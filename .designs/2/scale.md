# D4 — Scalability

"Scale" here is not request volume. It is how many trials fit into a subscription week, how the
order of trials protects the comparison, and what the per-trial construction of the lifted frame
costs. Vocabulary is in `api.md`. No option adds a service, a queue or a database.

The binding resource is the subscription's usage limit (AC-10.1, AC-10.3), then wall-clock per
trial, then disk for images and bundles. Everything else is small.

Decision points: D4.1 lanes, D4.2 ordering, D4.3 construction cost and its fallback ladder,
D4.4 sizes and statistics, D4.5 caps, projection and normal stops, D4.6 raw-store growth,
D4.7 periodic work.

## D4.1 Lanes

C-T-14 says trials of one agent run one at a time in a factory and that running several at once
"needs several factories". With one factory per trial that cost is already paid, so the limit on
concurrency is no longer agentfactory's.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One trial factory at a time | `lanes = 1` | Each trial has the host and the subscription to itself, so busy time is not bent by a neighbour. Slowest cycle; AC-2.2 ranks duration below a true baseline | **Recommended default** |
| B. N trial factories at once, N fixed for the whole cycle | `--lanes N`, written into the cycle manifest | Shorter cycle. Concurrency is then a condition "fixed across every trial" (C-T-0), which keeps comparisons inside the cycle valid; busy times are not comparable with a cycle run at another N. Needs the per-repository credential of D5.2 option C, or a scheduler rule that two concurrent trials never share a source repository | Recommended as the opt-in, after one cycle at N = 1 exists to compare against |
| C. One long-lived factory per lane, reused | the shape C-T-14 describes | Fewest containers | REJECTED: `elevation_assessment.md`, Verdict "Required (Candidate 0)" |
| D. Trials on rented machines | — | Unbounded lanes | REJECTED: fails AC-6.5 ("Raw material exists only on the machine that ran the cycle") and C-DEC (private data stays on the operator's machine) |

Host bound on N: agentfactory's own bootstrap gives a factory container 16 GB of memory
(`$A/quickdocker.sh:45`, `:601`); the trial factory keeps that limit so a trial's memory is a
fixed condition. Whether concurrent sessions reach a subscription limit sooner than serial ones
is [UNVERIFIED].

Grading never overlaps a running trial in the same lane: a lane collects, grades, then starts its
next trial. Grading containers compete for the processor with the project's test suite, which the
agent runs inside its busy time (C-T-11), so overlapping them would add load-dependent noise to
the measure. The cost is wall-clock only.

## D4.2 Ordering

AC-2.4 (breadth first), C-T-7 (profiles interleaved item by item), AC-4.3 (full cross), AC-4.4
(repeats) and verification reading 4 meet in one pure function, `plan` (api.md D1.3).

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Baseline pass, then rounds with a rotated arm order per item | below | Deterministic, so a resumed cycle and a test agree on the order; every configuration occupies each position equally often | **Recommended** |
| B. Baseline pass, then a seeded random order of the remaining slots | seed = cycle id | Also valid. Small sets can draw long same-profile runs by chance | Viable |
| C. One whole profile after another | — | Simplest to read in a log | REJECTED: violates C-T-7 ("never run one whole profile after another") |
| D. Adaptive order that stops running arms that look bad | — | Saves trials | REJECTED: fails AC-4.3 (every item under every configuration) and C-WE-F ("no decision taken until every run in a stage has finished") |

The order of option A:

1. Pass 1: every item of the stage once under the baseline, in a fixed item order.
2. Round r = 1, 2, …: for each item in the same order, the arms still owed for that round (the
   baseline's next repeat, and repeat r of each other configuration), starting at position
   (item index + r) of the configuration list.

A property test asserts: no slot other than a first-baseline slot precedes the last
first-baseline slot of its stage (AC-2.4); within a round no two consecutive items start with
the same configuration when more than one is owed (C-T-7).

Stages and the sealed set. C-WE-G forbids running the sealed set "while items or profiles are
being chosen", and AC-2.4 asks that "every item" run under the baseline first. They are
reconciled by scoping breadth-first to a stage: the screen stage's pass 1 covers every tuning
item; the sealed stage opens only on a recorded screen decision and has its own pass 1 over the
sealed items. This is a reading, additional to the ten in verification.md, and needs the same
confirmation.

The first experiment (C-WE-E) is one stage with four arms per item: baseline repeat 1 in pass 1;
then baseline repeat 2, the weakest profile and the candidate, rotated. The candidate runs
beside the baseline so that C-T-7 holds for the comparison that matters, and is not judged until
the stage is complete and the instrument decision is recorded (C-WE-D, C-WE-F). For the paired
saving of C-WE-F the candidate is paired with the baseline repeat of the same round on the same
item, the one nearest in time.

If the noise-floor result enlarges or changes the set (C-WE-E, C-WE-E2), an `amendment` record
adds items to the open cycle; every arm then owes trials on the new items under the same order
rule. Trials on a replaced item stay on record and are excluded from the decision by the item's
retirement event.

## D4.3 Construction cost and the fallback ladder

The elevation verdict requires that the design "carry the Q2 spike as its first build step and
name the directory-boundary fallback". The ladder, tried in this order by `doctor --deep`:

| Option | Shape | Per-trial cost | When | Verdict |
|---|---|---|---|---|
| A. Layered images, content-keyed; a trial factory starts from L3 | L0 and L1 once per pin; L2 once per repository environment; L3 once per (item, formula digest) | container start, credential injection, repository creation | spikes S1 and S2 pass | **Recommended** |
| B. Start each trial from L2 and run the factory initialisation at start | the bootstrap "may take a few minutes" by its own message (`$A/quickdocker.sh:714`) | A plus the initialisation | S1 fails (an initialised factory does not survive being imaged) | Fallback 1; the invariant holds unchanged |
| C. One container per lane; the factory root and the home directory restored from a snapshot before each trial | the assessment's "Fallback boundary" | a directory restore | A and B both fail | Fallback 2; weaker: long-running processes and the telemetry backend's own data persist (assessment, Self-Challenge, Candidate 0) |
| D. One factory, scrubbed between trials | — | none | never | REJECTED: `elevation_assessment.md`, Verdict "Required (Candidate 0)" |

Which rung a cycle used is `construction` in its manifest and part of every `start_digest`, so
trials built on different rungs are never compared.

What the per-trial cost does to the measurement: nothing. Busy time and wall-clock of a trial
run from `instance_start` to `instance_end` (data.md D2.3); construction and collection sit
outside that span and count only toward the cycle's wall-clock (AC-9.6). Build caches inside a
trial factory start cold for every row, which is equal for every row, where a reused factory
would hand later rows a warm cache [UNVERIFIED size of effect; assessment Q4 (iii)].

Caches and their keys (a wrong key here is a validity bug, not a slowdown):

| Cache | Key | Invalidated by |
|---|---|---|
| L1 | agentfactory commit, upstream `Dockerfile` and `quickstart.sh` content at that commit | a pin change |
| L2 | L1 digest, environment recipe digest | either |
| L3 | L2 digest, `start_tree`, formula digest, posture inputs | any |
| grader results | a run id unique per attempt and grade number | never reused: the SWE-bench harness returns the first verdict for a repeated run id (snapshot 8a) |
| dataset rows | dataset name and revision | a revision change |

Disk: the SWE-bench harness recommends 120 GB free (snapshot 8a) for its own images; L2 sizes
are [UNVERIFIED] until S8 builds one. `status` prints image and raw-store sizes. Images are
rebuildable and never hold a result, so pruning them is always safe.

GitHub operations: one repository created and one removed per attempt. Creation and deletion
limits for the sandbox owner are [UNVERIFIED] (spike S6); the first experiment of C-WE-E needs
one repository per run.

## D4.4 Sizes and statistics

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The formulae of C-WE-E as pure functions in the standard library, with the source's worked results as unit tests | `pairs_needed(disagree_rate, delta, alpha, power)`, `max_sd_for_gain(n, gain)` | No dependency. The item count is recomputed from the measured disagreement rate, as C-WE-E requires. The test for `pairs_needed` asserts the source's own example (a rate of 1 in 5 and a drop of 0.35 give 10) | **Recommended** |
| B. A statistics package in the control image | — | More tests available. A dependency for two closed-form expressions | Not recommended |
| C. Fixed sizes written into the manifest template | — | Nothing to compute | REJECTED: violates C-WE-E ("the item count is recalculated from the measured value before a candidate is judged") |

Rules are data with an id, evaluated by `decide` only when every slot of the stage is closed:

| Rule id | Source | Inputs |
|---|---|---|
| `instrument-v1` | C-WE-F stage 1, C-WE-D | planted-regression arm against baseline on C1 or C2; history-check grades (private, `seed` tier) |
| `screen-v1` | C-WE-F stages 2 and 3 | candidate pass counts on C1 and on C2 against the lower of the two baseline runs; median paired busy-time saving against `speed_gain_min` and against the largest baseline-to-baseline difference |
| `live-v1` | C-WE-F stage 4 | the prediction written before the first live run; per-profile figures from real issues, alternated by issue number |
| `promotion-v1` | AC-7.4 | pass counts, items the current best passed, median busy time against the current best's fastest trial, on tuning and held-out sets |
| `agreement-v1` | AC-8.4 | ranking of configurations on full-size tasks against the small set's |

`live-v1` is the one rule whose runs the harness does not make. Live issues are real work in
the operator's production factory, which this project never dispatches into (AC-1.3) and cannot
reach (C-ENV). The harness's part is to refuse a live decision without a prediction whose hash
predates it, to state the alternation (which profile an issue number gets), and to evaluate
figures the operator supplies in a private file under `$EVALS_PRO_DATA`; the tracked decision
holds the two outcomes and the counts only. How those figures are exported from the production
factory is a question for the operator.

`screen-v1` and `promotion-v1` are different rules from different sections of the source. The
profile decision of the worked example uses the first; a candidate produced by the improvement
loop uses the second. Where both could apply (a loop-produced configuration candidate for
`fable-implement`) the design requires both to pass, which can only make promotion rarer.

The three verdicts of the source's "Intended outcome" are derived from the rules, in this order,
so that exactly one is reported per agent and cycle: (3) the no-formula row's pass count on C1
is not below the lower of the two baseline runs, so the formula does not beat the bare model;
else (1) some cheaper profile passes `screen-v1`, and the sealed stage when it has run; else
(2) every cheaper profile lost quality or missed the speed bar. The order, and judging verdict 3
on C1 alone (the bare row writes no tests of its own to pin, so C2 is not comparable), are
proposals: the source states the verdicts but not how to choose between 3 and 1.

Spread (AC-4.4): per item and configuration, passes out of repeats and the minimum, median and
maximum busy time; per configuration, the median and range across items. A comparison is
computed only over items every compared configuration has finished (AC-4.3).

## D4.5 Caps, projection and normal stops

AC-2.3 needs the script to stop "by itself when the model reports the usage limit", and how
Claude Code signals that to an unattended run is not documented (snapshot fact 16).

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. `finished` as an allow-list, plus two stop signals: the documented limit messages found in a stalled attempt's transcript or pane, and a breaker on consecutive attempts that end without output | data.md D2.3 status table | Correctness does not depend on recognising the signal: an attempt cut off by the limit never reaches `instance_end`, so it is never scored. Recognition only decides whether to stop the run or try the next slot | **Recommended** |
| B. Ask the subscription how much is left before each trial | — | Would stop before wasting an attempt. A non-interactive query is NOT DOCUMENTED (snapshot 8b) | Not viable today |
| C. Pass a budget limit to Claude Code | `--max-budget-usd` | — | Not viable: whether it caps a subscription session is NOT VERIFIED (snapshot 8b), and `af` composes the `claude` command line itself (`$A/internal/session/session.go:757`) |

The form the limit message takes inside a transcript was not observable on this machine (no
local transcript holds one) [UNVERIFIED]; the message texts are those of snapshot 8b. The
breaker's count and the stall threshold are settings whose first values are chosen from the
spike's runs; the stall threshold must exceed the watchdog's own silence timeout (default 300
seconds, snapshot section 4) so the harness does not pre-empt agentfactory's recovery (C-T-5).

Time cap (AC-3.1) and "time over the cap" (AC-5.2) pull apart: killing at the cap makes the
second unmeasurable. So a trial has a cap (the failure threshold, per item and agent) and a hard
ceiling (`cap × hard_ceiling_factor`, a setting). A run that ends between them is `finished`,
failed, with its measured overrun; a run that reaches the ceiling is stopped, `finished`,
failed, with the overrun marked censored. A run past its cap that was idle (no request in
flight, no transcript activity) is `invalid infra:stall` instead (C-T-6).

Projection (AC-10.2): the count of pending slots is exact. Wall-clock and tokens are projected
from the cycle's own medians per item kind and configuration when they exist, else from the seed
data when `EVALS_PRO_DATA` is set, else printed as unknown. Caps (`--max-spend`, `--max-wall`)
are checked before each trial (api.md D1.1). List-price cost is tokens times a tracked,
versioned price table maintained from the provider's public list; a model missing from the
table is a refusal at admission, not a zero.

## D4.6 Raw-store growth

The source lists the size as not known.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Keep every bundle; print the store's size in `status` and at the end of each run | — | AC-6.3 and AC-7.1 keep working for old cycles. The operator prunes by deleting a cycle's directory | **Recommended** |
| B. Prune bundles older than N cycles automatically | — | Bounded disk. Silently removes what `/perfeval-agent` reads | Not recommended |
| C. Commit compressed bundles | — | Survives the machine | REJECTED: fails AC-6.1 (raw material "is never committed") |

## D4.7 Periodic work

All intervals count cycles, because a cycle starts only when the operator runs the script
(AC-2.1) and nothing may run on a timer.

| Requirement | Mechanism |
|---|---|
| Row choice (source, "How the rows are chosen") | a manifest holds the baseline, the no-formula row, and the next step down from today's profile, thinking level before model; the following step down enters the next cycle only if the previous one held quality. No grid is ever planned |
| AC-7.8 one loop step per run | a run that closes the last slot of the open cycle records the stage decisions, runs the improvement step, records its candidates and closes the cycle. The next run opens a cycle whose manifest lists those candidates beside the current best, and ends by promoting or rejecting each. A run never does both for the same candidate |
| AC-4.5 expensive agents last | agents carry a cost tier; `admit` refuses a configuration on a higher tier until a `decision` shows it held quality on a lower one |
| AC-8.4 full-size check | every `full_size_every` cycles the manifest adds the full-size items for the current best and the baseline; `agreement-v1` writes the result; an open disagreement makes `promotion-v1` refuse until an item admission or retirement dated after the disagreement is on record (the set "is revised") and a later agreement record passes |
| AC-8.5 refresh | every `refresh_every` cycles the run builds candidate items from the recently merged fixes of the configured source repositories, validates and pilots them in the same run, admits by the rule of data.md D2.5, and retires items every configuration passed in the same time |
| AC-8.7 baseline re-run | met by construction: every cycle runs the baseline on every item (AC-2.4, C-SEED-3). A drift table compares baselines across cycles and names any change of `claude_code_version`, model or `af_commit` between them |
| AC-8.6 one formula change | `formula_changes_per_agent`; a second candidate in one cycle is refused |

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D4.1 lanes | Easy between cycles, not within one | N is a manifest constant |
| D4.2 ordering | Moderate | changing it mid-cycle would break the property the order guarantees |
| D4.3 construction rung | Moderate | rungs are not comparable with each other; a change starts a new baseline |
| D4.4 rules | Difficult | "fixed in advance" is the point; a new rule is a new id, never an edit |
| D4.5 stop detection | Easy | no stored data depends on it |
| D4.6 retention | Easy | |

## Dependencies

Provides: `plan` order, stage rules and sizes (to D1, D2); lanes and the no-overlap rule for
grading (to D6); projections (to D3).

Requires: statuses and the manifest (D2); the credential model that bounds lanes (D5); the cost
of construction and of grading (D6).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R4.1 | The first experiment does not fit in one subscription week, so a stage spans a model or Claude Code change | High | the drift table of D4.7; `comparable` voids pairs whose held-constant fields differ, so the affected slots are run again |
| R4.2 | The usage-limit signal is missed and the run burns attempts until the breaker trips | Medium | the breaker; attempts ended this way are `invalid`, never scored |
| R4.3 | Scoping breadth-first to a stage is not what the operator meant | Medium | ask with the other readings; the alternative (sealed items in pass 1) contradicts C-WE-G |
| R4.4 | Hard items make L2 builds and grading slow enough to dominate the cycle | Medium | builds are cached by content; grading is outside the measured span |
| R4.5 | Repository creation is rate-limited | Medium | spike S6; one lane needs one creation per trial duration |
