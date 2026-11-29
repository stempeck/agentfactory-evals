# Concern #3 Investigation: A model profile can be set per trial (model, thinking level, sub-agent model independently), fast mode can be kept off and detected, and no row is distorted by context-window size

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

Mixed result. The sub-claims split as follows:

| # | Sub-claim (IMPLREADME source) | Holds today? |
|---|---|---|
| A | `af sling --model <profile>` selects a profile for one run, and the profile carries model and thinking level (Facts; 4.1) | **Holds**, with two caveats: the override marker is sticky, and af's step records name the profile, not the model each request was served by |
| B | The profiles the table needs exist (Intended outcome; D) | **Partly.** Only `opus-5-5` (xhigh) and `opus-5-5-high` ship in the pinned OSS seed. `opus-5-5-medium` and `sonnet-5-5-high` exist only in this repo's tracked `models.json`. No planted-regression profile and no sub-agent-model profile exists anywhere |
| C | The thinking level is actually passed and can be verified per request (threat 2; 5.5) | **Holds** for passing it. Per-request verification is possible from transcripts and OTel, but nothing in af or `/perfeval-agent` performs it |
| D | The sub-agent model can be set independently (Terms; 4.1; threat 9) | **Fails as af documents it.** af describes the semantics Claude Code had before v2.1.251. On the pinned Claude Code 2.1.322, `CLAUDE_CODE_SUBAGENT_MODEL` alone is outranked by the model the main session passes and by built-in agent definitions. `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` is needed, and no profile or af document uses it. Threat 9's statement "run on the main session's model" is **not reproduced** in the seed export (operator should recheck locally) |
| E | Fast mode is kept off (4.2; 10.1) | **Not guaranteed.** af has no fast-mode handling. No profile sets `CLAUDE_CODE_DISABLE_FAST_MODE`. Claude Code persists `fastMode` in user settings, and af sessions read those settings. On a subscription, fast mode bills usage credits |
| F | A trial that used fast mode is detected (4.2; 5.5) | **Feasible, not built.** Every assistant record carries `usage.speed`, and OTel `api_request` carries `speed`. Nothing in af reads either |
| G | No row is distorted by context-window size (threat 8) | **Holds for the planned rows.** Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2 all have 1M windows, and the profiles declare identical windows. The tool to check a window exists but has never been run in this factory. The 395,000-token figure is **not reproduced** (operator should recheck locally) |

## Summary

The basic mechanism works. `af sling --model <profile>` exports a `models.json` profile verbatim on the launch line, including `CLAUDE_CODE_EFFORT_LEVEL`. The selection is persisted, so step-boundary handoffs and watchdog respawns keep it, and Claude Code ranks that environment variable above every other effort setting, sub-agents included.

Three parts of the requirement cannot be met as written with what exists today:

1. **A sub-agent model cannot be pinned the way af documents.** af's own docs and code comments say `CLAUDE_CODE_SUBAGENT_MODEL` "overrides a sub-agent's own model choice". Since Claude Code v2.1.251 it does not: the model the main session passes on an Agent call and an agent definition's `model` both outrank it. Only `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) pins every sub-agent. In this dev factory, a built-in `claude-code-guide` sub-agent ran on `claude-haiku-5-5` under a `claude-fable-5-2` main session.
2. **Nothing keeps fast mode off.** No profile sets `CLAUDE_CODE_DISABLE_FAST_MODE=1`, and af does not handle fast mode at all. Fast mode is supported on both baseline models (Opus 5.5, Fable 5.2), persists across interactive sessions once toggled, and on a Max plan draws usage credits even with plan usage remaining.
3. **Detection and verification are unbuilt.** No af parser reads per-request `speed`, `effort` or sub-agent `model`.

Two profiles needed by the intended-outcome table are not in the pinned OSS seed. Context windows are not a problem for the four candidate models: all are 1M and every profile declares the same window.

## 5-Whys Analysis

