# Concern #6 Investigation: `/perfeval-agent` run against a stored cycle, without the container that produced it, producing a Verdict from stored results alone and applying a formula lever unattended

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The requirements assume four things about `/perfeval-agent`:

1. It reads a fixed set of inputs, "the per-run request payloads" among them (Facts; 6.2).
2. It can be pointed at a stored cycle with no container (6.3; Increment 1 done-when).
3. It can be limited to the tuning set (7.1, 8.1).
4. It can apply the Verdict's lever unattended (7.2; "Not known").

Checked against the skill as it ships, only part of this holds. The measurement layer, `scripts/perfeval.py`, is already path-driven. Every input is a command-line path, it uses only the standard library and `git`, and its selftest passes on a machine with no `af`. So a Verdict from stored files is technically within reach.

The instruction layer, `SKILL.md`, is a different story:

- **It needs a live factory.** Its Setup resolves everything through `af` (`af root`, `af agents list`, `af telemetry status`, `af telemetry report`). It forbids running `af` off the factory, and it stops when no factory root is found.
- **It cannot be held to a subset.** `--instances` is ignored by `runs` and `children`, and `gate` as the skill runs it reads every grader session.
- **It refuses to apply a lever unless the operator says so** after seeing the Verdict.
- **It conflicts with the per-cycle cap.** Its apply scope is "every measured formula lever", against 7.2's single lever and 8.6's default of 1 per agent.
- **It reads no request payloads at all.** The Facts line naming them is not reproduced.

The skill ships byte-identical in the open-source tree, which is AGPL-3.0. So an MIT repository that may hold no copy of agentfactory source (1.1) cannot carry a modified "stored-cycle" version of it. The design has to build an adapter around the unmodified skill or upstream a stored mode.

### Sub-claims: which hold and which do not

| # | Sub-claim (from IMPLREADME) | Holds? | Key evidence |
|---|---|---|---|
| A | Facts: `/perfeval-agent` reads "the per-run request payloads" | **No (not reproduced)** | No payload, gateway or OTLP input in SKILL.md or perfeval.py. The per-request data it uses is each response's `usage` in the transcripts (perfeval.py:296-315). |
| B1 | 6.3: the *script* can run on stored files without the container | **Yes** | Every input is a path argument (perfeval.py:1018-1055). Standard library only, Python 3.9+ (perfeval.py:13). The only external command is `git` (perfeval.py:433-434). Test T1 passes with no `af`. |
| B2 | 6.3: the *skill as written* can run without the container | **No** | SKILL.md:17-21, 29-43, 48; IMPLREADME 1.2 forbids `af` on the host. Test T3: Setup finds no root and stops (SKILL.md:33). |
| C | Can run non-interactively (`claude -p`) | **Yes, with conditions** | Public docs: skills expand in `-p`. But `--bare` drops the subscription login, and `-p` denies Bash calls that need approval unless they are pre-allowed. |
| D | 7.2: applies the Verdict's lever unattended | **No, as written** | SKILL.md:209-210 "Never apply or file without the operator saying so"; :65 and :212 "only when asked". Scope SKILL.md:237 conflicts with 7.2 and 8.6. |
| E | Restricts itself to formula levers and never drops or narrows a check | **Only as prose** | SKILL.md:152, 235-238. Controller labels are hard-coded per centre kind (perfeval.py:700-712). Nothing checks an edit. |
| F | 7.1/8.1: limited to the tuning set only | **No, not by itself** | `runs` and `children` ignore `--instances` (perfeval.py:479, 564). `gate` without `--report` reads every grader session (perfeval.py:951-952). Test T2. |
| G | Verdict names "the query that proves a change" usable here | **No** | `af telemetry compare` voids any arm whose runs differ in checkout commit or input digest (telemetry_compare.go:366-377). A cross-item tuning arm always differs. |
| H | Ships in the open-source tree | **Yes** | Byte-identical (sha256) at `internal/cmd/install_skills/perfeval-agent/` and `.claude/skills/perfeval-agent/`. Installed by `af install` (install.go:40, 329-334). The licence is AGPL-3.0 (LICENSE:1). |

## 5-Whys Analysis

### Why #1: Why can `/perfeval-agent`, as written, not be run against a stored cycle without the container?

Its Setup resolves every input through a live factory, and it forbids the alternative:

