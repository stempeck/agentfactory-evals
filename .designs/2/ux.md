# D3 — User Experience

The user is one operator at a terminal who starts a cycle and leaves (AC-2.1). Vocabulary is in
`api.md`; commands and flags are api.md D1.1. Console text below is illustrative: `<…>` marks a
value, and no figure is taken from the seed data.

Decision points: D3.1 setup, D3.2 console output of a run, D3.3 stop and resume, D3.4 the report
and the verdict, D3.5 the dashboard, D3.6 getting records into git, D3.7 refusal messages.

## D3.1 Setup

The lifted frame adds operator actions the source does not list: a sandbox GitHub identity
(Candidate 1 needs "an operator action") and a one-time spike per pin.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. `./evals doctor` checks every prerequisite; `run` refuses with the same lines | no prompt anywhere | Works with stdin closed. The operator learns each missing piece by running one read-only command | **Recommended** |
| B. A setup wizard inside `run` that asks for missing values | — | Friendlier the first time. A prompt in `run` blocks an unattended start | REJECTED: fails AC-2.1 ("runs it with nobody present") |
| C. A README checklist only | — | No code. Nothing verifies that the trial token cannot reach a real repository | Not recommended: leaves AC-1.3 to the operator's care |

What the operator does once, in the order `doctor` reports it:

| # | Action | Why | `doctor` line when missing |
|---|---|---|---|
| 1 | install and start a container runtime | AC-1.2; the one prerequisite beyond the operating system (verification reading 2) | `runtime: not found. Install Docker, or set EVALS_RUNTIME.` |
| 2 | run `claude setup-token` where a browser is available and save the token to a file | AC-10.1; the documented way to run on a subscription in a container (snapshot 8b) | `subscription token: EVALS_CLAUDE_TOKEN_FILE is unset.` |
| 3 | create the sandbox owner and a token that reaches only it | AC-1.3; Candidate 1 | `sandbox: EVALS_SANDBOX_OWNER is unset.` or `sandbox token can push to <real repo>: refused.` |
| 4 | optionally set `EVALS_PRO_DATA` | C-SEED-6 | `seed data: not set (seed-tier tests and seed starting values are skipped).` |
| 5 | nothing: the first `./evals` after a pin change runs the spike before the cycle (integration.md D6.2). `./evals doctor --deep` runs it on demand | the spike of the elevation verdict; AC-INC-1's "a fresh checkout runs one cycle with nobody present" | `spike: no passing record for af <commit> / claude <version> (the next run will make one).` |

The spike spends subscription tokens (it runs one small trial end to end). The `plan` line of a
run that will make one says so, and `doctor --deep` is the only `doctor` mode that spends.

## D3.2 Console output of a run

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Line-oriented log, one line per event, a fixed final line | below | Readable live and in a log file hours later; greppable; no terminal control codes | **Recommended** |
| B. A live progress display (bars, redrawn table) | — | Pleasant when watched. Nobody is watching (AC-2.1), and redraws corrupt a captured log | Not recommended |
| C. Silent; state only in `var/status.json` | — | Clean. AC-10.2 requires printed figures | REJECTED: fails AC-10.2 ("The script prints …") |

```
$ ./evals
preflight  ok   runtime <name version> | af <commit> | claude <version> | spike passed <date>
cycle      <cycle_id> open, resumed | stage: instrument
plan       <N> trials: <n1> baseline pass 1, <n2> baseline pass 2, <n3> planted regression, <n4> candidate | lanes 1
projected  <N - done> trials remain | wall-clock: unknown until measured (seed estimate: <t>)
orphans    none
[ 18/<N>]  <item_id>  <config name>  r1  started <hh:mm>
[ 18/<N>]  <item_id>  <config name>  r1  finished pass | c2 <share> | busy <t> | wall <t>
[ 19/<N>]  <item_id>  <config name>  r1  invalid infra:network | will be attempted again
…
used       this run: <tokens> output tokens | list-price <amount> | wall <t>
STOP reason=usage_limit cycle=<cycle_id> done=<n>/<N>
next       ./evals   resumes at trial <n+1>
```

