# D2 — Data Model

Vocabulary and path shorthand are in `api.md`. Nothing here exists yet; every path and field is a
proposal. No option below uses a database server, SQL or a migration: the source asks for files
in a repository (AC-6.1) and a git-ignored local directory.

Decision points: D2.1 the start state as data, D2.2 tracked record storage, D2.3 record kinds and
the trial record, D2.4 the raw bundle, D2.5 items and the split, D2.6 formula versions and
lineage, D2.7 seed data and starting values.

## D2.1 The start state as data

The lifted frame needs one datum that says what a trial started from.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. `StartSpec`: an allow-list manifest, hashed to `start_digest` | every input of `Constructor.start` (api.md D1.4) with its digest | The invariant becomes checkable: two attempts of a slot must have equal `start_digest`; an input not in the spec is a defect. Costs one more digest per record | **Recommended** |
| B. A scrub log: the locations cleaned and verified empty before each trial | — | Records effort, not state; the location list belongs to agentfactory (`$A/internal/config/paths.go:13-82`) and is open | REJECTED: `elevation_assessment.md`, Verdict "Required (Candidate 0)" (a scrub is a deny-list over an open set) |
| C. The image tag alone | `evals-item:<name>` | Tags are mutable, and run-time inputs (profile, task, repository seed) go unrecorded | Not recommended: leaves C-T-17's checkout commit and input digest unrecorded |
| D. A hash of every file in the container at start | — | Strongest evidence; slow, and unstable under timestamps | Not recommended |

