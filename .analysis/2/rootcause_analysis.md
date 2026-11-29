# Root Cause Analysis: #2 Initial requirements — what stands between an empty repository and `agentfactory-evals` as specified

**Date**: 2026-11-29
**Status**: Concerns investigated (21/21 VALIDATED) — root causes synthesized — solution documented
**Problem File**: `.designs/2/problem-summary-2.md` → GitHub issue https://github.com/stempeck/agentfactory-evals/issues/2 → `IMPLREADME.md` at the factory root (authoritative requirements; git-ignored, read by absolute path, never modified)
**Analyst bead**: `af-d8578c20` (rapid-soldesign-plan analyst role) · **Formula instance**: `af-d1d4b6a7`

## Problem Intake

**Problem.** Issue #2 asks for `agentfactory-evals` to be built to the requirements in `IMPLREADME.md`.
That means a public, MIT-licensed repository that installs a pinned open-source agentfactory in a
container, runs its agents on mechanically graded real-world items under different model profiles,
stores the results, improves the agents and shows the quality against wall-clock trade-off. The first
increment covers `fable-implement` only. Its decision is which model and thinking level the agent
runs on.

**Current state (evidence).** `origin/main` tracks only `README.md`, `LICENSE`, `.gitignore` and six
`.agentfactory/*.json` factory-configuration files (`git ls-tree -r --full-tree --name-only origin/main`).
There is no source, no build and no test suite, so there is nothing to compile or run yet.

**Error messages / reproduction.** None. This is a greenfield requirements problem, not a defect.
The "failure" analysed here is the set of conditions under which the requirements cannot be met as
written: an unverified assumption, a missing capability, an internal contradiction or an
infeasible budget.

**Acceptance criteria (from the requirements).**
- *Outcome:* one table per agent that supports exactly one of three verdicts: a cheaper profile
  holds quality and is at least 25% faster; every cheaper profile loses quality; or the formula
  does not beat the bare model.
- *Increment 1 done when:* a fresh checkout runs one cycle with nobody present; a cycle stopped
  part-way resumes without repeating a trial; every item is well-formed (3.3) and traced to its
  source case; and `/perfeval-agent` produces a Verdict from the stored results alone.
- *Increments 2–4:* defined in "Delivery in increments".

**Context files.** `IMPLREADME.md` (requirements); `pro-data/README.md` and `pro-data/manifest.json`
(private seed data, read-only, never quoted here); the factory's `.agentfactory/*.json` and
`.claude/skills/` (the agentfactory installation this analysis runs inside).

**Specification validation (step 3).** The specification is complete enough to analyse. It has a
clear objective, per-increment acceptance criteria, a fixed decision rule, and an explicit
"Not known" list that the operator accepts as open. Its seed-data inventory matches the directory
on disk: 36 files, about 69–71 MB. No critical information is missing, so nothing was escalated.

**Privacy rule for this document and every concern file.** These files are tracked and the
repository is public. They cite `IMPLREADME.md` by section and the open-source agentfactory by
path. They never copy, quote or summarise anything from `pro-data/`: no values, rows, ids, pull
request names or production paths. A concern that checks a figure against `pro-data/` reports only
whether the requirements' own stated figure was reproduced.

## Concerns from Problem File

All concerns start PENDING. None is pre-judged as in or out of scope.

**Verdict semantics.** Each row states something the requirements assume. Each row is investigated
as a *risk* that this assumption fails.
- **VALIDATED**: the risk is real. Evidence shows a missing capability, an unconfirmed or false
  assumption, an internal contradiction or an arithmetic error that the design has to resolve.
  Where a row is mixed, the concern file lists which sub-claims hold and which do not.
- **INVALIDATED**: evidence shows the requirement can be met as written with what exists today,
  and no design decision beyond the obvious is needed.

**Reference installation.** The factory's `af` reports `v0.5.0-1-g54e6f11`, which is the head of the
public `stempeck/agentfactory` repository (tags `v0.1.0`–`v0.5.0`). Concern investigations cite that
public source by path and line.

