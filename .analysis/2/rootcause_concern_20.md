# Concern #20 Investigation: the bare-model row ("Opus 5.5 `xhigh`, no formula") can be run under the same harness, input, time cap and grader as the formula rows

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

IMPLREADME assumes that a "no formula" row can sit beside the formula rows and be judged the same
way. It names three things that need it: the table row "Opus 5.5 `xhigh`, no formula", verdict 3,
and E2's "The model alone is a profile". Five findings show the assumption does not hold as written.

1. **The harness the requirements describe cannot launch a formula-less run.** `af sling` always
   instantiates a formula. An agent with no `formula` field is rejected outright: "agent %q is not
   a specialist" (`internal/cmd/sling.go:461-462`, unit-tested at `sling_test.go:434-440`). The
   runner in IMPLREADME section C waits for `instance_end`, and only `af done` writes that record
   (`internal/cmd/done.go:708`; `telemetry_compare.go:450-451`). A bare session never writes it.
2. **Each nearby option breaks another rule.** The `claude --bare` flag needs a separately billed
   API key, which 10.1 forbids, and it removes the sub-agent tool. The shipped `minimalworker`
   formula tells the agent "Do NOT … run tests". A one-step "null formula" keeps af's identity file,
   fidelity gate and watchdog, so it is not "no formula".
3. **The grader needs explicit decisions for this row.**
   - C2 scores the tests the agent added. A bare model given only the issue may add none, which
     scores 0 by construction.
   - The diff has to be collected by one function for both rows. The formula row pushes a branch
     and deletes its own working files (`todos/`). The bare row may leave changes uncommitted.
   - The F decision rule has no rule for verdict 3.
4. **Most measurements must be rebuilt for this row.** There are no step records. `/perfeval-agent`
   and `af telemetry compare` cannot run on it. The 5.4 breakdown and 5.5 identity fields "formula
   digest" and "agentfactory version" do not exist. Threats 1–5 and 17 cannot be "the same for
   every trial".
5. **The row's thinking level contradicts the rest of the document.** The table says `xhigh`. E2
   says "the baseline model and thinking level", and 4.1 allows one factor at a time. The baseline
   is Opus 5.5 `high` (`models.json:130` → `opus-5-5-high`, effort `high`, the same in the
   open-source shipped `models.json:102`). At `xhigh` the bare row differs from the baseline in
   two factors. A bare win could then be credited to `xhigh`, which undermines exactly the claim
   verdict 3 makes.

Some sub-claims do hold. The same input, the same time cap, the same model profile environment,
grading on C1 (held-back tests), wall-clock, tokens and sub-agent tokens can all be matched. They
need a second, purpose-built launch path; nothing existing provides one.

## 5-Whys Analysis

### Why #1: Why can't the bare row simply use the harness the other rows use?

The harness in IMPLREADME is `af sling`. Section C, "Harness", says "the thing under test is not a
model call: it is `af sling` inside a factory, and the runner only has to start a run, wait for
`instance_end`, and collect the diff" (IMPLREADME:321-324). `af sling` has two paths and both
instantiate a formula:

- **Formula path.** `--formula` goes to `runFormulaInstantiation`
  (`internal/cmd/sling.go:517-566`).
- **Specialist dispatch.** `--agent <name> "<task>"` goes to `dispatchToSpecialist`, which
  "instantiates the specialist agent's formula" (`sling.go:223-228`). `resolveSpecialistAgent`
  rejects any agent without a formula: `if entry.Formula == "" { … "agent %q is not a specialist
  (no formula field in agents.json)" }` (`sling.go:461-462`). The unit test
  `TestResolveSpecialistAgent` asserts that a formula-less agent (`manager`) errors with "not a
  specialist" (`sling_test.go:434-440`).
- **`--bare` is a different thing.** `af sling --bare` is "Sling an --agent with no task, for a
  recurring or scheduled re-sling" (`af sling --help`; `sling.go:114, 184-190`). It is taskless,
  not formula-less.