`StartSpec` fields: `construction` (the rung of scale.md D4.3 in use); `image_digest` (L3); its
build inputs `af_commit`, `claude_code_version`,
`env_digest` (L2 recipe), `start_tree` (git tree id of the item's starting state),
`formula_digest`, `posture_digest` (digest of the trial factory's `startup.json`, `factory.json`
and gate switches as constructed); and the run-time inputs `profile` (the environment map
written), `task_digest`, `repo_seed_commit`, `egress_policy_id`. Credentials are inputs but are
recorded only as "present", never by value or digest.

`input_digest` passed to `af sling --input-digest` is the hash of (`item_id`, `start_tree`,
`task_digest`). It is the same for every configuration of an item, which is what C-T-17 needs
held equal.

## D2.2 Tracked record storage

AC-6.1: "append-only with a versioned schema and are never rewritten".

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. JSONL files appended in place | `results/<cycle>/trials.jsonl` | Few files. Appending modifies a tracked file, so "never rewritten" needs a prefix check; concurrent lanes need a lock; merges conflict | Viable |
| B. One immutable JSON file per record | `results/<cycle>/trials/<trial_id>.json` and siblings | "Never rewritten" becomes "files under `results/` are only ever added", which one git command checks (`git diff --diff-filter=MD` over `results/` must be empty; run by `check-private` and the pre-push hook). No lock, no merge conflict. A dashboard link per trial (AC-9.5) is a file link. More files | **Recommended** |
| C. A SQLite file in the repository | — | Queries are easy. The file is rewritten in place on every insert | REJECTED: fails AC-6.1 ("never rewritten") |
| D. CSV | — | Opens anywhere; the per-step breakdown (AC-5.4) is nested and does not fit | Not recommended |

Every record carries `v` (schema version) and `kind`. Readers accept every version up to the
current one through upcasting functions; no stored record is migrated. A correction is a new
record that references the old one (`regrade`, `restore`, `retire`), never an edit.

Tracked records hold "numbers, identifiers and grades only". The schema enforces it: every
string field is an enum, a digest, an id matching a fixed pattern, or a timestamp. There is no
free-text field, so transcript text has nowhere to land (D5.5).

## D2.3 Record kinds and the trial record

| Kind | Path under `results/<cycle_id>/` | Written when | Serves |
|---|---|---|---|
| `manifest` | `manifest.json` | the cycle opens; never again | AC-2.2, AC-2.3, AC-4.3, C-WE-F ("fixed before the runs") |
| `amendment` | `amendments/<n>.json` | items are added after the noise-floor result (scale.md D4.2); it adds, never removes | C-WE-E, C-WE-E2 |
| `run` | `runs/<n>.json` | each script execution ends | AC-10.2, AC-9.6 |
| `trial` | `trials/<trial_id>.json` | an attempt ends in any status | AC-5.1 to AC-5.5, C-T-0 |
| `regrade` | `regrades/<trial_id>.<n>.json` | a stored diff is graded again | AC-6.1 (no rewrite) |
| `decision` | `decisions/<n>.json` | a stage of C-WE-F closes; a promotion, rejection or restore | C-WE-F, AC-7.4, AC-7.5 |
| `verdict` | `verdicts/<agent>.json` | `/perfeval-agent` ends | AC-7.1, AC-7.6 |
| `agreement` | `agreement.json` | a full-size comparison ends | AC-8.4 |

Outside a cycle: `configs/<config_id>.json` (api.md D1.5), `items/…` (D2.5),
`items/<kind>/events/<n>.json` (validation, pilot, admission, retirement with reason: AC-3.3,
AC-3.4, AC-3.9, AC-8.5), `predictions/<cycle_id>.toml` (C-T-10, C-WE-F stage 4; its hash is in
the manifest, so a prediction edited after the cycle opened is detected).

"Current best" is never a stored pointer: it is the latest `decision` of kind promote or restore
for the agent. Lineage (AC-7.6) is `parent`, `changed_factor` and `origin.verdict` on the
configuration record; "its scores in every cycle" is a query over trial records by `config_id`.

Term pinned: the source defines a cycle as "one execution of the script" and also requires that
"the next run of the script continues the same cycle" (AC-2.3). Here a cycle is the durable
entity opened by a manifest and closed by a decision; a `run` is one execution.

### Slot, attempt, status

A slot is (cycle, item, configuration, repeat). An attempt is one execution of a slot. Status:

| Status | Meaning | Closes the slot? |
|---|---|---|
| `finished` | the run reached `instance_end`, or exceeded its cap while busy; it is graded pass or fail | yes; never run again (AC-2.3) |
| `invalid` | an infrastructure cause (C-T-6), a fast-mode request (AC-4.2), a hindsight hit (D5.4), an incomplete bundle | no; a new attempt replaces it |
| `void` | observed identity differs from the requested configuration, or from the slot's other attempts on a held-constant field (C-T-17) | no |
| `interrupted` | the operator or a normal stop ended the script mid-trial | no |

`finished` is an allow-list: anything not positively finished is not finished. This is
verification reading 3 in data form, and it keeps AC-2.3 true when the usage-limit signal is
missed (D4.5). A collected attempt whose grading failed for the grader's own reasons stays
"collected" in the local journal and is graded on the next run; it is never executed again.

### The trial record

| Block | Fields | Source of each value | AC |
|---|---|---|---|
| `slot` | `item_id`, `config_id`, `repeat`, `attempt`, `trial_id` | harness | AC-5.5 (item, trial number) |
| `requested` | `config_id`, `start_digest` | harness | C-T-17 |
| `observed` | `agent`, `formula_digest` at start and at end, `af_version`, `af_commit`, `checkout_commit`, `tokenomics_state`, `input_digest` | the run's `instance_start` and `instance_end` records (`$A/internal/cmd/sling.go:835-862`, `$A/internal/cmd/done.go:706-720`) | AC-5.5, C-T-2, C-T-3, C-T-17 |
| | `claude_code_version` | `host_version` on `step_end` (snapshot 6a), cross-checked with `version` on transcript records | AC-5.5 |
| | `model`, `subagent_models` | `params.model` on each request record of the main and sub-agent transcripts | AC-5.5, C-T-9 |
| | `effort_levels` | `params.output_config.effort` on each request record, cross-checked with `effort_level` on `session_start` and `step_end` (snapshot 6a) | AC-5.5, C-T-2 ("taken from the request records") |
| | `request_speeds` | `message.usage.speed` on each response record | AC-5.5 ("as reported"), AC-4.2 |
| | `started_at`, `ended_at`, `steps_closed`, `sessions` | timestamps and counts of the run's step records | AC-5.5, C-T-17 |
| `quality` | per test group pass or fail; `c1`; `f2p_share`; `c2` as hunks, pinned, share; `c3` as added lines and files touched beside the reference fix's; the purpose measure of the agent kind; `over_cap` | grader | AC-5.1, C-WE-C, C-WE-E2 |
| `speed` | `wall_ms`, `busy_ms`, `over_cap_ms` | step records and transcripts | AC-5.2 |
| `volume` | `output_tokens`, `thinking_tokens`, `subagent_tokens`, `requests`, `list_price`, `price_table_id` | transcripts; a tracked, versioned price table | AC-5.3 |
| `breakdown` | per formula step, per sub-agent, per child agent | the pinned `perfeval.py` run over the bundle (D6.6) | AC-5.4 |
| `conditions` | `fidelity_flags`, `respawns`, `interventions`, `default_branch_moved`, `grader` (harness version, run id, architecture) | step records (`gate_flags`), the recovery log, the trial repository | C-T-4, C-T-5, C-T-13 |
| `labels` | `repo_id`, `set` (tuning or held-out), `item_kind` (quality or speed), `contamination` (pre-cutoff, post-cutoff, private) | item record and split manifest | AC-8.3, C-WE-G, C-WE-E2 |
| `raw` | `bundle_sha256`, `bundle_bytes` | bundle manifest | AC-9.5 |

Three facts about the sources above were checked in this session on a transcript written by
Claude Code 2.1.322 on this machine, reading key names only: request records exist as their own
record type and carry `params.model` and `params.output_config.effort`; response records carry
`message.usage.speed` (the only value seen was `standard`) and
`message.usage.output_tokens_details.thinking_tokens`; a `session-owner` record carries
`accountUuid` and `organizationUuid`. This sharpens the assessment's Candidate 2, Q2: request
speed does not need the OpenTelemetry backend. The format is internal and changes between
versions (snapshot 8b), so the parser is keyed by the transcript's `version` field and refuses a
version it has no fixture for (a harness fault, not a zero).

Validity derived from `observed`: `request_speeds` must be a subset of the allow-list
(`standard`); any other value, or a response record with no speed, makes the attempt `invalid`
(AC-4.2). `effort_levels` and `model` must equal the requested profile's, or the attempt is
`void`. `formula_digest` at start must equal the one at end (C-T-3).

Busy time uses the definition of the seed data's busy column (`pro-data/README.md`, cited by
path only), so project measurements replace the starting values like for like (C-SEED-3).

