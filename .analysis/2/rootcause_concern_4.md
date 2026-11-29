# Concern #4 Investigation: agentfactory's self-modifying behaviours can be turned off, cleared per trial, or held constant and recorded

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Requirement under test: IMPLREADME "Known threats to a valid result", items 1–5 ("Each is a requirement: the condition is either fixed across every trial or recorded per trial"), read together with 7.3 (a candidate may not change step ids, gates or artifact paths) and "Facts" (`af sling --model <profile>`; `/perfeval-agent` reads step records, transcripts and request payloads).

Source examined: open-source agentfactory at `54e6f11` (the same commit as the installed `af v0.5.0-1-g54e6f11`; Claude Code `2.1.322`). Paths below are relative to that checkout unless they start with `<factory>/` (the installed dev factory at `/home/dev/af/agentfactory-evals/.agentfactory/`). Everything I ran was read-only (`--help`, `status`, file reads).

## Verdict: VALIDATED

## Summary

Only one of the five threats can be met as written with what `af` provides: the continuous-improvement hook (3). It is off by default, needs two switches to turn on, is off in this factory, and the `formula_digest` on each `instance_start` record proves the formula did not change. Tokenomics (2) has a working off switch, and with it off the learned digest has no effect. The thinking level actually used can be read from the request records (`params.output_config.effort`). But IMPLREADME's assumption that tokenomics off stops "recycle a session at a step boundary" is false. The step-boundary handoff has its own occupancy trigger (`step_context.handoff_pct`), which tokenomics does not gate and nothing can switch off.

The other three threats fail in at least one leg:

- **Memory vault (1).** The injection hook is hard-coded in the embedded settings template and has no off switch. No `af` verb clears the vault; every teardown verb is built to keep it. The only `af` record of an injection is a pin count, kept for the last 8 sessions and overwritten. Every agent's identity file tells it to `af memory add` during its run, so trial N writes the notes that trial N+1 receives. This session showed it: it started with one note from an earlier run, and `memory_injected.json` recorded `pins_rendered: 0`.
- **Fidelity gate (4).** Only the factory-wide switch works. `af fidelity off --agent` is recorded but not honoured, which contradicts the CHANGELOG. The gate's state is not stamped on any step record. Its per-evaluation log lives in the agent's own `.runtime/`, which disappears with the worktree. "Same setting" is not "same treatment": the gate fires only while a formula is hooked (never on the bare-model row), once per Stop event (so a profile that takes more turns is graded more), and on a stochastic Haiku grader. During this investigation it graded this very agent 7 times in about 4 minutes and flagged once.
- **Watchdog and recovery (5).** Silence nudges type text into the pane and write no record. Watchdog-initiated and observer-logged respawns carry an empty `instance_id`; all 3 lines in this factory's log do. The recovery breaker, including a 6-per-24-hour rate cap, persists across trials until an operator resets it. The PreCompact `compact-handoff` and the step-boundary handoff cannot be switched off. Settings such as the silence timeout are not recorded anywhere.

So the requirement can be met only if the evals runner itself resets and captures state around every trial. `af` switches alone cannot do it.

## 5-Whys Analysis

### Why #1: Why can the evals not satisfy threats 1–5 just by setting `af` switches?

Because for several behaviours `af` gives either no off switch or no per-trial record. Where both exist, the record does not cover the trial.

