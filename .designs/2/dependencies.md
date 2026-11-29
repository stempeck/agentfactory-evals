# dependencies.md — Component dependencies and build order

Every component is a proposal; the repository holds no code (snapshot section 1). Module names
are those of integration.md D6.9; decision ids are those of the dimension files.

## Component dependencies (code level)

A module may import only from rows above its own.

| Layer | Module | Owns | Imports |
|---|---|---|---|
| 0 | `settings` | the one loader, including `EVALS_PRO_DATA` (C-SEED-6) | — |
| 0 | `schema` | record, item, configuration, `StartSpec` and bundle-manifest schemas with versions | — |
| 1 | `parsers` | native step records, transcripts by version, recovery log, report envelope | `schema` |
| 1 | `plan` | `plan`, `next_slots` (pure) | `schema` |
| 1 | `privacy` | marker check, credential redaction and scan | `settings` |
| 1 | `runtime` | the only functions that call the container CLI: build, create, exec, stream in and out, remove | `settings` |
| 1 | `github` | trial repository create, seed, issue, remove; preflight probes; the delivery call | `settings` |
| 1 | `store` | immutable tracked records, the journal, bundle files | `schema`, `settings` |
| 2 | `identity` | `identity`, `comparable`, busy time, volume | `parsers`, `schema` |
| 2 | `items` | item records, split manifest, events, admission computed from events | `schema`, `store` |
| 2 | `configs` | configuration records, `admit` | `schema`, `store` |
| 3 | `rules` | sizes, `decide` for each rule id, `guard` (all pure) | `schema`, `identity` |
| 3 | `constructor` | image keys and builds, `start`, assertions, `destroy` | `runtime`, `github`, `items`, `configs`, `store` |
| 3 | `graders` | C1 through the pinned harness, C2, C3; later kinds | `runtime`, `items`, `store` |
| 3 | `view` | the analysis container and the one-trial breakdown | `runtime`, `items`, `store` |
| 4 | `runners` | `af_sling`, `bare_claude` | `constructor`, `runtime`, `parsers` |
| 4 | `collect` | member streaming, sealing | `runtime`, `store`, `privacy` |
| 4 | `report` | Markdown report, dashboard | `store`, `rules` |
| 5 | `item_ops` | `item validate`, `item pilot` | `items`, `graders`, `runners`, `collect`, `constructor` |
| 5 | `improve` | the improvement session, candidates | `view`, `rules`, `configs`, `store`, `runtime` |
| 5 | `deliver` | the AC-7.7 pull request | `github`, `store`, `privacy` |
| 5 | `doctor` | static preflight and the spike S1 to S10 | `runtime`, `github`, `constructor`, `runners`, `collect`, `graders`, `view` |
| 6 | `cycle` | the orchestrator: reconcile, plan, run, grade, record, decide, improve, report | everything above |
| 7 | `cli` | the command surface of api.md D1.1 | `cycle`, `item_ops`, `doctor`, `report`, `privacy` |

Outside the package: the host shim `evals` (depends on a container runtime only); the control
image (Python, the pinned grading harness, the container CLI); the factory images L0 to L3 and
the egress proxy image.

External dependencies, each pinned or probed:

| Dependency | Pinned by | Used by |
|---|---|---|
| agentfactory | `agentfactory.pin` (commit id) | L0, L1, L3; the analysis container |
| Claude Code | the agentfactory pin (`/home/dev/projects/agentfactory/quickstart.sh:105`) | trial factories; the improvement session |
| the SWE-bench harness | version 5.0.2 and a hash in the control image (snapshot 8a) | `graders` |
| datasets of items | dataset name and revision on each item | `items`, `graders` |
| GitHub | the sandbox organisation and its credential; probed by preflight | `github` |
| a container runtime | probed by the shim | everything |

## Circular-dependency check

The table is layered, so the import graph is acyclic by construction. Three places where a cycle
would have formed, and how each is cut:

1. Items and graders. Validating an item needs a grader, and a grader needs the item record. Cut:
   `items` holds records and computes admission from events only; running a validation or a
   pilot lives in `item_ops`, three layers up.
2. Rules and identity. `decide` must refuse comparisons that `comparable` voids, and `comparable`
   is defined over identity. Cut: `rules` imports `identity`; `identity` imports no rule.
3. The spike and the cycle. `run` makes the spike record when none exists. Cut: `cycle` imports
   `doctor`; `doctor` imports no part of `cycle` and runs its one small trial through
   `constructor`, `runners` and `collect` directly.

At the data level there is one deliberate loop, across runs and not within one: a cycle's
bundles feed the improvement step, whose candidate enters the next cycle's manifest (AC-7.8).
It is broken by the manifest being written once: a cycle never reads a candidate produced from
its own results.

Image layers are a chain (L0, L1, L2, L3). L2 depends on L1 so that the environment is built on
the toolchain's base; a pin change therefore rebuilds every L2.

## Build order (critical path)

"CP" marks the critical path to the first cycle. Steps without it can proceed in parallel from
the step named.