## D2.4 The raw bundle

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One sealed, compressed archive per attempt with a manifest | `var/raw/<cycle_id>/<trial_id>.tar.xz` | The unit of storage is the unit of isolation: a tuning-only view is a set of archives (AC-7.1). Verifiable before the trial factory is removed. `tarfile` with xz is in the Python standard library | **Recommended** |
| B. One shared store per cycle, sliced by instance id when read | the shape of a long-lived factory's `steps/<agent>.jsonl` and `~/.claude/projects` | Smaller. A slice is a filter over shared state | REJECTED: `elevation_assessment.md`, Candidate 0 deletion ledger (e) and (f) |
| C. Keep each stopped trial factory as the stored material | — | Nothing to copy. Needs the container that produced it; holds credentials in its environment | REJECTED: fails AC-6.3 and AC-6.4 |
| D. Uncompressed directory per attempt | — | Easy to browse | REJECTED: fails AC-6.1 ("Raw material is compressed") |

Members, each listed in `manifest.json` with size and SHA-256:

| Member | AC-6.2 kind | Note |
|---|---|---|
| `steps/*.jsonl` | the step records | native, unchanged (C-SEED-1); every agent that wrote records in the factory, so a child agent's are included (AC-5.4) |
| `report.<agent>.json` | the telemetry report | `af telemetry report --agent <agent> --json` per agent with records, run in the trial factory before removal |
| `transcripts/<project dir>/…` | the session transcripts | the whole tree, with `subagents/` and `tool-results/` |
| (inside the transcripts) | the per-run request payloads | the request record types; the manifest asserts at least one is present rather than assuming it |
| `formula/<name>.formula.toml` | the formula text that ran | the store copy, read after `instance_end` |
| `runtime/…` | — | recovery log (`$A/internal/cmd/recovery.go:272`), the agent's fidelity log (snapshot section 4), `af telemetry status --json` |
| `delivered/diff.patch`, `delivered/pr.json` | — | the diff from the start commit to the delivered head; pull-request metadata |
| `start-spec.json` | — | D2.1 |

A bundle is `sealed` when every member's hash matches its manifest and the credential scan
(security.md D5.7) passed; `Constructor.destroy` requires that. It is `complete` when, in
addition, all five AC-6.2 kinds are present; status `finished` requires that, and a sealed
bundle that is not complete makes the attempt `invalid`. Grader output is a second archive
beside the first
(`<trial_id>.grade-<n>.tar.xz`), so a regrade adds a file and rewrites none.

The bundle keeps account and organization ids: that is why it is local-only (AC-6.1, AC-6.5). It
keeps no credential (AC-6.4).