- `.claude/skills/perfeval-agent/SKILL.md:17-21`: "Run every command inside the factory environment … Never run `af` on a machine that is not the factory, and never run `claude` inside the factory environment: a launch there can purge the old session transcripts this skill measures."
- `SKILL.md:29-33`: `AF=$(command -v af || echo "$HOME/.local/bin/af")`. It then globs `"$HOME"/af/*/.agentfactory/telemetry/steps/"$AGENT".jsonl` and runs `cd "$ROOT" && $AF root # must print ROOT; none listed: stop`.
- `SKILL.md:40-43` resolves the formula with `$AF agents list --json`, and runs `$AF telemetry status` and `$AF telemetry report --agent "$AGENT" --json > "$W/report.json"`.
- `SKILL.md:48`: "Stop and say so if telemetry is off, the report has no rows, or `$FORMULA` is empty."
- IMPLREADME 1.2: "`af` is never installed or run on the host."

On a host that holds only a stored cycle, Setup finds no factory root and stops (Test T3). The skill's own rule and requirement 1.2 both forbid running `af` there.

### Why #2: Why does it depend on a live factory when its measurement script takes plain paths?

The skill was written for an operator investigating a factory that is running now. Its description (SKILL.md:3) and Setup (SKILL.md:23-26) put the factory root at `~/af/<project>`. There, `af` regenerates the report on demand and transcripts sit in `~/.claude/projects`.

The script underneath is already independent of the factory:

- `perfeval.py:1018-1055`: every subcommand takes `--report`, `--steps-log`, `--transcripts` (repeatable), `--repo` and `--formula` as paths.
- `perfeval.py:184-187`: the default transcript root is `$CLAUDE_CONFIG_DIR/projects` or `~/.claude/projects`, and `--transcripts` overrides it.
- `perfeval.py:13`: "Standard library only; Python 3.9+ (vanilla macOS) and Linux." The only subprocess is `git` (perfeval.py:433-434, 1211).
- `af telemetry report --json` (without `--export`) is itself a pure projection of local files. It reads `config.TelemetryDir(factoryRoot)` step records (`internal/cmd/telemetry_json.go:295-338`, ReadEvents at :314) and `.runtime/recovery_log.jsonl` (`telemetry_context_read.go:56`, `recovery.go:271-272`). No backend, tmux or sqlite is involved. It can be captured inside the trial container before teardown, or regenerated later in any container with the pinned `af` from the stored step log and recovery log.

So the gap is in the instruction layer, not the measurement layer. No stored-cycle mode exists. Every input the script reads has to be supplied by something the skill does not describe.

### Why #3: Why can the requirement not simply rely on the skill to keep to the tuning set and to apply its lever?

Both decisions are left to a human operator.

**Subset selection** is optional, and only partly implemented:

- `--instances` is offered on every subcommand (perfeval.py:1028), but `cmd_runs` calls `load_report(a.report)` with no instance filter (perfeval.py:479). `cmd_children` does the same (perfeval.py:564).
- Without `--report`, `gate` scans every project directory for the agent under the transcript roots (perfeval.py:951-952). SKILL.md:174 runs it exactly that way.
- Phases 1 and 3 of the skill pass no `--instances` (SKILL.md:106-107, 133).
- The Setup glob takes any factory under `$HOME/af` (SKILL.md:31).
- Test T2 confirms all of this: `runs --instances af-0002` still lists `af-0001`, and `gate` reads 7 evaluations against 2 for the selected run.

**Consent** belongs to the operator:

- SKILL.md:209-210: "Then stop and offer: apply the lever (only if CONTROLLER is formula) … Never apply or file without the operator saying so."
- The checklist (SKILL.md:65) and the phase heading (SKILL.md:212) say "only when asked".

**Apply scope** is wider than 7.2 and 8.6 allow. SKILL.md:237: "**Scope.** Apply every measured formula lever or decline it with a ledger row." Requirement 7.2 applies "the lever the Verdict names", and 8.6 caps formula changes at 1 per agent per cycle.

**The apply phase also needs a factory, and leaves promotion to a human:**

- SKILL.md:214-219: "Edit in the factory root only. The running copy is `$ROOT/$STORE` … report that promotion into the agentfactory source and `af install --agents` are the operator's."
- SKILL.md:238: "Never commit."
- USING_AGENTFACTORY.md:402: "Promotion is the human's responsibility."
- Validation (SKILL.md:220-225) is `tomllib` (Python 3.11+) or `$AF formula show … in the factory`.