- **The docs are misleading.** `docs/formulas.md:110` labels `af sling --agent <name> "task
  description"` as "simple task dispatch (no formula)". The code shows that dispatch still runs
  the agent's formula. A designer who trusts that line will assume a capability that does not
  exist.

**End-of-run detection depends on the formula.** `instance_end` "is written at exactly one site
(done.go)" (`telemetry_compare.go:450-451`; emitted at `done.go:708`), and only when the last
formula step closes. A session that never runs `af done` never produces it. So the runner's stop
condition, "wait for `instance_end`", has no equivalent for the bare row.

### Why #2: Why not use the closest existing pieces (Claude Code's `--bare` flag, `minimalworker`, `factoryworker`, a null formula)?

None of them is a faithful bare row.

- **`claude --bare -p`** "never reads OAuth credentials … set `ANTHROPIC_API_KEY`"
  (code.claude.com/docs/en/headless, "Start faster with bare mode"). That breaks 10.1: "No
  separately billed key is used". It also leaves only "the Bash, file read, and file edit tools",
  so there is no Agent (sub-agent) tool. The row would measure the model minus a tool.
- **`minimalworker`** is a 2-step formula. Its directive says "Do NOT add steps, create PRs, run
  tests" (`minimalworker.formula.toml:28-29`). That actively biases against the tests C2 grades. It
  also mails an orchestrator (line 75) and runs `git push origin HEAD` (line 97). Its default
  profile is `opus-5-5` = `xhigh` (`models.json:139`, `models.json:88-93`), not the baseline
  `high`. *Inferred, not verified:* this default may be where the table's `xhigh` came from.
- **`factoryworker`** is a 9-step lifecycle formula with preflight tests, self-review and a PR
  (`factoryworker.formula.toml` steps at lines 51-445). It is a lighter formula, not the absence of
  one.
- **A custom one-step "null formula"** run through `af sling` keeps the stop condition. It also
  keeps everything that defines "the formula's harness":
  - the generated identity file (`agents/fable-implement/CLAUDE.md` is 16,512 bytes; minimalworker's
    is 7,431);
  - `af prime` on SessionStart;
  - mail injection;
  - the Stop-hook fidelity and quality gates;
  - the PreCompact `af compact-handoff`;
  - the watchdog (`agents/fable-implement/.claude/settings.json`, the `SessionStart`, `PreCompact`
    and `Stop` blocks; `startup.json` `watchdog_agents`).

  That would be a "minimal formula" row. Read literally, it is not "the model alone".

### Why #3: If the bare row needs its own launcher, what must that launcher hold equal, and is each item achievable?

