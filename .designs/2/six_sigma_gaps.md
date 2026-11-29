# Six-Sigma Gap Analysis

**Date**: 2026-11-29
**Source**: /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/.designs/2/source.md

## Gap Discovery Method
Independent analysis of escape paths, test type mismatches, sibling vulnerabilities,
version/config drift risks, and unstated assumptions.

Inputs read: `source.md`, `verification.md`, `codebase-snapshot.md`; the installed
`fable-implement` formula and `/perfeval-agent` skill; the public agentfactory clone; this
worktree's tracked files. Nothing under `pro-data/` was opened.

Path shorthand: `$A` = `/home/dev/projects/agentfactory` · `$S` =
`/home/dev/af/agentfactory-evals/.agentfactory/store/formulas` · `$SK` =
`/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent`. Line numbers are those of the real
files, read on 2026-11-29 at `af` v0.5.0-1-g54e6f11. "Snapshot" means `codebase-snapshot.md`.
`[UNVERIFIED]` marks a claim recalled and not checked in this session.

**Decision History check.** This repository has no ADRs and no prior design (snapshot, Decision
History), so no gap below is closed by an earlier decision here. Four are partly closed by
agentfactory's existing architecture and say so in their text: Claude Code auto-update (gap 13),
a formula edited mid-run (gap 34), a context-window shortfall at launch (gap 6), and the
hold-constant checks of `af telemetry compare` (gap 13).

## Gaps Identified

### A. Is a trial what its record says it is?

### Gap 1: Hindsight through the open network
**Category**: escape path
**Current state**: C-T-16 names four leak channels (later refs, earlier replay output, live `gh`
queries, earlier telemetry) and verification.md gives one control per channel. General egress is
not among them. The autonomous settings af installs deny one tool
(`$A/internal/claude/config/settings-autonomous.json:3-5`) and hold no web-tool, network or
sandbox rule (`grep -ciE 'webfetch|websearch|network|sandbox'` on that file is 0). Its Bash hook
checks path containment, so `curl`, `pip` and `go get` are open; what its permission-request hook
(`af plugin guard-event permission`) decides for WebFetch and WebSearch was not traced
`[UNVERIFIED]`. Every public item's merged fix, its pull request and the released
package containing the fix are one request away, and a `gh` credential scoped to the throwaway
repository does not stop unauthenticated reads of the upstream repository.
**Ideal state**: A trial container can reach the model endpoint and the throwaway remote and
nothing else. Dependencies are baked into the item's image. A preflight probe run inside the trial
container, before every launch, tries to fetch the item's upstream fix URL and its package index
and must fail; the trial record stores the probe result.
**Feasibility**: Partially feasible
**Feasibility rationale**: An egress allowlist by host name is ordinary container networking. It
cannot separate the throwaway repository from the upstream one, because both are served from the
same GitHub host names; path-level filtering needs a TLS-intercepting proxy with a CA installed in
the container, which is buildable but is one more component whose failure mode is "open".
What no network control reaches is the model's own memory of a public fix (C-WE-E2
"Contamination" already accepts this). Denying WebFetch and WebSearch in settings would change
the agent under test, so the control belongs at the network, not in the agent's settings.

### Gap 2: State that survives between trials, beyond the four named channels
**Category**: sibling vulnerability
**Current state**: The source controls the memory vault (C-T-1), learned telemetry (C-T-2) and
the four channels of C-T-16 one by one. The same bug class has more members in one container.
Verified: the vault survives every reset verb, `af sling --agent <name> --reset` included
(`$A/USING_MEMORY.md:34-35`). Candidates, each to be checked against the pinned build: agent
mail delivered at session start; closed beads holding earlier
task text; every earlier transcript under `~/.claude/projects` (readable by the next agent);
shell history; build and package caches; `.pytest_cache`-style test caches in a reused checkout.
An enumerated clear-list is correct only until agentfactory or Claude Code adds a state location.
**Ideal state**: Isolation by construction: each trial starts from an immutable image (factory
installed, item repository at its starting commit, dependency caches warm) and a fresh home
volume, and both are discarded after copy-out. The per-trial "vault is empty" check becomes an
assertion that cannot fail instead of a cleanup that can be incomplete. `AF_MEMORY_HOST_DIR`
(`$A/quickdocker.sh:31-37`) is never set.
**Feasibility**: Feasible
**Feasibility rationale**: Nothing here needs a later step's output. ADR-019 (no container
recreation) binds changes to `af`, not a harness that creates its own containers. The cost is
start-up time per trial, which is outside busy time, and image storage per item. Warm caches must
be in the image, or cold-cache download time becomes run-to-run noise.

### Gap 3: The throwaway remote can still touch a real repository
**Category**: escape path
**Current state**: verification.md asks for "a throwaway GitHub repository per trial or per item"
and "a credential scoped to it". Three paths around that: (a) if the throwaway is created as a
GitHub fork, `gh pr create` offers the parent as the base repository `[UNVERIFIED]`, which would
open a pull request on the real upstream (AC-1.3); (b) issue text, commit messages or a pull
request body that mention `owner/repo#N` create a cross-reference event on the real issue when
the mentioning repository is public `[UNVERIFIED]`; (c) the bootstrap af documents asks for a
classic token "with repo and read:org scopes" (`$A/quickdocker.sh:16-18`, `:471-478`, `:625`),
which can write to every repository the account can, and the acting identity is admin on both
real repositories (snapshot fact 5).
**Ideal state**: Throwaway repositories are created empty and private, never as forks, in an
owner that has no rights on any real repository; history is pushed as a single starting commit;
issue text is rewritten so upstream references do not auto-link. The trial credential is a
fine-grained token or an app installation token limited to the throwaway repositories. A
preflight asserts, by a read-only permission query, that the trial credential has no push right
on `stempeck/agentfactory` or `stempeck/agentfactory-evals`, and that the throwaway repository's
visibility is private before any push; either failure stops the cycle.
**Feasibility**: Feasible
**Feasibility rationale**: All of it is configuration plus two preflight queries. It requires an
operator action that cannot be automated from a fresh checkout: creating the owner and minting
the token. The `[UNVERIFIED]` GitHub behaviours must be confirmed on a disposable pair of
repositories before the first trial; if (a) and (b) turn out not to occur, the controls cost
nothing.