### Why #4: Why do the requirements assume otherwise?

IMPLREADME's Facts line describes the skill as observed in a live factory ("reads, inside a factory: …"). It adds "the per-run request payloads", which the skill does not read:

- A grep of SKILL.md and perfeval.py for `payload`, `litellm`, `gateway`, `otlp`, `otel` and `request` finds only "On request it applies …" (SKILL.md:3). See Test T5.
- What the script reads per request is the `usage` of each assistant response in the session transcripts, counted once per message id (perfeval.py:296-315).
- No `af` setting stores payloads. `af` never sets `OTEL_LOG_RAW_API_BODIES` (USING_TELEMETRY.md:318-321). The backend holds per-request token counts and model names (USING_TELEMETRY.md:312). The backend join behind a per-step token breakdown is "a known, permanent gap" (USING_TELEMETRY.md:156-166).
- The factory's `litellm.yaml` is a model-routing gateway to OpenAI models, with no logging callback (`.agentfactory/litellm.yaml:1-67`). It is not on the Max-subscription path required by 10.1.

Requirements 6.2, 6.3, 7.1 and 7.2 then extend this description to a stored, subset-restricted, unattended run. They were not checked against the skill's text. Only the "Not known" entry on unattended apply admits a gap, and it is right.

### Why #5 (root cause): Why is there no way today to meet 6.3, 7.1 and 7.2 as written?

Nothing maps a stored cycle onto the skill's inputs or decides on the operator's behalf. Missing today:

1. A stored-cycle layout contract that perfeval.py can read.
2. A builder for a tuning-only view.
3. A non-interactive consent rule.
4. A single-lever limit.
5. A mechanical check for 7.3.