The `plan` and `projected` lines are AC-10.2's projection; `used` is its closing figure; the
`STOP` line is the machine-readable end (api.md D1.7). A normal stop and a completed cycle look
the same except for `reason`, and both exit 0 (AC-10.3).

When a stage of C-WE-F closes, the run prints its decision and the values each condition took,
never a bare pass or fail. When the instrument stage fails it prints
`STOP reason=instrument_not_fit` and the check that failed, because "the set is not fit to judge
anything" is a result the operator must see first.

## D3.3 Stop and resume

"The operator can stop it at any time" (AC-2.3). What a stop does to a trial that is running:

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Stop now: the in-flight attempt is recorded `interrupted`, what it wrote is sealed as a partial bundle, its factory and repository are removed, the slot stays open | first `SIGINT` or `SIGTERM` | Spending stops at once. The interrupted attempt's tokens are spent for nothing | **Recommended as the default** |
| B. Drain: start nothing new, let in-flight trials finish | the operator creates the file `var/stop-after-trial`; the run removes it when it stops | Wastes nothing. "At any time" can then mean an hour or more | Recommended as the opt-in |
| C. Pause the trial factory and continue the same trial on the next run | `docker pause` | Wastes nothing and stops spending. The trial's wall-clock and busy time then span the pause, and a session idle that long is the stall C-T-6 calls invalid | REJECTED: violates C-T-6 (a trial touched by a long no-progress period "is invalid and is run again") |

The second and later runs need no memory from the operator. `./evals` with no arguments reads
the open cycle and continues (AC-2.5). Before planning it reconciles the journal:

| Found | Action | Line printed |
|---|---|---|
| a trial factory whose run has `instance_end` but no record | collect, grade, record as `finished` | `orphans   <trial_id>: finished while unattended, collected` |
| a trial factory still running (the control container died, the trial did not) | adopt it and wait | `orphans   <trial_id>: still running, adopted` |
| a trial factory exited or missing | record `interrupted`; remove what is left | `orphans   <trial_id>: lost, slot reopened` |
| a trial repository with no factory | remove | `orphans   <owner>/<repo>: removed` |

So a host reboot or a killed terminal costs at most the attempts that were in flight, and never
repeats a finished one.

## D3.4 The report and the verdict

C-WE-Z: the first decision must not wait for the dashboard.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. A generated Markdown report per cycle, printed at the end of a run and written beside the records | `results/<cycle_id>/report.md` | Increment 1 reaches its decision with it alone; reviewable in a pull request; built only from tracked records | **Recommended** |
| B. The dashboard as the only view | — | One artefact | REJECTED: violates C-WE-Z (the dashboard is a later increment and is "not needed for this decision") |
| C. A spreadsheet export | CSV | Familiar. Loses the claim limits and labels that must travel with the numbers | Not recommended |

Per agent the report holds, in this order:

1. The table of the source's "What a run produces": one row per configuration with hard items
   solved, the share of its own tests that pin its change, time per run and tokens per run; each
   cell shows the median and the spread across repeats (AC-4.4), and each row is named from what
   ran (api.md D1.5).
2. The verdict: exactly one of the three in the source's "Intended outcome", or
   `no verdict: stage <name> incomplete (<n>/<m> trials)`. No decision is printed while a stage
   has unfinished slots (C-WE-F).
3. The same table split per repository, and a line naming the repositories the verdict rests on
   (AC-8.3).
4. Labels: `set unproven` until an AC-8.4 agreement is on record (AC-3.9); `pre-cutoff public
   items: same-model comparison only` where it applies (C-WE-G, C-WE-E2).
5. The claim limits of C-WE-H as fixed text with the cycle's own numbers filled in: the smallest
   loss the screen could have seen, the defect kinds the grader does not see, and "nothing is
   claimed for repositories, task sizes or agents not run".
6. Conditions: counts of invalid, void and interrupted attempts by reason; respawns and fidelity
   flags per configuration (C-T-4, C-T-5); the per-step breakdown of the median run (C-T-11).