| Must be equal | Formula rows today | Bare row | Achievable? |
|---|---|---|---|
| Model and thinking level | `af sling --model` exports the profile env (`ANTHROPIC_MODEL`, `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`) and runs `claude --dangerously-skip-permissions --model <m>` (`internal/session/session.go:757-766`) | The same env and flags must be exported by the eval script. If the effort variable is left unset, Opus 5.5 defaults to **`medium`**. `CLAUDE_CODE_EFFORT_LEVEL` outranks `--effort` and settings (code.claude.com/docs/en/model-config) | Yes, if the script copies the profile env from `models.json`. The level actually used is taken from request records (threat 2) |
| Permission mode | bypass via flag | `claude -p` starts in Manual mode from v2.1.302 when nothing sets a mode (docs/headless). The installed version is 2.1.322 (`~/.local/bin/claude` → `versions/2.1.322`), so the flag must be passed | Yes |
| No one to answer questions | `permissions.deny: ["AskUserQuestion"]` (agent `settings.json`) | Same deny via `--settings`, or `--permission-prompts none` | Yes |
| Sub-agents | Agent tool available; `dispatch-admit` / `dispatch-retire` hooks | Agent tool available in non-bare Claude Code; no af hooks. Sub-agents follow the session's model and level unless a definition or the Agent tool's `model` parameter overrides them (docs/model-config) | Yes. Do not remove the tool; record the count and tokens per trial |
| Task input | `load-context` accepts a GitHub issue link (reads `gh issue view --comments`), a problem file, or **inline requirements** (`fable-implement.formula.toml:146-150`) | The same text (title, body and every comment) embedded in a fixed wrapper prompt | Yes. The wrapper is itself a tiny instruction set: it must be versioned and digested, and stands in for the "formula digest" |
| Starting repo state | af worktree at the item's start commit | The same commit in the same layout. Without `--bare`, `claude -p` runs the cwd project's `.claude/settings.json` hooks (docs/headless), so it must not start inside an af agent directory | Yes, with care |
| Time cap (3.1) | per item, above `fable-implement`'s floor | The same cap, enforced by the script (SIGINT, then SIGTERM; SIGTERM exits 143, docs/headless) | Yes |
| End-of-run | `instance_end` | Process exit of `claude -p` (exit 0 on success). `-p` waits up to 10 min idle for background sub-agents unless `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` is set (docs/headless). An interactive tmux session never exits and needs a Stop-hook sentinel | Yes, but it is a second stop rule the design must specify |
| Nudges and re-wakes | watchdog nudges and fidelity-gate mail wake the agent (threats 4–5) | None. A bare model that ends its turn early ends the trial | Inherent to "no formula". Must be stated, not silently assumed equal |
| Usage-limit and infra detection (2.3, threat 6) | from af and transcripts | `system/api_retry` events with `error: rate_limit` and similar in `stream-json` (docs/headless) | Yes, but it is a separate detector |
| Diff collected | pushed branch: `git push -u origin …` (line 1199); `rm -rf todos/fable-implement/` (line 1150); `gh pr create` (line 1292) | Possibly uncommitted, untracked scratch files, possibly no commit | Only if one function is applied to both, e.g. a working-tree diff against the start commit with af-owned and process paths excluded |
| Interactive vs print mode | af runs the interactive TUI in tmux (`session.go:757`) | `claude -p` is the natural unattended form | Behavioural differences between the modes are *recalled, not checked*. This is a confound to record, or remove by launching interactively with a sentinel |

### Why #4: Why does the grader not treat the bare row the same even with an identical diff pipeline?

**C2.** C2 is defined over "the tests the agent added or edited: for each hunk at least one must
fail. The measure is the share of hunks pinned" (IMPLREADME:309-312). `fable-implement`'s Phase 5
is required to write pinning tests (`fable-implement.formula.toml:678-715`). A bare model given only
the issue text is not required to write any. If it adds none, C2 is 0 (or undefined) by
construction. The table column "Its own tests enforce its change" is then decided by the
instruction, not the model.

This matters for verdict 3. Verdict 3 is about "anything the grader can see" (IMPLREADME:36-37).
If C2 counts and the bare prompt does not ask for tests, verdict 3 is nearly unreachable on C2. If
the bare prompt does ask for tests, the row tests "formula vs one-sentence instruction", which is a
different question. IMPLREADME does not choose between them.

**No rule for verdict 3.** F "The decision rule" (IMPLREADME:379-392) defines a pass rule only for
a cheaper *candidate*: pass counts on C1 and C2 no lower than the lower baseline run, plus ≥25%
busy-time saving. "Fixed before the runs" holds for verdict 1. Verdict 3 has no rule at all.

**The verdicts can overlap.** The intended outcome says the table supports "exactly one of three
verdicts" (IMPLREADME:30). A bare row that matches the formula is independent of whether `medium`
holds quality, so verdicts 3 and 1, or 3 and 2, can both be true.

**The run budget leaves the row out.** E's run count is "Baseline twice (20), planted regression
(10), candidate (10)" = 40 (IMPLREADME:347-348). It has no bare row, although the row "is always
included" (IMPLREADME:40-41). With it the first experiment is 50 runs.

### Why #5: Why don't the measurements and the analysis tooling carry over?

They are keyed on formula steps and af agent identity.