- **Memory: no off switch.** `af memory check --inject` is a fixed `SessionStart` hook in the embedded template (`internal/claude/config/settings-autonomous.json:72-89`, entry at `:86`; same in `settings-interactive.json:64`). `internal/config/` has no config key for memory; `grep` for any memory enable or disable key finds none. The subcommands are `add|list|show|graduate|expire|pin|unpin|import|export|status|check` (`internal/cmd/memory.go:82-208`). None of them clears a vault, and "Agents have no destructive verb here at all" (`USING_MEMORY.md:13-15`). The vault survives `af done`, `af down`, `af down --reset`, `af sling --reset`, worktree garbage collection and `af install --agents` (`USING_MEMORY.md:34-38`; `internal/config/paths.go:64-72`, which says the location was chosen so that nothing erases it). It is cleared only by deleting `<factory>/memory/<agent>/` from the filesystem; `memory.List` returns empty for a missing directory (`internal/memory/store.go:206-207`). A fresh container also clears it (`USING_MEMORY.md:40-44`), unless `AF_MEMORY_HOST_DIR` bind-mounts it from the host (`USING_MEMORY.md:107-117`).
- **Memory: the agent refills the vault.** Every role template carries the Memory Protocol: "Record a learning the moment you earn it: `af memory add`" (`internal/templates/memory_protocol.go:22-28`; `internal/templates/roles/fable-implement.md.tmpl:281-289`). The `formula` tag on a note only changes its ranking; it does not filter which notes are served (`internal/memory/slice.go:94-96,178-179`). So a vault empty at the start of trial 1 is not empty at the start of trial 2. Within one trial, a respawned session is also served whatever the previous session wrote.
- **Step-boundary recycle: no off switch, and not part of tokenomics.** `shouldBoundaryHandoff` fires on `pct >= cfg.HandoffPct` regardless of the tokenomics posture (`internal/cmd/done.go:454-471`). Only `admissionNoFit` and `efficiencyRelaunch` are tokenomics operands. A written `0` means "absent" and is replaced with the default, 75 (`internal/config/startup.go:629-636`). A written value must be 1–99, at or above `context_advisory_pct` and below `context_threshold_pct` (`startup.go:647-667`). The furthest it can be pushed is 98% with `context_threshold_pct` 99.
- **PreCompact handoff: no off switch.** `af compact-handoff` is hard-coded (`settings-autonomous.json:91-100`). For an autonomous agent it always recycles instead of letting Claude Code compact (`internal/cmd/compact_handoff.go`, Long text).
- **Fidelity: the per-agent switch does nothing.** `af fidelity off --agent` prints "no hook reads the override dir today, so the gate still grades" the agent (`internal/cmd/fidelity.go:192`). The hook reads only the factory-wide file (`hooks/fidelity-gate.sh:62-67`). This contradicts `CHANGELOG.md:298` ("exempts one misfiring agent instead of the whole factory").

### Why #2: Why do the records that do exist not give a per-trial account?

Because they record factory health, not experimental treatment: they are bounded, overwritten, kept per agent directory, or missing the trial key.

- **Memory injection record.** `.runtime/memory_injected.json` holds only `pins_rendered`, `pins_total` and `updated`, for at most 8 sessions, and is rewritten in place (`internal/cmd/memory_injected.go:17-31,51-87`). It never records how many ordinary notes were served or which ones. The only full record is the transcript's `hook_success` attachment for the `af memory check --inject` command (verified below).
- **Silence nudges.** `handleSilenceNudge` sends keys and discards the result. It writes no log line, no record and no breadcrumb (`internal/cmd/watchdog.go:138-140,155-160,1326-1334`). The nudge reaches the transcript only as a user turn whose text starts `your job is to \`af prime\`, execute, \`af done\``.
- **Respawn lines without `instance_id`.** `instance_id` is copied only from `opts.TriggerDetail.InstanceID` (`internal/cmd/recovery.go:1238`). The watchdog's crash and error-pattern respawn builds `RespawnOptions` with no `TriggerDetail` (`watchdog.go:674-681`), and observer lines (`unattributed_respawn`, `backend_stall_respawn`) carry none either. `session_id` is back-filled (`recovery.go:1225-1227`), so a line can be joined to a trial only through `session_id` → `session_start.instance_id`, and that works only while step records exist.
- **Recovery log rotation.** The log rotates at 10,000 lines and keeps one previous generation (`recovery.go:244`, `:345-392`).
- **Mail-only error patterns.** These escalate by mail and write no recovery-log line (`watchdog.go:662-666`).
- **Fidelity state not on step records.** The step schema carries `tokenomics_state` (on `instance_start`), `effort_level` (on `session_start` and `step_end`), `gate_flags` (on `step_end`) and `formula_digest` (on `instance_start`) (`internal/telemetry/event.go:206,283,334,364`; confirmed in `<factory>/telemetry/steps/rootcause-all.jsonl`). It has no field for fidelity-gate state, improvement-hook state, memory injection, or watchdog, recovery or step-context settings.
- **Fidelity logs per agent directory.** The per-evaluation `fidelity_log.jsonl` and `fidelity_debug.log` are written to `$(pwd)/.runtime`, the agent's own directory (`hooks/fidelity-gate.sh:16,302`). For a worktree agent that directory is deleted with the worktree.
- **`effort_level` is the request, not the use.** The step record's `effort_level` is only the launch environment variable `CLAUDE_CODE_EFFORT_LEVEL` (`internal/cmd/prime.go:558-564`), not what the API was sent.