### Why #1: Why might a trial not run under the profile the table row names?
Selecting the profile works.
- `af sling --help` lists `--model string  Per-agent model profile (or raw model id) from models.json — overrides the per-agent default for this launch` (OSS `internal/cmd/sling.go:111`).
- Precedence is `firstNonEmpty(cliModel, marker, agentModel(cfg, agent), legacyEntryModel, defaultModel(cfg))` (`internal/config/models.go:950-951`).
- The override is written to `<agentDir>/.runtime/model_override` (`sling.go:1202-1206`, `:1587-1591`), and respawns read it back (`sling.go:1331`, `internal/cmd/helpers.go:128-136`). Handoff, compaction and watchdog relaunches therefore keep the profile.
- Effort is exported "on every launch path — `af sling`, `af up`, and every handoff / compact / watchdog relaunch" (`USING_MODELS.md:93-94`). Tokenomics, the only thing that may lower it, is off in this factory (`.agentfactory/.tokenomics` = `off`; `startup.json` `tokenomics.enabled: "off"`).
- The escalate arm "Cannot fire in this release" (`USING_TOKENOMICS.md:148`), and `dispatch.json` pins no model.

There are two real gaps:
- **(a) Sticky marker.** The marker outranks the agents map and stays until `--reset` (`sling.go:1580-1586`). A trial launched without `--model` after an override trial in the same agent dir would silently run the previous trial's profile.
- **(b) Profile name, not served model.** af's step records carry the profile name with `model_source` "override" (`internal/cmd/telemetry_record.go:113-131`), never the model each request ran on. The statusline/window advisory ignores `--model` altogether: "an agent launched with `af sling --model X` is reported against the profile its configuration names rather than the one it is running" (`internal/cmd/statusline.go:523-526`).

### Why #2: Why can't the rows of the intended-outcome table be launched from a fresh install of the pinned agentfactory?
Because two of the profiles are not in the pinned seed.
- A fresh install seeds `models.json` from the agentfactory clone's own `.agentfactory/models.json` (`internal/cmd/seed_configs.go:65-96`).
- At pin 54e6f11 that file defines `opus-5-5` (xhigh), `opus-5-5-high` and `sonnet-5-5` (xhigh), but **not** `opus-5-5-medium` or `sonnet-5-5-high`.
- Both exist in this repo's tracked `origin/main:.agentfactory/models.json`, added by commit `bf413de` (2026-11-28, "Updated models and startup settings"), and so in the installed dev factory.
- No profile exists anywhere for the planted-regression row (smallest model, lowest thinking level: Haiku 5.5 `low`), or for any "sub-agent model only" row.

Adding profiles is "a config edit, not a code change" (`USING_MODELS.md:20-21`). A scratch-root test shows af accepts the needed keys (Tests, row 4).