## D2.5 Items and the split

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One directory per item holding a record that references its source; a separate split manifest; environments shared per repository | `items/<kind>/<item_id>/item.json`, `items/<kind>/split.json`, `items/envs/<env_id>/` | Provenance is a required field (AC-3.5). Held-back tests and the reference fix stay in the dataset at a pinned revision and are fetched into the control container only, so they are never inside an image a trial runs in | **Recommended** |
| B. Vendor full dataset rows (problem text, fix, test patch) into the repository | — | Self-contained. The licence of SWE-bench Verified's dataset is NOT VERIFIED (snapshot 8a) | Not recommended until the licence is settled |
| C. No local item record; name dataset instances in the cycle manifest | — | Least to maintain. Nowhere to keep validation, pilot and retirement events, caps or labels | REJECTED: fails AC-3.3 and AC-3.9 (admission and lifecycle need a record) |
| D. Items generated by a script from a template | — | Fast to grow the set | REJECTED: fails AC-3.5 ("never an invented task") |

Item record fields: `item_id`; `agent_kind`; `item_kind` (quality or speed, AC-3.1; or
full-size, AC-8.4);
`source` (`kind` one of public set, other repository, agentfactory history; dataset name and
revision and instance id, or repository, issue, fix commit and test origin; `history_outcome`,
one of none, wrong, reworked, discarded, so AC-3.5's preference is a sortable field);
`repo_id`, `language`, `repo_size_class`, `test_tooling`; `start` (`base_commit`,
`start_tree`); `env_id`; `task_digest`;
`grader` (type, fail-to-pass and pass-to-pass test references, test-file patterns and the
per-repository test command C2 needs, reference-fix reference); `caps` (seconds per agent;
validation rejects a cap at or below the agent's floor, AC-3.1); `issue_created_at` (from which
`contamination` is computed against the newest model under test, C-WE-G); `forbidden_refs`
(upstream repository slug, fix commit, issue and pull-request numbers; D5.4).

Admission is computed from the item's events, never set by hand. A cycle manifest may list an
item only if its latest validation passed (the reference fix passes the grader and the starting
state fails it, AC-3.3; the suite runs in L2, C-WE-G) and its pilot did not drop it. The pilot
(AC-3.4) runs the item once under the baseline and once under the cheapest configuration of the
comparison (verification reading 6: not fast mode), in a side cycle of its own; an item both
pass with busy times closer than the measured baseline-to-baseline difference, or both fail, is
dropped with that reason. An admitted item is retired by a later event when it stops meeting
AC-3.3, AC-3.4 or AC-3.5, or when every configuration passes it in the same time (AC-8.5).

`split.json` maps each item to `tuning` or `held_out` and names the held-out repositories. A
unit test asserts no item of a held-out repository is in `tuning` (AC-3.8). For the first
experiment the held-out set is the sealed set of C-WE-G; `plan` refuses a sealed item unless the
cycle's stage is `sealed` and the screen decision is on record, and refuses it a second time
("run once", C-WE-F).

Private items (built from the private agentfactory repository, and the history-check cases of
C-WE-D) use the same schema under `$EVALS_PRO_DATA/items/` and are never committed (C-WE-G).
Their tracked trial records carry an opaque `item_id` and grades only. The raw bundles of trials
on private items hold private source, so they are written under `$EVALS_PRO_DATA/raw/`, not
`var/raw/`: AC-1.5 says that material "lives only in `pro-data/`". Tension to resolve with the
operator: C-WE-G stores private items "under `pro-data/`", while C-SEED-8 calls a container copy
of `pro-data/` disposable. The design therefore writes there in two subtrees only (`items/` by
`./evals item`, `raw/` by `run`), on the host master copy, and reads everything else read-only.

## D2.6 Formula versions and lineage

Verification reading 5: agentfactory is AGPL-3.0, this repository is MIT (snapshot fact 6), and
AC-1.1 forbids a copy of agentfactory's source.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Tracked: digests and lineage only. Text: the raw store, and at promotion the pull request on agentfactory | `var/raw/formulas/<digest>.toml`; configuration records carry `formula_digest` | No agentfactory text is tracked. An unpromoted candidate's text is raw material and is lost with the machine (AC-6.5 accepts that for raw material) | **Recommended** |
| B. Tracked patch of the candidate against its parent | — | Small and reviewable. Even a zero-context patch reproduces removed lines of the formula | REJECTED: fails AC-1.1 ("contains no copy of agentfactory's source") |
| C. Tracked full text of each candidate | — | Self-contained | REJECTED: fails AC-1.1 |
| D. Push each candidate as a branch of a fork of agentfactory under the sandbox owner | — | Durable off the machine and licence-clean. Publishes text generated from tuning bundles before any marker check has a pull request to attach to | Not recommended for unpromoted candidates; it is how the promoted one is delivered (D6.8) |

Restore (AC-7.5) appends a decision naming an earlier `config_id`. It needs that configuration's
formula text: from the raw store by digest, else from the delivery pull request recorded on the
configuration, else from the pinned install when the digest is the shipped formula's. If none
has it, restore is refused with that reason.

## D2.7 Seed data and starting values

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Native parsers; starting values computed at run time from `$EVALS_PRO_DATA`; none tracked | the same parser functions read seed files and the project's own bundles | Meets C-SEED-1 (the seed files are the parser tests, in the `seed` tier). A fresh clone without the seed data sizes its first experiment from the design sizes of C-WE-E and reports time projections as unknown until measured | **Recommended** |
| B. A tracked file of starting values | `baselines/starting.json` | Works in CI. The values are figures taken from `pro-data/` | REJECTED: violates C-SEED-4 (nothing "copied, quoted or summarised into a tracked file") |
| C. Convert the seed files once into the project's own record format | — | One reader | REJECTED: violates C-SEED-1 ("Native files stay native") |
| D. Ignore the seed data | — | Simplest | REJECTED: violates C-SEED-2 (it is the accepted starting baseline) |

The `seed` tier first checks the seed files against `pro-data/manifest.json`, which the source
says carries their sizes and checksums, and skips with that reason on a mismatch.

Every derived figure carries `origin`: `seed` or `measured` with the cycle that measured it.
After the noise-floor run, `decide` reads only `measured` values (C-SEED-3, C-WE-E). Seed-derived
runs are never written as `trial` records. `telemetry report --json` output and transcripts of
agents other than the first are absent from the export (C-SEED-10), so their parsers are tested
on synthetic fixtures and on the project's own first bundles.

Fixtures in `tests/fixtures/` are synthetic, generated by code in the repository, or scrubbed
output of trials on public repositories (C-SEED-4). A fixture generator never takes a seed file
as input.

## Lifecycle

| Datum | Created | Changed | Removed |
|---|---|---|---|
| L0 to L3 images | on first need, keyed by content | never | pruned by the operator; rebuilt on demand |
| trial factory, trial repository | `Constructor.start` | by the agent only | `Constructor.destroy`, after bundle verification |
| journal (`var/journal/<cycle>.jsonl`) | before each creation | appended | kept; it is how orphans are found |
| raw bundle | at collection | never | by the operator only |
| tracked records | when an attempt, run, stage or decision ends | never | never |

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D2.1 `StartSpec` | Moderate | adding a field is a schema version; removing one weakens every later comparison |
| D2.2 one file per record | Difficult | paths are linked from dashboards and cited in decisions |
| D2.3 trial record | Difficult | immutable once written; only upcasters can adapt it |
| D2.4 bundle layout | Moderate | the analysis-view builder is its only reader |
| D2.5 item schema | Moderate | items are few and re-validated on change |
| D2.6 text out of the repository | Easy to relax, Difficult to tighten after a commit | published text cannot be unpublished |
| D2.7 starting values at run time | Easy | no stored data |

## Dependencies

Provides: record schemas and `StartSpec` (to D1, D4, D6); the allow-list schema for tracked
records and the bundle manifest (to D5); the labels reports group by (to D3).

Requires: the input list (D1.4); stage rules and sizes (D4); the credential scan and marker
check (D5); the run's record formats, the report command, the grader's output (D6).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R2.1 | The transcript format changes with the Claude Code version (snapshot 8b) | High | the version is pinned by the agentfactory pin (`$A/quickstart.sh:105`); the parser refuses unknown versions; a pin bump requires new fixtures |
| R2.2 | `instance_end` has never been observed in this factory (snapshot fact 14), so its JSON fields are known only from `done.go` | Medium | spike S3 captures one; the trial record's `observed` block is finalised after it |
| R2.3 | The JSON key under which the input digest is recorded was not observed (no run here passed one) [UNVERIFIED] | Low | S3 |
| R2.4 | A private item's opaque id or its grades are judged by the operator to be private data | Medium | ask before the first private trial; until answered, private-item records stay in the raw store |
| R2.5 | The value `usage.speed` takes for a fast request is unobserved [UNVERIFIED] | Low | allow-list, not deny-list |
| R2.6 | An agent leaves the trial with no delivered diff (no pull request) | Low | graded as an empty patch: `finished`, failed |