### Why #3: Why does a constant setting not give a constant treatment, as threats 4 and 5 assume?

Because the gate and the supervisor respond to what the run does, and that differs by row.

- **Fidelity only fires with a formula.** The gate fires only while a formula is hooked (`USING_AGENTFACTORY.md:377`; `fidelity-gate.sh:123-133`, which exits on a step that is not ready). So the "Opus 5.5 `xhigh`, no formula" row is never graded and never mailed, whatever the setting.
- **More turns, more grading.** It fires on every Stop event. A profile that takes more turns gets more Haiku grading and more chances of a `STEP_FIDELITY` urgent mail (`fidelity-gate.sh:343`) that causes another turn.
- **The grader is not controlled by the profile.** It is `claude -p --model haiku` (`fidelity-gate.sh:287`). The `haiku` alias resolves per Claude Code version (in this factory it resolved to `claude-haiku-5-5`, per the grader transcripts). Its verdicts are stochastic, and its tokens come from the same subscription.
- **Recovery state carries across trials.** The breaker at `<root>/.runtime/recovery/<agent>.json` "never expires on its own" (`USING_RECOVERY.md:295-301`). `rate_cap_max` 6 per `rate_cap_window_secs` 86,400 counts recycles across trials of the same agent (`startup.json` defaults, `af watchdog --help`). Once it latches, later trials get no recovery at all until `af recovery reset <agent>`, which is operator-only.
- **Sticky profile marker.** `af sling --model` writes `.runtime/model_override` (`internal/cmd/sling.go:1205,1581-1591`). A later trial slung without `--model` into the same agent directory inherits it, because the marker is precedence step 2 (`USING_RECOVERY.md:181-183`). Only `--reset` wipes it.

### Why #4: Why does IMPLREADME expect the switches to suffice?

It describes each threat by its observed effect and assigns it to one switch.

- **The step-boundary recycle is assigned to tokenomics.** IMPLREADME blames "recycle a session at a step boundary" on "learned telemetry and tokenomics". In the code the boundary handoff is the cooperative rung of the context ladder (`USING_RECOVERY.md:74-81,378-392`; `startup.go:73-77`). Two of its three triggers are tokenomics operands; the occupancy trigger is not.
- **"Off" is expected to be enough elsewhere.** For memory it is not, because there is no off. For fidelity it is not, because the per-agent off is a no-op and the treatment varies by row. For the watchdog it is not, because nudges are unrecorded.
- **The documentation contradicts itself on the digest.** `USING_TELEMETRY.md:304` says "Nothing reads this summary yet", while `USING_TOKENOMICS.md:335-338` and the code (`internal/cmd/tokenomics_admission.go:165,235-240,579-601`) read the digest for admission and effort when tokenomics is on.

### Why #5 (root cause): Why is there no single place that makes a trial clean?

agentfactory is built so that durability and supervision cannot be turned off:

- the vault exists to outlive every teardown;
- the context ladder is validated so that its cooperative rung always fires before forced recovery;
- hooks never block and fail open (ADR-007);
- the watchdog always runs ("narrows what the watchdog DOES, never whether it RUNS", `af watchdog --help`).

