# conflicts.md — Cross-dimension conflict matrix

Legend: (none) no conflict; **T** tension, a trade-off was needed; **X** direct conflict, a
resolution was required. Each cell compares the recommended options of the two dimensions.
Decision ids (D1.1 and so on) are those of the dimension files.

| | API | Data | UX | Scale | Security | Integration |
|---|---|---|---|---|---|---|
| **API** | — | T1 | (none) N1 | T2 | T3 | T4 |
| **Data** | T1 | — | T5 | T6 | T7 | T8 |
| **UX** | (none) N1 | T5 | — | T9 | T10 | T11 |
| **Scale** | T2 | T6 | T9 | — | T12 | T13 |
| **Security** | T3 | T7 | T10 | T12 | — | **X1** |
| **Integration** | T4 | T8 | T11 | T13 | **X1** | — |

Fifteen pairs: thirteen tensions, one direct conflict, one pair with none. That so few pairs
are free is a consequence of the frame: the harness measures a system it does not own, under a
privacy wall, on a rationed budget.

## (none) cells

**N1 — API × UX.** The UX recommendations add no interface of their own: every operator action
is a command, flag or setting of api.md D1.1 and D1.6, and every message uses the template and
`STOP` line of api.md D1.7. The one mechanism outside the command surface, the drain file of
ux.md D3.3, is read by `run` and changes no stored data, so nothing in either file constrains
the other.

## Tensions

**T1 — API × Data: flags against an immutable manifest.**
Nature: `--repeats`, `--lanes` and selectors are per-invocation; the manifest is written once
(data.md D2.3). Impact: a flag passed on a resumed cycle could silently change what the cycle
is. Options: let flags amend the manifest; ignore them on resume; refuse them on resume. Chosen:
manifest-shaping flags apply only when a cycle opens and are refused afterwards; selectors filter
which pending slots a run executes and never alter the plan (api.md D1.1). Rationale: C-WE-F
needs the plan "fixed before the runs".

**T2 — API × Scale: caps and lanes.**
Nature: a cap could be enforced by stopping a running trial; Scale wants no trial wasted and
lanes fixed for a cycle. Impact: overshoot of one trial per lane. Options: stop at the cap; check
between trials. Chosen: check between trials and state the overshoot (api.md D1.1). Rationale: a
stopped trial is spent budget with no result, and AC-2.5 asks for a cap, not a hard limit.

**T3 — API × Security: the control container holds the runtime socket.**
Nature: the host boundary of api.md D1.2 needs sibling containers; the socket is root-equivalent
on the host. Impact: any code in the control container can reach the host. Options: harness on
the host (rejected: AC-1.4); a rootless or remote runtime (an extra tool); restrict what runs in
the control container. Chosen: only harness code runs there, no model session ever does, and
trial factories and the analysis container get neither socket nor mount (security.md D5.1).
Rationale: the untrusted party is the agent, and it never shares a container with the socket.

**T4 — API × Integration: two homes for a profile.**
Nature: api.md D1.5 makes configurations immutable records; profiles for four of the five rows
already exist in the tracked `models.json` (snapshot fact 11), which Integration leaves alone as
the developing factory's file. Impact: the two can drift. Options: read `models.json` (rejected,
D1.5-A); copy once into configuration records. Chosen: configuration records are the only source
for a trial; a trial factory's `models.json` is written by `Constructor` from the record.
Rationale: AC-7.6 needs an identity that cannot change under a lineage.

**T5 — Data × UX: reasons without free text.**
Nature: tracked records have no free-text field (data.md D2.2); the dashboard must say "why each
was promoted or rejected" (AC-9.4). Impact: a reason cannot be a sentence in a record. Options:
allow a text field; store reasons as an enumerated condition plus its values. Chosen: the latter;
sentences are produced when the report is rendered (ux.md D3.5). Rationale: one free-text field
is the hole C-SEED-4 warns about.

**T6 — Data × Scale: an immutable manifest against a set that the noise floor may change.**
Nature: C-WE-E recalculates the item count and C-WE-E2 replaces items after the noise-floor run;
the manifest cannot be edited. Impact: without a mechanism the cycle would have to restart and
re-run its baseline. Options: a new cycle; an editable manifest; add-only amendments. Chosen:
`amendment` records that add items, with retirement events excluding replaced ones
(scale.md D4.2). Rationale: C-SEED-3 wants the candidate judged against the baseline of the same
cycle, and no finished trial may be repeated.