### Why #3: Why can't the sub-agent model be set independently as af documents?
- af says `CLAUDE_CODE_SUBAGENT_MODEL` "overrides a sub-agent's own model choice" (`USING_MODELS.md:37`). Its code says "the host documents it as overriding the per-invocation model parameter AND a sub-agent definition's own model frontmatter" (`internal/config/models.go:702-704`).
- The current public docs say the reverse. The env-var reference says: "Two sources take precedence over it: a model Claude passes when it spawns the agent, and a `model` field in the agent's definition, including `inherit` … Before v2.1.251, this variable overrode both the per-invocation model and the definition's `model` field" (https://code.claude.com/docs/en/env-vars).
- The installed Claude Code is 2.1.322: it is the `version` on every local transcript record and the pin in `CHANGELOG.md:28`. af's description is therefore stale.
- To pin every sub-agent you must "set `CLAUDE_CODE_SUBAGENT_MODEL` to that model and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` to `1`. Requires Claude Code v2.1.257 or later … Setting `CLAUDE_CODE_SUBAGENT_MODEL` alone doesn't change the built-in Explore and Plan models" (https://code.claude.com/docs/en/sub-agents). Forks still keep the parent's model.
- The built-in `claude-code-guide` type runs on Haiku (same page).
- No profile in the pinned seed or the installed factory sets `_FORCE`. Every launch whose profile does not declare `CLAUDE_CODE_SUBAGENT_MODEL` exports it as `''`: it is in `RedirectFamilyEnvVars` (`models.go:271-281`), cleared at `internal/session/session.go:644-648`, and visible in this session's own environment.

Observed in this dev factory (Claude Code 2.1.322), from its own sub-agent `.meta.json` and transcript records:
- `general-purpose` sub-agents inherited the parent's model and effort (opus-5-5/xhigh under opus-5-5/xhigh).
- A built-in `claude-code-guide` sub-agent ran `claude-haiku-5-5` under a `claude-fable-5-2` main session.

So "sub-agents run on the main session's model" (threat 9) is true only by default. The main session can choose otherwise per Agent call, and built-in types do. Checked against the seed export, the statement is **not reproduced** for every fable-implement worktree (operator should recheck locally).

The formula is not the cause: `fable-implement.formula.toml` (identical to OSS, sha256 `f6ba250b…`) names no model or sub-agent type for its investigators (`:525`) or its blind reviewer (`:867`). It therefore hard-codes nothing that would override a profile.

### Why #4: Why can't fast mode be relied on to stay off, and why isn't it detected?
**Off.** af contains no fast-mode handling. The only mention in Go code is an ignored `fast_mode` field in a statusline fixture (`internal/statusline/testdata/README.md:18`). No profile sets `CLAUDE_CODE_DISABLE_FAST_MODE` ("Set to `1` to disable fast mode", env-vars page).

Claude Code saves the `/fast` toggle to the `fastMode` user setting, and "fast mode you turn on in an interactive session persists across sessions on a supported model" (https://code.claude.com/docs/en/fast-mode). af sessions are interactive. They get only a project `.claude/settings.json` (`internal/claude/settings.go:35-54`), and af sets no per-agent `CLAUDE_CONFIG_DIR` (`models.go:374-375` reserves it to the plugin channel). The user-level `~/.claude/settings.json` therefore applies to every agent. It has no `fastMode` key on this dev machine today, but nothing enforces that in a container.

Fast mode is supported on `claude-opus-5-5` and `claude-fable-5-2`, the two baseline models (https://platform.claude.com/docs/en/build-with-claude/fast-mode). "For Claude Code users on subscription plans … fast mode is available via usage credits only", and "Fast mode usage draws directly from usage credits, even if you have remaining usage on your plan" (fast-mode page). One fast request is thus also a 10.1 violation (separately billed spend).

**Detected.** The API reports it per request: "The response `usage` object includes a `speed` field … either `"fast"` or `"standard"`" (fast-mode API page). Claude Code's OTel `api_request` event carries `speed` `"fast"`/`"normal"` (https://code.claude.com/docs/en/monitoring-usage).

The local transcripts carry `message.usage.speed` on 310 of 310 assistant records, all `standard`, in main and sub-agent files alike. But af's transcript readers and `/perfeval-agent` read only token counts. `perfeval.py:35` defines `USAGE_KEYS` = input, cache_read, cache_create and output; `:310-314` keeps only `usage`. The validity check 4.2 requires has to be built.

### Why #5: Why can the thinking level that actually ran be verified, and what limits it?
- af exports the declared level verbatim (`session.go:609-623`). Claude Code ranks `CLAUDE_CODE_EFFORT_LEVEL` first: it "Takes precedence over `--effort`, `/effort`, and the `modelSettings` and `effortLevel` settings" (env-vars page).
- For sub-agents, "The `CLAUDE_CODE_EFFORT_LEVEL` environment variable takes precedence over both [the `effort` field and parameter]" (sub-agents page).
- Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable models all accept `low` to `max` (https://code.claude.com/docs/en/model-config), so no planned row is silently clamped.

There are two per-request sources:
- **Transcripts (observed, undocumented).** Claude Code 2.1.322 writes top-level `effort` and `perTurnEffort` on every assistant record, sub-agents included. Locally, sessions launched before `models.json` was last written (01:34:26Z) show `fable-5-2`/`xhigh`, and later ones `high`. The recorded level tracks the profile.
- **OTel (documented).** `effort` is the "Effort level applied to the request" (monitoring page).

af itself records only the exported level, on `session_start` and `step_end` (`internal/telemetry/event.go:323-334`). That is the profile, not "the request records" threat 2 asks for.

There are two limits:
- **The fidelity grader runs outside the profile.** It runs `claude -p --model haiku` under `env -i HOME PATH` plus OTel only (`hooks/fidelity-gate.sh:278-287`), so it never sees the profile and runs at Haiku's default (`medium` observed). A per-request check must exclude grader sessions. They are constant across profiles.
- **Sub-agent effort cannot vary on its own.** With the env var set, the sub-agent's `effort` field, parameter and `CLAUDE_CODE_SUBAGENT_EFFORT` are all outranked. IMPLREADME does not ask for that factor, so this is a note, not a blocker.

### Why #6 (threat 8): Could a row measure window size rather than quality?
Not for the planned rows.
- **Equal windows.** Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2 all have a "1M tokens" context window (https://platform.claude.com/docs/en/about-claude/models/overview). Claude Code runs them "with the 1M window by default, with no `[1m]` suffix needed" (model-config page). The support article lists 1M for all four in Claude Code, with no usage-credit note (https://support.claude.com/en/articles/8606394).
- **Equal profile declarations.** Every relevant profile declares `CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000` and `CLAUDE_CODE_AUTO_COMPACT_WINDOW=500000`.
- **Equal recycle thresholds.** af's recycle rungs are percentages of occupancy against the full window: advisory 70, step-boundary handoff 75, forced recovery 85 (`startup.json:10-11,27`; `USING_RECOVERY.md:57,75-80,380-382`). Equal windows mean equal thresholds.
- **[Inferred] Rungs unlikely to fire.** On these profiles, Claude Code compacts at 500k before any rung (700k / 750k / 850k of 1M) can fire.
- **The 395,000-token figure.** The figure is **not reproduced** as an exact maximum in the export (operator should recheck locally). It is in any case below the 500k compaction point.

The check threat 8 demands exists. `af config models check <profile>` "runs the installed Claude Code harness once against a loopback stub and reports the context window it applies" (its `--help`). Launches whose recorded window is short of the declaration are refused unless `--accept-window` is passed (`CHANGELOG.md:20-22`). But it has never been run in this factory: there is no `.runtime/model_coverage/` record. The design must run it per profile, in the container, at the pinned Claude Code.

One residual unknown touches 10.1 rather than threat 8: whether Sonnet 5.5 context beyond 200K is covered by a Max plan's limits or billed to usage credits. Sonnet 4.6's 1M variant "requires usage credits on every subscription plan, including Max" (model-config page). The 5.5 entries carry no such note, but no page states the 5.5 billing outright.

### Root cause
agentfactory's profile mechanism selects and preserves the main model and thinking level, but it was not built to make each request's configuration a controlled, verified quantity. There are three gaps:
- **Sub-agent model.** af documents the sub-agent key with pre-v2.1.251 Claude Code semantics and never sets the force switch, so the sub-agent model is chosen per Agent call by the model under test.
- **Fast mode.** af has no fast-mode control at all, and Claude Code's persistent `fastMode` user setting reaches every af session.
- **Per-request verification.** af records the profile it selected, not the model, effort and speed each request reports, so none of 4.2, threat 2 or 5.5's "request speed as reported" is checked by anything that exists.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| `--model` flag selects a profile per launch | OSS `internal/cmd/sling.go:111` | `"Per-agent model profile (or raw model id) from models.json — overrides the per-agent default for this launch"` |
| Precedence: CLI > marker > agents map > default | `internal/config/models.go:951` | `selection := firstNonEmpty(cliModel, marker, agentModel(cfg, agent), legacyEntryModel, defaultModel(cfg))` |
| Override persisted for respawns, sticky until `--reset` | `sling.go:1202-1206,1580-1591` | `writeModelOverride(agentDir, reports.ModelName)`; "the existing --reset .runtime wipe cleans it" |
| Unknown profile names fail fast when models.json is populated | `sling.go:1321-1328` | `unknown model profile %q: not defined in models.json` |
| Profile keys emitted verbatim on launch line | `internal/session/session.go:609-623` | `exports += fmt.Sprintf(" %s=%s", ev.Key, shellQuote(ev.Value))` |
| Sub-agent model key cleared when undeclared | `models.go:271-281`; `session.go:644-648`; this session's env | `CLAUDE_CODE_SUBAGENT_MODEL` in `RedirectFamilyEnvVars`; session env shows `CLAUDE_CODE_SUBAGENT_MODEL=` |
| af documents stale sub-agent semantics | `USING_MODELS.md:37`; `models.go:702-704` | "it overrides a sub-agent's own model choice" |
| Current host semantics | https://code.claude.com/docs/en/env-vars | "Two sources take precedence over it … Before v2.1.251, this variable overrode both …"; `_FORCE` "Requires Claude Code v2.1.257 or later" |
| Pinned Claude Code version | `CHANGELOG.md:28`; local transcripts | "Claude Code is pinned to **2.1.322**"; all records `version` 2.1.322 |
| Built-in sub-agent ran a non-main model | local `subagents/*.meta.json` and transcript (dev factory) | `agentType: claude-code-guide`, records `claude-haiku-5-5`, parent `claude-fable-5-2` |
| general-purpose sub-agents inherit model and effort | local dev transcripts | 8 sub-agents: `claude-opus-5-5` / `xhigh` under `claude-opus-5-5` / `xhigh` |
| Formula hard-codes no sub-agent model | `fable-implement.formula.toml:525,867` | "Spawn 4 investigators **in a single message**"; "Spawn blind reviewer sub-agent", with no model or type |
| Pinned seed lacks two table profiles | OSS `.agentfactory/models.json` @54e6f11; `seed_configs.go:65-96` | profiles: codex, codex-subscription, default, fable-5, fable-5-2, lmstudio, opus-4-8, opus-5, opus-5-5, opus-5-5-high, sonnet-5-5 |
| Table profiles exist in this repo's tracked config | `origin/main:.agentfactory/models.json`, commit `bf413de` | adds `opus-5-5-medium`, `sonnet-5-5-high`, `sonnet-5-5-medium`, `fable-5-2-high`, `fable-5-2-medium` |
| Effort vocabulary validated at write | `models.go:124` | `effortLevels = {"low","medium","high","xhigh","max","auto"}` |
| Env effort outranks all, sub-agents included | env-vars page; sub-agents page | "Takes precedence over `--effort`, `/effort` …"; "takes precedence over both" |
| af records exported level, not per-request level | `internal/telemetry/event.go:323-334` | `EffortLevel` on `session_start` and `step_end` |
| af step records name the profile | `internal/cmd/telemetry_record.go:113-119` | `return marker, telemetry.ModelSourceOverride` |
| Window advisory ignores `--model` | `internal/cmd/statusline.go:523-526` | "reported against the profile its configuration names rather than the one it is running" |
| Per-request effort in transcripts | local dev transcripts, 310 assistant records | top-level `effort` and `perTurnEffort` on 310/310 |
| Per-request speed in transcripts | local dev transcripts | `message.usage.speed` on 310/310, value `standard` |
| Per-request speed and effort in OTel | https://code.claude.com/docs/en/monitoring-usage | `speed` "fast" or "normal"; `effort` "applied to the request"; `query_source`, `agent.name` separate sub-agents |
| af and `/perfeval-agent` ignore speed and effort | `perfeval.py:35,310-314`; grep of `internal/` | only token keys parsed; no `speed`/`fast_mode` reader in Go |
| Fast mode persists and bills credits | https://code.claude.com/docs/en/fast-mode | "persists across sessions"; "draws directly from usage credits, even if you have remaining usage on your plan" |
| Fast mode supported on baseline models | https://platform.claude.com/docs/en/build-with-claude/fast-mode | supportedModels include `claude-opus-5-5`, `claude-fable-5-2` |
| Fast-mode kill switch | env-vars page | `CLAUDE_CODE_DISABLE_FAST_MODE` "Set to `1` to disable fast mode" |
| No per-agent Claude config dir | `internal/claude/settings.go:35-54`; `models.go:374-375` | af writes `<agentDir>/.claude/settings.json` only; profile may not set `CLAUDE_CONFIG_DIR` |
| Grader outside profile | `hooks/fidelity-gate.sh:278-287` | `env -i HOME="$HOME" PATH="$PATH" … claude -p --model haiku` |
| All candidate windows 1M | platform models overview; support article 8606394 | Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5: "1M tokens" |
| Recycle rungs are % of window | `startup.json:10-11,27`; `USING_RECOVERY.md:380-382` | threshold 85, advisory 70, handoff 75 |
| Window check tool exists, never run here | `af config models check --help`; `CHANGELOG.md:20-25` | "reports the context window it applies"; no `.runtime/model_coverage/` exists |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Flag exists | `af sling --help` | PASS: `--model`, `--accept-window` present |
| Resolve baseline | `af config models show --agent fable-implement` (read-only) | PASS: `resolves to profile "opus-5-5-high" (via the agents map; a per-launch --model still overrides)` |
| Seed vs installed profiles | python compare of OSS `.agentfactory/models.json` and installed copy | FAIL for B: `opus-5-5-medium`, `sonnet-5-5-high` absent from the pinned seed |
| af accepts needed keys | scratch root `<scratchpad>/c3/fac`: profiles with `CLAUDE_CODE_DISABLE_FAST_MODE=1`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`, plus `haiku-5-5-low`; `AF_ROOT=<scratch> af config models show --agent fable-implement` | PASS: all three profiles load, exit 0, no files written |
| Usage keys in transcripts | `python3 -I keys.py` over dev-factory transcripts | PASS: `speed`, `service_tier` on 310/310 `usage`; top-level `effort`, `perTurnEffort` on 310/310 |
| Sub-agent model and effort | `python3 -I effort.py` / `subfiles.py` | general-purpose sub-agents inherit; `claude-code-guide` on `claude-haiku-5-5` under fable-5-2 (effort `high` = env level) |
| Effort tracks profile edits | `python3 -I perfile.py`; `stat` of models.json | PASS: fable-5-2 sessions before 01:34:26Z `xhigh`, after `high`; each session uniform |
| af reads speed | `grep -rni "speed\|fast_mode" internal cmd` | FAIL for F: no reader (only an ignored fixture field) |
| Threat-9 statement vs seed export | `python3 -I submodel.py` (boolean only) | **not reproduced** (operator should recheck locally) |
| 395,000-token figure vs seed export | `python3 -I ctx.py` (boolean only) | **not reproduced** as exact maximum (operator should recheck locally) |
| Window probe | `af config models check` | NOT RUN: it writes `.runtime/model_coverage/` (state change). No prior record exists |

## Conclusion

**VALIDATED.** Per-trial main model and thinking level work today (A, C), and context window does not distort the planned rows (G). But the requirement's assumptions fail in four places:
- the needed profiles are not in the pinned agentfactory (B);
- the sub-agent model cannot be pinned with the key af documents (D);
- nothing keeps fast mode off (E);
- nothing detects fast mode or verifies the model and effort each request actually used (F; threat 2; 5.5).

**What the design must do:**
1. **Own the profile registry.** The project ships its own synthetic `models.json` and loads it into the container factory with `af config models set`, rather than relying on the pinned seed or on this repo's dev config. It needs one profile per row: `opus-5-5` xhigh / high / medium, `sonnet-5-5-high`, the planted-regression profile (`claude-haiku-5-5` at `low`), and each sub-agent-only row named as its own profile.
2. **Put these keys in every profile:** `ANTHROPIC_MODEL`, `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_DISABLE_FAST_MODE=1`, `CLAUDE_CODE_SUBAGENT_MODEL=<model>`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`, and identical `CLAUDE_CODE_MAX_CONTEXT_TOKENS` and `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. af accepts all of them (Tests, row 4) and unsets them for any profile that omits them.
3. **Decide whether the baseline is forced.** Forcing sub-agents onto the main model changes today's shipped behaviour wherever the model would have chosen another sub-agent model. The design must either force every row, baseline included, and say so, or leave the baseline unforced and record its sub-agent models.
4. **Name model rows honestly.** A "model" row changes both main and inheriting sub-agents. Name it that way (threat 9), or pin the sub-agents.
5. **Pass `--model` on every trial**, the baseline included, and give each trial a clean agent dir or use `--reset`. The override marker is sticky and outranks the agents map.
6. **Build a per-trial validator.** It reads every assistant record in the main and `subagents/` transcripts (and/or OTel `api_request`). It excludes fidelity- and quality-grader sessions, which run under `env -i` on Haiku, and asserts:
   - `message.model` equals the profile's model (sub-agents: the profile's sub-agent model);
   - `effort` equals the profile's level;
   - `usage.speed` is never `fast`.

   Any violation makes the trial invalid and it is re-run (4.2). The observed model, effort and speed go into the trial identity (5.5). OTel events carry account and email attributes, so raw OTel stays in the git-ignored store (6.1).
7. **Probe each window before first use.** Run `af config models check <profile>` per profile inside the container at the pinned Claude Code 2.1.322, record the window applied, and refuse a row whose window differs from the baseline's (threat 8).
8. **Confirm the account settings** on the operator's account: that `fastMode` is absent from the container's user settings, and that Sonnet 5.5 context above 200K draws plan limits, not usage credits (10.1). Both are unverified here.
9. **Optional: report the doc drift upstream.** Flag the stale semantics in `USING_MODELS.md:37` and `models.go:702-704` to agentfactory as a finding.

Every web fact above was fetched on 2026-11-29 from the URLs cited. None is recalled.