That is right for a production factory and wrong for an experiment. agentfactory-evals has no layer that resets and captures state around each trial, and the requirement assumes `af` provides one. **The root cause is a missing capability in the design: a per-trial reset-and-capture contract owned by the evals runner, naming each file, switch and transcript marker.**

## Evidence Gathered

### Threat 1: memory vault

| Finding | Source | Evidence |
|---|---|---|
| (a) Mechanism | `internal/claude/config/settings-autonomous.json:86`; `internal/cmd/memory.go:1115-1171` | `SessionStart` runs `af memory check --inject`; it serves up to 5 notes and the pins (≤ 4 KB), and an empty vault injects 0 bytes (`memory.go:1165-1166`) |
| (b) No off switch | `internal/cmd/memory.go:82-208`; `USING_MEMORY.md:13-15` | No disable key or clear verb; "Agents have no destructive verb here at all" |
| (b) State is factory-wide, keyed per agent | `internal/config/paths.go:64-83`; `USING_MEMORY.md:10` | `<factory-root>/.agentfactory/memory/<agent>/`; worktree agents share the factory-root vault (this session: worktree agent served from `<factory>/memory/rootcause-all/`) |
| (b) Survives every `af` teardown | `USING_MEMORY.md:34-38` | "untouched by `af done`, `af down`, `af down <agent> --reset`, `af sling --agent <name> --reset`, worktree garbage collection…" |
| (b) How to clear | `internal/memory/store.go:206-207` | A missing vault directory reads as empty, so `rm -rf <root>/.agentfactory/memory/<agent>` clears it; a new container also clears it unless `AF_MEMORY_HOST_DIR` is set (`USING_MEMORY.md:107-121`) |
| Agents write notes during a run | `internal/templates/memory_protocol.go:22-28`; `roles/fable-implement.md.tmpl:281-289` | "Record a learning the moment you earn it: `af memory add`…" is in `fable-implement`'s identity |
| (c) `af` record is pins only | `internal/cmd/memory_injected.go:17-31,51-87` | `{pins_rendered, pins_total, updated}`, at most 8 sessions, overwritten |
| (c) Transcript holds the real record | this session's transcript (`85b7804f…jsonl`, record 5) | `attachment.type=hook_success`, `hookName=SessionStart:startup`, `command=… af memory check --inject`, non-empty content that included the earlier run's note; at the same time `memory_injected.json` = `pins_rendered:0, pins_total:0` |
| Claude Code's own auto-memory is off by environment only | `quickstart.sh:1766` | `export CLAUDE_CODE_DISABLE_AUTO_MEMORY="${…:-1}"` written to the shell rc; set (`1`) in this session; no `~/.claude/projects/*/memory` directories exist |

### Threat 2: learned telemetry and tokenomics