**T7 — Data × Security: native bundles against credential removal, and where private bundles live.**
Nature: bundle members are kept native (C-SEED-1's intent for formats), but a transcript may
hold a credential the agent printed (AC-6.4); and a private item's bundle holds private source.
Impact: either a stored credential or an altered file; either private source outside `pro-data/`
or writes into it. Options: fail the trial on any hit; redact. Chosen: redact exact secret
values and credential-shaped strings with a counted placeholder, then re-scan
(security.md D5.7); write private-item bundles under `$EVALS_PRO_DATA/raw/` (data.md D2.5).
Rationale: AC-6.4 is absolute; a placeholder does not change any field a parser reads; AC-1.5
says private material "lives only in `pro-data/`".

**T8 — Data × Integration: identity from the run's records against a runner that writes none.**
Nature: `identity` projects from step records (Candidate 2); the no-formula row runs outside any
factory and has only a transcript (integration.md D6.3). Impact: a required identity block
cannot be filled the same way for every row. Options: run the bare row inside a factory
(rejected: C-WE-E2); make the required set depend on the runner. Chosen: the latter; the bare
row's agentfactory fields are null by definition, its prompt-template digest stands in for the
formula digest, and the report names the runner. A second point in this pair: native records are
never renamed, so the view builder refuses a set with colliding instance ids rather than
rewriting them (integration.md D6.6). Rationale: a null that is defined is honest; a factory
around the bare model is not "no formula".

**T9 — UX × Scale: "stop at any time" against a wasted attempt.**
Nature: stopping now discards the in-flight attempt's tokens; draining can take as long as a
trial. Chosen: stop now by default, drain as the opt-in (ux.md D3.3). Rationale: AC-2.3's wording
is about the operator's control; the budget argument is the operator's to make each time. A
second point: AC-10.2's projection is exact for trial counts and "unknown until measured" for
time and tokens (scale.md D4.5), since printing a seed-derived figure as an estimate would
contradict C-WE-E2's warning that it is a floor.

**T10 — UX × Security: setup friction.**
Nature: Security adds a sandbox organisation, a scoped token, a probe repository and a preflight
with no override. Impact: the first cycle is further away. Options: an override flag; a warning
instead of a refusal. Chosen: neither; `doctor` names each missing piece and its remedy
(ux.md D3.1). Rationale: the failure this prevents is an issue filed on a real repository, which
cannot be undone.

**T11 — UX × Integration: "a fresh checkout runs one cycle" against a spike that must come first.**
Nature: the elevation verdict makes the spike the first build step; AC-INC-1 wants one unattended
command. Options: a separate mandatory command; fold the spike into `run`. Chosen: `run` makes
the spike record itself when none exists for the current pins and stops with exit 2 if a
required spike fails (api.md D1.1). Rationale: one command, and no cycle on an unproven
construction.

**T12 — Scale × Security: lanes against one sandbox credential.**
Nature: with one token, a trial can read every repository of the sandbox organisation, including
a concurrent trial's. Two trials of the same source repository at different starting commits
would expose the later history to the earlier one. Impact: hindsight between concurrent trials,
which the invariant's word "later" does not literally cover. Options: one lane; a scheduler rule
that concurrent trials never share a source repository; a token per trial repository
(security.md D5.2-D). Chosen: one lane by default; the scheduler rule when lanes exceed 1; D5.2-D
as the stronger form once its token lifetime is verified. Rationale: AC-3.7 is about what a
trial can see, whoever wrote it. A second point: every attempt voided for a hindsight hit costs a
re-run from the weekly limit; that cost is accepted and reported (ux.md D3.4 item 6).

**T13 — Scale × Integration: construction and a second environment against cycle length.**
Nature: an image per item and formula, a repository per attempt, a grader that does not overlap
a trial, and an environment built twice (L2 and the grader's image). Impact: wall-clock and disk
per cycle rise. Options: reuse factories (rejected by the elevation verdict); overlap grading;
accept the cost. Chosen: accept it; content-keyed caches make it mostly one-off, and the measured
span excludes it (scale.md D4.3). Rationale: AC-2.2 ranks duration below a true baseline.

## Direct conflict

**X1 — Security × Integration: the agent must reach GitHub, and a trial must see nothing later than its start.**
Nature: C-T-12 requires a GitHub remote and `gh` for the pull request, so GitHub stays reachable
from a trial factory (integration.md D6.5). AC-3.7 and C-T-16 require that a trial see no later
commit, pull request or issue. The upstream public repository of every public item is on the
same host and is readable with any token or none. No network rule that distinguishes the two can
be applied at the host level.
Impact: a trial can fetch the merged fix; a pass would then measure retrieval.
Resolution options: (1) no egress to GitHub: violates C-T-12. (2) Path-level filtering through a
TLS-intercepting proxy: closes the channel, changes the agent's environment, unverified.
(3) Detect and void: scan the trial's tool inputs and web-tool results for the item's
`forbidden_refs`. (4) A host allow-list that closes everything except the model provider and
GitHub.
Chosen: (3) and (4) together (security.md D5.4-B), with (2) held ready if detection reports
hits. The residual is stated: GitHub reads are detected after the fact, not prevented.
Rationale: (3) is the only control that also covers server-side search and needs nothing the
spike has yet to prove; (4) removes the channels that can be removed without touching C-T-12. A
voided attempt is re-run, so a leak costs budget, not validity.

## Elevation-level conflicts

New abstractions and components, checked against the recommendations of the other dimensions.

| New component (proposed by) | Checked against | Finding |
|---|---|---|
| `Constructor` and the trial factory (API D1.3, Security D5.1, Integration D6.2) | Scale D4.3 | No conflict. The cost is outside the measured span, and the fallback ladder keeps the invariant on its first two rungs; the third is named weaker and recorded in `start_digest` |
| The trial repository per attempt (Security D5.2, Integration D6.3) | Scale D4.3; UX D3.3 | Tension only: creation rate is unverified (S6); orphans are reconciled from the journal |
| The control container with the socket (API D1.2) | Security D5.1 | T3 |
| The egress proxy (Security D5.4) | Integration D6.2 | A conflict found and resolved here: a suite that downloads at test time would pass admission and fail in a trial. Admission now runs the suite under the trial's egress policy (integration.md D6.2). Image builds are not behind the proxy; they hold no credential and precede every trial |
| `identity` and `comparable` (API D1.3, Data D2.3; Candidate 2) | Integration D6.3 `bare_claude` | T8 |
| The analysis container (Integration D6.6) | Security D5.6; the skill's own rule against running `claude` in a factory environment | No conflict: the view holds copies, the session uses its own configuration directory, and the same builder serves the tuning-only rule |
| A credential that cannot write outside the sandbox (Security D5.2-C) | Integration D6.8 delivery | No conflict, and a dependency made explicit: delivery cannot use that credential, so a second one is required, which is the assessment's Candidate 1 |
| Lanes as a manifest constant (Scale D4.1-B) | Security D5.2; the invariant's wording | T12. The invariant should be read as "readable by another trial", not only "a later trial" |
| The spike gate (Integration D6.2) | UX D3.1; AC-INC-1 | T11 |
| `amendment` records (Scale D4.2) | Data D2.2 | No conflict: an amendment is a new file and adds only |
| The watchdog in the trial factory (Integration D6.7-A) | Scale D4.5 stall detection | No conflict once the harness's stall threshold exceeds the watchdog's silence timeout; otherwise the harness would void runs agentfactory was about to recover |
| The conservative `guard` (API D1.3) | Integration D6.6 (what the skill may edit) | Tension: the guard also rejects title and description changes, which the skill's own rules tell it to keep consistent. Accepted: a candidate that needs them is rejected with that reason and reported, not silently narrowed |

Two findings change how an offered candidate of the assessment should be read, and are raised
for the synthesis rather than settled here:

1. Candidate 1 eliminates its category only for a credential type that cannot write to a public
   repository outside its owner (security.md D5.2). Disjoint identities alone leave an issue on
   any public repository possible.
2. Candidate 2's stated exception, that request speed is visible only through the telemetry
   backend, does not hold on Claude Code 2.1.322: the response records of a transcript carry it
   (data.md D2.3). The exceptions that remain are the harness's own fields.