The skill text cannot be changed inside this repository. It is agentfactory source under AGPL-3.0 (OSS `LICENSE:1`; `README.md:9, 499-501`), the evals repository is MIT (`LICENSE:1` of the worktree), and 1.1 forbids "a copy of agentfactory's source". The adapter therefore has to sit outside the skill, or a stored mode has to be delivered upstream and pinned.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Skill ships in the OSS tree, unchanged | OSS@54e6f11 `internal/cmd/install_skills/perfeval-agent/{SKILL.md,scripts/perfeval.py}`, `.claude/skills/perfeval-agent/` | sha256 identical to the dev factory copy: SKILL.md `b56c9c1a…`, perfeval.py `f142dec2…` |
| Installed by `af install` into the factory root | OSS `internal/cmd/install.go:40`, `:329-334`, `:589-611` | `//go:embed install_skills/*`; "Write built-in skills to .claude/skills/" |
| Listed as a required OSS skill | OSS `internal/cmd/install_test.go:658`; `CHANGELOG.md:246-247` | `"install_skills/perfeval-agent/SKILL.md"`; "both shipped by `af install`" |
| OSS licence is AGPL-3.0; evals repo is MIT | OSS `LICENSE:1`, `README.md:499-501`; worktree `LICENSE:1` | "GNU AFFERO GENERAL PUBLIC LICENSE"; "MIT License" |
| Not tracked in the evals repo | `git ls-tree --full-tree -r HEAD` | Only README, LICENSE, .gitignore and six `.agentfactory/*.json` files |
| Setup requires a live factory | SKILL.md:17-21, 29-33, 40-43, 48 | `$AF root`, `$AF agents list --json`, `$AF telemetry status`, `$AF telemetry report`; "none listed: stop" |
| Hard-coded locations | SKILL.md:31, 34, 44 | `$HOME/af/*/…/steps/$AGENT.jsonl`; `mktemp -d "$HOME/.cache/perfeval.XXXXXX"`; `--transcripts $HOME/.claude/projects` |
| Inputs redirectable at script level | perfeval.py:1018-1055, 184-187 | `--report`, `--steps-log`, `--transcripts` (repeatable), `--repo`, `--formula`; `CLAUDE_CONFIG_DIR` fallback |
| Transcript matching is by directory-name glob | perfeval.py:190-198, 251-252, 255-261 | `*<worktree>--agentfactory-agents-<agent>`; `<session>/subagents/agent-*.jsonl` and `.meta.json` description |
| Step-log fields the script relies on exist at the pinned version | OSS `internal/telemetry/event.go:147,150,154,160,164,206,279,283,293,363` | `worktree_id`, `instance_id`, `step_title`, `step_label`, `model`, `formula_digest`, `subagent_launches`, `gate_flags`, `host_version`, `af_commit`. Records also carry `formula` and `effort_level` (dev-factory step log keys) |
| `af telemetry report --json` is a pure local read | OSS `internal/cmd/telemetry_json.go:295-338`; `telemetry_context_read.go:56`; `recovery.go:271-272` | Reads the step records and `.runtime/recovery_log.jsonl`. No tmux, sqlite or backend unless `--export` is passed (`telemetry.go:220-237`) |
| No request payloads read | SKILL.md, perfeval.py (grep) | Only "On request" (SKILL.md:3). Per-request `usage` comes from the transcripts (perfeval.py:296-315) |
| No payload source in `af` | OSS `USING_TELEMETRY.md:156-166`, `:312`, `:318-321` | Backend holds "Token counts and model names, per request"; per-step join "a known, permanent gap"; `af` sets none of the content switches, including `OTEL_LOG_RAW_API_BODIES` |
| LiteLLM config is routing only | `.agentfactory/litellm.yaml:1-67` | `model_list` to `openai/gpt-5.6-*`; `general_settings: master_key`; no logging callbacks |
| Apply needs operator consent | SKILL.md:3, 65, 209-210, 212 | "On request it applies"; "Never apply or file without the operator saying so" |
| Apply scope conflicts with 7.2 and 8.6 | SKILL.md:237 | "Apply every measured formula lever or decline it with a ledger row" |
| Apply edits a factory store and never commits | SKILL.md:214-219, 238; USING_AGENTFACTORY.md:402 | "Edit in the factory root only … `$ROOT/$STORE`"; "Never commit"; "Promotion is the human's responsibility" |
| Validation route | SKILL.md:220-225 | `tomllib` (Python 3.11+) or `$AF formula show <f> --json` in the factory |
| Never-narrow rule is prose only | SKILL.md:86-87, 152, 235-236 | "the lever is never 'verify less'"; "a lever may move, pipeline or shard a check, never drop or narrow it" |
| Controllers are fixed labels; no model or thinking-level lever | perfeval.py:700-712; SKILL.md:196 | "formula: step text", "formula: the step's sub-agent prompts", "gate code; …", "factory config …"; CONTROLLER is `formula \| factory config \| Go code` |
| `--instances` ignored by `runs` and `children` | perfeval.py:479, 564 (against :1028) | `rows = load_report(a.report)` with no filter |
| `gate` as the skill runs it reads all sessions | perfeval.py:944-952; SKILL.md:174 | Without `--report` it scans `project_dirs(...)` over all time |
| Verdict needs agentfactory source for its code citations | SKILL.md:88-89, 198, 256-271 | "STATUS SEMANTICS: <the code behind every telemetry status relied on>"; greps of `internal/cmd/done.go`, `hooks/fidelity-gate.sh` |
| Phase 8 needs worktrees or the factory's git | SKILL.md:183-186 | `wc -c` per artifact, or `git -C "$ROOT" log --all …` |
| `fable-implement` has no child agents | `.agentfactory/store/formulas/fable-implement.formula.toml` | 0 `sling --agent` lines, 32 steps, identical to the OSS embedded copy. 7 other formulas do dispatch children (e.g. design-plan-impl 6 lines) |
| Formula has no structured gate or artifact fields | same file, `tomllib` parse | Step keys are only `id`, `title`, `description`, `needs` |
| The proof query voids across items | OSS `internal/cmd/telemetry_compare.go:366-377` and `compareConstantCheck` | `checkout_commit_constant` and `input_digest_constant` must hold within each arm |
| Headless use of skills (public, checked 2026-11-29) | https://code.claude.com/docs/en/headless | "User-invoked skills and custom commands work. Include `/skill-name` in the prompt string and Claude Code expands it before running." Bare mode "doesn't use your subscription login". In Manual mode `-p` "a call that needs approval is denied unless something approves it". `--resume "$session_id"` continues a session |
| Config dir holds session history (public, checked 2026-11-29) | https://code.claude.com/docs/en/settings | "set `CLAUDE_CONFIG_DIR`; Claude Code then stores your settings, session history, and plugins there instead" |