| Finding | Source | Evidence |
|---|---|---|
| (b) Two-key umbrella, off by default | `USING_TOKENOMICS.md:74-79`; `tokenomics_admission.go:344-346` | `af tokenomics off` (`.agentfactory/.tokenomics`) **or** `startup.json` `tokenomics.enabled:"off"` vetoes every mechanism; each toggle write is logged to `.agentfactory/.tokenomics.log` |
| (b) Learned reads are gated | `tokenomics_admission.go:235-240,547-551,357-363` | With the umbrella off, admission reads no digest and the effort actuator exports the profile's declared level unchanged |
| (d) Digest: location and persistence | `internal/telemetry/rebuild.go:10-17`; `telemetry_digest.go:47-50,96,114-119` | `telemetry/digest/<formula>.json`, built across agents and **merged** with stored history; it is re-derived from `telemetry/steps/*.jsonl{,.1}` at every `af done` |
| (d) How to clear the digest | `USING_TELEMETRY.md:298-305` | "delete the directory first if what you want is a rebuild from only what the store can still prove": delete both `digest/` and the step records, otherwise the next close rebuilds it; unnecessary while tokenomics is off |
| (d) `prime_cost` is a measurement, not learning | `internal/cmd/prime_economics.go:60-61,75-90` | One record per agent, reset when the session id changes, behind the telemetry gate |
| (d) No cost-record writer in the OSS build | `grep` over `internal/` | No writer for `telemetry/cost/`; `<factory>/telemetry/` has only `digest/`, `steps/` and `prime_cost/`. IMPLREADME's seed table names cost records, which this build does not produce |
| (c) Per-trial records | `event.go:334,364`; `<factory>/telemetry/steps/rootcause-all.jsonl` | `instance_start.tokenomics_state`, `session_start` and `step_end` `.effort_level`, and intervention records `{mechanism, action, objective, effort_level}` |
| Step `effort_level` is the requested level | `internal/cmd/prime.go:558-564` | Read from `os.Getenv(CLAUDE_CODE_EFFORT_LEVEL)` |
| The level actually sent is readable | this session's transcript `api-request` record | `params.output_config.effort` = `xhigh`, `params.model` = `claude-opus-5-5` |
| Step-boundary recycle is not gated by tokenomics | `internal/cmd/done.go:454-471` | `return admissionNoFit \|\| efficiencyRelaunch \|\| pct >= float64(cfg.HandoffPct)` |
| …and cannot be disabled | `internal/config/startup.go:629-636,647-667` | `0` is replaced by the default 75; a written value must be 1–99 and below `context_threshold_pct` |
| …but is recorded with its instance | `done.go:584`; `USING_RECOVERY.md:69-81` | `recycleDetail{ObservedPct, ThresholdPct, InstanceID}` → recovery-log `trigger=step_boundary_handoff` |
| Sticky per-launch profile | `internal/cmd/sling.go:1581-1591` | `.runtime/model_override` written on `--model`, read on a later launch, wiped only by `--reset` |
| Installed state | `af tokenomics status` | `tokenomics: off`; `umbrella: startup.json tokenomics.enabled=off`; `learned coverage: 6 aggregates`; no interventions on disk |

### Threat 3: continuous-improvement hook

| Finding | Source | Evidence |
|---|---|---|
| (a) Mechanism and hold time | `USING_AGENTFACTORY.md:389-400`; `internal/cmd/improvement.go:877-887` | Fires on a dispatched final `af done`; the agent edits `<root>/.agentfactory/store/formulas/<agent>.formula.toml`; the pending marker is reaped after 30 min (`AF_IMPROVEMENT_REAP_AFTER`) |
| (b) Switch: two keys, off by default | `af improvement --help`; `USING_AGENTFACTORY.md:398` | Fires only if `.agentfactory/.improvement-hook` = `on` **and** the agent's `continuous_improvement` flag is set; "never seeded by `af install --init` (absent ⇒ off)" |
| (b) `af up` re-applies `startup.json` | `internal/cmd/up.go:476-481`; `fidelity.go:548-551` | `"improvement":"off"` rewrites the toggle file on every blanket `af up` |
| (c) Per-trial record | `event.go:206` | `instance_start.formula_digest` proves which formula text ran |
| Installed state | `af improvement`; `<factory>/startup.json` | `improvement hook: off`; `fable-implement off skipped`; `agents.json` has no `continuous_improvement` key for `fable-implement` |

### Threat 4: fidelity gate