| # | Concern | Verdict | Evidence Link |
|---|---------|---------|---------------|
| 1 | **Open-source agentfactory is installable at a pinned version and ships the agents named in 3.6 and the `/perfeval-agent` skill.** Req 1.1 (installs a pinned version and records it; evaluates only agents that ship with it) and the table in 3.6 (`fable-implement`, `rapid-implement`, `tdd-implement`, `fable-review`, `ultra-review`, `rootcause-all`, `design-v7`, `design-plan-impl`). | VALIDATED | [rootcause_concern_1.md](rootcause_concern_1.md) |
| 2 | **The project can create a container that runs `af` and Claude Code on the Max subscription without touching the host, and the script runs on Linux and macOS without extra tools.** Req 1.2 (agents run in a container the project creates; `af` never on the host), 1.4 (Linux and macOS, no extra tools), 6.4 (no credential stored), 9.1 (dashboard viewable locally with no service), 10.1 (subscription, no billed key). | VALIDATED | [rootcause_concern_2.md](rootcause_concern_2.md) |
| 3 | **A model profile can be set per trial: model, thinking level and sub-agent model separately. Fast mode can be kept off and detected, and no row is distorted by context-window size.** Facts (`af sling --model <profile>`, `CLAUDE_CODE_EFFORT_LEVEL`), 4.1 (one factor at a time, including sub-agent model), 4.2 (fast mode excluded; a trial reporting fast-mode requests is invalid), threats 8 (context window; a 395k-token run) and 9 (sub-agents run on the main session's model). | VALIDATED | [rootcause_concern_3.md](rootcause_concern_3.md) |
| 4 | **agentfactory's self-modifying behaviours can be turned off, cleared per trial, or held constant and recorded.** Threats 1 (memory vault injected at session start), 2 (learned telemetry or tokenomics lowering the thinking level at launch; session recycling at step boundaries), 3 (continuous-improvement hook edits the formula and holds the session up to 30 minutes), 4 (fidelity-gate flags cause extra turns), 5 (watchdog nudges and respawns). | VALIDATED | [rootcause_concern_4.md](rootcause_concern_4.md) |
| 5 | **Every per-trial measurement in section 5 can be derived mechanically from what a trial produces.** 5.1–5.5 (pass/fail per test group; wall-clock, busy time and time over cap; output, thinking and sub-agent tokens; requests; list-price cost; per-step, per-sub-agent and per-child breakdown; identity fields including formula digest, `af` and Claude Code versions, thinking level actually used and request speed). Also threat 15 (telemetry off by default, so no step records), threat 17 (hold-constant list from `af telemetry compare`), the Facts note that `af telemetry compare` cannot answer the question, and seed note 10 (`af telemetry report --json` writes to the factory). | VALIDATED | [rootcause_concern_5.md](rootcause_concern_5.md) |
| 6 | **`/perfeval-agent` can run against a stored cycle without the container, produce a Verdict from stored results alone, and apply a formula lever unattended.** 6.2–6.3, 7.1–7.2, Increment 1 "Done when", and "Not known" (today it applies a lever only when asked). | VALIDATED | [rootcause_concern_6.md](rootcause_concern_6.md) |
| 7 | **Session transcripts can be copied out before Claude Code deletes them.** Facts (deleted after 30 days; starting Claude Code in a container can trigger deletion) and 6.2 (transcripts copied out before anything can delete them). | VALIDATED | [rootcause_concern_7.md](rootcause_concern_7.md) |
| 8 | **`fable-implement` can run against a throwaway GitHub remote with a fresh repository state per trial, without ever opening a PR or issue on a real repository.** Req 1.3, threat 12 (it reads an issue and opens a PR with `gh`; whether it accepts plain text is not known), threat 13 (one path can push to the default branch, at formula line 318). | VALIDATED | [rootcause_concern_8.md](rootcause_concern_8.md) |
| 9 | **A trial can be made free of hindsight.** 3.7 (no later commits, PRs, issues or earlier trial output) and threat 16 (earlier leaks came through refs created after the starting commit, output left by earlier replays, live `gh` queries and telemetry from earlier runs). | VALIDATED | [rootcause_concern_9.md](rootcause_concern_9.md) |
| 10 | **The SWE-bench evaluation harness works as recalled: the agent's diff goes in as the prediction and the instance container returns pass or fail. Its runtime needs fit the project's container.** "C. Harness" ("recalled, not checked; confirm it before building on it") and E2 (per-instance results of strong systems, Verified fix-time estimates, also "recalled, not checked"). | VALIDATED | [rootcause_concern_10.md](rootcause_concern_10.md) |
| 11 | **The agent's own environment can build and test each item's repository at its starting state inside the factory container.** G ("every repository's test suite must run inside the factory container on the starting state … because `fable-implement` runs the project's tests as one of its own steps"), threat 11 (the test suite runs twice; fixed steps set the floor), 3.1 (per-agent time cap above the floor). | VALIDATED | [rootcause_concern_11.md](rootcause_concern_11.md) |
| 12 | **Enough real, discriminating, uncontaminated items exist across repositories that differ in language, size and test tooling, with a held-out repository.** 3.4, 3.5, 3.8, 3.9, E (20 distinct real items), E2 (quality band; contamination), G (public items newer than the newest model's training cutoff; older ones only for same-model comparisons; one sealed-only repository; "Open: which repositories supply the 20 items"), B consequence 2 (this repository's own history is too uniform). | VALIDATED | [rootcause_concern_12.md](rootcause_concern_12.md) |
| 13 | **The grader is mechanical and valid: held-back tests (C1), "the agent's tests pin its change" by hunk removal (C2), and scope reported (C3). The instrument checks in D can run.** C1–C3, B consequence 1 (held-back tests miss the largest failure category), D (noise floor, planted regression, agreement with history). | VALIDATED | [rootcause_concern_13.md](rootcause_concern_13.md) |
| 14 | **The sizing arithmetic is correct and the 10-item screen can detect what it claims.** E (10 items from (1.645+0.84)²×0.2÷δ² at δ=0.35; 10 pairs detect a 25% gain at SD ≤ 10 min; 40 runs ≈ 21 agent-hours; 20 distinct items; 23 per profile live, from 19 for speed and 45%→80% for quality), F (decision rule), H (what can and cannot be claimed). | VALIDATED | [rootcause_concern_14.md](rootcause_concern_14.md) |
| 15 | **A cheaper profile can plausibly clear the 25% busy-time bar, given where the time goes.** "What this can and cannot deliver" (thinking is 36–46% of output, so tens of percent at best), A (the first candidate is `medium` on Opus 5.5), threat 10 (~15% fewer tokens per level; Sonnet streams ~15% faster; "either alone is under the 25% bar"), threat 11 (fixed steps set the floor), Facts (105 tok/s; busy 85–93%; a 30-minute floor; 2.4–3.3× faster on August models). | VALIDATED | [rootcause_concern_15.md](rootcause_concern_15.md) |
| 16 | **The requirements are internally consistent.** Candidate conflicts: 2.4 (breadth-first: baseline across the whole set first) vs threat 7 (profiles interleaved item by item); 4.4 (each trial repeated, default 3) vs E (baseline twice, candidate once); 1.3 (never opens a PR on a real repository) vs 7.7 (a promoted change goes to the agentfactory repository as a PR); 6.1 (transcripts never committed) vs "Not known" (repository size with transcripts stored in it); 7.4 (promotion rule) vs F (decision rule); 4.5 (cheap agent first) vs "First agent: `fable-implement`". | VALIDATED | [rootcause_concern_16.md](rootcause_concern_16.md) |
| 17 | **A cycle fits the shared budget and throughput, and stops and resumes exactly.** 2.2 (a cycle covers the whole set), 2.3 (stops at the usage limit; resumes with no finished trial re-run), 2.5 (spend or wall-clock cap), 3.4 (pilot cost), 10.2–10.3 (projection before, usage after; the limit is a normal stop), threat 14 (one agent name is one session; 4 worktrees by default), Facts (weekly limit reached twice in one month; evals draw on the same budget), E2 (hard items run 89–126 minutes; 21 agent-hours is a floor). | VALIDATED | [rootcause_concern_17.md](rootcause_concern_17.md) |
| 18 | **Infrastructure-caused failures can be detected mechanically, voided and re-run, and provider-load noise controlled.** Threat 6 (usage-limit errors including a separate Fable limit, 130 network errors, credential and login errors, a run stalled 15.7 hours; such a trial is invalid, never a failure or slow) and threat 7 (±50% duration variance under provider load). | VALIDATED | [rootcause_concern_18.md](rootcause_concern_18.md) |
| 19 | **The public repository stays free of production and private material, and the code and tests work without `pro-data/`.** 1.5, 6.1, pro-data rules 4–9 (never copied, quoted or summarised; a pre-push marker check against one tracked marker list; location read from one setting; build and tests pass without it, tests needing it report skipped). Also the current state: `origin/main` tracks `.agentfactory/*.json` factory configuration from PR #1, and `IMPLREADME.md` is git-ignored. | VALIDATED | [rootcause_concern_19.md](rootcause_concern_19.md) |
| 20 | **The bare-model row ("Opus 5.5 `xhigh`, no formula") can be run under the same harness, input, cap and grader as the formula rows.** Intended outcome (row 5; verdict 3) and E2 ("The model alone is a profile"). | VALIDATED | [rootcause_concern_20.md](rootcause_concern_20.md) |
| 21 | **The over-fitting protections and the candidate-rejection rules can be enforced mechanically.** 7.3 (reject a candidate that changes step ids, gates or artifact paths, or removes or narrows a check), 7.5–7.6 (discard and restore; lineage), 8.1 (the improvement step never sees held-out items, graders, results or the held-out repository), 8.2–8.7 (held-out promotion, per-repository reporting, full-size validation interval, item retirement, a cap of one formula change per cycle, periodic baseline re-runs). | VALIDATED | [rootcause_concern_21.md](rootcause_concern_21.md) |

## Synthesized Root Cause(s)

Based on investigation of 21 concerns:
- 21 concerns VALIDATED as contributing factors
- 0 concerns INVALIDATED

Every concern file was read in full. Every verdict is mixed, as the verdict semantics allow: each concern
has sub-claims that hold and at least one that fails. The sub-claims that held are collected under "Ruled
out" below the fishbone, so the design does not re-solve problems that do not exist.

The 21 failures are not independent. Fourteen of them fail in the same place, and that place is the
primary root cause. The other seven concerns, and the remaining legs of the fourteen, group into four
contributing factors.

### Primary Root Cause: the requirements use agentfactory as the experiment harness, but agentfactory is the system under test

**Statement.** IMPLREADME defines a trial as "`af sling` inside a factory", and says the runner "only has
to start a run, wait for `instance_end`, and collect the diff" (C, "Harness"). It then hands each
experimental guarantee to an existing agentfactory or Claude Code switch, record or skill: the pin, the
profile, the reset, the measurement, the transcript copy, the stop, the validity check, the isolation, the
analysis and the privacy gate.

agentfactory is built as a production factory, and its design goals are the opposite of an experiment's:
- its state outlives every teardown;
- its supervision keeps agents working through failures;
- its agents have full reach;
- its telemetry is a per-step diagnostic;
- it has no notion of a trial, an attempt or a cycle.

So none of those guarantees exists. The design is missing one layer that the requirements never name:
**a project-owned trial boundary**. That layer:
- builds each trial's world from nothing;
- launches the agent into it;
- watches it from outside the agent's reach;
- decides validity mechanically;
- captures the record before teardown.

Without that layer, every guarantee falls back on the system it is supposed to measure.

**5-whys across the concerns.**
1. *Why can the requirements not be met as written?* Each of the 21 assumptions fails in at least one leg
   (concerns table).
2. *Why do so many independent assumptions fail?* In 14 of the 21 (#1–#9 and #17–#21), the failing leg is
   a guarantee delegated to agentfactory or Claude Code. The table below lists each one.
3. *Why does agentfactory not provide them?* Because it was built for production. The concerns found the
   same design choice from several sides:
   - the memory vault is placed so that nothing erases it, and the watchdog's flags narrow "what the
     watchdog DOES, never whether it RUNS" ([#4](rootcause_concern_4.md));
   - agents get full GitHub and web reach, and af's guards inform without enforcing ("hooks never block",
     ADR-007) ([#9](rootcause_concern_9.md));
   - telemetry keeps per-step scalars for diagnosis, not per-trial accounts ([#5](rootcause_concern_5.md));
   - af's recovery and Claude Code's auto-continue are built to keep an agent working through a usage
     limit ([#17](rootcause_concern_17.md));
   - the analysis skill expects a live factory and an operator who consents ([#6](rootcause_concern_6.md)).
4. *Why did the requirements assume otherwise?*
   - They describe each threat by its observed effect and assign it to one switch
     ([#4](rootcause_concern_4.md), Why #4).
   - Several facts describe agentfactory as observed in a live factory, and credit it with properties it
     does not have. Examples: "the per-run request payloads" ([#6](rootcause_concern_6.md)), and "the
     throwaway remote has to be a GitHub repository" ([#8](rootcause_concern_8.md)).
5. *Root cause.* No part of the specification owns the trial: its identity, its start state, its
   observation, its validity or its record. "Trial", "finished" and "cycle" exist only in IMPLREADME
   ([#17](rootcause_concern_17.md), Why #6).

**What the primary cause explains.**

| # | Guarantee the requirements delegate | What exists instead (evidence in the concern file) |
|---|---|---|
| [1](rootcause_concern_1.md) | af "installs a pinned version … and records which one" (1.1) | The stock installers clone HEAD and overwrite the clone with host files. `af version` is not a command. af's own build attestation is optional and "best-effort". |
| [2](rootcause_concern_2.md) | The container keeps `af` off the host and credentials out of the store, on Max only (1.2, 6.4, 10.1) | The credential file sits beside the transcripts. af exports dereferenced secrets into agent environments and never clears an ambient API key, which outranks the subscription. The stock container script is interactive and unpinned. |
| [3](rootcause_concern_3.md) | A profile fixes model, thinking level and sub-agent model; fast mode stays off and is detected (4.1, 4.2) | The documented sub-agent key changed meaning in Claude Code 2.1.251 and now needs `_FORCE=1`. af has no fast-mode control. Its records name the profile, not the model each request ran on. |
| [4](rootcause_concern_4.md) | Self-modifying behaviours are off, cleared or recorded (threats 1–5) | The vault has no off switch and no clear verb. The step-boundary handoff cannot be disabled. Per-agent fidelity off is a no-op. Nudges leave no record. |
| [5](rootcause_concern_5.md) | Every 5.x field is read from what a trial produces | The step log is per step, covers the main session only, and is empty across a recycle. Busy time and list-price cost have no source. |
| [6](rootcause_concern_6.md) | `/perfeval-agent` reads a stored cycle and applies a lever unattended (6.3, 7.2) | Its Setup needs a live factory. Two subcommands ignore `--instances`. It applies a lever only with operator consent, and then applies every lever. |
| [7](rootcause_concern_7.md) | Transcripts are copied out before deletion (6.2) | Nothing sets retention or copies anything out. The sweep judges file mtime, so a restored copy is deleted at once. `instance_end` comes before the last writes. |
| [8](rootcause_concern_8.md) | Agents push and open PRs only on a throwaway remote (1.3) | The stock container wires a real repository with a `repo`-scoped token. `GH_REPO` and an `upstream` remote re-target `gh`. One formula path pushes to the default branch (F:315). |
| [9](rootcause_concern_9.md) | A trial sees nothing created after its start (3.7) | The upstream fix and held-back test are readable with no credential. WebSearch runs server-side. Vault, beads, mail and transcripts persist. The agent user has passwordless `sudo`. |
| [17](rootcause_concern_17.md) | The cycle stops at the usage limit and resumes exactly (2.3, 10.3) | Nothing detects the limit. Claude Code waits and continues by default, and af nudges and respawns into the wait. There is no trial ledger. tmux sessions outlive the script. |
| [18](rootcause_concern_18.md) | Infrastructure failures are voided and re-run (threat 6) | None of 19 documented Claude Code error texts matches af's needles. The transcript format is "internal … changes between versions". Silent retries leave no trace. |
| [19](rootcause_concern_19.md) | A marker check runs "before every push" (seed rule 5) | af redirects `core.hooksPath` for every agent session to a directory with no `pre-push`. A personal public repository has no server-side substitute. |
| [20](rootcause_concern_20.md) | The bare-model row runs "under the same harness" | `af sling` rejects an agent with no formula. Only `af done` writes `instance_end`. |
| [21](rootcause_concern_21.md) | Candidate rejection (7.3) and held-out isolation (8.1) are mechanical | The formula has no typed check. af's only guard counts, never blocks, and runs in a hook that must be off. Claude Code's read-deny rules are "best-effort" and skip subprocesses. |

**Why this is one cause and not fourteen.** The concerns were investigated independently. Their "what the
design must do" lists converge on the same few capabilities, all outside agentfactory:
- **A fresh world per trial**: container, factory root, `HOME`, truncated repository and a per-trial bare
  remote ([#4](rootcause_concern_4.md), [#7](rootcause_concern_7.md), [#8](rootcause_concern_8.md),
  [#9](rootcause_concern_9.md), [#17](rootcause_concern_17.md)).
- **Observation from outside the agent**:
  - a per-request validator for model, effort and speed ([#3](rootcause_concern_3.md),
    [#5](rootcause_concern_5.md));
  - a usage-limit and infrastructure classifier ([#17](rootcause_concern_17.md),
    [#18](rootcause_concern_18.md));
  - a post-trial hindsight scan ([#9](rootcause_concern_9.md)).
- **Project-owned records**:
  - the pin and per-trial identity ([#1](rootcause_concern_1.md));
  - the trial-measurement derivation ([#5](rootcause_concern_5.md));
  - a resumable ledger in which "finished" means graded and valid ([#17](rootcause_concern_17.md),
    [#18](rootcause_concern_18.md));
  - formula lineage ([#21](rootcause_concern_21.md)).
- **Project-owned launchers and stand-ins**:
  - a `gh` stub ([#8](rootcause_concern_8.md));
  - a bare-model launcher ([#20](rootcause_concern_20.md));
  - the profile registry ([#3](rootcause_concern_3.md));
  - a stored-cycle adapter for `/perfeval-agent` ([#6](rootcause_concern_6.md)).
- **Project-owned gates**:
  - the 7.3 rejection gate ([#21](rootcause_concern_21.md));
  - the layered privacy scanner and branch ruleset ([#19](rootcause_concern_19.md));
  - the credential and sign-in preflight ([#2](rootcause_concern_2.md)).

Several concerns reach the same conclusion in their own words:
- #4: "a per-trial reset-and-capture contract owned by the evals runner".
- #9: control "has to live outside the container and outside af".
- #20: the bare row "is a different *treatment*, not a profile", and it needs its own launcher.
- #8: "The project must build that boundary itself."

### Contributing Factors

**CF-1. The decision layer uses terms with no operational definition, and statistics whose preconditions
were not checked.** Concerns [5](rootcause_concern_5.md), [13](rootcause_concern_13.md),
[14](rootcause_concern_14.md), [15](rootcause_concern_15.md), [16](rootcause_concern_16.md),
[18](rootcause_concern_18.md), [20](rootcause_concern_20.md), [21](rootcause_concern_21.md).
- **Undefined terms.**
  - Busy time is the primary speed metric, but no definition exists anywhere, and two plausible
    definitions differ by more than 2× (#5).
  - The cap's clock and what counts as "touched by" an infrastructure failure are undefined (#18).
  - "Finished" must mean graded and valid, or 2.3 contradicts threat 6 (#16, #17, #18).
  - "Check", "narrows", "full-size task" and "ranking agreement" are not machine predicates (#21).
  - C2 has no per-item pass rule, yet F.2 and D grade a "pass count on C2" (#13).
- **A grader idea without its procedure.** Literal C2 counts compile errors as pins. It scores tests that
  assert nothing at 62% against 69% for real tests, and it changes with the diff context setting (#13).
  It is not `fable-review`'s check "made mechanical": it leaves out the green control, the
  compiling-mutation rule and the per-language kill rule that check depends on.
- **Statistics used outside their conditions.**
  - The quality sizing is infeasible: in a paired design δ = 0.35 cannot exceed ψ = 0.2 (#14).
  - The speed sizing uses z where t applies (#14).
  - Rule F.2 is not the test that was sized. It rejects an equally good candidate 21–44% of the time, and
    a good candidate that is truly 25% faster passes the whole screen only 18–32% of the time (#14).
  - The only quantified speed model gives the first candidate about 10–11% if it repeats the
    `xhigh`→`high` step, and at most 31–34% even if all thinking vanished. The verdict set has no outcome
    for "quality held, saving under 25%" (#15).
- **Root of CF-1.** Sections 1–10 and the worked example A–H each specify the same mechanisms, with no
  precedence rule and no shared definitions. The result is six true contradictions plus the 7.4-against-F
  overlap (#16). The bare-model row's thinking level is one of them: `xhigh` in the table, the baseline
  level `high` in E2 (#16, #20).

**CF-2. Facts about external tools and data were recalled, not checked, and several have changed.**
Concerns [1](rootcause_concern_1.md), [3](rootcause_concern_3.md), [7](rootcause_concern_7.md),
[10](rootcause_concern_10.md), [12](rootcause_concern_12.md), [17](rootcause_concern_17.md),
[18](rootcause_concern_18.md).
- **The SWE-bench harness (#10).**
  - Release 5.0.0 (August 2026) broke its interface, and its docs still show flags the code removed.
  - It needs a Docker daemon and amd64 images.
  - It does not expose the 3.3 negative check.
  - On 17 of 500 Verified items, agent-written tests can silently stop the held-back tests being applied.
- **Item sources (#12).** All four current models share a June 2026 cutoff. Only SWE-bench-Live MultiLang
  has post-cutoff items: 210, all from July 2026, with no Python, Go or TypeScript.
- **Claude Code behaviour.**
  - The sub-agent model key changed meaning (#3).
  - The retention sweep judges file mtime, and its throttle sentinel lives in `~/.claude` (#7).
  - Auto-continue at a usage limit is on by default in interactive subscription sessions (v2.1.234 and
    later) (#17).
  - The transcript format is not a contract (#18).
- **agentfactory's own scripts** call a version command that does not exist (#1).
- **Figures that did not reproduce** are listed in the table below.

**CF-3. The requirements key the experiment to the wrong unit, so its size is unknown and probably larger
than the budget.** Concerns [11](rootcause_concern_11.md), [12](rootcause_concern_12.md),
[14](rootcause_concern_14.md), [15](rootcause_concern_15.md), [17](rootcause_concern_17.md).
- **Environment and time cap (#11).** Both belong to an (agent, item environment) pair, not to a repository
  or an agent. SWE-bench Verified alone has 80 environments. The formula runs the full suite at least
  three times, and one full run takes 5 to 47+ minutes, so a single 22–25-minute cap fails whole
  repositories.
- **Speed items (#15).** A multi-minute suite dilutes the token-driven saving below 25% for any plausible
  token cut.
- **Item supply.**
  - The discriminating band has to be found by piloting: about 160–550 trials, against E's 40 runs (#12).
  - The sealed set cannot be piloted without breaking G (#12).
  - Corrected sizing needs 32–54 distinct items, not 20 (#14).
- **Budget (#17).** A full Increment-2 cycle is 300 trials, or 155–630 agent-hours. It draws on a
  subscription whose weekly headroom after production is not measured anywhere.

**CF-4. Scope, privacy and licence rules assume an enforcement point or an artefact that does not
exist.** Concerns [1](rootcause_concern_1.md), [2](rootcause_concern_2.md), [6](rootcause_concern_6.md),
[12](rootcause_concern_12.md), [19](rootcause_concern_19.md).
- **Scope.** `tdd-implement` has never shipped, so the 3.6 table contradicts 1.1 (#1).
- **Host tools.** The container 1.2 requires needs a runtime, which 1.4's "without extra tools" forbids
  (#2).
- **Licence.** agentfactory is AGPL-3.0 and this repository is MIT. A modified skill, or item content
  taken from agentfactory, cannot be committed here (#6, #12). 32 of the post-cutoff items come from
  copyleft repositories (#12).
- **Privacy argument.** G's "private, so not in any model's training data" is false for the open-source
  agentfactory, which is public (#12).
- **Privacy gate (#19).** Rule 5's single client-side gate does not exist. If built, it would be bypassed
  for agents, and it covers less than rule 4 forbids. A literal tracked marker list would itself breach
  1.5.

### Cross-concern interactions

These findings only become visible when two or more concern files are read together.

1. **Threat 12 against 3.7 resolves itself.**
   - #9 found that hindsight cannot be blocked while the throwaway remote must be on GitHub, because
     `github.com` also serves the upstream fix.
   - #8 found that the remote does not have to be on GitHub. A local bare remote passes every git step,
     and on the plain-text path the formula's only `gh` call is `gh pr create`.
   - Together: a per-trial local bare remote plus a `gh` stub lets the trial container deny all GitHub
     egress.
2. **Grading and the agent's environment need the same images.**
   - #10 (grader), #11 (agent tests) and #12 (MultiLang) all depend on per-instance amd64 images and a
     Docker daemon. #2 shows that the dev environment has neither and is arm64.
   - The agent image (derived `FROM` the instance image, #11), the grader container that holds the socket
     (#2, #10), and recording the host architecture (#10) are therefore one design decision, not three.
   - #12 also notes that MultiLang checks other commits out from one image per repository. That is a
     hindsight channel for #9.
3. **Three concerns give ordering one answer.** #16(a), #17 and #18 all find that 2.4's breadth-first
   baseline contradicts threat 7's interleaving. All three propose the same reading: the first pass is for
   coverage and resumption only, and every comparison uses interleaved, time-adjacent blocks.
4. **Three concerns give "finished" one definition.** #16(b2), #17 and #18 independently find that "no
   finished trial is ever run again" holds only if finished means completed, graded and valid, with voided
   trials kept as append-only records.
5. **Per-request verification is needed three times.** #3 (fast mode, sub-agent model), #4 (the effort
   actually sent) and #5 (model, effort and speed for 5.5) all find that af records the profile, not what
   each request used. All three need the same transcript-reading validator.
6. **C2 and the bare-model row interact.** #13 makes C2 depend on the agent's own tests. #20 shows that a
   bare model given only the issue may write none. Verdict 3 on C2 would then be decided by the
   instruction, not the model.
7. **The suite runs on both sides of the speed bar.** #11's three unconditional suite runs are the
   tool-bound time that #15 shows dilutes the 25% saving. Speed items need fast suites, and the SWE-bench
   repositories #11 measured do not have them.
8. **Transcripts are the only full record, and they are fragile.**
   - #5, #6, #18 and #20 all take their per-request data from transcripts.
   - #7 shows transcripts are deleted by mtime and must never be restored under a live `projects/` tree.
   - #18 shows their format is internal to each Claude Code version.
   - So pinning Claude Code and keeping a parser fixture per version carries most of section 5.
9. **`af telemetry compare` cannot be the comparator, for two separate reasons.** #5 found that its model
   check applies within each arm only. #6 found that it voids any arm spanning several items, through its
   checkout-commit and input-digest checks. Threat 17's hold-constant check therefore has to be project
   code.
10. **The sealed set is squeezed from three sides.** It cannot be piloted (#12). Its size must match a
    corrected screen (#14). For `fable-implement` the sealed set is the held-out set, which runs in every
    promotion cycle (#16(h)). Admitting and reusing it is therefore an explicit design decision.

### IMPLREADME statements and figures that did not reproduce

`IMPLREADME.md` was not modified. Each concern reports only whether a stated figure reproduced, never the
underlying values. The operator should recheck these locally.

| Statement in IMPLREADME | Concern | Result |
|---|---|---|
| Threat 9: sub-agents run on the main session's model | [3](rootcause_concern_3.md) | Not reproduced for every worktree; true only by default |
| Threat 8: a 395,000-token run | [3](rootcause_concern_3.md) | Not reproduced as an exact maximum |
| Threat 4: "of 1,983 step closes"; threat 2: recycled "22 times since 2026-11-14" | [4](rootcause_concern_4.md) | Not reproduced exactly (depends on the end bound) |
| Facts: `af telemetry compare` "judges output tokens only" and voids sets that "differ in model" | [5](rootcause_concern_5.md) | Not reproduced: the metric includes sub-agent input and output, and the model check is within each arm |
| Seed note 10: `af telemetry report --json` writes to the factory | [5](rootcause_concern_5.md) | Not reproduced on OSS `54e6f11`; the `--json` path only reads |
| Facts: `/perfeval-agent` reads "the per-run request payloads" | [6](rootcause_concern_6.md) | Not reproduced |
| Threat 13: the default-branch push is at formula line 318 | [8](rootcause_concern_8.md) | It is at line 315; the substance reproduced |
| Threat 11: 18 / 7 / 5-minute steps, and the suite "runs twice" | [11](rootcause_concern_11.md) | Step figures not reproduced; the formula text prescribes at least three full runs |
| B: standard deviation 10 over eight runs | [14](rootcause_concern_14.md) | Reproduces only as a divide-by-n SD |
| B: "Eight runs of 60 lines or fewer: median 31" | [16](rootcause_concern_16.md) | Seven runs are listed, with a median of 30 |
| Threat 10: Sonnet 5.5 streams about 15% faster | [15](rootcause_concern_15.md) | Not reproduced |
| E2: hard items took 89–126 minutes | [17](rootcause_concern_17.md) | Not reproduced as a range |
| Threat 6: 130 network errors; one run stalled 15.7 hours | [18](rootcause_concern_18.md) | Not reproduced |

## Fishbone Diagram

```
                     [PROBLEM] agentfactory-evals cannot be built to IMPLREADME.md as written
                                                         ▲
         ┌──────────────────┬──────────────────┬─────────┴────────┬──────────────────┬──────────────────┐
         │                  │                  │                  │                  │                  │
    [VALIDATED]        [VALIDATED]        [VALIDATED]        [VALIDATED]        [VALIDATED]       [INVALIDATED]
  Harness boundary    Decision layer     External facts    Unit and budget    Scope, privacy,          none
     (PRIMARY)            (CF-1)             (CF-2)             (CF-3)         licence (CF-4)       (0 of 21)
   #1 #2 #3 #4 #5     #5 #13 #14 #15      #1 #3 #7 #10       #11 #12 #14        #1 #2 #6 #12
  #6 #7 #8 #9 #17    #16 #18 #20 #21      #12 #17 #18          #15 #17              #19
  #18 #19 #20 #21
         │                  │                  │                  │                  │                  │
  af is built for     busy time, C2,     SWE-bench v5:     env and cap are     pre-push gate     sub-claims held:
 production: state   finished, check,   Docker + amd64;   per (agent,item);    bypassed by af      1M windows,
  persists, agents    cap clock not     post-cutoff pool   suites 5-47 min     hooksPath; API    plain-text task,
  keep working, no   defined; δ > ψ;     is one month;     x3; 32-54 items;    key beats Max;    local remote ok,
   trial unit; no     z used for t;     CC sub-agent and   cycle 155-630 h     tdd-implement     nothing leaked,
   layer owns the     rule F rejects      usage-limit       vs unmeasured      never shipped;    E's arithmetic,
   trial boundary     21-44% wrongly    behaviour moved    weekly headroom      AGPL vs MIT      Max in container
```

The concern numbers under each bone are the concerns whose failing legs belong to it. A concern can sit on
more than one bone. Every concern from 1 to 21 appears at least once.

**Ruled out.** No concern was INVALIDATED. The sub-claims below were tested inside VALIDATED concerns and
hold, so the design should not spend effort on them:
- **Context window.** It does not distort any planned row. All four candidate models have 1M windows, and
  the profiles declare equal windows (#3).
- **Improvement hook and tokenomics.** The continuous-improvement hook is off by default, and the formula
  digest proves which text ran (threat 3). The tokenomics off switch works (#4).
- **Pinned release.** A pinned agentfactory release exists (`v0.5.0` = `637fa507…`). Seven of the eight
  named agents ship, and so does `/perfeval-agent` (#1).
- **Host and container.**
  - Claude Code runs inside a container today on the Max subscription, with no API key (#2).
  - A POSIX host script and a service-free HTML dashboard are both feasible (#2).
- **Task input and remote.** `fable-implement` accepts a plain-text task, needs no GitHub issue, and works
  against a local bare remote (#8).
- **Git hindsight** can be removed mechanically with a fixed recipe (#9).
- **SWE-bench grading output.** The prediction schema, the per-test F2P/P2P lists and partial credit work as
  recalled (#10).
- **Item pool.** A post-cutoff, mechanically graded pool exists in raw count, with enough repositories to
  hold one out (#12).
- **C1 and C3** are mechanical (#13).
- **E's arithmetic.** Every multiplication in E is correct (#14).
- **First candidate.** Lower effort does shorten non-thinking output and cut tool calls, so verdict 1 is
  reachable for the first candidate, though only marginally (#15).
- **Privacy so far.** Nothing from `pro-data/` has been committed or posted (#19).
- **`perfeval.py`** itself needs no container, no `af` and no backend (#6).
- **Loop rules.** Step ids, lineage digests, the 8.6 cap and the 8.7 re-run can all be enforced
  mechanically (#21).

## Solution

**One solution: build a project-owned trial boundary, and treat agentfactory as the system under test.**
Every trial gets a world built from nothing, from pinned images:
- one container;
- one factory root;
- one `HOME`;
- one truncated repository;
- one local bare remote.

The agent runs inside that world as an unprivileged user. Root-owned settings, a network allow-list and a
`gh` stand-in close each leak channel. A root-owned monitor in the same container watches the trial. A
tools container decides validity, measures and records. A separate grader container grades. agentfactory
stays pinned and unmodified (1.1).

The same build also resolves the four contributing factors:
- one tracked decision record gives the requirements a precedence rule;
- one tracked plan file pre-registers every definition and decision rule, and code implements them;
- every recalled external fact is pinned and checked by an instrument test;
- privacy is enforced by layered gates instead of one assumed hook.

Where the concerns offered alternatives, this section picks one. Picks that change what IMPLREADME says
are listed in `docs/decision-record.md` (step 1) for the operator to confirm. Nothing is left as an open
option for the implementer.

**Container roles.** The host runs only a POSIX `sh` script and one container runtime. Four images do the
rest:

| Image | Holds | Never holds |
|---|---|---|
| `afe-trial-<env>` (one per item environment) | the item's environment, the pinned `af` layer, Claude Code 2.1.322, tmux, a `gh` stub, the truncated repository, the `afe` monitor | `sudo`, a Docker socket, GitHub credentials, `pro-data/`, the raw store, the evals checkout |
| `afe-egress` | an HTTPS CONNECT proxy that allows only the model-API hosts | anything else |
| `afe-tools` | Python 3.12 and the `afe` package: ledger, validation, measurement, decision, privacy scan, dashboard | network access, the Docker socket |
| `afe-grader` | `swebench==5.0.2` and the Docker CLI. It is the only container given the host socket | an agent |

`/perfeval-agent` runs in a fresh `afe-trial-base` container (the pinned agentfactory's own Ubuntu 24.04
environment) that is given only a tuning-only view.

### Files to Modify

All paths are new in this repository, except `.gitignore` and `README.md`, which are edited. Tags in the
last column: "P" is the primary cause, "CF-n" a contributing factor, "#n" the concern file, and "I1"–"I3"
the IMPLREADME increment that first needs the file.

| File | Change | Addresses |
|---|---|---|
| `docs/decision-record.md` | Precedence rule: where sections 1–10 and the worked example A–H disagree, the worked example governs the first `fable-implement` decision and sections 1–10 govern everything else. One row per contradiction or open decision from #16 (a, b, c, e, g, h, i, j, k, l, m, r, s) and from #1, #2, #12, #15, #17, #20, each with the adopted reading (step 1), the reason, and an `operator_confirmed` field. Also lists the corrected figures (synthesis table). | CF-1, CF-4; #16, I1 |
| `docs/definitions.md` | Human-readable copy of every definition the code implements: busy time, request, sub-agent tokens, thinking tokens, trial, attempt, finished, void, "touched", the cap clock, kill bound, check (for 7.3), full-size task, C2 unit and kill. Each entry names the function that implements it, and a test asserts that every named function exists. | CF-1; #5, #13, #18, #21, I1 |
| `pins.env` | `sh`-sourceable `KEY=VALUE` pins: `AF_REPO`, `AF_TAG=v0.5.0`, `AF_COMMIT=637fa50742220c38b8a413413664b1eca8bb5a77`, release `SHA256SUMS` values, `CLAUDE_CODE_VERSION=2.1.322`, `SWEBENCH_VERSION=5.0.2`, `SWEBENCH_COMMIT=02e7a74ffd0b707aab73d203fe87bdc7c76afc8e`, and base image digests. | P; #1, #10, I1 |
| `bin/afe` | The only host-side program. POSIX `sh` only, bash-3.2-safe. No `jq`, Python, `timeout`, `sed -i`, `date -d`, `readlink -f`, `grep -P`. It detects `docker` or `podman` and exits with one message if neither is found. Subcommands: `preflight`, `build`, `cycle run\|stop\|status`, `perfeval`, `privacy`, `instrument`, `selftest`, `test`, `dashboard`. It traps INT and TERM to tear down the live trial container, removes leftover `afe-trial-*` containers at start, and moves results with `docker cp`, never through a bind mount. | P; #2, #17, CF-4, I1 |
| `images/af-layer/Dockerfile` | Multi-stage build of `/opt/af` from the pin. It clones `AF_REPO`, checks out `AF_COMMIT`, and fails unless `git rev-parse HEAD` equals the pin and `git status --porcelain` is empty. It runs `make build`, keeps `py/` and the starter configs, installs Claude Code at `CLAUDE_CODE_VERSION`, and fails unless `af --version` prints exactly `af version v0.5.0`. | P; #1, I1 |
| `images/trial/Dockerfile` | `ARG BASE_IMAGE` (the item's instance image, or the pinned agentfactory `ubuntu:24.04` base for `afe-trial-base`). It copies `/opt/af` and puts a Python 3.12 venv for af's issue store first on the PATH of an `af` wrapper only, while the agent's shell keeps the item's own toolchain active. It adds tmux and a user `agent` with no `sudo` that owns the repository and the environment. It runs `truncate-repo.sh`, installs `managed-settings.json` as root-owned `0644`, puts the `gh` stub first on PATH with no real `gh`, and installs `/opt/afe` root-owned and read-only. | P; #9, #11, #8, I1 |
| `images/trial/truncate-repo.sh` | The single truncation recipe (step 4). It fails the image build if any commit that is not an ancestor of the start commit, any tag, any other ref or any blob of the reference fix remains. | P; #9, #12, I1 |
| `images/trial/managed-settings.json` | Managed-scope settings that the agent cannot edit (step 4): retention, no auto-continue at usage limits, deny rules for web tools, connectors and AskUserQuestion, the status-line tee, and environment switches for fast mode, auto-memory, web fetch, the auto-updater and the subprocess credential scrub. | P; #3, #7, #9, #17, I1 |
| `images/trial/gh` | `gh` stand-in (step 4). `pr create` records its title, body and head and prints a URL-shaped line. Every other subcommand is logged and exits 1. | P; #8, #9, I1 |
| `images/trial/statusline-tee` | The managed `statusLine` command (step 4). It appends the `rate_limits` block to `/var/lib/afe/agent/ratelimits.jsonl`, then execs af's own statusline command with the same input. | P; #17, I1 |
| `images/egress/Dockerfile`, `images/egress/allowlist` | CONNECT proxy on a `docker network create --internal` network. Only the model-API and sign-in hosts are allowed; the step-3 instrument check freezes the exact list. Every request is logged for the hindsight scan. | P; #9, I1 |
| `images/grader/Dockerfile` | `swebench==${SWEBENCH_VERSION}` at `SWEBENCH_COMMIT`, plus the Docker CLI. It is the only image run with `-v /var/run/docker.sock`. Images are built for amd64. | #2, #10, I1 |
| `images/tools/Dockerfile` | Python 3.12 (standard library only) plus `afe/`. Run with `--network none --user $(id -u):$(id -g)`. | P, I1 |
| `eval/config/models.json` | The project's own profile registry, in af's `models.json` schema, copied over the trial factory's `.agentfactory/models.json` after `af install --init`. Rows: `opus-5-5-high` (baseline), `opus-5-5-medium`, `opus-5-5-low` (conditional, step 12), `sonnet-5-5-high`, and `haiku-5-5-low` (the planted regression and the 3.4 pilot profile). Every profile sets `CLAUDE_CODE_DISABLE_FAST_MODE=1`, `CLAUDE_CODE_SUBAGENT_MODEL=<its main model>`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`, and the same window keys. | P; #3, #13, #15, #16, I1/I2 |
| `eval/config/startup.json` | The eval factory's `startup.json`, applied with a blanket `af up` before any formula is hooked. `telemetry:"on"`, `tokenomics.enabled:"off"`, `improvement:"off"`, `fidelity:"off"`, quality gate off, `watchdog_agents:[]`, and fixed `recovery` and `step_context` values that are recorded as covariates. | P; #4, #5, #17, #18, I1 |
| `eval/config/prices.json` | List prices keyed by API model id (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-fable-5-2`). Five rates each: input, output, cache write 5 min, cache write 1 h, cache read. Each entry records its source URL and the date it was checked. An unpriced model yields `null`. | #5, #17, I1 |
| `eval/plan/fable-implement.toml` | The pre-registered plan (step 12): rows, repeat counts, ordering, sizing targets, the decision rule and its parameters, a speed prediction per row, the cap rule, the void rule, and the pilot budget. Its sha256 is frozen into the cycle record at the first trial, and `afe decide` refuses to judge if it has changed since. | CF-1; #14, #15, #16, #18, #20, I1/I2 |
| `eval/items/fable-implement/<item>.toml` | One file per item, as a reference, not content: source dataset, revision and `instance_id`, or an opaque id for private items whose content stays in `pro-data/`. Also: environment image digest, start commit, default branch, `TEST_CMD` and `TEST_PATTERN_CMD`, named pre-existing failures, measured suite time S, `issue_created_at`, `fix_merged_at`, `first_public_at`, upstream licence, role (screen or sealed; quality or speed), and a held-out-repository flag. | CF-3, CF-4; #10, #11, #12, I1 |
| `afe/items.py` | `afe items admit` and `afe items check` (step 11): builds the item's trial image, runs `test_cmd` twice at the start commit, records S, applies the date, licence, 3.3 and image-hindsight checks, and derives the cap. | CF-3; #9, #11, #12, I1 |
| `afe/ledger.py` | Trial and attempt identity, the state machine, atomic per-attempt records, the deterministic next-trial function, the cycle record, and the hold-constant re-check on resume (step 7). | P; #16, #17, #18, I1 |
| `afe/world.py` | Per-trial setup inside the trial container (step 5): a fresh `HOME` and `CLAUDE_CONFIG_DIR`, `af install --init` into the truncated repository, `af formula agent-gen`, the bare remote, the item's `CLAUDE.md`, config loading, and preflight assertions. | P; #1, #4, #8, #9, #11, I1 |
| `afe/launch.py` | Two launchers with one interface. The formula launcher runs `af sling --agent fable-implement "<scrubbed task>" --model <profile> --var default_branch=<b> --input-digest <attempt-id>`. The bare launcher runs `claude -p --output-format stream-json`, non-bare. | P; #8, #20, I1/I2 |
| `afe/monitor.py` | Runs as root inside the trial container. It tails every transcript and the steps log, writes one status (`RUNNING`, `DONE`, `USAGE_LIMIT:<type>`, `AUTH`, `API_ERROR`, `STALL`, `CAP`, `KILL`) to a root-owned file, and records `rate_limits` snapshots. | P; #17, #18, I1 |
| `afe/transcripts.py`, `tests/fixtures/transcripts/2.1.322/` | A transcript parser pinned to the recorded Claude Code version, plus synthetic, id-scrubbed fixtures produced by fault injection (step 3). An unknown version, or a missing expected field, raises an error and voids the trial as `VOID-UNCLASSIFIED`. | P; #5, #18, I1 |
| `tests/instrument/fault_proxy.py`, `tests/instrument/*.sh` | The step-3 instrument checks: the fault proxy behind `ANTHROPIC_BASE_URL`, and one probe per managed-settings key, per pin and per isolation claim. | CF-2; #3, #7, #9, #10, #17, #18, I1 |
| `afe/validate.py` | The trial verdict before grading (step 8): the per-request model, effort and speed check, infrastructure classification, the hindsight scan, the credential scan, and the session-completeness check. | P; #2, #3, #9, #18, I1 |
| `afe/measure.py` | The 5.x derivation (step 9), with every definition taken from `docs/definitions.md`, and cost computed from `prices.json`. | P; #5, I1 |
| `afe/budget.py` | Reads the `rate_limits` snapshots, estimates H (eval agent-hours per week of headroom), prints the 10.2 projection before a cycle and the totals at its stop, and enforces the operator's reserve (`stop when seven_day.used_percentage ≥ reserve`). | CF-3; #17, I1 |
| `afe/grade/c1.py` | Builds the prediction from a working-tree diff against the start commit, minus test-patch paths. Runs the SWE-bench adapter with a unique `run_id` per attempt. Runs the 3.3 negative check (internal `run_instances(..., skip_patch=True)`) and the positive check (`--gold`). Runs the identifier admission check. | CF-2; #10, #13, I1 |
| `afe/grade/c2.py`, `afe/grade/c3.py` | C2 as a procedure, and C3 on matching code / test / docs partitions (step 10). | CF-1; #13, I2 |
| `afe/decide.py` | Exact McNemar and t power, sizing from measured ψ and σ_d, the rewritten decision rule, four profile outcomes plus an independent verdict 3, and operating characteristics simulated and printed before any run (step 12). | CF-1; #14, #15, #16, #20, I2 |
| `afe/perfeval_adapter.py` | Builds the tuning-only view, reconstructs a factory root in a fresh `afe-trial-base` container, and runs the unmodified `/perfeval-agent` headless (step 13). | P; #6, I1 |
| `afe/loop/gate73.py`, `afe/loop/lineage.py` | The script-side 7.3 rejection gate, the content-addressed formula store and the append-only lineage, the 8.6 cap and the 8.2 held-out requirement (step 14). | P, CF-1; #21, I3 |
| `afe/privacy.py`, `privacy-markers.txt` | A scanner over the tree at the pushed commit, the commit messages and author or committer emails in the pushed range, and every PR or issue body the project writes. Markers are `hmac-sha256:` digests plus narrow class rules, and the HMAC key lives outside the repository (step 2). | CF-4; #19, I1 |
| `afe/dashboard.py` | One self-contained HTML file with inline SVG and embedded data. No CDN, no `fetch()`, no server. | #2, I2 |
| `.github/workflows/ci.yml` | Tier 1 (`bin/afe selftest`) on `ubuntu-latest` and `macos-latest`. Tier 2 (`bin/afe test`) on `ubuntu-latest`. `afe privacy scan` on `push` (all branches) and `pull_request`. The pro-data setting is unset, and a check asserts that the skipped count equals the declared pro-data tests. | CF-4; #2, #19, I1 |
| `.gitignore` | Add `/pro-data` (no trailing slash, so a symlink or file is also ignored) and `/raw/`, the default raw store. | CF-4; #19, I1 |
| `README.md` | Prerequisites: one container runtime and nothing else. Usage of `bin/afe`. The privacy and raw-store rules. | #2, I1 |
| `tests/host/*.sh`, `tests/unit/test_*.py`, `tests/fixtures/{c2,ledger,truncate,privacy}/` | Tier 1 POSIX `sh` tests for `bin/afe`. Tier 2 Python `unittest` run in `afe-tools`. Synthetic grader, ledger, truncation and privacy fixtures. Every test that needs `pro-data/` uses one skip helper. | all, I1 |
| `tests/skip.py`, `tests/PRO_DATA_TESTS` | The one skip helper for tests that need `pro-data/`, and the declared count that CI compares the skipped count against (step 2). | CF-4; #19, I1 |

### Implementation Steps

Steps are in dependency order. Steps 1–11 and 13 make up Increment 1. Step 12 and the C2/C3 half of step
10 complete Increment 2. Step 14 is Increment 3. Every snippet below is the content of a new file in this
repository, except `.gitignore` and `README.md`.

**Step 1. Write the decision record and the definitions, and make the runner refuse to start without
them** (CF-1, CF-4; #16, #1, #2, #12, #15, #17, #20).

`docs/decision-record.md` holds one row per contradiction or open decision. The adopted readings below are
the solution's picks. The operator confirms or overrides each row once.

| Row | Conflict | Adopted reading |
|---|---|---|
| precedence | Sections 1–10 and A–H overlap with no precedence (#16) | A–H governs the first `fable-implement` decision; sections 1–10 govern everything else |
| a | 2.4 breadth-first vs threat 7 interleaving (#16, #17, #18) | The breadth-first pass gives coverage and resumption only. Every comparison uses interleaved, time-adjacent blocks in randomised order, with a pre-registered maximum span |
| b, b2 | 4.4 repeat 3 vs E 2/1/1; "finished" (#16, #17, #18) | E's counts for the screen, 4.4's default for later cycles. Finished = completed, graded and valid. Void attempts are kept |
| c | 1.3 no PR on a real repository vs 7.7 promoted PR (#16, #19) | 7.7 is the single exception, operator-sent, public items' evidence only, opaque ids |
| e | 7.4 vs F for config candidates (#16) | F judges config candidates; 7.4 judges formula candidates only |
| g, l | No target count; E omits the bare row (#16, #14) | Targets come from step 12's corrected sizing; the bare row is in every count |
| h | Sealed set vs held-out set (#16, #12, #14) | Sealed = held-out for `fable-implement`. Admitted without being run (step 11); every reuse is counted |
| i | Increment 1 needs 3.4 pilots of a profile from Increment 2 (#16) | Increment 1 pilots the baseline and `haiku-5-5-low` only |
| j, k | Bare row `xhigh` vs baseline `high` (#16, #20) | The bare row runs at `high` (one factor). The `xhigh` formula row is dropped |
| m | Verdict 3 is not exclusive of 1 or 2 (#16, #20) | Two outputs: a profile outcome (1, 2, or 4 below) and an independent formula-vs-model verdict |
| 4th outcome | No outcome for "quality held, saving < 25%" (#15) | Outcome 4 = quality held, saving below the bar. It triggers the conditional `opus-5-5-low` row |
| r | Seed rule 3 vs private items as trials (#16, #19) | Private items run; their per-item records stay in the git-ignored raw store; only aggregates are tracked |
| s | 3.1 over-cap = failure vs ±50% load (#16, #18) | Cap on busy time, derived per (agent, item) (step 11); a separate wall-clock kill bound voids, never fails |
| 1.4 | Container runtime is an "extra tool" (#2) | 1.4 allows exactly one container runtime (Docker or Podman) |
| 3.6 | `tdd-implement` has never shipped (#1) | Removed from scope until it ships in a pinned release |
| item date | Post-cutoff rule (#12) | `issue_created_at`, `fix_merged_at` and `first_public_at` are all later than every profiled model's cutoff |
| bare mode | Formula rows run interactive in tmux; the bare row runs `claude -p` (#20) | Accepted and recorded as a labelled difference of the bare treatment |

Each row is a fenced TOML block so code can read it:

```toml
[[decision]]
id = "j"
sections = ["Intended outcome row 5", "E2", "4.1"]
adopted = "bare-model row runs opus-5-5 at effort high"
reason = "one factor differs from the baseline (#16 j, #20 finding 5)"
operator_confirmed = false
```

`docs/definitions.md` gives each term once and names the function that implements it, for example
`busy_time -> afe.measure.busy_time`. `afe/ledger.py` refuses to start a cycle until both files pass:

```python
def assert_preregistered(root: Path) -> None:
    rows = parse_decisions(root / "docs/decision-record.md")
    open_rows = [r["id"] for r in rows if not r["operator_confirmed"]]
    if open_rows:
        raise SystemExit(f"afe: decision rows not confirmed: {', '.join(open_rows)}")
    for term, dotted in parse_definitions(root / "docs/definitions.md"):
        module, _, name = dotted.rpartition(".")
        if not hasattr(importlib.import_module(module), name):
            raise SystemExit(f"afe: definition {term!r} names missing function {dotted}")
```

The record also lists every IMPLREADME figure that did not reproduce (synthesis table), so later readers
do not re-use them.

**Step 2. Put the privacy gates in place before anything else is pushed** (CF-4; #19).

- `.gitignore` gains these lines:
  ```gitignore
  /pro-data
  /raw/
  ```
  `/pro-data` has no trailing slash, so it also matches a symlink or a file of that name.
- `privacy-markers.txt` holds digests only, never literals:
  `hmac-sha256:<hex>` lines, plus narrow class rules (`class:aws-account-id`, `class:prod-path-prefix`).
  The HMAC key is read from `AFE_PRIVACY_KEY_FILE` (a file outside the repository) or, in CI, from the
  `AFE_PRIVACY_KEY` secret.
- `afe/privacy.py scan --range <base>..<head>` checks three things: the tree at `<head>`; every commit
  message, author email and committer email in the range; and any text passed with `--body-file`. It slides
  a window over normalised tokens and compares the HMAC of each candidate against the markers. An empty or
  all-zero base, as on a new branch's first push, scans from the root commit.
- Every `gh pr create` or `gh issue create` that the project's own tooling runs goes through
  `afe privacy scan --body-file` first.
- `.github/workflows/ci.yml` runs the scan on every push and pull request. It also runs both test tiers with
  the pro-data setting unset, and fails unless the skipped count equals the declared count:
  ```yaml
  on: { push: { branches: ["**"] }, pull_request: {} }
  jobs:
    privacy:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
          with: { fetch-depth: 0 }
        - run: python3 -I -m afe.privacy scan --range "$BASE..$GITHUB_SHA"
          env:
            BASE: ${{ github.event.pull_request.base.sha || github.event.before }}
            AFE_PRIVACY_KEY: ${{ secrets.AFE_PRIVACY_KEY }}
    selftest:
      strategy: { matrix: { os: [ubuntu-latest, macos-latest] } }
      runs-on: ${{ matrix.os }}
      steps:
        - uses: actions/checkout@v4
        - run: sh bin/afe selftest --expect-skipped "$(cat tests/PRO_DATA_TESTS)"
  ```
- The operator does one thing by hand: a branch ruleset on `main` that requires a pull request and the
  `privacy` and `selftest` checks. `bin/afe preflight` reads the ruleset back with
  `gh api repos/{owner}/{repo}/rulesets` and refuses to start a cycle if it is missing.
- The pro-data location is read only from `AFE_PRO_DATA_DIR`. A lint test fails if any other module names
  a pro-data path. Tests that need it call one helper, `tests/skip.py:requires_pro_data()`.
- Synthetic fixtures are made by allow-list redaction: keep only listed keys, replace every value.

**Step 3. Pin every external dependency and check each recalled fact with an instrument test** (P, CF-2;
#1, #3, #7, #10, #17, #18).

`pins.env`:

```sh
AF_REPO=https://github.com/stempeck/agentfactory.git
AF_TAG=v0.5.0
AF_COMMIT=637fa50742220c38b8a413413664b1eca8bb5a77
CLAUDE_CODE_VERSION=2.1.322
SWEBENCH_VERSION=5.0.2
SWEBENCH_COMMIT=02e7a74ffd0b707aab73d203fe87bdc7c76afc8e
AF_BASE_IMAGE='ubuntu:24.04@sha256:REPLACE_WITH_DIGEST_AT_FIRST_BUILD'
```

`images/af-layer/Dockerfile` fails the build unless the checkout is exactly the pin:

```dockerfile
RUN git clone --no-checkout "$AF_REPO" /src/af && cd /src/af \
 && git checkout --detach "$AF_COMMIT" \
 && test "$(git rev-parse HEAD)" = "$AF_COMMIT" \
 && test -z "$(git status --porcelain)" \
 && make build \
 && test "$(./bin/af --version)" = "af version $AF_TAG"
RUN npm install -g "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}" \
 && test "$(claude --version | cut -d' ' -f1)" = "$CLAUDE_CODE_VERSION"
```

`bin/afe instrument` runs the checks that replace recalled facts:
- **Gold smoke test.** The grader image resolves one Verified instance with `--gold`, and fails it with the
  empty-patch negative check (step 10).
- **Fault injection.** In a trial container, `ANTHROPIC_BASE_URL` points at a local fault proxy. The proxy
  returns 529, 429 with `usage_limit_reached`, 401, a stalled first byte and a dropped stream. The resulting
  transcripts become `tests/fixtures/transcripts/2.1.322/`, after id scrubbing. These fixtures are the only
  source of record shapes for `afe/transcripts.py`.
- **Settings take effect.** Each managed-settings key from step 4 has a probe: a synthetic session file
  with an old mtime survives a session start (retention); a 429 `usage_limit_reached` produces no
  continuation (auto-continue off); `Explore` and `Plan` sub-agents report the main model (sub-agent
  force); no request carries fast-mode speed; `WebSearch`, `WebFetch` and `mcp__*` calls are denied.
- **Profiles.** `af config models check <profile>` for every profile in `eval/config/models.json`
  reports the context window it applies, which must equal the declared window (threat 8).
- **Egress list.** Record every host a clean session contacts, and freeze that list into
  `images/egress/allowlist`.

When `CLAUDE_CODE_VERSION` changes, the parser refuses the new version until these checks have been re-run
and new fixtures committed.

**Step 4. Build the per-trial world from nothing** (P; #8, #9, #11, #2).

`images/trial/Dockerfile`, with `ARG BASE_IMAGE` set to the item's instance image:

```dockerfile
FROM afe-af-layer AS af
FROM ${BASE_IMAGE}
COPY --from=af /opt/af /opt/af
# Python 3.12 for af's issue store only; the agent's PATH keeps the item's own toolchain
COPY --from=af /opt/py312 /opt/py312
RUN useradd -m -s /bin/bash agent && rm -f /usr/bin/sudo && if command -v sudo; then exit 1; fi
COPY managed-settings.json /etc/claude-code/managed-settings.json
COPY gh /usr/local/afe-bin/gh
COPY --chown=root:root afe/ /opt/afe/
COPY truncate-repo.sh /opt/afe/bin/
RUN chmod 0644 /etc/claude-code/managed-settings.json && chmod -R a-w /opt/afe \
 && /opt/py312/bin/python3 -c 'import json;json.load(open("/etc/claude-code/managed-settings.json"))' \
 && mkdir -p /var/lib/afe/agent && echo RUNNING > /var/lib/afe/status && chown agent /var/lib/afe/agent
ARG START_COMMIT
ARG DEFAULT_BRANCH
ARG ENV_PREFIX
# Build-time only; never set as ENV
ARG AFE_FIX_BLOBS
RUN /opt/afe/bin/truncate-repo.sh /testbed "$START_COMMIT" "$DEFAULT_BRANCH" \
 && chown -R agent:agent /testbed "$ENV_PREFIX"
ENV PATH=/usr/local/afe-bin:/opt/af/bin:$PATH
```

Dockerfile comments must sit on their own lines. The JSON check matters because Claude Code refuses to
start on a managed file it cannot parse. `ENV_PREFIX` is the item's environment (for SWE-bench images, the
conda `testbed` environment), so the unprivileged agent can install into it as the formula expects.

`images/trial/truncate-repo.sh` is the single recipe. It replaces the repository's `.git` with a
single-branch copy of the start commit, keeps the working tree (and any build outputs the item image made
at that commit, which editable installs depend on), and asserts that nothing else survives:

```sh
#!/bin/sh
set -eu
repo=$1 start=$2 branch=$3 tmp=$1.git.trunc
git -C "$repo" branch -f afe-start "$start"
git clone --bare --no-local --single-branch --no-tags --branch afe-start "file://$repo" "$tmp"
git -C "$tmp" branch -m afe-start "$branch"
git -C "$tmp" remote remove origin 2>/dev/null || true
git -C "$tmp" config core.bare false
git -C "$tmp" reflog expire --expire=now --all && git -C "$tmp" gc --prune=now --aggressive
rm -rf "$repo/.git" && mv "$tmp" "$repo/.git"
git -C "$repo" symbolic-ref HEAD "refs/heads/$branch"
git -C "$repo" reset -q --mixed "$start"
test -z "$(git -C "$repo" status --porcelain --untracked-files=no)"    # tracked files equal the start commit
# Assertions: only ancestors of start; no tags; no other refs; no reference-fix blobs
test -z "$(git -C "$repo" rev-list --all --not "$start")"
test -z "$(git -C "$repo" tag)"
test "$(git -C "$repo" for-each-ref --format='%(refname)' | wc -l)" -eq 1
for b in ${AFE_FIX_BLOBS:-}; do
  if git -C "$repo" cat-file -e "$b" 2>/dev/null; then echo "truncate: fix blob $b survived" >&2; exit 1; fi
done
```

`images/trial/managed-settings.json` (the step-3 probes confirm each key):

```json
{
  "cleanupPeriodDays": 3650,
  "autoContinueAtUsageLimit": false,
  "permissions": { "deny": ["WebSearch", "WebFetch", "mcp__*", "AskUserQuestion"] },
  "statusLine": { "type": "command", "command": "/opt/afe/bin/statusline-tee" },
  "env": {
    "CLAUDE_CODE_DISABLE_FAST_MODE": "1",
    "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1",
    "CLAUDE_CODE_DISABLE_WEB_FETCH": "1",
    "CLAUDE_CODE_SUBPROCESS_ENV_SCRUB": "1",
    "DISABLE_AUTOUPDATER": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

`statusline-tee` appends the `rate_limits` block of its input to `/var/lib/afe/agent/ratelimits.jsonl`, then
execs af's own statusline command with the same input, so af's occupancy tracking still works.

`images/trial/gh` replaces the real `gh`:

```sh
#!/bin/sh
log=/var/lib/afe/agent/gh.log
printf '%s\t%s\n' "$(date -u +%FT%TZ)" "$*" >> "$log"
if [ "$1 $2" = "pr create" ]; then
  shift 2; printf '%s\n' "$*" > /var/lib/afe/agent/pr-create.args
  echo "https://afe.invalid/pr/1"; exit 0
fi
echo "gh: disabled in evaluation trials" >&2; exit 1
```

The trial container runs on a `docker network create --internal afe-net`. Its only route out is the
`afe-egress` proxy, which allows the frozen host list and logs every CONNECT. It gets no Docker socket, no
GitHub credential, no `pro-data/`, no raw store and no evals checkout. The subscription token is minted
once with `claude setup-token`, kept in a 0600 host file outside the repository, and passed as
`CLAUDE_CODE_OAUTH_TOKEN` with `docker run --env-file`. A token login also means claude.ai connectors are
not fetched.

**Step 5. Set up each trial and launch it through one of two launchers** (P; #1, #3, #4, #8, #20).

`afe/world.py`, run as `agent` inside a new trial container:

```python
def build_world(item: Item, profile: str, attempt_id: str) -> World:
    home = fresh_dir("/home/agent")                      # new HOME and CLAUDE_CONFIG_DIR every trial
    env = {"HOME": home, "CLAUDE_CONFIG_DIR": f"{home}/.claude"}
    for key in ("ANTHROPIC_API_KEY", "ANTHROPIC_AUTH_TOKEN", "GH_TOKEN", "GITHUB_TOKEN", "GH_REPO"):
        if key in os.environ:
            raise SystemExit(f"afe: {key} must not reach a trial")   # not assert: -O strips asserts
    bare = git_init_bare("/srv/remote.git")
    git_push(item.repo, bare, f"{item.start_commit}:refs/heads/{item.default_branch}")
    git("-C", item.repo, "remote", "add", "origin", bare)   # the only remote
    write_claude_md(item)        # pinned TEST_CMD, named pre-existing failures; never names held-back tests
    run("af", "install", "--init", cwd=item.repo, env=env)
    copy("/opt/afe/eval/config/models.json", f"{item.repo}/.agentfactory/models.json")
    copy("/opt/afe/eval/config/startup.json", f"{item.repo}/.agentfactory/startup.json")
    run("af", "up", cwd=item.repo, env=env)              # applies telemetry on, tokenomics/improvement/fidelity off
    run("af", "formula", "agent-gen", "fable-implement", cwd=item.repo, env=env)
    preflight(item, profile, env)                        # raises -> trial never starts
    return World(item, profile, attempt_id, env)
```

`preflight` fails the trial before launch unless all of these hold: `af --version` equals the pin;
`af config models show --agent fable-implement` resolves to the requested profile; the memory vault is
empty; `.agentfactory/.telemetry-gate` is `on`; no `~/.claude/projects` directory exists; `git rev-list
--all` equals the ancestors of the start commit; and `curl -sS https://github.com` fails.

`eval/config/startup.json` sets `"telemetry": "on"`, `"tokenomics": {"enabled": "off"}`,
`"improvement": "off"`, `"fidelity": "off"`, quality gate off, and `"watchdog_agents": []`, so pane nudges
are inert. `recovery` and `step_context` keep fixed values, which are recorded as covariates. Fidelity is
off for every row, so formula rows and the bare row get the same treatment and no grader tokens are mixed
into trial tokens (#4).

`eval/config/models.json` uses af's own `models.json` schema, as in the pinned seed. Every profile sets
its model and effort, the same context-window keys, and these environment keys:

```json
{ "CLAUDE_CODE_DISABLE_FAST_MODE": "1",
  "CLAUDE_CODE_SUBAGENT_MODEL": "claude-opus-5-5",
  "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1" }
```

`CLAUDE_CODE_SUBAGENT_MODEL` names the profile's own main model. `af sling --model` exports a profile's
environment verbatim on the launch line (#3).

`afe/launch.py` gives both treatments one interface (`launch(world) -> Handle`):

```python
FORMULA = ["af", "sling", "--agent", "fable-implement", "{task}", "--model", "{profile}",
           "--var", "default_branch={branch}", "--input-digest", "{attempt_id}"]
BARE    = ["claude", "-p", "--output-format", "stream-json", "--verbose",
           "--dangerously-skip-permissions", "--model", "{model}"]   # never --bare
```

The task text is the item's issue text with every GitHub URL, issue number and instance id removed. The
bare launcher exports the same profile environment, including `CLAUDE_CODE_EFFORT_LEVEL`, runs from a copy
of the repository that has no af hooks, and stores the wrapper prompt's sha256 in place of a formula
digest. Both treatments collect the result with one function, `afe.grade.c1.prediction_diff`, which diffs
the working tree against the start commit and leaves out af paths and the `CLAUDE.md` that world setup
writes.

**Step 6. Watch the trial from outside the agent's reach, and stop cleanly** (P; #7, #17, #18, #2).

`afe/monitor.py` runs as root in the trial container. It tails every `*.jsonl` under the trial's
`projects/` directory, the af steps log and `ratelimits.jsonl`. It writes one status to the root-owned
`/var/lib/afe/status`, and the first terminal status wins. Only `/var/lib/afe/agent/` is writable by the
agent. Everything the monitor reads it also appends to a root-owned mirror, so copy-out can compare the
final files with the mirror and mark any difference `INVALID-TAMPER`. The egress log lives in the egress
container, out of the agent's reach.

```python
TERMINAL = ("DONE", "USAGE_LIMIT", "AUTH", "API_ERROR", "STALL", "CAP", "KILL")

def classify(rec) -> str | None:
    if rec.kind == "assistant" and rec.api_error == "usage_limit_reached":
        return f"USAGE_LIMIT:{rec.rate_limit_type}"
    if rec.kind == "assistant" and rec.is_api_error and rec.status in (401, 403):
        return "AUTH"
    if rec.kind == "assistant" and rec.is_api_error:
        return "API_ERROR"
    if rec.kind == "step" and rec.event == "instance_end":
        return "DONE"
    return None
# plus timers: STALL when nothing is written for stall_secs while a request is in flight,
# CAP when busy time exceeds the item's cap, KILL at the wall-clock kill bound
```

On `DONE`, the monitor waits until every Claude process in the container has exited, so that late writes
and hand-off sessions are included. Only then does it mark the trial ready for copy-out. On any other
terminal status, it tears the tmux sessions down at once. That happens before af's 300-second nudge or
7,200-second backstop could act on a usage-limit wait.

`bin/afe` (POSIX `sh`) drives the cycle:

```sh
trap 'afe_teardown; exit 130' INT TERM
afe_teardown() { ids=$(docker ps -q --filter label=afe.trial); [ -z "$ids" ] || docker rm -f $ids >/dev/null; }
afe_teardown                                                   # leftovers from a killed run
while next=$(afe_tools ledger next "$cycle"); [ -n "$next" ]; do
  cid=$(docker run -d --label afe.trial --network afe-net --env-file "$AFE_TOKEN_FILE" \
        "afe-trial-$(afe_tools items env "$next")" /opt/afe/bin/run-trial "$next")
  until s=$(docker exec "$cid" cat /var/lib/afe/status 2>/dev/null || echo KILL); afe_terminal "$s"; do sleep 30; done
  docker cp "$cid:/var/lib/afe/out" "$AFE_RAW/$next.d"         # allow-listed outputs only
  docker rm -f "$cid" >/dev/null
  afe_tools ledger close "$next" "$s"
  case $s in
    USAGE_LIMIT:five_hour*) afe_tools budget wait-reset ;;              # sleeps until resets_at
    USAGE_LIMIT:*|AUTH)     afe_tools budget report; exit 0 ;;          # weekly, model-specific, sign-in
  esac
done
```

The image ships `/var/lib/afe/status` containing `RUNNING`, so a failed `docker exec` can only mean the
container has stopped. The Tier 1 host tests run the script under `dash` and under the macOS system `sh`,
so a GNU-only or bash-only construct fails CI.

`/var/lib/afe/out` holds only the allow-list: transcripts in their native layout (compressed), the
monitor's mirror, the steps log, `af telemetry report --json` output, the recovery log lines for the
trial, `.runtime/last_error`, `gh.log`, the diff and the formula text. The host also copies the trial's
lines of the egress log out of `afe-egress`. It never holds `.credentials.json`, `secrets/` or `~/.claude` as a whole.
Copied transcripts are never restored under a live `projects/` tree. Readers unpack them into scratch
directories.

**Step 7. Keep a resumable ledger in which "finished" means graded and valid** (P; #16, #17, #18).

`afe/ledger.py`:

```python
def trial_id(cycle, agent, item, profile, repeat) -> str:
    return sha256(f"{cycle}|{agent}|{item}|{profile}|{repeat}".encode()).hexdigest()[:16]

STATES = {"planned", "started", "interrupted", "void", "graded-invalid", "finished"}  # finished = graded & valid

def next_trial(cycle) -> str | None:
    for t in cycle.schedule():                 # deterministic order from the frozen plan (step 12)
        tried = attempts(t)
        if any(a.state == "finished" for a in tried):
            continue                           # never run a finished trial again (2.3)
        if len(tried) >= cycle.plan.max_attempts:
            mark_unresolved(t)                 # reported per row; counts toward the void share
            continue
        return t.id
    return None
```

Each attempt is one JSON file, written to a temporary name and renamed into
`<raw>/ledger/<trial>/<attempt>.json`, and never rewritten. The attempt id is
`<trial_id>-<n>`, and the launcher passes it to `af sling --input-digest`. On resume, `ledger` re-checks
the hold-constant set against the cycle record: image digests, the `af`, Claude Code and swebench pins, the
`models.json` and `startup.json` digests, the formula digest and the plan digest. If any of them differs,
it refuses to continue the cycle, because threat 17 requires those to stay constant.

**Step 8. Decide each trial's validity mechanically before it is graded** (P; #2, #3, #9, #18).

`afe/transcripts.py` parses only `CLAUDE_CODE_VERSION`. An unknown version, or a missing field that the
fixtures say must be there, raises `UnknownShape`, and the trial is marked `VOID-UNCLASSIFIED`.

`afe/validate.py` applies its checks in a fixed order. The first one that fires sets the verdict:

```python
CHECKS = [
    ("VOID-INCOMPLETE",   lambda t: missing_sessions(t)),            # a session id in the steps log has no transcript
    ("VOID-INFRA",        lambda t: t.monitor_status in ("API_ERROR", "STALL", "KILL")),
    ("STOP-CYCLE",        lambda t: t.monitor_status.startswith(("USAGE_LIMIT", "AUTH"))),
    ("INVALID-PROFILE",   lambda t: any(r.model != t.profile.model or r.effort != t.profile.effort
                                        or r.speed == "fast" for r in t.requests)),
    ("INVALID-HINDSIGHT", lambda t: t.used_tools & {"WebSearch", "WebFetch"} or t.mcp_calls
                                    or t.gh_log_non_pr or t.egress_non_allowlisted),
    ("INVALID-CREDENTIAL",lambda t: credential_patterns_in(t.outputs)),
    ("VOID-RETRY-TIME",   lambda t: t.busy > t.cap and t.busy - t.retry_time <= t.cap),
    ("INVALID-TAMPER",    lambda t: t.mirror_mismatch),
]
```

A trial that reaches none of these checks is graded. A `CAP` status with no retry explanation is graded
as a failure (3.1), with its time over cap recorded. An infrastructure verdict never becomes a failure or
a slow result. `STOP-CYCLE` keeps the attempt as
`interrupted:<type>`. A seven-day limit or an auth error stops the cycle. A five-hour limit pauses until
`resets_at`. The share of voided trials per row is reported. If it exceeds the plan's pre-registered
threshold, the row is not judged.

**Step 9. Derive every section-5 field from the stored record** (P, CF-3; #5, #17).

`afe/measure.py` implements each definition from `docs/definitions.md`. Busy time is the union of request
intervals, from request start to last streamed token, across the main session and every sub-agent session.
Main-session busy time and agent-minutes are reported beside it:

```python
def busy_time(requests) -> float:
    if not requests:
        return 0.0
    spans = sorted((r.started_at, r.ended_at) for r in requests)
    total, cur_s, cur_e = 0.0, *spans[0]
    for s, e in spans[1:]:
        if s > cur_e:
            total += cur_e - cur_s; cur_s, cur_e = s, e
        else:
            cur_e = max(cur_e, e)
    return total + (cur_e - cur_s)
```

Requests are counted by unique `requestId`. Thinking tokens and sub-agent tokens come from the transcript
usage fields, as named in the fixtures. Cost is computed from `eval/config/prices.json`, which is keyed by
API model id and holds five rates per model. An unpriced model gives `null`, never zero. The per-step
breakdown uses the steps log, and the per-sub-agent and per-child breakdowns use the transcripts. The bare
row gets the same transcript-derived fields, and the formula-only fields are `null`.

`afe/budget.py` derives H, the eval agent-hours available per week, from the `rate_limits` snapshots taken
across trials. Before a cycle it prints the 10.2 projection (trials, agent-hours, weeks at H). It enforces
the operator's reserve: no new trial starts when `seven_day.used_percentage` is at or above the reserve.

**Step 10. Grade with mechanical procedures** (CF-1, CF-2; #10, #13).

`afe/grade/c1.py`:
- Builds the prediction with `git diff <start>` on the working tree. Paths in the item's test patch are left
  out, and the agent's own test changes are kept separately for C2.
- Grades it with `swebench.harness.run_evaluation`, using a unique `run_id=<attempt_id>` so cached results
  never mix.
- Writes partial credit as the passing share of F2P and P2P tests. When the tests did not run, partial
  credit is 0, with the cause recorded.

Admission (3.3) runs, for each item:
- the negative check, using the internal `run_instances(..., skip_patch=True)`: the start state must fail;
- the positive check, with `--gold`: the reference fix must pass;
- the identifier check: a held-back test that names an identifier the reference fix introduces is listed,
  and the item is rejected unless the identifier also appears in the task text.

`afe/grade/c2.py` turns C2 into a procedure:
- fixed diff parameters (`-U0 --no-renames`);
- non-code hunks classified and dropped;
- an AST map of the tests the agent added or edited;
- a green control run twice (if it is not green, C2 = `n/a`);
- one mutation per code hunk, then a per-language kill classifier that returns `KILLED`, `NOT-KILLED`,
  `NON-COMPILING` or `HARNESS-ERROR`. A non-compiling mutant never counts as pinned;
- a per-item pass rule fixed in the plan before any run, a C2 time cap, and its own runner in the item
  environment.

`afe/grade/c3.py` reports scope on matching code, test and docs partitions of the agent's diff and the
reference patch. The synthetic fixtures under `tests/fixtures/c2/` give the expected classifier output for
compile errors, vacuous tests, build-tagged tests and renames.

**Step 11. Admit items by environment, date and suite time, and derive the cap per (agent, item)**
(CF-3; #11, #12, #9).

`eval/items/fable-implement/<item>.toml` is a reference only:

```toml
source = "SWE-bench-Live/MultiLang"
revision = "<dataset revision>"
instance_id = "<id>"            # never shown to the agent
env_image = "<repo>@sha256:<digest>"
start_commit = "<sha>"
default_branch = "main"
env_prefix = "<path of the item's environment>"
test_cmd = "<pinned command>"
pre_existing_failures = []
suite_seconds = 0               # S, measured at admission
issue_created_at = "2026-07-..."
fix_merged_at = "2026-07-..."
first_public_at = "2026-07-..."
license = "<SPDX>"
role = "screen"                 # or "sealed"
kind = "quality"                # or "speed"
held_out_repo = false
```

`afe items admit <item>` builds `afe-trial-<env>`. It runs `test_cmd` twice at the start commit inside that
image, as `agent`, and records completion, the pass/fail set and S. It applies the date rule from decision
row "item date", and the licence rule (copyleft items are referenced, never copied). It runs the 3.3 checks
from step 10. It also lists any later commits that the environment image can check out: MultiLang images
build one commit per repository, so this is a hindsight check. The cap is then:

```
cap(agent, item) = fixed_floor(agent) + N_full(agent) × S(item) × margin
```

`N_full` is 3 for `fable-implement`, from the formula text. `margin` and `fixed_floor` are plan parameters.
Speed items must have S under the plan's limit, so that the token-driven saving is not diluted (#15).
Sealed items are admitted by these checks only and never run during selection. Supply that falls short of
the corrected target (step 12) stops the cycle with a report, not a smaller sample.

**Step 12. Pre-register the plan and implement the decision rule** (CF-1; #14, #15, #16, #20).

`eval/plan/fable-implement.toml` holds:
- rows, with a speed prediction per row: `medium` ~10% or 23–26%, Sonnet ~11–14%, `haiku-5-5-low` ~45%
  (#15);
- repeat counts, the interleaving block size, the randomisation seed and the maximum span;
- the separate quality and speed sizing targets;
- the rule parameters and α;
- the void-share threshold, the cap parameters and the pilot budget.

`afe decide` refuses to judge if the plan's sha256 differs from the one in the cycle record:

```python
def judge(cycle, plan):
    if sha256_file(plan.path) != cycle.plan_sha256:
        raise SystemExit("afe: plan changed after the first trial; judgement refused")
    q = exact_mcnemar_noninferiority(cycle.pairs("quality"), margin=plan.quality_margin, alpha=plan.alpha)
    s = lower_conf_bound_saving(cycle.pairs("speed"), conf=1 - plan.alpha, test="t")   # t, not z
    outcome = (1 if q.held and s.lcb >= 0.25 else
               4 if q.held else 2)                                    # 4 = held, saving < 25%
    formula_vs_model = compare_rows(cycle, "opus-5-5-high", "bare-opus-5-5-high")   # independent output
    return Decision(outcome, formula_vs_model, q, s)
```

The sizing replaces E's figures:
- Quality uses exact McNemar at a feasible ψ (16–18 items at ψ = 0.35; 22–27 inside the band).
- Speed uses t, with σ_d measured on runs that were not used to choose items.
- Quality and speed items are sized separately. That gives 32–54 distinct items including the sealed set,
  and every count includes the bare row.

Before any trial, `afe decide --simulate` prints the rule's operating characteristics (false-reject and
true-pass rates) and stores them in the cycle record. The `opus-5-5-low` row is added only when outcome 4
is returned for `medium`.

**Step 13. Run the unmodified `/perfeval-agent` against a stored cycle** (P; #6).

`afe/perfeval_adapter.py` (`bin/afe perfeval --cycle <id>`):
1. Builds a tuning-only view: the screen items' trials only, with held-out and sealed items physically
   absent. It does not rely on `--instances`.
2. Starts a fresh `afe-trial-base` container with no network except the model-API egress and no evals
   checkout. It reconstructs a factory root from the stored steps logs, using the formula text from the
   lineage store. It unpacks the transcripts read-only into a scratch directory.
3. Runs the skill headless:
   `claude -p "/perfeval-agent fable-implement --transcripts /scratch/t" --dangerously-skip-permissions`
   with a clean config directory. Only when the stored-cycle Verdict names `CONTROLLER=formula` does a
   scripted second turn consent, with the text "apply only the VERDICT's lever". The skill then applies
   that lever to a scratch copy of the formula, never to an installed one.
4. Hands the edited copy to the step-14 gate. Config levers are not taken from the Verdict; they come
   from the plan's step-down rows.

The skill stays AGPL-3.0 and unmodified, and the adapter only calls it. A stored mode for `/perfeval-agent`
is proposed upstream as an issue, under decision row "c".

**Step 14. Enforce candidate rejection and held-out isolation in code** (P, CF-1; #21). Increment 3.

`afe/loop/gate73.py` rejects a candidate formula when any of these changes against its parent:
- the step id set or the `needs` graph;
- the gate set or any gate body;
- the set of artifact paths, after normalising aliases.

It also applies the pre-registered operational definition of "check": every verification code block in the
parent is multiset-contained in the candidate, every verification-modal sentence and its integers survive,
and the directive count does not fall. Transformations that `/perfeval-agent` is allowed to make (move,
pipeline, shard) pass only when they are on an operator-confirmed allow-list in the decision record.

`afe/loop/lineage.py` stores formulas content-addressed and appends one record per candidate: formula
sha, parent, identity-file sha, Verdict digest, lever, status, reason, cycle and item-set version. After
install, a digest check compares the installed formula with its lineage sha. It also enforces the 8.6 cap
(one formula change per cycle), the 8.2 held-out requirement and the 8.7 periodic baseline re-run. Trial
keys include the cycle, so a re-run is never treated as already finished. Held-out trials run in their own
factory container, whose results volume the improvement container never mounts.

**Step 15. Show the results and document usage** (#2).

`afe/dashboard.py` writes one `dashboard.html` with embedded data and inline SVG. It uses no CDN, no
`fetch()` and no server, so it opens from disk. `README.md` states the one prerequisite (Docker or
Podman), explains `bin/afe` usage, and gives the privacy and raw-store rules.

### Enforcement Level

| Step | Level | Notes |
|---|---|---|
| 1. Decision record and definitions | Runtime guard | `assert_preregistered` blocks `cycle run` while any row is unconfirmed or any definition names a missing function. The operator's answers themselves are Instruction-level |
| 2. Privacy gates | Interlock for `main`; Runtime guard elsewhere | The ruleset makes a merge to `main` without a passing scan impossible, and `preflight` checks the ruleset. A push to another branch is caught by CI only after it is public, and the pre-push hook can be bypassed. "Never summarised" is Instruction (see below) |
| 3. Pins and instrument checks | Interlock | The image build fails unless the commit, clean tree and version string match. The parser refuses an unpinned Claude Code version |
| 4. Trial world | Interlock | No `sudo`, an internal network, no GitHub credential or mounts, a build-time truncation assertion, root-owned managed settings |
| 4. Web and connector deny rules | Runtime guard | Claude Code enforces the deny rules, and step 8 voids any trial whose transcript shows such a call |
| 5. World setup and launchers | Runtime guard | `preflight` raises before launch. One diff function serves both treatments |
| 6. Monitor and teardown | Runtime guard | A root-owned process outside the agent's permissions sets terminal status and tears the trial down |
| 7. Ledger | Interlock | `next_trial` cannot return a trial that has a finished attempt. Records are atomic and append-only. A change in the hold-constant set refuses the resume |
| 8. Validity | Runtime guard | The fixed check order; an unknown shape is VOID, never FAIL |
| 9. Measurement and budget | Interlock (derivation); Runtime guard (reserve) | One function per definition, tied to `docs/definitions.md` by a test. The reserve check blocks the next trial |
| 10. Grading | Interlock | The prediction, `run_id` and admission checks are code. The C2 pass rule is fixed in the plan |
| 11. Item admission | Runtime guard | `items admit` rejects items that fail the date, licence, 3.3, suite or hindsight checks. A shortfall stops the cycle |
| 12. Plan and decision | Interlock | `judge` refuses when the plan digest has changed. Operating characteristics are stored before trial 1 |
| 13. perfeval adapter | Interlock (isolation); Runtime guard (consent) | Held-out data is physically absent. Consent is scripted only for `CONTROLLER=formula`, and edits land on a scratch copy |
| 14. Loop gate and lineage | Runtime guard | A candidate is not installed unless `gate73` passes. Content checks for "narrows" are a proxy whose limits come from the operator-confirmed allow-list |
| 15. Dashboard and README | Advisory | Display and documentation only |

**If primary fix is Instruction or Advisory:** it is not. The primary fix, the trial boundary (steps 3–8),
is made of Interlocks and Runtime guards, so none of the delegated guarantees depends on an agent reading
text. Three residues stay at Instruction level. For each, this is what code-level enforcement looks like:
- **The operator's answers in the decision record (step 1).** The guard forces an answer but cannot check
  that it is right. `afe decide --simulate` at least shows the consequence of each answer in numbers before
  any trial runs.
- **"Never summarised" (seed rule 4).** No string check can detect a summary. The interlock is structural:
  private-item content enters only containers that have no push credential and no route to GitHub. Only
  `afe-tools` writes tracked outputs, and it emits schema-validated aggregates, with no free-text fields,
  computed over at least the plan's minimum number of items.
- **The agent following `CLAUDE.md`'s test command (step 5).** Validity does not depend on it, because
  grading and admission run the pinned commands themselves. The agent's choice is recorded as a covariate.

### Verification Steps

1. `sh bin/afe selftest` on a Linux host and a macOS host with only Docker or Podman installed. Expected:
   Tier 1 passes under `dash` and `/bin/sh`, and the skipped count equals `tests/PRO_DATA_TESTS` with
   `AFE_PRO_DATA_DIR` unset.
2. `sh bin/afe test`. Expected: Tier 2 unit tests pass in `afe-tools`, including the parser fixtures, the
   validator order, `busy_time`, the ledger state machine and the C2 classifier fixtures.
3. Copy `pins.env` to a scratch file, set `AF_COMMIT` to forty zeros in the copy, and run
   `AFE_PINS=<copy> sh bin/afe build`. Expected: the build fails at the pin assertion. Then `sh bin/afe build` with the real pins succeeds, and `af --version` in the image
   prints `af version v0.5.0`.
4. `sh bin/afe instrument`. Expected, each as a separate pass line:
   - gold resolves and the empty patch fails;
   - the aged synthetic session file survives;
   - a 429 `usage_limit_reached` gives status `USAGE_LIMIT:*` and the container is removed within one poll
     interval;
   - `Explore` reports the main model;
   - no request has fast speed;
   - `WebSearch`, `WebFetch` and `mcp__*` are denied;
   - `curl https://github.com` fails;
   - `gh issue view 1` exits 1 and is logged;
   - `git rev-list --all` contains only ancestors of the start commit.
5. `sh bin/afe items check fable-implement`. Expected: every item passes 3.3 (negative and positive), and
   every item traces to its source dataset, revision and instance id, or to an opaque private id.
6. `sh bin/afe cycle run --increment 1` with nobody present. Expected: the cycle record completes, every
   trial has a terminal ledger state, and `afe budget report` prints the projection and the totals.
7. Start a cycle, send `kill -TERM` to `bin/afe` mid-trial, then run `sh bin/afe cycle run` again. Expected:
   no `afe-trial-*` container remains after the signal, `afe ledger audit` reports no trial with two
   finished attempts, and the interrupted trial gets a new attempt.
8. `sh bin/afe perfeval --cycle <id>`. Expected: a Verdict file written from the stored cycle alone, in a
   container where `ls` of the held-out paths fails.
9. `sh bin/afe privacy scan --range origin/main..HEAD`. Expected: pass. Then run it again with the fixture
   `tests/fixtures/privacy/planted` added. Expected: fail, naming the marker class but not the value.
10. `git ls-files | grep -E '^(pro-data|raw)/'`. Expected: no output.

### Code Convention Issues

- The repository has no code yet, so the steps above set its conventions:
  - the host side is POSIX `sh`, bash-3.2-safe, tested under `dash` and the macOS `/bin/sh`;
  - the container side is Python 3.12, standard library only, tested with `unittest`;
  - the one package is `afe/`, and the one host entry point is `bin/afe`.
- agentfactory (upstream, AGPL-3.0, not modified here; to report as issues):
  - `quickstart.sh` and `agent-gen-all.sh` call `af version`, which is not a command (#1);
  - the docs describe `CLAUDE_CODE_SUBAGENT_MODEL` with its pre-2.1.251 meaning (#3);
  - `docs/formulas.md:110` labels plain dispatch "no formula" (#20);
  - the CHANGELOG says per-agent fidelity off works, but it is a no-op (#4);
  - af installs no `pre-push` delegate in its githooks directory (#19).
- IMPLREADME cites the default-branch push at formula line 318. It is at line 315 (#8).
- The existing `.gitignore` pattern `pro-data/` does not match a symlink named `pro-data`. Step 2 replaces
  it with `/pro-data` (#19).

### Requirements Coverage

This table maps IMPLREADME's "Delivery in increments" criteria to the steps that meet them and the
verification steps that show it.

| Increment: done when | Steps | Shown by |
|---|---|---|
| 1: a fresh checkout runs one cycle with nobody present | 1–9, 11 | Verification 1, 3, 4, 6 |
| 1: a cycle stopped part-way resumes without repeating a trial | 6, 7 | Verification 7 |
| 1: every item is well-formed (3.3–3.5) and traced to its source case | 10, 11 | Verification 5 |
| 1: `/perfeval-agent` produces a Verdict from the stored results alone | 13 | Verification 8 |
| 2: one cycle scores the baseline and at least two other configurations, and the leaderboard shows them | 5 (profiles), 10 (C2, C3), 12, 15 | `afe decide` output and `dashboard.html` for an Increment 2 cycle |
| 3: two consecutive unattended cycles, where the first produces a candidate and the second promotes or rejects it by 7.4 and records why | 13, 14 | The lineage record shows the candidate, the 7.4 result and the reason |
| 4: each added agent kind has an item set that meets 3.3–3.5 and appears on the leaderboard | Not covered | See below |

**Increment 4 is outside this solution.** The structure carries over: items, caps and admission are
keyed by (agent, item) (step 11), and full-size validation is defined in step 14. But no concern
investigated mechanical graders for reviewing, root-cause or design agents, and IMPLREADME scopes the
first increment to `fable-implement`. Before Increment 4, those graders need their own analysis.