## Tests Performed

`$S` is the skill's `scripts/perfeval.py` and `$C6` is a scratch directory. No real or private data was used: every run used the script's own synthetic fixture or read file and directory *names* only.

| Test | Command | Result |
|---|---|---|
| T1: script runs with no `af`, HOME redirected | `env -i PATH=/usr/bin:/bin HOME=$C6/fakehome TMPDIR=$C6/tmp python3 -I $S selftest` | **PASS**: "selftest: all checks passed (Python 3.12.3)". `command -v af` gives none. Every check, including "runs: a factory root without git history still compares digests", passed |
| T2: subset filtering (probe on the script's `fixture()`) | `python3 -I $C6/probe_subset.py $S $C6/fx` | `steps --instances af-0002` counted 1 instance (honoured). `tokens --instances af-0002` covered 1 instance (honoured). **`runs --instances af-0002` listed `['af-0001','af-0002']` (ignored)**. **`children --instances af-0002` matched 2/2 parent rows (ignored)**. **`gate` without `--report` gave 7 evaluations, against 2 with `--report --steps-log --instances af-0001`**. `gate --instances` without `--report` exits "needs --report and --steps-log". The default root follows `CLAUDE_CONFIG_DIR` |
| T3: SKILL.md Setup on a host holding only stored data | `env -i PATH=/usr/bin:/bin HOME=$C6/fakehome bash -c '<SKILL.md:29-33 resolution and glob>'` | **FAIL (as written)**: "AF … exists=no"; "factory roots found by the Setup glob: 0 (SKILL.md:33 says: none listed: stop)". No `af` binary was reachable or run |
| T4: ships in OSS | `sha256sum` of the dev, OSS `install_skills` and OSS `.claude/skills` copies | **Identical** for SKILL.md and perfeval.py |
| T5: request-payload input | `grep -n -i "payload\|litellm\|gateway\|otlp\|otel\|request" SKILL.md perfeval.py` | Only SKILL.md:3 ("On request …"). **No payload input** |
| T6: what 7.3 could compare structurally | `python3 -I -c 'tomllib.load(...)'` on `fable-implement.formula.toml` | Top keys: description, formula, steps, vars, version. Step keys: id(32), title(32), description(32), needs(31). Gates and artifact paths exist only inside the description prose |
| T7: real transcript layout (names only) | `ls`/`find` under `~/.claude/projects/*agentfactory-agents-*` in this dev factory | Directory names end `--agentfactory-worktrees-<wt>--agentfactory-agents-<agent>`. `<session>/subagents/agent-*.meta.json` exists with keys including `description` and `agentType`. Matches perfeval.py:190-198 and 255-261 |
| T8: `compare` usable on a multi-item tuning arm | Code read of `telemetry_compare.go:366-377` and `compareConstantCheck` | **No**: a constant check fails when one arm holds more than one value; items differ in checkout commit and input digest |
| Not run, deliberately | `claude -p "/perfeval-agent …"`, `af telemetry report`, the skill itself | Forbidden by the task's rules. A Claude launch can also purge transcripts (SKILL.md:20-21; IMPLREADME Facts). Headless behaviour is taken from the public docs above, checked on 2026-11-29, not observed |

## Conclusion

**VALIDATED.** Requirements 6.3 and 7.1–7.2, and Increment 1's "`/perfeval-agent` produces a Verdict from the stored results alone", cannot be met with the skill as written:

- Its Setup needs a live factory and stops without one (SKILL.md:17-48; Test T3).
- It cannot be held to the tuning set by itself (perfeval.py:479, 564, 951-952; Test T2).
- It applies a lever only when the operator says so (SKILL.md:209-210), and then applies "every measured formula lever" (SKILL.md:237), against 7.2 and 8.6.
- The Facts line naming "per-run request payloads" as one of its inputs is **not reproduced** (Test T5).

What does hold:

- The skill ships in the pinned open-source tree (Test T4).
- Its measurement script needs no container, no `af`, no tmux, no sqlite and no backend (Test T1). Every input can be redirected by argument (perfeval.py:1018-1055).
- `af telemetry report --json` is a pure read of local files that can be captured in the container.
- Skills can be invoked headless.
- For `fable-implement` no child-agent reports are needed.

The IMPLREADME "Not known" entry on unattended apply is accurate and still open.

**What the design must do:**

1. **Define the stored-cycle layout as a contract with perfeval.py**, per trial:
   - the `af telemetry report --agent <agent> --json` output, captured in the container at trial end, plus `.runtime/recovery_log.jsonl` so it can be regenerated;
   - the agent's `telemetry/steps/<agent>.jsonl` records for that instance;
   - transcripts copied with Claude Code's project-directory names intact (`…<worktree>--agentfactory-agents-<agent>/<session>.jsonl`, `<session>/subagents/agent-*.jsonl` and `.meta.json`), with grader sessions kept;
   - the formula text that ran, and its digest.

   For agents with children, also store each child's report.

   Drop "per-run request payloads" from what 6.2 stores *for `/perfeval-agent`*. If request records are needed for another purpose (for example the thinking level actually used, Known threat 2), define them separately.

2. **Build a tuning-only view per invocation**, and never rely on `--instances`. Filter the report rows and step-log records to tuning-set instances of one configuration, normally the current best (one model profile and one formula digest). Expose only those trials' transcript directories under a dedicated root.

   Run the analysing session where held-out raw material is not visible and the repository's result records are not visible either (6.1 puts held-out results in the repo; 8.1). A separate analysis container, or a directory sandbox, does this.

3. **Supply the inputs Setup would have resolved, without `af` on the host:**
   - the formula name, from the step log's `formula` field;
   - "today's text", meaning the current best version;
   - a small git repository of formula versions, so `runs --repo` can match digests to commits;
   - a clone of the open-source agentfactory at the pinned commit, for the STATUS SEMANTICS and Run-model citations (SKILL.md:198, 256-271).

   Then choose one route:
   - **(a)** Reconstruct a factory root (steps, recovery log, `agents.json`, telemetry gate, store formula) inside a fresh container from the pinned image, so the unmodified skill runs. This is still "without the container that produced it".
   - **(b)** Deliver a stored-cycle mode upstream to agentfactory as a pull request and pin that version.

   Do not commit a modified copy: it is AGPL source, and 1.1 forbids it.

4. **Protect stored transcripts from purge.** Pass them with an explicit `--transcripts <store>`, read-only. Never let them be the analysing Claude session's `CLAUDE_CONFIG_DIR`/`~/.claude/projects`, which is what the skill's default `--transcripts $HOME/.claude/projects` implies.

5. **Make the headless run explicit.** Use `claude -p "/perfeval-agent <agent> …"` without `--bare`, because bare mode does not use the subscription login (10.1). Then:
   - pre-allow the Bash, python3, git and file tools the skill uses, with `--permission-prompts none`;
   - pin what non-bare `-p` loads (hooks, CLAUDE.md, auto memory) by running it under a dedicated, clean config directory;
   - capture the `session_id`.

6. **Decide and record the consent rule (7.2).** One way: running the script is the operator's standing approval. A second scripted turn (`claude -p --resume <id> "apply the lever"`) is sent only when the Verdict's CONTROLLER field reads `formula`. Instruct "apply only the VERDICT's lever", overriding SKILL.md:237, so 8.6's cap of 1 holds.

   The apply phase must then run against a scratch copy of the current best formula, not a factory store. The harness turns that edit into a candidate version with a digest and lineage (7.6), and itself regenerates the agent in the trial container (`af install --agents`, which the skill leaves to the operator).

   Validate the TOML with Python 3.11+ `tomllib`, or with the pinned `af` inside a container. Vanilla macOS `python3` is 3.9 (recalled, not checked), and 1.2 forbids `af` on the host.

7. **Enforce 7.3 mechanically in the harness**, because the skill's "never verify less" is only an instruction. Compare step `id`s and `needs` structurally, since T6 shows these are the only structured fields. Treat gates, artifact paths and checks inside description prose as a separate design problem, because the skill permits a lever to "move, pipeline or shard a check" (SKILL.md:235).

8. **Replace the Verdict's AFTER and proof query** (`af telemetry compare`, SKILL.md:239-252) with promotion rule 7.4. `compare` voids any arm spanning several items (telemetry_compare.go:366-377).

9. **Take configuration candidates (model, thinking level) from the step-down plan** in "How the rows are chosen". The Verdict never names such a lever: its controllers are fixed to formula, gate code or factory config (perfeval.py:700-712).