| Finding | Source | Evidence |
|---|---|---|
| (a) Mechanism | `hooks/fidelity-gate.sh:287,343,354-370`; `settings-autonomous.json:123` | Stop hook → `claude -p --model haiku`; a flag sends an urgent `STEP_FIDELITY` mail to the agent; 3 flags send `FIDELITY_ESCALATION` to the agent and the supervisor |
| (b) Factory-wide switch only | `fidelity-gate.sh:62-67`; `internal/cmd/fidelity.go:104-108,192` | The hook reads `.agentfactory/.fidelity-gate` alone; the `--agent` override is "recorded … no hook reads the override dir today" |
| Contradiction with the CHANGELOG | `CHANGELOG.md:298` | "`af fidelity off --agent <name>` exempts one misfiring agent instead of the whole factory" |
| (b) When "off" is refused | `fidelity.go:513-517`; `USING_AGENTFACTORY.md:144` | Refused while `<root>/.runtime/hooked_formula` exists, and inside an agent session |
| (b) Default and re-assertion | `af fidelity --help`; `<factory>/.fidelity-gate.log` | On by default (seeded by `install --init`); `af up` re-applies `startup.json` (`… af-up on` lines) |
| Fires only with a formula | `USING_AGENTFACTORY.md:377`; `fidelity-gate.sh:123-133` | "Fires only while a formula is active" |
| (c) Per-evaluation record | `fidelity-gate.sh:16,302,392-402` | `$(pwd)/.runtime/fidelity_log.jsonl`: `{ts, step_id, verdict_ok, violations_after, escalated, interventions, effort_level}`; also `fidelity_debug.log` (`EXIT2: gate_disabled` on every Stop when off) |
| (c) Flags on step records | `internal/cmd/telemetry_gate_flags.go:12-19,55-80`; `event.go:283` | `step_end.gate_flags` counts the agent's `STEP_FIDELITY`/`QUALITY_GATE` mails in the step window |
| (c) Gate state not on step records | `event.go` (full schema) | No fidelity-state field |
| Grader leaves its own transcripts | `~/.claude/projects/<agent-dir-slug>/` | 7 short `entrypoint=sdk-cli` sessions on `claude-haiku-5-5` next to this agent's `cli` transcript (rapid-soldesign-plan's directory has 3) |
| Live effect on this agent | `<worktree agent>/.runtime/fidelity_log.jsonl` | 7 evaluations between 01:52:53Z and 01:56:52Z; the last has `verdict_ok:false, violations_after:1` |
| Quality gate is the same kind of hook | `settings-autonomous.json:119`; `<worktree agent>/.runtime/quality_debug.log` | Off in this factory (`EXIT2: gate_disabled` each Stop); not listed among IMPLREADME's threats |

### Threat 5: watchdog and recovery

| Finding | Source | Evidence |
|---|---|---|
| (a) Two surfaces | `USING_RECOVERY.md:9-27,228-240` | Pane monitoring (scope = `startup.json` `watchdog_agents`) and occupancy recovery (every live agent minus `recovery.exclude`) |
| (b) Switches | `USING_RECOVERY.md:369-371`; `af watchdog --help` | `recovery.enabled:false`; `recovery.exclude`; empty `watchdog_agents` makes pane monitoring inert; the process itself always runs; `--interval` and `--silence-timeout` are process flags that no config file holds |
| Nudge writes no record | `internal/cmd/watchdog.go:138-140,155-160,1326-1334` | `_ = watchdogNudgeFn(sessionID)`; nothing logged |
| Respawn line has no instance | `watchdog.go:674-681`; `recovery.go:1225-1238` | No `TriggerDetail` → `instance_id:""`; `session_id` back-filled |
| Observed in this factory | `<root>/.runtime/recovery_log.jsonl` | 3 lines (`backend_stall_respawn`, 2 × `unattributed_respawn`, one of them this agent at 01:37:54Z), all with `instance_id` empty and `session_id` set; no `self_handoff` line for the handoff that started this session (cause not determined) |
| (c) Recovery log | `recovery.go:244,272,298-318` | `<root>/.runtime/recovery_log.jsonl`, `{v, at, agent, trigger, observed_pct, threshold_pct, projected_pct, session_id, instance_id, resumed_step, attempt, outcome}`; rotates at 10,000 lines |
| (d) Breaker carries across trials | `recovery.go:260-269`; `USING_RECOVERY.md:291-325` | `<root>/.runtime/recovery/<agent>.json`, holding `rate_cap_count`, `halted` and more; never expires; `af recovery reset <agent>` is operator-only |
| Context advisory mail | `recovery.go:1984-2007` | One `CONTEXT ADVISORY` mail per session at 70%; no record beyond the mail; off when `recovery.enabled:false` |
| Respawns are visible in step records | `<factory>/telemetry/steps/rootcause-all.jsonl` | Each new session writes `session_start` carrying `instance_id` and `session_id`, which is the join key |
| Installed state | `<factory>/startup.json` (identical to the tracked `origin/main:.agentfactory/startup.json`) | `recovery.enabled:true`; `watchdog_agents` includes `fable-implement`; `step_context.handoff_pct:75` |