## D3.5 The dashboard

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One self-contained static HTML file with inline data, inline SVG charts and no external request | `dashboard/index.html`, written by `./evals report` | Opens from disk with networking off (AC-9.1 as read in verification.md). Charts are simple scatter and line plots, drawn by the generator | **Recommended** |
| B. Static HTML that loads a chart library from a CDN | — | Richer charts for less code. Blank without a network | REJECTED: fails AC-9.1 (must be "viewable by opening it locally") |
| C. Static HTML with a chart library vendored into the repository | — | Richer charts offline. Third-party code to licence and update | Viable, not recommended |
| D. A local web application | — | Interactive queries | REJECTED: fails AC-9.1 ("No service has to be running") |

Contents, each traced to its AC:

| View | Content | AC |
|---|---|---|
| Leaderboard, one per agent kind | scatter: quality on one axis, wall-clock on the other, one point per configuration, the baseline and the current best marked by shape and by text | AC-9.2 |
| | agents of different kinds never share a chart or a ranking; the page has no cross-kind table | AC-9.3 |
| Agent page | trend lines of quality, busy time and cost across cycles; the current best; every candidate with `promoted` or `rejected: <condition that failed and its value>` | AC-9.4 |
| Trial list | each trial links to its tracked record file, and to the local bundle path, shown as available or absent on this machine | AC-9.5 |
| Cycle page | tokens, list-price equivalent and wall-clock used; trials done out of planned; attempts by status | AC-9.6 |
| Every page | the `unproven` banner, the repository list and the claim limits of D3.4 | AC-3.9, AC-8.3, C-WE-H |

## D3.6 Getting records into git

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The script writes records and the dashboard into the working tree; the operator commits and pushes | closing line: `records   <n> new files under results/ — review, then git add results dashboard` | The operator sees what is published. Until they push, the records are on one machine | **Recommended** |
| B. The script commits locally and never pushes | — | Records survive a `git clean`. The control container needs a git identity | Viable |
| C. The script commits and pushes | — | AC-6.5's survival of records needs no operator. Publishes to a public repository with nobody present, and puts a credential for a real repository beside the harness | Not recommended |

The pre-push hook (`./evals check-private`) is installed by `doctor`, which reports
`pre-push hook: missing` until it is (C-SEED-5).

## D3.7 Refusal messages

One template (api.md D1.7): what was refused, the rule, the one command that fixes it.

```
refused: trial token can push to stempeck/agentfactory-evals
rule:    AC-1.3 (a trial never writes to a real repository)
fix:     point EVALS_SANDBOX_TOKEN_FILE at a token of the sandbox owner; then ./evals doctor
```

```
refused: 4 non-baseline slots selected while 3 first-baseline slots are pending
rule:    AC-2.4 (breadth first)
fix:     ./evals            (runs the pending baseline slots first)
```

```
fault:   bundle for <trial_id> could not be sealed (credential scan: 1 hit in transcripts/…)
kept:    trial factory <container> and repository <owner>/<repo> were NOT removed
fix:     ./evals status     (lists what was kept and why)
```

A fault that leaves a trial factory in place says so, because the default of every other path is
removal and the operator would otherwise not look for it.

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D3.1 setup by `doctor` | Easy | messages only |
| D3.2 console format | Moderate | the `STOP` line is scripted against |
| D3.3 stop semantics | Easy | no stored data depends on it |
| D3.4 report | Easy | regenerated from records |
| D3.5 dashboard | Easy | regenerated from records |
| D3.6 operator commits | Easy | |

## Dependencies

Provides: the report and dashboard contents (to D2, as queries its records must answer); the stop
contract (to D4, D6).

Requires: commands, exit codes and the `STOP` line (D1); labels, statuses and decisions (D2);
stage rules and projections (D4); the preflight checks behind `doctor` (D5, D6).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R3.1 | The operator never creates the sandbox identity and runs with their own token | High | `run` refuses when the trial token can push to either real repository (D5.2); there is no override flag |
| R3.2 | Records are never pushed and are lost with the machine | Medium | the closing line counts unpushed record files on every run |
| R3.3 | An "unproven" set is read as proven | Medium | the banner is on every page and in every report until an AC-8.4 record exists |
| R3.4 | The default stop throws away an attempt that was nearly done | Low | the drain opt-in; `status` shows each in-flight trial's elapsed time before the operator decides |