- **`/perfeval-agent` stops on such runs.** It says to "Stop and say so if telemetry is off, the
  report has no rows, or `$FORMULA` is empty" (`.claude/skills/perfeval-agent/SKILL.md:48-49`).
  `perfeval.py` builds instances only from step spans in `af telemetry report`
  (`perfeval.py:355-365`). It finds transcripts only in project directories named
  `*agentfactory-agents-<agent>` (`perfeval.py:190-192`). A bare session has no step rows, no
  formula and a different directory name, so it yields zero instances.
- **The skill itself warns against this kind of launch.** It says "never run `claude` inside the
  factory environment: a launch there can purge the old session transcripts this skill measures"
  (SKILL.md:20-21). IMPLREADME's facts agree: "starting it in a container can trigger that
  deletion" (IMPLREADME:74-75). Every bare trial is such a launch, so transcripts must be copied
  out first (6.2), and retention (`cleanupPeriodDays`, *semantics recalled*) raised.
- **Telemetry environment.** af injects the OTEL env at launch (`internal/telemetry/launchenv.go:35-44`),
  including the `af.formula_instance` and `af.agent` resource attributes. A bare launch gets none
  of it unless the eval script sets it.
- **`af telemetry compare`** voids any comparison whose arms differ in `formula_digest_constant`,
  `steps_closed_constant` or `run_completion` (a missing `instance_end`)
  (`telemetry_compare.go:42-57, 450-466`). It can never compare a bare row with a formula row.
- **Threat 17's list breaks by design.** Threat 17 adopts that list "with the model as the one
  thing allowed to differ" (IMPLREADME:548-551). For the bare row the formula differs and the
  steps closed are zero. If the row is `xhigh`, the thinking level also differs.

What survives per section 5, given a purpose-built collector:

| Measure | Bare row |
|---|---|
| 5.1 quality (C1, partial credit, C3) | yes |
| 5.1 C2 | only meaningful if the instruction asks for tests (Why #4) |
| 5.2 wall-clock and time over cap | yes, from the eval script's clock |
| 5.2 busy time | yes, computed from transcript timestamps. The same transcript-only method must then be used for the formula rows, or the two are not comparable |
| 5.3 tokens, sub-agent tokens, requests, cost | yes, from transcript `usage` and `subagents/`, OTEL if launched with the env, or `--output-format json` `total_cost_usd` (a client estimate) |
| 5.4 per-step and child-agent breakdown | no, by definition. Per-sub-agent only |
| 5.5 identity | Claude Code version, model, level and speed: yes. Formula digest and agentfactory version: none. Record the wrapper-prompt digest instead |
| Threats 1–5 (memory, tokenomics, improvement hook, fidelity gate, watchdog) | absent, not "the same for every trial". Record them as absent |

**Root cause.** IMPLREADME defines a trial as "`af sling` inside a factory". It defines every
control (threats 1–5 and 17), every measurement (5.4, 5.5, 6.2, `/perfeval-agent`) and the stop
condition (`instance_end`) in terms of a formula run. It then adds a row that has no formula and
asserts it is "a profile" like the others. The row is a different *treatment*, not a profile. It
needs its own launcher, its own stop rule, its own instruction text, its own decision rule and a
reduced measurement set. Its thinking level is also stated two incompatible ways.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Table bare row is `xhigh` | IMPLREADME.md:28 | "Opus 5.5 `xhigh`, no formula" |
| Baseline row is `high` | IMPLREADME.md:25 | "Opus 5.5 `high` with the formula (today's setting)" |
| E2 says baseline level | IMPLREADME.md:370-372 | "The same items run with the baseline model and thinking level and no formula" |
| One factor at a time | IMPLREADME.md:161-162 | "differ from the baseline in one factor at a time" |
| Rows step down | IMPLREADME.md:39-41 | "step down one factor at a time … The bare-model row is always included" |
| Harness assumes `af sling` + `instance_end` | IMPLREADME.md:321-324 | "it is `af sling` inside a factory … wait for `instance_end`, and collect the diff" |
| C2 depends on the agent's own tests | IMPLREADME.md:309-312 | "run the tests the agent added or edited" |
| Decision rule covers only a cheaper candidate | IMPLREADME.md:385-387 | "The candidate's pass count on C1 and on C2 …" |
| Run budget omits the bare row | IMPLREADME.md:347-348 | "Baseline twice (20), planted regression (10), candidate (10)" |
| Constant list allows only the model to differ | IMPLREADME.md:548-551 | "with the model as the one thing allowed to differ" |
| Baseline profile is `high` (installed) | .agentfactory/models.json:130, 94-99 | `"fable-implement": "opus-5-5-high"`; `"CLAUDE_CODE_EFFORT_LEVEL": "high"` |
| Baseline profile is `high` (open-source shipped) | agentfactory-oss `.agentfactory/models.json:102, 73-78` | same mapping and effort |
| `opus-5-5` profile is `xhigh` | .agentfactory/models.json:88-93 | `"CLAUDE_CODE_EFFORT_LEVEL": "xhigh"` |
| Sling rejects formula-less agents | internal/cmd/sling.go:461-462 | `if entry.Formula == "" { … "is not a specialist (no formula field in agents.json)"` |
| Test pins the rejection | internal/cmd/sling_test.go:434-440 | `want it to contain 'not a specialist'` |
| Specialist dispatch instantiates the formula | internal/cmd/sling.go:223-228 | "dispatchToSpecialist instantiates the specialist agent's formula" |
| `--bare` means taskless, not formula-less | `af sling --help`; sling.go:114, 184-190 | "Sling an --agent with no task, for a recurring or scheduled re-sling" |
| Docs mislabel dispatch as "no formula" | docs/formulas.md:110 | `af sling --agent <name> "task description"  # simple task dispatch (no formula)` |
| `instance_end` has one writer | telemetry_compare.go:450-451; done.go:708 | "instance_end is written at exactly one site (done.go)" |
| `compare` voids formula or step differences | telemetry_compare.go:42-57 | `formula_digest_constant`, `steps_closed_constant`, `run_completion` |
| af launch line | internal/session/session.go:757-766 | `claude := "claude --dangerously-skip-permissions"` … `--model` |
| af telemetry env injected at launch | internal/telemetry/launchenv.go:35-44 | `CLAUDE_CODE_ENABLE_TELEMETRY=1`, `OTEL_RESOURCE_ATTRIBUTES` with `af.formula_instance` |
| Formula harness hooks | .agentfactory/agents/fable-implement/.claude/settings.json | SessionStart `af prime --hook`; Stop `quality-gate.sh`, `fidelity-gate.sh`; PreCompact `af compact-handoff`; deny `AskUserQuestion` |
| fable-implement accepts inline text | fable-implement.formula.toml:146-150 | "**Inline requirements** (the bead description is the problem) → **MODE=issue**" |
| fable-implement reads issue comments | fable-implement.formula.toml:148 | `gh issue view <number> --comments` |
| fable-implement must write pinning tests | fable-implement.formula.toml:678-715 | "Write the pinning-test set … One test per acceptance criterion" |
| fable-implement deletes working files, pushes, opens a PR | fable-implement.formula.toml:1150, 1199, 1292 | `rm -rf todos/fable-implement/`; `git push -u origin …`; `gh pr create` |
| minimalworker forbids tests | minimalworker.formula.toml:28-29 | "Do NOT add steps, create PRs, run tests" |
| minimalworker pushes | minimalworker.formula.toml:97 | `git push origin HEAD 2>/dev/null \|\| true` |
| perfeval stops without steps or formula | .claude/skills/perfeval-agent/SKILL.md:48-49 | "Stop and say so if telemetry is off, the report has no rows, or `$FORMULA` is empty" |
| perfeval warns against `claude` launches | SKILL.md:20-21 | "never run `claude` inside the factory environment: a launch there can purge the old session transcripts" |
| perfeval instances come from step spans | perfeval.py:355-365 | `for iid, st in sorted(spans(rows).items() …` |
| perfeval finds transcripts by af agent dir | perfeval.py:190-192 | `"*agentfactory-agents-%s" % agent` |
| `claude --bare` needs an API key, no sub-agents | code.claude.com/docs/en/headless | "bare mode doesn't use your subscription login"; "access to the Bash, file read, and file edit tools" |
| `-p` defaults to Manual mode | code.claude.com/docs/en/headless | "With Claude Code v2.1.302 or later, `claude -p` runs start in Manual mode" |
| `-p` loads project hooks | code.claude.com/docs/en/headless | "Without `--bare`, a `-p` session runs the hooks in a project's `.claude/settings.json`" |
| `-p` background wait | code.claude.com/docs/en/headless | "stops whatever is still running after 10 minutes of continuous idle waiting by default" |
| Effort default and precedence | code.claude.com/docs/en/model-config | "Opus 5.5 … default to `medium`"; `CLAUDE_CODE_EFFORT_LEVEL` is first in precedence |
| `-p` sessions persist by default | code.claude.com/docs/en/cli-reference | `--no-session-persistence`: "sessions are not saved to disk … Print mode only" |
| Installed Claude Code version | `ls -la $(which claude)` | `→ …/claude/versions/2.1.322` |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Can `af sling` dispatch without a formula? | `af sling --help` | PASS (read). Only `--formula` or specialist `--agent` paths exist. `--bare` = "no task", not "no formula" |
| Code path for a formula-less agent | read `sling.go:119-190, 440-463` | Confirmed: `resolveSpecialistAgent` errors when `entry.Formula == ""` |
| Run the pinning unit test | `GOCACHE=<scratch>/c20/gocache GOFLAGS=-mod=readonly GOPROXY=off go test ./internal/cmd -run 'TestResolveSpecialistAgent$…'` (in the open-source clone) | NOT EXECUTED: `fork/exec …/cmd.test: permission denied`, because `/tmp` is mounted `noexec` and the task rules forbid writing temp files elsewhere. The evidence rests on reading the test source (`sling_test.go:402-445`) |
| Baseline profile | `python3 -I` reading both `models.json` files | `fable-implement -> opus-5-5-high`, effort `high`, in both the installed and the open-source shipped config |
| Who writes `instance_end` | `grep -rn instance_end --include=*.go internal \| grep -v _test` | Only `done.go` (`done.go:708`); `telemetry_compare.go:450` documents the single site |
| Does `/perfeval-agent` handle a session with no steps? | read `perfeval.py:150-365, 635-700` | No. Instances are derived from report step spans and the steps log; without them there are zero instances |
| Harness hooks a bare session would lack | `cat agents/fable-implement/.claude/settings.json` | SessionStart, Stop (fidelity and quality), PreCompact, PreToolUse containment and dispatch-admit, AskUserQuestion deny |
| Claude Code headless behaviour | WebFetch of public docs (cli-reference, headless, model-config, settings) | Confirmed `--bare` API-key requirement, Manual-mode default, project hooks under `-p`, exit at end of turn, effort precedence and default |
| Installed Claude Code version (no session started) | `ls -la /home/dev/.local/bin/claude` | 2.1.322 |

No Claude Code session was started, no `af` state-changing command was run, and nothing in the
private seed data was read.

## Conclusion

**VALIDATED.** The bare-model row cannot be run "under the same harness" as written. Several things
the requirements treat as uniform have to be defined separately for it.

**Holds:**
- The same task text can be given. `fable-implement` itself accepts inline requirements
  (`fable-implement.formula.toml:150`).
- The same model profile env can be exported to a plain `claude` launch.
- The same per-item time cap can be enforced by the eval script.
- C1 (held-back tests), partial credit and C3 can grade any diff.
- Wall-clock, tokens, sub-agent tokens, Claude Code version, model and level can be measured from
  transcripts.

**Does not hold:**
1. There is no formula-less launch path in af (`sling.go:461-462`). The section C runner's stop
   signal `instance_end` is never written by a bare session (`done.go:708`).
2. The nearby options each break a rule. `claude --bare` violates 10.1 (API key) and removes the
   sub-agent tool. `minimalworker` forbids running tests. A null formula keeps af's identity file,
   gates and watchdog.
3. C2 is decided by whether the bare instruction asks for tests.
4. Verdict 3 has no decision rule in F.
5. E's 40-run budget omits the "always included" bare row.
6. 5.4, two 5.5 fields, 6.2's step records and telemetry report, `/perfeval-agent` and
   `af telemetry compare` all depend on formula step records.
7. Threats 1–5 and 17 cannot be "the same for every trial" for this row.
8. The table's `xhigh` contradicts E2 and 4.1, which require the baseline level `high`.

**What the design must do:**
1. **Fix the row's thinking level to `high`, the baseline** (`opus-5-5-high`), as E2 and 4.1
   require. Correct the table's `xhigh`, or name a second, separate row "`xhigh`, no formula" that
   is compared only against "`xhigh` with the formula", and only when that row is run. Verdict 3
   is judged on bare-`high` against the baseline row: same model, same level, the formula as the
   only difference, and the baseline is run twice anyway for the noise floor. Export
   `CLAUDE_CODE_EFFORT_LEVEL` explicitly (the Opus 5.5 default is `medium`). Take the level
   actually used from request records.
2. **Build a second launcher in the eval script.** It runs `claude -p` (not `--bare`) on the
   subscription with:
   - `--dangerously-skip-permissions`, `--model`, and the profile env copied from `models.json`;
   - AskUserQuestion denied, as in the af agent settings;
   - the OTEL env and resource attributes that af would inject (`launchenv.go:35-44`);
   - `--output-format stream-json`;
   - a cwd at the trial's repository root with no af hooks loaded.

   Define its stop rule: process exit, or the time cap, with the background-wait ceiling set
   explicitly. Detect usage-limit and infra errors from its `api_retry` and result events. Record
   interactive-vs-print mode as a known difference, or launch interactively with a Stop-hook
   sentinel to remove it.
3. **Fix the bare instruction.** Write one versioned wrapper prompt that embeds the item's issue
   text verbatim (title, body, all comments) and states the unattended contract. Record its digest
   in place of the formula digest. Decide explicitly whether it asks for tests:
   - If not, report C2 for the bare row as "no tests added" and judge verdict 3 on C1 only.
   - If so, say the row tests "formula vs a one-line instruction".
4. **Collect the diff with one function for every row.** Diff the final working tree (committed,
   staged, unstaged and untracked) against the item's start commit. Exclude af-owned and process
   paths (`.agentfactory/`, `todos/`). Never read the PR or the pushed branch for one row and the
   working tree for another.
5. **Add a verdict-3 rule to F before any run.** For example: bare-`high` passes at least the
   lower of the two baseline runs' C1 count → verdict 3, reported with the time saved. Allow
   verdict 3 to be reported beside verdict 1 or 2 rather than "exactly one".
6. **Add the bare row to the run budget** (E: 40 → 50 runs for the first experiment). State
   whether the sealed set also runs it.
7. **Define the bare row's reduced measurement set.** Busy time, tokens, sub-agents and cost are
   computed from transcripts by the project's own code. Use the same transcript-only method for
   every row, so the busy times are comparable. Mark 5.4 per-step and child-agent, af version and
   formula digest as "n/a". Record threats 1–5 as "absent" for this row. Exclude the row from
   `/perfeval-agent`, the improvement loop and `af telemetry compare`. Amend threat 17's constant
   list for this row: the formula differs by design.
8. **Protect transcripts.** Copy each trial's transcript and `subagents/` out immediately after
   the process exits, and raise Claude Code's transcript retention before the first launch. Every
   bare trial is a `claude` launch inside the factory container, the thing SKILL.md:20-21 and
   IMPLREADME:74-75 warn can trigger deletion.