### Gap 4: The usage-limit stop has no machine-readable signal, and af reacts to it the wrong way
**Category**: failure mode gap
**Current state**: AC-2.3 and AC-10.3 need the limit detected. Snapshot fact 16: no exit code or
structured field is documented. Inside an af session the limit shows as a message in a tmux pane
that then stops changing. The watchdog's failure table holds HTTP 5xx, connection and LiteLLM
signatures and no subscription-limit message (`$A/internal/cmd/watchdog.go:250-267`;
`grep -rniE 'weekly limit|usage limit|hit your|session limit'` over `$A/internal`, `$A/hooks`,
`$A/cmd` returns no hit). A silent pane is what the watchdog nudges and respawns, so a limit is
answered with respawns, up to `recovery.max_attempts` (3 in the tracked `startup.json`). A missed
limit then looks like a stalled trial, runs to its cap, is graded failed, and the script starts
the next trial into the same wall.
**Ideal state**: Three independent detectors, any one of which stops the cycle normally:
(1) the pinned Claude Code version's limit strings searched in the trial's transcripts and pane
capture; (2) a one-request canary on the same credential before each trial and after any trial
that ends without `instance_end`; (3) a streak rule: two consecutive trials with no model output
in their final minutes stop the cycle and are marked invalid, not failed. The session limit and
the weekly limit are told apart, because one resets in hours and the other in days; whether the
script may wait out a session limit is an operator decision the source does not make ("it stops
by itself").
**Feasibility**: Partially feasible
**Feasibility rationale**: All three are buildable. (1) depends on strings that change with the
Claude Code version; pinning makes that a known-version fixture, not a guarantee. (2) spends a
request per trial and can itself be the request that meets the limit, which is the wanted
outcome. A limit reached mid-trial always costs that trial; C-T-6 already makes it invalid.
Residual: a limit message in a form none of the three recognises costs at most two trials.

### Gap 5: "Invalid and run again" can bias the result it protects
**Category**: unstated assumption
**Current state**: C-T-6 makes any trial "touched by" an infrastructure failure invalid and
re-run. The assumption is that invalidation is independent of the configuration and of the
outcome. It is not: the chance of meeting a network error, a limit or a respawn grows with run
length, so the longest runs (the struggling ones, and the slower profile's) are removed most
often and replaced by a fresh draw. That shortens the slow arm's measured time and raises its
measured pass rate. "Touched" is undefined: a request retried once and recovered is in the
transcript as an error. A stalled run also always exceeds its cap, so AC-3.1 ("over the cap is a
failure") and C-T-6 ("never counted as a failure or as slow") both claim it.
**Ideal state**: A written classification with precedence, as code: named blocking causes
(limit, authentication, endpoint unreachable beyond N minutes, respawn, container loss)
invalidate; recovered retries are counted on the record and do not invalidate; an over-cap trial
is a failure only when no blocking cause is present. Every invalid trial keeps its record. The
report shows, per configuration, the invalid count, the causes and the elapsed time at
invalidation, and a comparison whose arms differ in invalid rate beyond the noise floor is
flagged. Re-runs per item and configuration are capped.
**Feasibility**: Feasible
**Feasibility rationale**: It is a rule and four counters. The bias itself cannot be removed
while invalid trials are replaced, only made visible; the alternative (keeping
infrastructure-hit trials as data) is forbidden by C-T-6. The threshold N and the re-run cap are
operator choices.

### Gap 6: The profile that ran is not observable where the source says it is
**Category**: observability gap
**Current state**: C-T-2 requires the thinking level "actually used" from the request records.
(a) af's step records echo the launch environment: `effort_level` on `session_start` and
`step_end` is `os.Getenv` of the profile key (`$A/internal/cmd/prime.go:558-564`, `:125`;
`$A/internal/cmd/done.go:236`). (b) A real transcript captured from Claude Code 2.1.221 has no
effort key in its per-request usage object (key set of all 30 assistant records in
`$A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl`). The host reports
the level in force only at session scope, in the statusline payload
(`$A/internal/statusline/payload.go:35-36`). (c) Sub-agents: a per-call `model` argument outranks
`CLAUDE_CODE_SUBAGENT_MODEL` (snapshot 8b), so the main model can choose a sub-agent's model call
by call, and no tracked profile sets the variable (snapshot fact 11). With about 65% of output
from sub-agents (C-T-9), a row's label does not determine the model that produced most of its
tokens. (d) Turning tokenomics off does not stop session recycling: the cooperative handoff at a
step boundary is a recovery rung (`$A/USING_RECOVERY.md:381`; tracked `startup.json` has
`recovery.enabled: true`, `step_context.handoff_pct: 75`), and auto-compaction at the profile's
`CLAUDE_CODE_AUTO_COMPACT_WINDOW` is a further context event not in the threat list.
(e) Whether Claude Code substitutes another model when a model-specific limit is reached is
`[UNVERIFIED]`.
**Ideal state**: Per trial, measured and stored: the distribution of resolved model ids over
every request of the main session and of every sub-agent transcript; the session-scope effort
level as the host reported it; counts of sessions, handoffs, respawns and compactions. A trial
whose main-session requests are not all on the configured model is invalid. A comparison is
reported only when both arms' sub-agent model distributions match the row's definition. A
sub-agent-only row sets `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` (snapshot 8b). A launch refused by the
window gate (`$A/internal/cmd/sling.go:244-251`) is recorded as a refused configuration, never
overridden with `--accept-window`; this existing gate already covers the launch-time half of
C-T-8.
**Feasibility**: Partially feasible
**Feasibility rationale**: Model ids per request are in the transcripts, so (c) and (e) are fully
observable. Per-request thinking level is not in any public artifact found; only the session-scope
value is. If the host silently lowers the level for one request, nothing records it. The source's
Seed data table says the private per-request export supplies the "thinking level actually used";
how that was derived can only be in `pro-data/README.md` (not opened for this analysis), which the
design may cite and may not restate, so the public observable has to be chosen and tested
independently. Thinking tokens per
request give an indirect check: a level change shows as a shift in thinking share.

### Gap 7: Fast-mode and billing-path checks fail open
**Category**: observability gap
**Current state**: AC-4.2 invalidates a trial that "reports fast-mode requests". Snapshot fact 15
says the only evidence is the OpenTelemetry `speed` attribute with values `fast` or `normal`.
Found here: the transcript itself carries `speed` in each request's usage object, with the value
`standard` (same captured file as gap 6b, all 30 records), and the statusline payload carries a
`fast_mode` boolean (`$A/internal/statusline/testdata/payload/effort_2_1_281.json:38`). So there
are three sources with two vocabularies, and a check written as `speed == "fast"` passes on any
value it has never seen, on a missing field, and on a trial whose telemetry backend was down.
Separately, AC-10.1: the fidelity gate grades every turn through `claude -p`
(`$A/hooks/fidelity-gate.sh:287`), and in `-p` an API key "is always used when present" (snapshot
8b), so one stray key bills the API through the grader even while the main session stays on the
subscription.
**Ideal state**: Allowlist, not denylist: a trial is valid only when every request of every
session (main, sub-agent, grader) carries the one known normal value, and the count of requests
checked equals the count of requests in the transcripts. An unknown value or a count mismatch
makes the trial invalid with reason `speed-unverified`. `CLAUDE_CODE_DISABLE_FAST_MODE=1` and the
absence of `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` and `apiKeyHelper` are asserted from
inside the launched session's environment, not from the launcher's.
**Feasibility**: Feasible
**Feasibility rationale**: The field exists in a real transcript, so the check needs no telemetry
backend. The vocabulary must be re-captured for the pinned Claude Code version (the capture is
2.1.221; this machine runs 2.1.322) before the allowlist is written, because the transcript
format "changes between versions" (snapshot 8b).

### Gap 8: A stopped script leaves a running agent, and a crash leaves a half-written ledger
**Category**: failure mode gap
**Current state**: AC-2.3 lets the operator stop "at any time". `af sling` starts the agent in a
tmux session inside the container (snapshot fact 14), so killing the host script stops nothing:
the agent keeps spending, and the next `af sling` for that agent errors on the active formula
(snapshot section 4, `af sling --help`, "Formula succession"). verification.md's evidence is one
kill mid-trial. The states between "agent finished" and "record written" are not covered: after
`instance_end` and before transcript copy-out; after copy-out and before grading; after grading
and before the record lands; mid-append, which leaves a torn last line in a file AC-6.1 says is
never rewritten. AC-6.5 says tracked records survive the loss of the machine, which is true only
after a commit and a push that no requirement assigns to anyone.
**Ideal state**: A write-ahead intent per trial (id, item, configuration, container name) before
launch. On every start the script reconciles: any intent without a terminal record has its
container and session destroyed and is recorded `interrupted`, never resumed. One file per trial
record, created exclusively and renamed into place, so no append can tear and two branches never
conflict. A lock prevents two concurrent script runs. A signal handler tears down the trial
container on a catchable stop; reconciliation covers the uncatchable one. Tests inject a crash at
each named state. Whether the script commits records, and whether it pushes, is stated as a
decision; an unattended push of a public repository's default branch (unprotected, snapshot 7c)
should need the operator.
**Feasibility**: Feasible
**Feasibility rationale**: Standard journaling. An interrupted trial's tokens are spent and lost;
that is inherent to stopping at any time.

### Gap 9: End of trial rests on one signal, and the formula has twelve exits that wait for a supervisor
**Category**: failure mode gap
**Current state**: The runner is to "wait for `instance_end`" (C-WE-C). That record has one
writer, `af done` at the last step (`$A/internal/cmd/done.go:702-708`; snapshot 6h). The formula
mails a supervisor at twelve sites (`$S/fable-implement.formula.toml:169, 326, 439, 575, 645,
762, 916, 1286, 1288, 1311, 1315, 1318`), several of which end the step with `exit 1`. An eval
factory has no supervisor to answer, so an escalation is a dead end that shows up only as a cap
overrun. The opposite case also exists: a pull request is open and correct, and the final
`af done` fails, so no `instance_end` is written.
**Ideal state**: Terminal states are classified from several signals: `instance_end`; a pull
request on the throwaway remote; supervisor mail in the outbox, by subject class; session idle
time; cap reached. Each trial records which one ended it. A HELP or ESCALATION about the task
(unclear requirements, consensus failed) is an agent outcome and is graded on whatever diff
exists; one about infrastructure (`gh` failure) is invalid. The rate of escalations per
configuration is reported, because a cheaper profile that escalates more is a quality finding the
pass rate alone would hide inside "failed".
**Feasibility**: Feasible
**Feasibility rationale**: All signals are files or API reads available at trial end. The
subject-to-class table is tied to this formula version and must be regenerated when the formula
digest changes.

### Gap 10: A starting state whose tests are not green sends the agent down an unmeasured path
**Category**: escape path
**Current state**: C-T-13 knows the push to the default branch and asks for per-trial repository
state. C-WE-G asks that the suite "run" in the factory container on the starting state. Running
is not passing. Step `preflight-tests` branches on any failure on the default branch
(`$S/fable-implement.formula.toml:300-308`): fix and push (`:310-318`), or file a bead, mail the
supervisor and proceed (`:321-333`). Real starting commits often have failing or
environment-dependent tests. Then the trial spends time on work unrelated to the item, the diff
base moves, and whether it happens can differ by profile and by repeat.
**Ideal state**: Admission requires the suite to pass on the starting state in the exact trial
image, repeated enough times to show it is not flaky, or the item records a known-failing list
and is labelled. Every trial records the default-branch head on the throwaway remote before and
after, and which preflight branch was taken; a trial that moved the default branch is flagged and
its diff is taken against the original starting commit. Diff collection is defined once: remote
branch head against the starting commit, factory-managed paths excluded (af's own exclude list,
snapshot section 2), with a collision check at admission for repositories that track a path af
writes.
**Feasibility**: Feasible
**Feasibility rationale**: Admission-time test runs and two `git ls-remote` reads per trial. It
narrows the pool of usable real cases, which C-WE-G already accepts in principle.

### Gap 11: The agent works in one environment and is graded in another
**Category**: dependency fragility
**Current state**: C-WE-C grades public items in the SWE-bench instance container; C-WE-G
requires the suite to run in the factory container because the formula runs tests itself. Those
are two environments. A diff can pass where the agent tested it and fail where it is graded, for
reasons that are neither the agent's nor the profile's. Prebuilt instance images are x86_64 and
this machine and Apple Silicon are arm64 (snapshot fact 3), so one of the two environments runs
under emulation, and the time the agent spends running tests then depends on the host.
**Ideal state**: One image per item serves both roles: the factory layer (af, Claude Code) is
added on top of the item's grading image, so the agent's test runs and the grader's use the same
interpreter and dependencies. Host architecture, emulation on or off, CPU count and the image
digest are trial identity fields, and a comparison never mixes hosts.
**Feasibility**: Partially feasible
**Feasibility rationale**: Layering works where the instance image's base can host af and Claude
Code; older base images may not, and each failure costs an item. On arm64 the choice is between
emulated x86_64 images (slow, and "experimental" upstream) and locally built arm64 images that
are no longer the published ones. Timing results from an emulated host do not transfer to a
native one; the report has to say which it was.

### Gap 12: The eval factory's configuration is not this repository's tracked configuration
**Category**: version/config drift
**Current state**: Snapshot fact 11 points at the tracked `.agentfactory/models.json` as already
holding four of the five rows. Those six tracked files configure the factory that develops this
project. They were edited again the day they were first tracked (`90bdc3d`, then `bf413de`). If the eval reads profiles
from them by name, a development-side edit silently changes what a row means between cycles; a
profile name is not an identity. The tracked `startup.json` also has `start_dispatch: true`, and
`af up` then starts the dispatcher (`$A/internal/cmd/up.go:514`), which polls for labelled issues
every 300 seconds (tracked `dispatch.json`); in an eval factory that is a second, unplanned way
for an agent run to start. Today the tracked profiles happen to be clean: `opus-5-5`,
`opus-5-5-high` and `opus-5-5-medium` differ only in the effort key, and `sonnet-5-5-high`
differs from `opus-5-5-high` only in the model key; `default` differs from `opus-5-5` in three
further keys.
**Ideal state**: The eval owns its configuration files, separate from the development factory's.
A configuration's identity is the digest of its fully resolved environment map plus the factory
switches (dispatch off, tokenomics off, improvement off, fidelity setting, recovery and watchdog
values), stored on every trial. AC-4.1's one-factor rule is checked by diffing resolved maps, not
names. The switches are read back from inside the eval factory at launch and compared with the
digest's inputs.
**Feasibility**: Feasible
**Feasibility rationale**: Hashing a map and reading six one-word switch files (snapshot 6d).

### Gap 13: The hold-constant list is recalled, and shorter than the one in code
**Category**: version/config drift
**Current state**: C-T-17 lists six things `af telemetry compare` holds equal. The pinned build
defines sixteen named checks (`$A/internal/cmd/telemetry_compare.go:42-57`), among them
tokenomics state per arm, nesting comparability, measured-step coverage and run completion. The
source's own line citation for the default-branch push has already drifted by three lines
(snapshot fact 7). Neither list contains what this project adds: grader and harness version,
dataset revision, item image digest, host architecture, parallel lanes, price-table version, the
resolved model id (profiles use undated model names, so a provider-side update is invisible in
the profile). AC-5.5's identity fields omit all of these. One item is already closed by existing
architecture: Claude Code cannot update itself mid-cycle, because af's settings set
`DISABLE_AUTOUPDATER` (`$A/internal/claude/config/settings-autonomous.json:2`) and the bootstrap
installs it at a checksummed pin (`$A/quickstart.sh:189`).
**Ideal state**: The equality list is data in this repository, generated from the pinned af
build's check names and extended with the project's own fields. Every field is on every trial
record; a comparison across a difference is void, per field, with the field named. Formula
locations are cited by step id, never by line.
**Feasibility**: Feasible
**Feasibility rationale**: Record fields and an equality check. A provider-side model change
under an unchanged id remains invisible to any client; AC-8.7's baseline re-run is the only
detector and it detects drift, not its cause.

### Gap 14: The breadth-first baseline is separated in time from what it is compared with
**Category**: unstated assumption
**Current state**: verification.md reading 4 reconciles AC-2.4 with C-T-7 by running the first
baseline pass as a block and interleaving afterwards. The block is then hours or days older than
every candidate trial, which is the design C-T-7 forbids, for the first repeat. A stop makes it
worse: a weekly-limit stop separates the two halves of a pair by up to a week. AC-2.3 forbids
re-running the finished half.
**Ideal state**: The first pass is used for coverage and as one arm of the noise floor. Paired
comparisons use the baseline repeat that ran adjacent to the candidate on the same item. Each
pair records the gap between its two start times; pairs split by more than a set gap are reported
separately, and the conclusion is shown with and without them. An extra baseline repeat run for
adjacency is a new trial number, not a re-run. The difference between first-pass and interleaved
baseline times is reported as the drift indicator.
**Feasibility**: Feasible
**Feasibility rationale**: Scheduling and one field. It costs up to one more baseline repeat per
item when a stop splits pairs.

### Gap 15: The bare-model row is not one factor away from anything
**Category**: scope gap
**Current state**: The row is always included (Intended outcome) and carries verdict 3, but
AC-4.1's four factors do not include "no formula". Without a formula there are no step records,
no `instance_end`, no fidelity gate, and nothing for `/perfeval-agent` to read. The prompt the
bare model receives is a free design choice that decides verdict 3. Three unrelated things are
already called bare: `af sling --bare` (an agent with no task, snapshot section 4), `claude
--bare` (skips hooks and accepts only API-key authentication, snapshot 8b, so using it would
break AC-10.1), and this row.
**Ideal state**: The row is launched through the same `af sling` path with a minimal carrier
formula, so launch, hooks, gate, telemetry and end-of-run detection are identical and only the
step text differs; `minimalworker` ships with two steps
(`$S/minimalworker.formula.toml:51, 84`) and is a candidate carrier. The carrier's digest and the
task prompt's digest are part of the row's identity, both fixed before the first run. The row is
named so it cannot be confused with either flag.
**Feasibility**: Partially feasible
**Feasibility rationale**: The mechanics are feasible. What stays open is fairness: any carrier
tells the model something (open a pull request, write tests or not), and C2 scores the agent's
own tests, which a bare model was never asked to write. Verdict 3 can be stated only for C1, or
the carrier must ask for tests, which makes it a small formula. The operator has to pick.

### B. Is the grade right?

### Gap 16: Hunk-pinning (C2) measures build breakage as readily as test quality
**Category**: test type mismatch
**Current state**: C-WE-C item 2: remove each non-test hunk, run the agent's tests, "at least one
must fail". Cases the definition does not separate: (a) in a compiled language, removing a hunk
that declares something another hunk uses fails the build, every test "fails", and the hunk
counts as pinned with no assertion involved, so C2 is systematically higher in Go, Rust or Java
than in Python; (b) the agent wrote no tests, or made no non-test change: the share is 0/n or
0/0; (c) the agent's tests fail on its own final state, or are flaky: everything is pinned;
(d) the hunk count depends on diff context settings; (e) for a hunk that only deletes lines, "remove" has to mean restoring them.
C-WE-F then speaks of a "pass count on C2", but C2 is a share with no stated pass threshold.
C-WE-C also says public items are graded with the SWE-bench harness "as it stands", which runs
one fixed evaluation script per instance and cannot run the agent's tests per hunk.
**Ideal state**: Preconditions recorded per trial: the agent's tests pass on the agent's final
state N times in the item's image. Each hunk reversal has one of four results: assertion failure
(pinned), build or collection failure (not evaluable), all pass (unpinned), infrastructure error
(retry). The score is pinned over evaluable, with the not-evaluable count beside it. No tests is
0 with reason; no non-test hunks is "not applicable", never 1. The diff algorithm and context
width are fixed. The pass threshold C-WE-F needs is set by the operator before the first run.
C2 runs in the item's image through the harness's custom-instance path (snapshot 8a) or a direct
container run, and the history check on P20 (C-WE-D) is run with the four-way result.
**Feasibility**: Partially feasible
**Feasibility rationale**: The four-way classification needs a per-language rule to tell a build
failure from an assertion failure; that is a small table per test runner and it must exist before
an item from that language is admitted. Hunks that are only evaluable together (a new function
and its call site) cannot be scored singly by any mechanical rule; they stay "not evaluable", so
on some changes C2 covers a minority of hunks and says so. Cost is one test run per hunk.

### Gap 17: Choosing hard items also chooses broken graders
**Category**: unstated assumption
**Current state**: C-WE-E2 draws quality items from the band strong systems fail. AC-3.3 proves
only that the reference passes and the start fails. Snapshot 8a records an audit in which most of
a sampled set of hard Verified problems had tests that reject correct fixes. Selecting for
difficulty therefore enriches for items where a pass means "matched the reference's unstated
choices". The same defect arises in items built from a repository's own history, with no curation
at all: a held-back test that calls an identifier the reference fix introduced cannot pass for
any other correct design, and in a compiled language it fails the whole package's build. In
"fail-only" repositories a test missing from the log counts as passed (snapshot 8a), which
inflates the partial-credit share.
**Ideal state**: An admission check beyond 3.3: each fail-to-pass test is classified by how it
fails on the starting state. A build, import or collection failure marks the item
`interface-coupled`, and it is excluded from quality comparisons or reported apart. After each
cycle, a fail-to-pass test that fails for every configuration while the other tests of the item
pass is flagged for review. Partial credit is not computed for fail-only repositories.
**Feasibility**: Partially feasible
**Feasibility rationale**: The failure-kind classification is mechanical and reuses gap 16's
table. A test that compiles but asserts an incidental detail of the reference is not mechanically
distinguishable from a correct strict test; only reading it settles that. The residual is a set
of items that measure agreement with one fix, bounded by the per-item flag and by partial credit.

### Gap 18: The grader's own failures and verdict classes are not mapped
**Category**: failure mode gap
**Current state**: The source expects "pass or fail". The harness returns resolved, unresolved,
empty patch, error, and two failure flags, and caches by run id and instance id, so a second diff
under the same run id gets the first verdict (snapshot 8a). Unmapped, an image pull failure or a
grading timeout becomes an agent failure, and a reused run id becomes a wrong grade that looks
valid.
**Ideal state**: A fixed mapping: resolved is pass; unresolved and patch-does-not-apply are
fail; empty patch is fail with reason; container, pull and timeout errors and both flags are
`grade-error`, which re-grades the stored diff and never re-runs the trial. The run id is derived
from the trial id and the grader version. A grade is its own append-only record carrying harness
version, dataset revision and image digest, so a re-grade under a corrected grader adds a record
and rewrites nothing (AC-6.1). The diff is stored before grading starts.
**Feasibility**: Feasible
**Feasibility rationale**: The diff is the only input the grader needs and it is already
collected. The harness's own grading timeout (1800 s default, snapshot 8a) must be set per item
from the reference run, or a slow suite is misread as an error.

### Gap 19: Committing public items commits other people's text under this repository's licence
**Category**: scope gap
**Current state**: C-WE-G: "Items from public repositories are committed." An item is an issue
text, a fix and tests. The dataset licence for SWE-bench Verified is not verified (snapshot 8a),
and the source repositories carry their own licences, not all permissive `[UNVERIFIED]`. The
repository is MIT (AC-1.5).
**Ideal state**: The repository commits a manifest per item: dataset name and revision, instance
id, starting commit, content hashes, split, labels, admission and pilot records. Content is
fetched at run time and checked against the hashes. A dataset or image that has disappeared
retires the item with that reason.
**Feasibility**: Feasible
**Feasibility rationale**: Pointers and hashes are facts, not copies. It adds a run-time
dependency on the dataset host and the image registry; both are pinned by revision and digest, and
their absence is a `grade-error` or an admission failure, not a wrong result.

### C. Do the decision rules decide what they are meant to?

### Gap 20: The promotion rule of AC-7.4 rejects an identical candidate most of the time
**Category**: unstated assumption
**Current state**: Three clauses, none defined over repeats. (a) "fails none the current best
passed": AC-3.4 and C-WE-E2 deliberately fill the set with items the baseline passes only
sometimes. For an item with pass probability p in both arms, the chance that the best passed and
an identical candidate failed is p(1−p). Over 10 such items the chance of no such item is
(1−p(1−p))^10: 0.75^10 = 5.6% at p = 0.5, 0.84^10 = 17.5% at p = 0.8. With one trial per item in
each arm, the clause's false-reject rate on the item set the requirements ask for is 82% to 94%. (b) "median busy time is below the
current best's fastest trial" is the bar of `af telemetry compare`, which is defined for five
runs per arm on one frozen input (snapshot section 4). With the default 3 repeats on one item, an
identical candidate passes by chance when the two fastest of six runs are both its own: 4 of 20
arrangements, 20% (at five per arm it is 21 of 252, 8.3%). Across a set of items the clause is ambiguous: per item (then all items? most?)
or pooled, where the "fastest trial" is the quickest item's and the clause compares unlike tasks.
(c) AC-7.2 turns configuration levers into candidates judged by this rule, while C-WE-F judges a
configuration by a different rule (pass count not below the lower baseline run; median paired
saving of at least 25% and above the largest baseline-against-baseline difference).
verification.md's ten readings do not list this conflict.
**Ideal state**: Before any candidate is run, the rule is written as code with each term defined
(what "passed" means over repeats, the unit of the time clause, which rule governs configuration
candidates), and its operating characteristics are computed by simulation from the measured noise
floor: the probability of promoting an identical candidate, and of promoting one that is truly
25% faster with no quality change. Both numbers are printed with every decision. If the
true-improvement pass probability is below a stated level, the cycle says the rule cannot promote
on this set, rather than recording a string of rejections.
**Feasibility**: Partially feasible
**Feasibility rationale**: Definitions and simulation are feasible. The text of AC-7.4 is fixed
by C-0, and no definition of its terms gives clause (a) a usable false-reject rate on
some-but-not-all items; either the operator amends the clause (for example to a noise-aware form
like C-WE-F's) or promotions will be rare for a reason unrelated to the candidates. That is an
operator decision, not a design choice.

### Gap 21: Each promotion may lose an invisible amount, and promotions compound
**Category**: failure mode gap
**Current state**: A candidate is compared with the current best (AC-7.4). C-WE-H states that a
loss under about 35 points of pass rate is invisible to a 10-item screen. A sequence of
promotions, each within the invisible band of its predecessor, can walk quality down without any
single comparison failing. Nothing compares the current best with the configuration the agent
shipped with.
**Ideal state**: Every promotion decision also tests the candidate against the original shipped
baseline, using all baseline trials accumulated across cycles on the same items (AC-8.7 re-runs
supply them), so the anchor comparison gains power as cycles accumulate while each step
comparison does not. The cumulative quality difference from the anchor is a dashboard trend with
its interval, and a stated bound on it blocks promotion.
**Feasibility**: Feasible
**Feasibility rationale**: The data already exists under AC-8.7. Pooling across cycles assumes
the items and grader are unchanged; retired or re-graded items are excluded by identity fields
(gap 13).

### Gap 22: Items are selected on the same runs that measure the noise
**Category**: unstated assumption
**Current state**: C-WE-E2: an item the baseline passes twice or fails twice in the noise-floor
run is a candidate for replacement. C-WE-E: the item count is recalculated from the disagreement
rate that run measures. C-WE-F: the screen's quality bar is the lower of those same two runs.
Keeping items because their two runs disagreed drives the measured disagreement rate on the kept
set towards 1, and the sizing formula then asks for (1.645 + 0.84)² × 1.0 ÷ 0.35² = 50 items. An
item with a true pass probability of 0.5 agrees with itself half the time and is flagged for
replacement. And the rate measured on 10 items is barely a measurement: 2 disagreements in 10 has
a 95% interval of about 3% to 56%, which the formula turns into 1 to 28 items; 0 in 10 turns into
0 items.
**Ideal state**: Selection and measurement use different runs. Pilot runs (AC-3.4) and published
per-instance results choose the items; after the set is fixed, a fresh pair of baseline runs
measures the noise and serves as the screen's baseline. The recalculation uses an upper
confidence bound, has a floor, and pools baseline pairs across cycles as they accumulate.
**Feasibility**: Feasible
**Feasibility rationale**: It costs one more baseline pass over the set (10 runs in the worked
example's arithmetic) on top of the 40 in C-WE-E. Without it the first experiment's sizing and
its quality bar are both artefacts of the selection.

### Gap 23: The three verdicts do not cover the outcomes
**Category**: scope gap
**Current state**: Success is that the table supports "exactly one of three verdicts". A cheaper
profile that holds quality and is 15% faster satisfies none: not 1 (under 25%), not 2 (quality
held), and 3 is about the formula. Verdicts 1 and 3 can hold together. An instrument failure
(C-WE-F step 1) and a void comparison (C-T-17) are also outcomes.
**Ideal state**: A decision table over every combination of (quality held or not, speed gain at
least 25% or not, formula beats bare or not, instrument valid or not, comparison void or not),
each cell mapped to a verdict or to a named non-verdict such as "no change worth acting on", with
precedence where two hold. The report generator can only emit a cell of that table.
**Feasibility**: Feasible
**Feasibility rationale**: It is an enumeration. The names and precedence of the added outcomes
need the operator's agreement because they extend the stated success criterion.

### Gap 24: The held-out set is consulted at every promotion; the sealed set is "run once"
**Category**: unstated assumption
**Current state**: C-WE-F runs the sealed set once and C-WE-G never runs it while items or
profiles are being chosen. AC-7.4 and AC-8.2 use the held-out set in every promotion decision,
cycle after cycle. Whether these are one set is not stated. A set that gates repeated decisions
is being selected on: each accepted candidate is one that happened to do well on it.
**Ideal state**: The design states whether sealed and held-out are the same items. Each held-out
item carries a count of the decisions it has informed; the dashboard shows it. Held-out items are
refreshed through AC-8.5's schedule so the count stays low, and a promotion that passes on tuning
and fails on held-out is recorded as evidence of over-fitting, not only as a rejection.
**Feasibility**: Partially feasible
**Feasibility rationale**: Counting and refreshing are feasible. Selection on a reused held-out
set cannot be removed, only kept small; with one candidate per agent per cycle (AC-8.6) the
exposure grows slowly. Fresh held-out items from a whole held-out repository are scarce, which
limits refresh.

### Gap 25: AC-8.4 asks for a ranking from one configuration
**Category**: scope gap
**Current state**: "the current best is also run on a few full-size tasks. If their ranking of
configurations disagrees with the small set's…". One configuration has no ranking. With two
configurations and a few tasks, agreement by chance is one in two, so "agrees" carries almost no
information and "disagrees" freezes promotion on noise.
**Ideal state**: The full-size check runs at least the shipped baseline and the current best,
paired on the same tasks. Disagreement is defined as a reversal of the sign of the quality or
time difference larger than the noise floor measured on those tasks, not any difference in order.
The dashboard's "unproven" label (AC-3.9) is lifted only by a result that could have failed.
**Feasibility**: Partially feasible
**Feasibility rationale**: Definable and runnable. Full-size tasks run far longer than small ones
(C-WE-E2 gives the measured range), so "a few" pairs cannot give the check much power; the source's "Not known"
list already carries this as open.

### Gap 26: The live stage cannot be executed by this project
**Category**: scope gap
**Current state**: C-WE-F stage 4 alternates real issues between two profiles and needs 23 per
profile. Real issues run in the production factory, which this project never reads, writes or
dispatches into (AC-1.3) and cannot reach (C-ENV). Its quality measure is first-review findings
by `fable-review`, which is not a mechanical grader.
**Ideal state**: The project's deliverable for stage 4 is bounded: the written prediction with a
timestamp, the allocation rule, and an analysis that reads a later one-time export in the
existing native formats (C-SEED-1). Who switches the production profile and who makes the export
is stated as the operator's. Results are labelled as resting on a model reviewer.
**Feasibility**: Partially feasible
**Feasibility rationale**: The analysis half is feasible. The execution half is outside the
system boundary by requirement.

### Gap 27: One pool of 10 items is sized for quality and for speed, and busy time has no public definition
**Category**: unstated assumption
**Current state**: C-WE-E sizes 10 items for a 35-point quality drop and for a 25% speed gain,
using a paired standard deviation of 10 minutes taken from small tasks. C-WE-E2 says small tasks
hide quality and hard tasks run much longer. A pool of hard items has an unknown, larger time
spread, so its speed power is unknown; a pool of small items has no quality power. How the 10
split between the two kinds is not stated. Separately, every speed rule is in busy time, and
`perfeval.py` has no such quantity (`grep -ci busy $SK/scripts/perfeval.py` is 0). The source
takes its busy minutes from `pro-data/derived/runs.csv` (C-WE-B), whose columns are documented in
the private README (not opened for this analysis), so no public definition exists yet.
**Ideal state**: Each claim names the item kind it rests on: speed from speed items, quality
from quality items, each sized by its own calculation after the noise floor. Busy time is defined
in this repository in terms of transcript fields, with tests on synthetic fixtures. On the
operator's machine a test that is skipped elsewhere (C-SEED-7) runs the same function over the
private transcripts and compares with the private per-run table, which is the only way to show
the starting values and the project's measurements are the same quantity.
**Feasibility**: Feasible
**Feasibility rationale**: Sizing is arithmetic the source already shows. The definition must be
written from public reasoning (the gap-charging rules of `$SK/SKILL.md:162-165` are a public
starting point), not by restating the private README (C-SEED-4).

### D. Does private material stay private, and do credentials stay out?

### Gap 28: The pre-push check is a two-marker denylist on a hook that a clone does not have
**Category**: escape path
**Current state**: C-SEED-5: a check before every push fails on an account or organization id or
a production-factory path. AC-1.5 forbids six classes of material: source code, issue,
pull-request and review text, transcripts, account ids, factory configuration. The check sees
two. C-SEED-4 forbids copying, quoting or summarising into a commit message, a pull request or
an issue; a tracked-file scan sees none of those, and AC-7.7 has an unattended step write a pull
request body. Git hooks are not part of a clone, so a fresh checkout has no check until something
installs it, and `--no-verify` skips it. A CI scan runs after the push, when the content is
already public. The marker file is itself tracked: listing a real account id there publishes it,
and a generic id pattern matches every session and instance id the result records legitimately
hold.
**Ideal state**: (1) The script refuses to start a cycle unless `core.hooksPath` points at the
tracked hook directory. (2) Markers for ids are stored as SHA-256 digests; the check hashes every
id-shaped token in the outgoing content and compares, so the tracked file reveals nothing and
legitimate ids do not match. (3) Where `pro-data/` exists (the only machine a leak can start
from), the check also compares outgoing content against a local, untracked fingerprint of
`pro-data/` text (hashed line shingles), which catches copies and quotes of any of the six
classes. (4) The same check runs on commit messages and on any pull-request or issue body before
the `gh` call that creates it. (5) Tracked result records are validated against a schema with no
free-text field (AC-6.1 "numbers, identifiers and grades only").
**Feasibility**: Partially feasible
**Feasibility rationale**: (1), (2), (4) and (5) are feasible. (3) is feasible for verbatim and
near-verbatim text. A summary or paraphrase has no mechanical detector, and a client-side hook
can always be bypassed by someone who means to; C-SEED-4's "summarised" clause stays a rule for
agents and people, not a check. Digests protect high-entropy ids only; a production path is
low-entropy and the marker file discloses it by listing it, which the operator should accept
knowingly or drop that marker.

### Gap 29: Credentials reach the transcripts, and the trial container is a credential holder
**Category**: escape path
**Current state**: AC-6.4's proposed evidence is a scan for a token-shaped string. Transcripts
record tool output, so `env`, `gh auth status`, a remote URL with an embedded token or a printed
credentials file put the real credential into the raw store in whatever encoding the tool
printed. The container holds a one-year subscription token (snapshot 8b) and a GitHub token,
readable by an agent that runs with permission prompts off and processes untrusted repository
text. If the container shares the host's `~/.claude` to obtain the login, every transcript the
operator has is exposed to the trial, and a Claude Code start there can run the retention sweep
over them (source, Facts). SWE-bench grading needs the Docker socket (snapshot 8a); a socket
inside the agent's container is control of the host.
**Ideal state**: The scan is by exact value: the script knows every secret it injected and
searches the raw bundle for each, plain and in common encodings, before compression; a hit fails
the store step and quarantines the bundle. The trial container gets a token via environment only,
never a mount of the host's Claude directory. Grading runs from a separate grader container or
the host side; the agent's container never has the socket. A preflight checks the subscription
token's validity so expiry is a refusal to start, not a cycle of invalid trials.
**Feasibility**: Partially feasible
**Feasibility rationale**: Exact-value scanning and container separation are feasible. An agent
with shell access can always read its own environment; with gap 1's egress limit it cannot send
the token anywhere but the two allowed hosts, which is the achievable bound. A secret transformed
by the agent (split, re-encoded oddly) escapes any scan.

### Gap 30: Private items leak through identifiers, and depend on commits that may not persist
**Category**: escape path
**Current state**: C-WE-G keeps private items under `pro-data/` and runs them on the operator's
machine. Three edges: (a) their result records are tracked (AC-6.1), and an item identifier that
embeds a private pull-request number, issue number or commit id publishes it; (b) C-T-12 requires
a GitHub remote, so a private item's source is pushed to a throwaway repository, and one created
public by mistake publishes private source (the formula itself only reacts to visibility at
`$S/fable-implement.formula.toml:1317-1318`); (c) the history check needs the first submitted
commit of a pull request (C-WE-D), and C-SEED-11 says commits live only in the private
repository; a commit no branch points at may not be retrievable later `[UNVERIFIED]`.
**Ideal state**: Private items have opaque public ids, with the mapping kept in `pro-data/` (the
source already does this for P01 to P20). Per-repository reporting (AC-8.3) names the private
repository by a fixed label. Throwaway repositories for private items are created private and
verified private before the push (gap 3). The commits the history check needs are fetched once
and archived locally by the operator.
**Feasibility**: Feasible
**Feasibility rationale**: An id scheme, a preflight shared with gap 3, and one operator action.
If a needed commit is already unreachable, the P20 half of the instrument check cannot run, and
C-WE-F step 1 must say whether "not run" stops the stage.

### Gap 31: Held-out sealing is described as a view, but the improvement step can read files
**Category**: escape path
**Current state**: AC-8.1; verification.md's evidence is a filtered view and a test that the
view omits a planted held-out bundle. The improvement step is a model session with a shell. A
view is a function; the session is bounded by its file system. Held-out results are also in the
tracked records and the dashboard, both present in any checkout the session runs in, and af keeps
one step-record file per agent with every trial appended (snapshot 6a), so a per-agent file mixes
tuning and held-out runs unless each trial's records are separated at copy-out.
**Ideal state**: The improvement step runs in its own container whose mounts hold only
tuning-set bundles, the tuning-set records and the formula text. The test is behavioural: a
canary held-out bundle and a canary held-out record are placed in the stores, and a search from
inside the improvement container must find neither. Step records are stored per trial, never per
agent.
**Feasibility**: Feasible
**Feasibility rationale**: Mount selection and one canary test. It requires records to be
splittable by split, which gap 8's one-file-per-trial layout gives.

### E. Can the improvement loop run as written?

### Gap 32: `/perfeval-agent` needs a live factory, one population, and things the store list does not name
**Category**: dependency fragility
**Current state**: AC-6.3 and AC-INC-1 need a Verdict "from the stored results alone". As
written the skill (a) requires `af` in a factory root: `af root`, `af agents list --json`,
`af telemetry status`, `af telemetry report --agent … --json` (`$SK/SKILL.md:29-44`), and
forbids running `af` anywhere that is not the factory (`:17-21`); AC-1.2 forbids `af` on the
host, so "without the container that produced it" still needs a container with `af` and a
rebuilt factory root; (b) picks the factory with the most records under `~/af/*`
(`:31-33`), which is the wrong one as soon as two exist; (c) measures a population of runs in
one factory, by medians over runs, while gap 2's isolation gives one run per factory; (d) forbids
starting `claude` in the factory environment (`:20-21`), while the unattended loop must run the
skill in a Claude session somewhere; (e) stops at the Verdict and applies a lever "only when
asked" (`:209-210`), which the source lists as not known; (f) asks for five fresh runs per arm
afterwards (`:239-240`), not AC-4.4's three. AC-6.2 lists "the per-run request payloads" among
what the skill reads; the word "payload" occurs in neither `SKILL.md` nor `perfeval.py` (grep,
0 hits each), so that store item has no referent yet. A cycle's tuning-set runs for one agent
also span several configurations, and a ranking of cost centres over a mix of models is
confounded (the skill's own rule 5, `:90-92`).
**Ideal state**: A replay step builds a disposable factory root in a fresh container from the
stored bundles of the selected trials: concatenated step records, the transcripts under their
original directory names (`$SK/SKILL.md:274-276`), the formula text, and the stored per-trial
telemetry reports. The selection is tuning set, one configuration (the current best), given to
the skill as `--instances`. The replay is tested in increment 1 by producing a Verdict with the
producing container deleted. The store manifest is derived from what `perfeval.py` opens, and the
"request payloads" item is resolved with the operator or dropped.
**Feasibility**: Partially feasible
**Feasibility rationale**: Whether `af telemetry report` reproduces a valid multi-run report from
concatenated per-trial step records, with no bead store behind them, is `[UNVERIFIED]`; it must be
tried before the store format is frozen, because the alternative (merging per-trial report files)
depends on a report schema not yet observed here. Unattended application contradicts the skill's
text; running it unattended means either a wrapper prompt that supplies the "operator said so",
or a change to the skill, which is agentfactory source and not this repository's to edit.

### Gap 33: "Removes or narrows a check" has no mechanical test
**Category**: test type mismatch
**Current state**: AC-7.3 rejects a candidate that changes step identifiers, gates or artifact
paths, "or removes or narrows a check". The first three are properties of parsed TOML. A check in
a formula is prose inside a step description. The lever the source expects most ("a formula that
asks for less", Intended outcome) works by removing text. verification.md proposes "a mechanical
comparison … with a test per kind of change"; for narrowing, such a test can only confirm that
the comparison catches the examples its author thought of.
**Ideal state**: The guard is stated as three layers with their limits: structural (ids, gate
steps, `needs` edges, artifact paths, numeric thresholds in gate titles and text: exact
comparison); lexical (any deleted or changed line inside a gate step or an "Exit criteria"
paragraph rejects the candidate; other deletions are listed in the candidate record);
behavioural (C1 and C2 on tuning and held-out, which is what detects a check that stopped
working). The candidate record says which layers passed. AC-7.7's unmerged pull request is the
only place a person reads the change, and the pull request says so.
**Feasibility**: Infeasible
**Feasibility rationale**: Deciding whether an edit to natural-language instructions narrows a
check is a judgement about meaning. A mechanical rule is either over-strict (rejecting every
deletion, which rejects the intended lever) or incomplete. A judge model is excluded from grading
by AC-3.2 and would be a judge of the guard in any case. The specific constraint: the property is
semantic, and the layers above bound it without deciding it.

### Gap 34: A candidate formula has nowhere durable to live, and installing it has side effects
**Category**: dependency fragility
**Current state**: Formula text is agentfactory source under AGPL-3.0 and cannot be committed
here (snapshot fact 6; verification.md reading 5 leaves the placement open). If candidates live
only in the local raw store, AC-6.5 loses them with the machine, and then AC-7.5's "kept and can
be restored" and AC-7.6's lineage point at digests whose text no longer exists. Running a
candidate has its own hazards: `af install` overwrites the store copy on any byte difference
(snapshot section 4); a title or description change turns two of agentfactory's tests red until
the agent is regenerated, and the generated agent files must not be hand-edited
(`$SK/SKILL.md:220-232`); the candidate was written by a session that read transcripts, so its
text and the pull-request body can carry what those transcripts held.
**Ideal state**: Candidates are commits on a branch of a fork of the public agentfactory
repository, where the licence is the right one; lineage records here hold the fork commit id and
the formula digest only. A candidate is installed in the eval image by building from that commit
through the documented path, and the trial is valid only if the digest on `instance_start` equals
the candidate's and the digest re-hashed at `instance_end` equals it too; that second hash is
existing architecture (`$A/internal/cmd/done.go:702-713`) and closes the "formula changed inside
a run" half of C-T-3 for free. Gap 28's check runs on the candidate diff and on the pull-request
body before either is pushed.
**Feasibility**: Feasible
**Feasibility rationale**: A fork is a project-provided remote, not a production repository; the
delivery pull request to the real repository remains AC-7.7's one sanctioned write. Pushing a
candidate branch is a publication step and needs the gap 28 check first, since a fork of a public
repository is public.

### F. Portability and the tests themselves

### Gap 35: "Linux and macOS without extra tools" is not reachable for the whole system
**Category**: scope gap
**Current state**: verification.md reading 2 narrows AC-1.4 to "a container runtime and what the
operating system ships" and awaits the operator. Further limits: the skill's own notes show
macOS-specific handling is already needed just to copy one file into a container
(`$SK/SKILL.md:35-36`); a host-side Python differs in version between the two systems, and on
macOS is not present until developer tools are installed `[UNVERIFIED]`; af's bootstrap names
Docker specifically (`$A/quickdocker.sh:17`); hosted macOS CI runners may not offer a container
runtime `[UNVERIFIED]`, in which case the container-dependent tests never run on macOS in CI;
trial workspaces on a bind mount from a case-insensitive macOS volume break repositories with
case-colliding paths.
**Ideal state**: The host part is a small POSIX shell entry point whose only jobs are to check
for a container runtime and to start the project's own tool container; planning, storage,
grading orchestration and all tests run inside it. Trial workspaces live in container volumes.
The test suite is split and labelled: host-shim tests (run on both systems in CI) and container
tests (run wherever a runtime exists). The cycle report states the host system it ran on.
**Feasibility**: Partially feasible
**Feasibility rationale**: The shim keeps host requirements to the runtime alone. Parity of
results across the two systems is not achievable where grading images are x86_64 only (gap 11),
and macOS coverage in CI is limited to what a runner without a container runtime can execute; the
rest is verified by the operator's own run.

### Gap 36: Several proposed proofs are structural where the requirement is behavioural, and rest on formats nobody has observed
**Category**: test type mismatch
**Current state**: From verification.md's evidence column: AC-1.2 "a test asserts every `af` call
in the code goes through the container-exec wrapper" inspects code, not behaviour. AC-3.7 "a leak
test searches the workspace and remote for the fix commit" searches where the author thought to
look. AC-8.1 tests the view function (gap 31). AC-4.2 "a fixture trial with one fast request"
and AC-2.3 "a simulated usage-limit signal" test parsers against fixtures the implementer writes
from belief: the limit signal is undocumented (snapshot fact 16), `instance_end` has never been
observed in this factory (snapshot fact 14), and the fast-mode vocabulary is already different
from the documented one (gap 7). C-SEED-7 makes every test against real native files skip in CI,
so CI can be green with no real-format test having run. AC-9.2's "render test" can pass on a
chart that plots the wrong numbers.
**Ideal state**: Behavioural counterparts: for AC-1.2, the suite and a short cycle run with a
tripwire `af` first on the host `PATH` that records any invocation; zero invocations is the pass.
For AC-3.7 and C-T-16, a canary per channel (a later ref, an earlier trial's output, a vault
note, a mail, a telemetry record, a fetch of the upstream fix) is planted and a probe inside the
trial container must find none. For formats, a "format canary" stage runs first in every cycle
after a version change: one real short trial whose raw output is validated against the parsers'
expected key sets, and an unknown or missing key fails loudly instead of reading as zero; its
scrubbed output becomes the committed fixture (allowed by C-SEED-4 for public-repository
trials). The suite prints the count of skipped private-data tests, and the pre-push run on the
operator's machine requires that count to be zero. Dashboard tests compare the data series
embedded in the generated file with the records.
**Feasibility**: Feasible
**Feasibility rationale**: Each is a test that can be written before the code it tests. The
format canary costs one short trial per version change. A limit signal can only be captured when
a limit actually occurs; until then that one fixture stays synthetic and is labelled so.

## Summary Table
| # | Gap | Category | Impact | Feasibility | Specific constraint (if infeasible) |
|---|-----|----------|--------|-------------|--------------------------------------|
| 1 | Hindsight through the open network | escape path | High | Partially feasible | Upstream and throwaway share host names; model memory is out of reach |
| 2 | State surviving between trials | sibling vulnerability | High | Feasible | |
| 3 | Throwaway remote touching a real repository | escape path | High | Feasible | |
| 4 | Usage-limit stop has no signal; watchdog respawns | failure mode gap | High | Partially feasible | Signal is undocumented text tied to a Claude Code version |
| 5 | Invalid-and-rerun bias; cap against stall | unstated assumption | High | Feasible | |
| 6 | Profile that ran is not observable as stated | observability gap | High | Partially feasible | No per-request thinking level in any public artifact |
| 7 | Fast-mode and billing checks fail open | observability gap | Medium | Feasible | |
| 8 | Orphaned agent, crash points, torn ledger, unassigned push | failure mode gap | High | Feasible | |
| 9 | Single end signal; twelve supervisor exits | failure mode gap | Medium | Feasible | |
| 10 | Non-green starting state and the preflight branch | escape path | Medium | Feasible | |
| 11 | Two environments; emulation | dependency fragility | High | Partially feasible | Prebuilt grading images are x86_64 |
| 12 | Eval configuration is not the tracked configuration | version/config drift | Medium | Feasible | |
| 13 | Hold-constant list recalled and short | version/config drift | Medium | Feasible | |
| 14 | Baseline separated in time from candidates | unstated assumption | Medium | Feasible | |
| 15 | Bare-model row is not one factor | scope gap | Medium | Partially feasible | Any carrier prompt is itself a small formula |
| 16 | C2 counts build breakage as a pin; no pass threshold | test type mismatch | High | Partially feasible | Co-dependent hunks cannot be scored singly |
| 17 | Hard items select flawed or interface-coupled tests | unstated assumption | High | Partially feasible | Over-strict assertions need a reader |
| 18 | Harness verdicts and grader failures unmapped | failure mode gap | Medium | Feasible | |
| 19 | Committed items carry third-party text | scope gap | Low | Feasible | |
| 20 | AC-7.4 rejects an identical candidate 82% to 94% of the time | unstated assumption | High | Partially feasible | The clause's text is fixed by C-0 |
| 21 | Losses compound across promotions | failure mode gap | High | Feasible | |
| 22 | Item selection and noise measurement share runs | unstated assumption | High | Feasible | |
| 23 | Three verdicts do not cover the outcomes | scope gap | Medium | Feasible | |
| 24 | Held-out reused; sealed "run once" | unstated assumption | Medium | Partially feasible | A reused held-out set is selected on by definition |
| 25 | AC-8.4 ranking from one configuration | scope gap | Medium | Partially feasible | A few long tasks give little power |
| 26 | Live stage outside the project | scope gap | Medium | Partially feasible | Production factory is out of reach by requirement |
| 27 | One pool sized twice; busy time undefined in public | unstated assumption | Medium | Feasible | |
| 28 | Pre-push check: two markers, client-side, files only | escape path | High | Partially feasible | Paraphrase has no detector; hooks are bypassable |
| 29 | Credentials in transcripts and in the trial container | escape path | High | Partially feasible | An agent can read its own environment |
| 30 | Private item identifiers, visibility, commit retention | escape path | Medium | Feasible | |
| 31 | Held-out sealing is a file-system property | escape path | High | Feasible | |
| 32 | `/perfeval-agent` replay needs a factory and one population | dependency fragility | High | Partially feasible | Report regeneration from stored records untested; skill forbids unattended apply |
| 33 | "Narrows a check" has no mechanical test | test type mismatch | High | Infeasible | The property is semantic; only structural, lexical and behavioural bounds exist |
| 34 | Candidate formula custody and installation | dependency fragility | Medium | Feasible | |
| 35 | Linux and macOS without extra tools | scope gap | Medium | Partially feasible | Container runtime required; x86_64 images; macOS CI |
| 36 | Structural proofs; fixtures for unobserved formats | test type mismatch | High | Feasible | |

Totals: 36 gaps. Feasible 20, partially feasible 15, infeasible 1.

## Practical Ceiling

This is a measurement system built on three things it does not control: a hosted model whose
behaviour and load change without notice, a client whose transcript format and limit messages are
undocumented internals, and graders taken from other people's test suites. Six-sigma in the
manufacturing sense is not available to any design here. What is available is that a wrong
number is never recorded as a valid one: the 20 feasible gaps and the feasible parts of the
other 16 all convert a silent error into a void, invalid or labelled record.

Residual risks that remain after every feasible gap is closed:

1. **Small-sample decisions.** With about 10 items and 2 to 3 repeats, a quality loss under
   roughly 35 points is invisible (C-WE-H), any promotion rule has double-digit error rates in
   one direction or the other (gap 20), and the full-size agreement check has little power
   (gap 25). More items is the only remedy and the weekly limit prices it.
2. **Grader validity by inspection only.** No mechanical check proves a held-back test accepts
   every correct fix (gap 17) or that an edited formula still performs every check (gap 33).
   Both end at a person reading a diff.
3. **Unobservable provider state.** A model changed behind an unchanged id, per-request thinking
   level, and load on the day are seen only through their effects; interleaving and baseline
   re-runs detect them after the fact (gaps 6, 13, 14).
4. **Contamination and memory.** A model may recall a public fix; network controls do not touch
   that (gap 1).
5. **Deliberate bypass.** The privacy wall holds against accident, not against someone who skips
   the hook or paraphrases private text (gap 28); credentials in a container are readable by the
   agent that runs there (gap 29).
6. **Selection through invalidation.** Replacing infrastructure-hit trials biases towards short
   runs; it can be reported, not removed (gap 5).
7. **Cross-host parity.** Timing from an emulated or differently sized host does not transfer
   (gaps 11, 35).

Seven gaps need an operator decision before the affected part can be built, because they extend
or conflict with fixed source text: whether the script may wait out a session limit (4); the
invalidation thresholds (5); what the bare row is asked to do (15); the pass threshold for C2
(16); the wording of AC-7.4's first clause (20); the outcomes beyond the three verdicts (23); and
whether sealed and held-out are one set (24).