| # | Step | Needs | Exit test | CP |
|---|---|---|---|---|
| 0 | Operator: container runtime; subscription token; sandbox organisation, its scoped credential and the probe repository; answers to the open readings | — | `./evals doctor` passes its static checks | CP |
| 1 | Shim, control image, `settings`, `cli` skeleton, test tiers, continuous integration | 0 (for the container tier only) | `./evals test --tier unit` on Linux and macOS | CP |
| 2 | `privacy`: the marker file, `check-private`, the pre-push hook | 1 | a planted marker fails the hook. Done before any other code is pushed (C-SEED-5) | CP |
| 3 | The pin; L0 and L1; **spike S1** | 1 | a container from an imaged factory answers `af root` with empty state | CP |
| 4 | `runtime`, `github`, minimal `constructor`; **spikes S2, S6**; the egress proxy and **S5** | 3 | an unattended session makes its first request; the preflight probes pass | CP |
| 5 | `schema`, `store`, `plan`, the pure part of `rules` (sizes, `instrument-v1`, `screen-v1`) | 1 | property tests of order and resume on a simulated runner | from 1 |
| 6 | `af_sling`, `collect`; **spikes S3, S4**; synthetic fixtures of the captured record shapes | 4 | one small trial reaches `instance_end`; a sealed, complete bundle exists; the factory and repository are gone | CP |
| 7 | `parsers`, `identity`, finalised against step 6's shapes | 5, 6 | a trial record is produced from the step 6 bundle; a fast-speed fixture voids | CP |
| 8 | `graders`: the harness wrapper and **spike S7**; C2; C3 | 4, 5 | a known instance resolves with its reference fix; C2 on a synthetic two-hunk change | CP |
| 9 | One environment recipe; L2, L3; **spike S8**; `item_ops`; the first admitted items | 4, 8 | the admission cross-check passes for each item, under the egress policy | CP |
| 10 | `cycle` with reconciliation; `report` in Markdown | 5, 6, 7, 8 | a cycle killed mid-trial resumes with no finished slot repeated | CP |
| 11 | `view`; **spike S9**; `./evals perfeval` | 5, 6 | the skill produces a Verdict from stored bundles with every trial factory removed | CP (AC-INC-1) |
| 12 | The split manifest and the sealed stage | 9, 10 | `plan` refuses a sealed item outside its stage, and a second time | before the first decision |
| — | **Increment 1 complete**; the first experiment of C-WE-E can run | 0 to 12 | AC-INC-1's four conditions | |
| 13 | `configs` with `admit`, repeats, `bare_claude`, the dashboard | 10 | AC-INC-2 | |
| 14 | `improve` and **spike S10**; `guard`; `promotion-v1`; restore; lineage; `deliver` | 11, 13 | AC-INC-3 | |
| 15 | Later graders and the chained trial; full-size items and `agreement-v1`; refresh | 13 | AC-INC-4 | |

Two placements differ from the increment table of the source and are raised for synthesis:

- The sealed stage (step 12) is built in increment 1, although "the held-out set" is listed
  under increment 3. The first decision's rule has a sealed stage (C-WE-F stage 3) and C-WE-Z
  says that decision does not need the loop; so the split and the stage come early, and
  increment 3 adds their use by promotion.
- `bare_claude` is placed in increment 2 with the other configurations. The source's outcome
  says the bare-model row "is always included", while C-WE-E's count of runs for the first
  experiment does not include it. If the operator wants it in the first experiment it moves to
  step 6, and it needs no spike beyond S2.

## Risks on the critical path

| Step | Risk | Severity | What it blocks | Mitigation |
|---|---|---|---|---|
| 0 | The reading that a container runtime is an allowed prerequisite is refused (api.md R1.1) | High | everything | no design satisfies AC-1.2 without one; ask before step 1 |
| 0 | No credential type confines writes to the sandbox organisation (security.md R5.1) | Critical | step 4 onward | spike S6 runs first among the spikes; if it fails no cycle starts. The only other lock is path-level egress filtering (security.md D5.4-C), which would itself have to be verified first |
| 3, 4 | An imaged factory does not start cleanly, or the session is not unattended (integration.md R6.1) | High | step 6 | the ladder of scale.md D4.3: initialise at start, then the directory snapshot |
| 6 | `instance_end` is not written as expected, or the watchdog cannot run alone (data.md R2.2, integration.md R6.5) | Medium | step 7 | S3 captures the shapes before `parsers` is finalised; posture B |
| 8 | The grading harness does not run on the operator's architecture (integration.md R6.3) | High | step 9 | local image builds; else an x86_64 host for grading |
| 9 | No shortlisted repository's suite runs in L2, or the two environments disagree (integration.md R6.2) | High | the item set, hence AC-INC-1 | option B per repository; a different repository; this is where the open question of C-WE-G is settled |
| 9 | The repositories that supply the items are still open in the source | High | the item set | integration.md D6.10 shortlist; the operator's choice |
| 10 onward | The weekly limit ends runs before a stage completes (scale.md R4.1) | High | the first decision's date, not its validity | resumable cycle; the drift table |
| 11 | The skill does not run against a constructed view (S9) | Medium | AC-INC-1 condition four | integration.md D6.6 option B |

Not on the path to the first cycle but needed before it is trusted: the `forbidden_refs` scan
(security.md D5.4-A) ships with step 6, since it reads the same transcripts the bundle holds.