### IMPLREADME figures checked against `pro-data/` (result only)

| Figure | Result |
|---|---|
| "126 flags on 59 … step closes since 2026-11-14" | reproduced (for closes before 2026-11-28) |
| "… of 1,983 step closes" | not reproduced exactly (depends on the end bound; operator should recheck locally) |
| "recycle a session at a step boundary (22 times since 2026-11-14)" | not reproduced exactly (operator should recheck locally). Also check how many of those lines carry `projected_pct`: only those were caused by tokenomics admission, and the rest would recur with tokenomics off |
| "lower the thinking level at launch (last seen in September 2026)" | reproduced |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Installed `af` matches the source | `af --version`; `git log -1` | PASS: `v0.5.0-1-g54e6f11` == `54e6f11` |
| Vault state | `af memory status` | Not empty: `rootcause-all (you) 2 active`, `rapid-soldesign-plan 2`, `design-v7 2`, `manager 4`; `fable-implement` 0 (no directory) |
| This session received memory | parsed own transcript record 5; read `.runtime/memory_injected.json` | CONFIRMED: `hook_success` attachment for `af memory check --inject` with content that included the 01:33Z note (written 4 min before this session at 01:37:13Z); `memory_injected.json` = `pins_rendered 0 / pins_total 0` (injection invisible to `af`'s own record) |
| Tokenomics posture | `af tokenomics status` | PASS off: both halves off, mechanisms dark, 0 interventions, 6 learned aggregates already on disk |
| Improvement posture | `af improvement` | PASS off: factory `off`, every agent `skipped` |
| Fidelity posture | `af fidelity status`; `cat <factory>/.fidelity-gate{,.log}` | `on`; provenance shows `af-up on` re-applied 4 times |
| Fidelity firing live | read the agent's `.runtime/fidelity_log.jsonl` and `fidelity_debug.log`; listed `~/.claude/projects/<slug>/` | 7 evaluations in about 4 min, 1 flagged; 7 Haiku `sdk-cli` transcripts beside the agent's |
| Tracked config equals installed | `git show origin/main:.agentfactory/startup.json \| diff - <factory>/startup.json` | IDENTICAL |
| Recovery log attribution | parsed `<root>/.runtime/recovery_log.jsonl` | 3/3 lines `instance_id` empty, `session_id` set |
| Step-record field coverage | parsed `<factory>/telemetry/steps/rootcause-all.jsonl` | `instance_start{tokenomics_state, formula_digest, af_version, model}`, `session_start{effort_level, model}`, `step_end{effort_level, gate_flags, model}`; no fidelity, improvement, memory or recovery-settings field |
| Requested vs sent effort | parsed own transcript `api-request` | `params.output_config.effort` present (`xhigh`) |
| Claude Code auto-memory | `env`; `ls ~/.claude/projects/*/memory` | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`; no auto-memory directories |
| Seed figures | private count script under `<scratchpad>/c4/` (extract deleted afterwards) | See the table above (result only) |

## Conclusion

**VALIDATED.** The assumption that each of threats 1–5 can be "turned off, cleared per trial, or held constant and recorded" using agentfactory as it ships does not hold.

**What holds:**
- Threat 3 (improvement hook): off by default, needs two switches, `af up` re-applies it from `startup.json`, and `instance_start.formula_digest` is the per-trial proof. It is met as written.
- Threat 2, the learned-data half: the tokenomics umbrella has a real off switch, its toggle writes are logged, `instance_start.tokenomics_state` records it, and with it off neither the digest nor the effort actuator touches a run (`tokenomics_admission.go:235-240,547-551`). The thinking level actually sent is in each request record (`params.output_config.effort`).

**What fails:**
1. **Memory (1).** There is no off switch and no `af` clear verb. Every teardown verb deliberately keeps the vault. Agents are told to write to it during every run. The only `af` record of an injection is a pin count. This session started with a note from an earlier run.
2. **Step-boundary recycle (2).** It is not a tokenomics behaviour. Its occupancy trigger cannot be switched off (`done.go:471`, `startup.go:629-667`). It is recorded with its instance id, though, so it must be recorded rather than switched off.
3. **Fidelity (4).** Only the factory-wide switch works; per-agent off is a no-op, contrary to `CHANGELOG.md:298`. The gate's state is on no step record. Its run log disappears with the worktree. Its treatment differs between the formula rows and the bare-model row, and with turn count, even when the setting is identical.
4. **Watchdog and recovery (5).** Nudges leave no record. Watchdog and observer respawn lines have no `instance_id`. The breaker and its 24-hour rate cap carry across trials. `compact-handoff` cannot be switched off. Watchdog settings are not recorded.

**What the design must do.** It must own a per-trial reset-and-capture contract in the runner, run as the operator inside the container, never on the host.

1. **Before every trial:**
   - Delete `<root>/.agentfactory/memory/<agent>/` and check `af memory status` shows 0 for the agent, or give each trial a fresh factory. Never set `AF_MEMORY_HOST_DIR`.
   - Run `af recovery reset <agent>`.
   - Slice every trial with an explicit `--model <profile>` (or `--reset`) so `.runtime/model_override` cannot leak from the last trial.
   - Assert `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` in the agent environment.
   - Pin the eval factory's `startup.json`, tracked in this repository: `tokenomics.enabled:"off"`, `improvement:"off"`, one fixed `fidelity` value, fixed `recovery`, `step_context` and `watchdog_agents`. Apply it with a blanket `af up` before any formula is hooked at the root.
   - Recommend `fidelity:"off"` for every row, so the bare-model row and the formula rows get the same treatment and grader tokens do not mix into trial tokens. If it is kept `on`, record `gate_flags` and the grader runs as covariates.
2. **After every trial, before teardown, store in the raw store (6.2):**
   - the agent's `.runtime/` (`fidelity_log.jsonl`, `fidelity_debug.log`, `quality_debug.log`, `memory_injected.json`, `model_override`);
   - the factory-root recovery-log lines in the trial window, and `.runtime/recovery/<agent>.json`;
   - the toggle files and their `.log` provenance;
   - digests of `startup.json`, `models.json` and `agents.json`;
   - the vault listing before and after the trial.
3. **Derive from the transcripts:**
   - non-empty `SessionStart` `af memory check --inject` attachments;
   - watchdog nudge turns (the fixed `your job is to \`af prime\`…` text);
   - injected `STEP_FIDELITY`, `FIDELITY_ESCALATION`, `CONTEXT ADVISORY` and `HANDOFF` mails;
   - Haiku `sdk-cli` grader sessions, separated from the agent's own;
   - per-request `effort` and `model`.
   Join each respawn to its trial by `session_id` → `session_start.instance_id`, or by agent and time window, since threat 14 allows only one trial per agent per factory at a time.
4. **Mark a trial invalid,** or record the condition as a named covariate, when:
   - the vault was not empty at start;
   - `tokenomics_state` is `on`, or any intervention record exists;
   - `formula_digest` differs from the configured one;
   - the breaker was halted;
   - a nudge, `compact_handoff` or `step_boundary_handoff` occurred (these are covariates under threat 8).
5. **Correct the requirement text:** threat 2 should not promise that tokenomics off removes step-boundary recycles, and threat 4 should not rely on `af fidelity off --agent`.
