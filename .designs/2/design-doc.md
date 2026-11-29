# Design: agentfactory-evals — measuring which model profile each agent should run on

## Executive Summary

`agentfactory-evals` runs agentfactory's shipped agents on real, mechanically graded tasks under
different model profiles and records quality, time and tokens, so that each agent's profile is
chosen on evidence. This design covers all four increments and details increment 1: one script
that runs a resumable cycle for `fable-implement` and reaches the first decision (does the next
lower thinking level hold quality and save at least 25% of busy time).

Three independent analyses shaped it, and a cross-review by the analyst then changed it. The
architecture elevation returned **Frame-lift required**: a trial's start state is constructed,
never cleaned. Each trial attempt gets a new factory container from an immutable image, whose
repository has one remote, a local bare repository holding only the starting commit. The
container can reach the model provider and nothing else: it holds no GitHub credential and no
real `gh`, and web tools are denied by root-owned settings the agent cannot edit. The reason for
construction is that the list of places a factory keeps state belongs to agentfactory and
changes with each pinned version, and `af` has no verb to empty the memory vault or the
learned-data cache. The six dimension analyses were redone in that frame. The gap analysis found
36 gaps; the design closes the 20 feasible ones and the feasible parts of 15 more, and states
the one that cannot be closed (deciding mechanically whether a formula edit "narrows a check").

Nothing here has been run. No container runtime exists on the machine the design was written
on, so the design starts with spikes, and no cycle starts until the required ones pass. The
first two are whether a factory image starts cleanly in a new container and whether an
`af sling`-launched session runs unattended with only the subscription token. Fourteen questions
need the operator's answer before the parts they affect are built; they are listed under "Open
questions for the operator" at the end of the Decisions Made section. One of them is a departure
from the wording of the requirements: threat 12 says the throwaway remote "has to be a GitHub
repository", written when it was not known whether the formula accepts a plain-text task. It
does, so this design uses a local remote and asks the operator to confirm.

What the first decision can claim is limited, and the report says so every time. The
requirements say a loss under about 35 points of pass rate is invisible to a 10-item screen;
the analyst's exact calculation puts the smallest drop a 10-item screen sees with 80% power
nearer 58 points. The report therefore prints the value computed from the actual item count and
measured disagreement rate, never a fixed figure.

## Constraints Respected
All proposals respect the constraints captured in source.md:
- C-0: requirements file is read-only — no component writes to `IMPLREADME.md`; conflicts with it are raised as operator questions, not resolved by editing it.
- C-WE-A: the first decision — the first manifest compares `fable-implement` at Opus 5.5 `high` with `medium`, one factor changed; the 25% threshold is the setting `speed_gain_min`, measured in busy time.
- C-WE-B: what the raw material shows — merged-or-closed is never a quality label; the grader has a second mechanical check (C2); items come from more than one repository; scope is measured (C3).
- C-WE-C: the grader — C1 through the SWE-bench harness pinned at 5.0.2 using the checked interface, C2 hunk-pinning, C3 reported with no threshold; the runner is `af sling`, wait for `instance_end`, collect the diff; no general eval framework.
- C-WE-D: instrument checks — rule `instrument-v1` requires the noise-floor pair, the planted-regression arm and the private history check before any candidate is judged.
- C-WE-E: sizes — the worked arithmetic is kept as a regression test and labelled infeasible (a 0.35 drop cannot occur at a 0.2 disagreement rate in a paired design); sizing uses an exact McNemar test for quality and t for speed, from measured values; seed figures are starting values only.
- C-WE-E2: what the screen uses — quality items from the some-but-not-all band, speed items, partial credit per trial, a no-formula row, contamination labels.
- C-WE-F: the decision rule — four rules with ids, fixed in the manifest, evaluated only when every slot of a stage is closed; the sealed stage runs once; the live stage needs a stored prediction.
- C-WE-G: sealing and placement — `plan` refuses a sealed item outside its stage; private items live under `$EVALS_PRO_DATA`; a repository's suite must pass in the trial image before admission; a comparison between two models is admitted only on items whose issue, fix and first publication are all later than both models' cutoffs.
- C-WE-H: claim limits — every report and dashboard page carries the claim-limit text with the detectable drop computed from the actual item count, and the repository list.
- C-WE-Z: later increments — the first decision is reached with the Markdown report alone; the loop and dashboard are increments 2 and 3.
- C-SEED-1: native formats — one set of parsers reads seed files and the project's own bundles; nothing is converted.
- C-SEED-2: accepted baseline — seed values are used as they stand; no component reconciles the two factories.
- C-SEED-3: stopgap — every derived figure carries `origin`; after the noise-floor run `decide` reads measured values only; seed runs are never trial records.
- C-SEED-4: nothing from `pro-data/` in tracked files — tracked records have no free-text field; fixture generators take no seed file; the privacy check also covers commit messages and pull-request bodies.
- C-SEED-5: pre-push check — `./evals check-private` with one tracked marker file of keyed digests, run by the hooks, by CI on every push and pull request, and required by a branch ruleset on `main`; a cycle refuses to start unless the ruleset is in place.
- C-SEED-6: one setting — `EVALS_PRO_DATA`, read in one function, with no default beside the working directory.
- C-SEED-7: passes without `pro-data/` — the `seed` test tier reports itself skipped and prints the skipped count.
- C-SEED-8: host copy is the master — the harness reads `pro-data/` read-only except two subtrees for private items and their bundles, written on the host master copy.
- C-SEED-9: scrubbed is not publishable — the privacy wall applies regardless of scrubbing.
- C-SEED-10: not in the export — telemetry-report and other agents' transcript parsers are tested on synthetic fixtures and the project's own first bundles.
- C-SEED-11: no source in the export — private items and the history check need the private repository on the operator's machine.
- C-T-0: fixed or recorded — every threat below has a control fixed at launch and asserted, or a per-trial field.
- C-T-1: memory vault — a new factory per trial; `constructor` asserts the vault holds no note before launch.
- C-T-2: learned telemetry and tokenomics — a new factory has no learned data; the thinking level used is read from each request record of the transcripts.
- C-T-3: improvement hook — `af up` is never run in a trial factory; the switch is asserted off; the formula digest is compared at start and end.
- C-T-4: fidelity gate — the shipped default (on) is part of `posture_digest`; flags are recorded per trial.
- C-T-5: watchdog and recovery — shipped settings in `posture_digest`; respawns read from the recovery log per trial.
- C-T-6: infrastructure failures — status `invalid` with a class, decided by a written precedence rule keyed to transcripts captured by fault injection; an unknown record shape is invalid, never finished; the attempt is replaced, never scored.
- C-T-7: provider load — after the baseline pass, arms rotate within each item; a candidate is paired with the baseline repeat nearest in time.
- C-T-8: context window — `configs.admit` compares the two context keys with the baseline's; `af sling` runs its own window gate and `--accept-window` is never passed.
- C-T-9: sub-agents — the model of every sub-agent request is recorded; a sub-agent-only profile is its own configuration.
- C-T-10: expected saving — a cycle does not open without a stored prediction per row.
- C-T-11: where the time is — the per-step breakdown is in every report.
- C-T-12: GitHub — DEPARTS FROM THE WORDING, pending operator question 12: the trial remote is a local bare repository and the task is plain text, because the formula accepts both and a GitHub remote keeps the merged fix reachable; `gh pr create` is answered by a stand-in that records it.
- C-T-13: repository state — one local bare remote per trial attempt; a moved default branch is recorded and the diff is taken from the starting commit.
- C-T-14: one session per agent — one agent, one factory, one trial; lanes are a manifest constant.
- C-T-15: telemetry — recording is asserted on before launch; a bundle without step records is incomplete.
- C-T-16: hindsight — all four channels are removed by construction: later refs (one-commit remote), earlier output and telemetry (new factory), live `gh` queries (no GitHub egress, a stand-in for `gh`); web tools are denied by root-owned settings, and a scan for forbidden references is the second layer.
- C-T-17: hold constant — one function, `comparable`, owns the list; a mismatch voids a comparison per field.
- C-DEC: operator decisions — taken as given: open-source agents only, `fable-implement` first, the subscription only, no fast mode, on-demand loop.
- C-ENV: environment — no component reaches the production factory; `pro-data/` is reached only through the one setting.
- C-INF-1: design artifacts are public — no `pro-data/` content is in any design file; private files are cited by path only.
- C-INF-2: the requirements file is untracked — the wholesale copies of it stay uncommitted until the operator answers.

## AC Traceability (REQUIRED)

The requirements file is deliberately kept out of this public repository, and the operator has
not yet said whether its text may be quoted here (operator question 13). Until then the quote
column gives the requirement's id and its place in the requirements file; the verbatim text is
in `source.md` and `synthesis-checklist.md`, held locally beside this file.

| AC id | Verbatim quote from source.md | Clause breakdown | Addressed by | Verified by |
|-------|------------------------------|------------------|--------------|-------------|
| AC-1.1 | (held locally) requirements file L90-92; `source.md` heading AC-1.1 | (i) a new repository `agentfactory-evals` (ii) no copy of agentfactory's source (iii) installs a pinned version of open-source agentfactory (iv) records which one (v) only agents that ship with it are evaluated | (i) this repository (ii) `privacy.check-private` compares tracked files by digest against the pinned install's file list; formula text is kept only in the raw store (`store`) (iii) `agentfactory.pin` + image layers L0/L1 built by `constructor` (iv) the pin file, and `af_version`/`af_commit` in the trial record's `observed` block (`identity`) (v) agent registry generated at L1 build from the pin's shipped formulas (`constructor`), enforced by `configs.admit` | unit `test_no_agentfactory_source_tracked`; container `test_trial_record_carries_af_commit`; unit `test_registry_matches_pin` |
| AC-1.2 | (held locally) requirements file L93-93; `source.md` heading AC-1.2 | (i) agents run in a container the project creates (ii) `af` is never installed or run on the host | (i) `constructor.start` creates one trial factory per attempt through `runtime` (ii) the `evals` shim never calls `af`; every `af` call goes through `runtime.exec`; behavioural test: a tripwire `af` first on the host PATH records zero invocations over the test suite and a short cycle (`doctor`, test tier `container`) | container `test_tripwire_af_never_invoked_on_host`; unit `test_af_calls_only_in_runtime_exec` |
| AC-1.3 | (held locally) requirements file L94-96; `source.md` heading AC-1.3 | (i) never reads from, writes to or dispatches into a production factory (ii) never opens a pull request or issue on a real repository (iii) agents that open pull requests do so against a throwaway remote the project provides | (i) no component holds a production-factory path or credential; `rules.live-v1` only evaluates figures the operator supplies (ii) a trial factory holds no GitHub credential and no real `gh`, and its egress is the model provider only, so a write to a real repository is impossible by construction; `deliver` is the one sanctioned exception, uses its own credential and never runs in a trial factory (iii) `constructor.start` creates a local bare remote per attempt as `origin`; the `gh` stand-in records the `pr create` (a departure from C-T-12's wording, operator question 12) | container `test_no_github_route_or_credential_in_trial`; container `test_gh_stand_in_records_pr_create_and_refuses_the_rest`; unit `test_deliver_never_called_from_a_trial` |
| AC-1.4 | (held locally) requirements file L97-97; `source.md` heading AC-1.4 | (i) the script runs on Linux and macOS without extra tools installed (ii) its tests do too | (i) POSIX `sh` shim `evals` + control container; the only prerequisite is a container runtime (reading 2, operator to confirm); `doctor` lists each prerequisite (ii) test tier `unit` runs in the control image on both systems and in CI; tiers `container` and `seed` report themselves skipped when their prerequisite is absent (`cli test`) | CI matrix: `shim` and `unit` tiers on Linux and macOS; `./evals doctor` |
| AC-1.5 | (held locally) requirements file L98-101; `source.md` heading AC-1.5 | (i) public and MIT-licensed (ii) nothing from the production factory or the private repository is committed: source code, issue/pull-request/review text, transcript, account id, factory configuration (iii) that material lives only in `pro-data/` | (i) existing LICENSE and repository visibility (ii) `schema` (no free-text field in any tracked record), `privacy.check-private` (hashed markers, local `pro-data/` fingerprint, runs on files, commit messages and pull-request bodies), fixture generators that take no seed file (iii) `settings.EVALS_PRO_DATA`; private items and their bundles written under it by `items` and `store` | unit `test_check_private_fails_on_planted_marker`; unit `test_records_have_no_free_text` |
| AC-2.1 | (held locally) requirements file L105-106; `source.md` heading AC-2.1 | (i) a single script starts a cycle (ii) runs it with nobody present (iii) a cycle starts only when the operator runs the script | (i) `evals` shim → `cli run` → `cycle` (ii) no prompt anywhere (`doctor` refuses with a message instead); unattended agent session proven by spike S2 (iii) the repository installs no timer, cron entry or daemon; all intervals count cycles (`plan`) | spike S2; unit `test_run_with_stdin_closed`; unit `test_no_scheduler_installed` |
| AC-2.2 | (held locally) requirements file L107-108; `source.md` heading AC-2.2 | (i) a cycle covers the entire evaluation set (ii) duration matters less than a true baseline | (i) `schema` cycle manifest lists every admitted item; `plan` schedules all of them; selectors filter a run and never alter the plan (`cli`) (ii) one lane by default (`plan`, manifest constant `lanes`) | unit `test_plan_covers_every_admitted_item` |
| AC-2.3 | (held locally) requirements file L109-111; `source.md` heading AC-2.3 | (i) a cycle is incremental (ii) the operator can stop it at any time (iii) it stops by itself when the model reports the usage limit (iv) every finished trial is kept (v) the next run continues the same cycle from where it stopped (vi) no finished trial is ever run again | (i) `store`: one immutable record per attempt plus a write-ahead journal (ii) `cycle` signal handler: stop-now default, drain opt-in (iii) the in-container monitor reads the usage-limit record from the live transcript and tears the trial down, with auto-continue off; a canary request and a breaker are backstops (iv) `store` records are never modified (v) `cycle.reconcile` + `plan` over existing records (vi) status `finished` is an allow-list with a gap check and closes the slot; `plan.next_slots` never returns a closed slot | unit `test_kill_and_resume_repeats_no_finished_slot` (crash injected at each journal state); container `test_injected_usage_limit_tears_down_and_stops`; unit `test_gap_check_rejects_waited_out_limit` |
| AC-2.4 | (held locally) requirements file L112-113; `source.md` heading AC-2.4 | (i) every item runs once under the baseline before any repeat or other configuration starts (ii) a cycle stopped early still holds a baseline across the whole set | (i) `plan` pass 1 (per stage), with a property test; `cli` refuses a non-baseline slot while a first-baseline slot is pending (ii) follows from (i): pass 1 is ordered first | unit property `test_no_slot_precedes_last_first_baseline` |
| AC-2.5 | (held locally) requirements file L114-115; `source.md` heading AC-2.5 | (i) no arguments runs or resumes the default cycle (ii) arguments select agents, configurations and items (iii) a cap on spend or wall-clock can be passed (iv) there is none by default | (i) `cli` default action `run` (ii) `--agent`, `--config`, `--item` (iii) `--max-spend`, `--max-wall`, checked by `cycle` before each trial (iv) both default to unset (`settings`) | unit `test_cli_selectors_and_caps`; unit `test_no_cap_by_default` |
| AC-3.1 | (held locally) requirements file L119-123; `source.md` heading AC-3.1 | (i) quality items, hard enough that the baseline does not always pass (ii) speed items, small real changes (iii) every item has a time cap per agent above that agent's measured floor (iv) a trial over the cap is a failure | (i) `items` field `item_kind=quality`, admitted through the pilot and the noise-floor band (`item_ops`) (ii) `item_kind=speed`, with a suite short enough for the plan limit (iii) `item_ops` derives the cap per (agent, item) as the agent's floor plus three suite runs with a margin (iv) `runners.wait` cap and hard ceiling; `graders` records `over_cap` as failed, unless a blocking infrastructure cause makes it invalid (`rules` classifier) | unit `test_cap_includes_three_suite_runs`; unit `test_over_cap_is_failed_unless_blocking_cause` |
| AC-3.2 | (held locally) requirements file L124-125; `source.md` heading AC-3.2 | (i) mechanically graded, no judge model in the baseline set (ii) each item carries tests that fail on the starting state and pass on the reference (iii) and tests that pass on both | (i) `graders` contains no model call (ii) item `grader.fail_to_pass` references (iii) item `grader.pass_to_pass` references | unit `test_grader_has_no_model_call`; unit `test_item_requires_both_test_groups` |
| AC-3.3 | (held locally) requirements file L126-128; `source.md` heading AC-3.3 | (i) an item enters the set only after the reference result passes its grader and the starting state fails it (ii) that does not show the item is worth running; 3.4, 3.5 and 8.4 do | (i) `item_ops validate`, run in the grader's image and in L2 under the trial's egress policy; `items` admission is computed from the validation event (ii) pilot event (3.4), provenance fields (3.5) and the `agreement` record (8.4) are separate inputs to admission and to the `unproven` label | container `test_validate_reference_passes_start_fails` (grader image and L2) |
| AC-3.4 | (held locally) requirements file L129-132; `source.md` heading AC-3.4 | (i) each candidate item is piloted on the baseline and on the cheapest quick configuration (ii) items both pass in the same time are dropped (iii) items both fail are dropped (iv) items the baseline passes some but not all of the time are the most informative; all-fail is as useless as all-pass | (i) `item_ops pilot` in a side cycle (ii)(iii) `items` admission rule over pilot events, with the drop reason recorded (iv) item selection uses pilot runs and published per-instance results; the noise floor is then measured on a fresh pair of baseline runs (`rules`), so selection and measurement do not share runs | unit `test_pilot_admission_rule`; unit `test_noise_pair_never_removes_items_it_measures` |
| AC-3.5 | (held locally) requirements file L133-138; `source.md` heading AC-3.5 | (i) each item is a real issue with a real merged fix and real tests, never invented (ii) records where it comes from (iii) repositories differ in language, size and test tooling (iv) three kinds of source: other repositories where agentfactory has run, public sets, agentfactory's own history (v) cases where an agent's output was wrong, reworked or discarded are preferred | (i) `items.source` is required and references a dataset instance or a repository issue and fix commit; no generator exists (ii) `items.source` provenance fields (iii) `items` fields `language`, `repo_size_class`, `test_tooling`; the set report lists them (`report`) (iv) `items.source.kind` enum (v) `items.source.history_outcome`, a sortable field | unit `test_item_requires_provenance`; unit `test_set_report_lists_language_size_tooling` |
| AC-3.6 | (held locally) requirements file L139-146; `source.md` heading AC-3.6 | (i) implementing agents: the change is correct, graded by held-back tests (ii) reviewing agents: real defects found and no false alarms, graded on changes with planted defects and clean changes (iii) root cause: the right location named, graded against the file and function the known fix touched (iv) design and plan: every acceptance criterion covered and every cited file and line real, by mechanical checks and by whether an implementing agent given the output passes the held-back tests | (i) `graders.implementing` (C1 through the pinned SWE-bench harness, C2, C3); `tdd-implement` does not ship and is out of scope (ii) `graders.reviewing` (increment 4) (iii) `graders.root_cause` (increment 4) (iv) `graders.design_plan` with a chained implementing trial (increment 4) | container spike S7 (C1); unit `test_c2_four_way_result`; increment 4: one test per later grader |
| AC-3.7 | (held locally) requirements file L148-149; `source.md` heading AC-3.7 | (i) a trial cannot see later commits (ii) later pull requests (iii) later issues (iv) earlier trial output | (i) `constructor`: the local bare remote and the repository hold one commit; a launch assertion checks that only ancestors of the start exist (ii)(iii) no GitHub egress, no real `gh`, web tools and connectors denied by root-owned managed settings; any web-tool, `mcp__` or non-`pr create` `gh` call voids the attempt; `collect` scans for the item's `forbidden_refs` as a second layer (iv) `constructor`: a new factory per attempt; canary test per channel (`doctor`) | container `test_isolation_canaries` (later ref, earlier output, vault note, mail, telemetry record, fetch of the upstream fix); container `test_web_tools_denied`; unit `test_forbidden_refs_scan_voids` |
| AC-3.8 | (held locally) requirements file L150-151; `source.md` heading AC-3.8 | (i) each agent kind has a tuning set and a held-out set (ii) at least one whole repository is held out, with no item of it ever in tuning | (i) `items` `split.json` (ii) `split.json` names held-out repositories; unit test on `items` | unit `test_no_held_out_repository_item_in_tuning` |
| AC-3.9 | (held locally) requirements file L152-157; `source.md` heading AC-3.9 | (i) no target count and no category list (ii) an item stays only while it meets 3.3, 3.4 and 3.5 (iii) a few such items beat many (iv) the set is unproven until it ranks configurations as full-size work does, and the dashboard says so (v) first increment `fable-implement` | (i) `rules.pairs_needed` computes sizes from measured noise; no quota in `schema` (ii) `items` lifecycle events (admit, retire with reason) (iii) same as (i) and (ii) (iv) `report` prints `set unproven` until an `agreement` record exists (v) the first cycle manifest | unit `test_item_lifecycle_events`; unit `test_report_says_unproven_without_agreement` |
| AC-4.1 | (held locally) requirements file L161-162; `source.md` heading AC-4.1 | (i) configurations differ from the baseline in one factor at a time (ii) the factors are thinking level, model, sub-agent model, formula version | (i) `configs.admit` diffs the resolved environment maps and formula digests, not names (ii) `configs` field `changed_factor` enum; the no-formula row is a fifth, named kind outside this rule | unit `test_admit_rejects_two_factor_difference` (resolved maps, not names) |
| AC-4.2 | (held locally) requirements file L163-164; `source.md` heading AC-4.2 | (i) fast mode is excluded (ii) no configuration turns it on (iii) a trial that reports fast-mode requests is invalid | (i)(ii) `constructor` writes `CLAUDE_CODE_DISABLE_FAST_MODE=1` into every profile; it is not a configuration key (iii) `identity` reads `message.usage.speed` on every response record of every session; anything outside the allow-list, a missing value, or a count mismatch makes the attempt `invalid` | unit `test_unknown_or_missing_speed_invalidates`; container `test_fast_mode_forced_off_in_session_env` |
| AC-4.3 | (held locally) requirements file L165-165; `source.md` heading AC-4.3 | (i) every item runs under every configuration in the comparison | (i) `plan` produces the full cross; `rules.decide` computes a comparison only over items every compared configuration has finished | unit `test_plan_is_full_cross`; unit `test_comparison_only_over_common_items` |
| AC-4.4 | (held locally) requirements file L166-166; `source.md` heading AC-4.4 | (i) each trial is repeated, default 3 (ii) the spread is reported | (i) setting `repeats`, default 3, fixed in the manifest (ii) `report`: passes out of repeats and minimum, median, maximum busy time | unit `test_repeats_default_three`; unit `test_report_shows_spread` |
| AC-4.5 | (held locally) requirements file L167-167; `source.md` heading AC-4.5 | (i) a configuration is tried on an expensive agent only after it has held quality on a cheap one | (i) agents carry a cost tier; `configs.admit` refuses until a `decision` record shows the configuration held quality on a lower tier | unit `test_admit_refuses_higher_tier_without_decision` |
| AC-5.1 | (held locally) requirements file L171-171; `source.md` heading AC-5.1 | (i) pass or fail per test group (ii) the purpose measure | (i) trial record `quality` block, from `graders` (ii) `quality.c1`, `f2p_share`, `c2`, `c3`, or the agent kind's measure | unit `test_trial_record_quality_block` on synthetic fixtures |
| AC-5.2 | (held locally) requirements file L172-172; `source.md` heading AC-5.2 | (i) wall-clock (ii) busy time (iii) time over the cap | (i) `identity` from step-record timestamps (ii) `identity.busy_time`, defined in this repository over transcript fields, tested on synthetic fixtures and cross-checked in the `seed` tier (iii) `over_cap_ms`, measured up to the hard ceiling (`runners.wait`) | unit `test_busy_time_on_synthetic_transcript`; seed `test_busy_time_matches_private_table` |
| AC-5.3 | (held locally) requirements file L173-173; `source.md` heading AC-5.3 | (i) output tokens (ii) thinking tokens (iii) sub-agent tokens (iv) requests (v) list-price cost | (i)-(iv) `parsers` + `identity` over main and sub-agent transcripts (v) tokens times a tracked, versioned price table (`prices/`), by `identity` | unit `test_volume_and_price_table`; unit `test_unknown_model_price_is_refusal` |
| AC-5.4 | (held locally) requirements file L174-174; `source.md` heading AC-5.4 | (i) per formula step (ii) per sub-agent (iii) per child agent | (i)-(iii) `view` runs the pinned `perfeval.py` over a one-trial view; `collect` bundles every agent's step records so child agents are included (shape fixed by spike S9) | spike S9; container `test_breakdown_reconciles_with_volume` |
| AC-5.5 | (held locally) requirements file L175-176; `source.md` heading AC-5.5 | (i) item (ii) agent (iii) formula digest (iv) agentfactory version (v) Claude Code version (vi) model (vii) thinking level (viii) request speed as reported (ix) trial number (x) start and end time | (i)(ix) trial record `slot` block (`cycle`) (ii)(iii)(iv) `identity` from `instance_start`; formula digest also from `instance_end` (v) `host_version` on `step_end`, cross-checked with the transcript `version` (vi) `params.model` per request record (vii) `params.output_config.effort` per request record (viii) `message.usage.speed` per response record (x) step-record timestamps | unit `test_trial_record_schema_requires_identity`; container format canary (spike S3) |
| AC-6.1 | (held locally) requirements file L180-184; `source.md` heading AC-6.1 | (i) results are stored in two places (ii) the repository holds result records and the dashboard: numbers, identifiers and grades only (iii) raw material is in a git-ignored local directory and never committed (iv) records are append-only with a versioned schema and never rewritten (v) raw material is compressed | (i) `store`: `results/` and `var/raw/` (ii) `schema`: every string field is an enum, digest, id or timestamp (iii) `.gitignore` entry for `var/`; `privacy.check-private` (iv) one immutable file per record with `v`; `check-private` fails on any modified or deleted file under `results/` (v) `collect` writes one `tar.xz` per attempt | unit `test_results_files_are_add_only`; unit `test_bundle_is_compressed` |
| AC-6.2 | (held locally) requirements file L185-187; `source.md` heading AC-6.2 | (i) step records (ii) telemetry report (iii) session transcripts (iv) per-run request payloads (v) formula text that ran (vi) transcripts are copied out before anything can delete them | (i)-(v) `collect` bundle members `steps/`, `report.<agent>.json`, `transcripts/` (whose request records are the payloads; the manifest asserts at least one), `formula/` (vi) `runners.af_sling` order: collect and seal before `constructor.destroy`; no Claude Code process starts in the factory after the run ends | container `test_bundle_has_five_kinds`; unit `test_destroy_refuses_unsealed_bundle` |
| AC-6.3 | (held locally) requirements file L188-188; `source.md` heading AC-6.3 | (i) `/perfeval-agent` can be run against a stored cycle without the container that produced it | (i) `view` builds an analysis container from L1 and the stored bundles (`cli perfeval`); tested with every trial factory removed (spike S9) | spike S9: Verdict produced with every trial factory removed |
| AC-6.4 | (held locally) requirements file L189-189; `source.md` heading AC-6.4 | (i) nothing stored contains a credential | (i) `privacy` exact-value redaction and scan of every injected secret (plain, base64, URL-encoded) before sealing, by `collect`; `schema` leaves tracked records no free text; images are built before any credential exists (`constructor`) | unit `test_injected_secret_is_redacted_in_all_encodings`; unit `test_residual_secret_is_a_fault` |
| AC-6.5 | (held locally) requirements file L190-191; `source.md` heading AC-6.5 | (i) raw material exists only on the machine that ran the cycle (ii) losing that machine loses it (iii) the result records in the repository survive | (i)(ii) `store` has no upload or sync path for `var/raw/` (iii) `report` builds from tracked records alone; the closing line counts unpushed record files so the operator commits and pushes them | unit `test_no_upload_path_for_raw`; unit `test_report_builds_from_tracked_records_only` |
| AC-7.1 | (held locally) requirements file L195-196; `source.md` heading AC-7.1 | (i) after grading the cycle runs `/perfeval-agent` on each agent (ii) using that cycle's stored results (iii) from the tuning set only | (i) `improve`, called by `cycle` after the stage decisions (ii)(iii) `view` is given the tuning-set bundles of one configuration only; the analysis container has no mount, no GitHub credential and model-provider egress only | container `test_improve_view_holds_tuning_bundles_only` |
| AC-7.2 | (held locally) requirements file L197-199; `source.md` heading AC-7.2 | (i) a formula-controlled lever produces a candidate formula version (ii) configuration-controlled levers become candidate configurations | (i) `improve` takes the edited store copy out of the analysis container (spike S10) (ii) `improve` reads the session's structured lever file and writes a `configs` record with `parent` and `origin.verdict` | spike S10; unit `test_lever_file_yields_formula_or_config_candidate` |
| AC-7.3 | (held locally) requirements file L200-201; `source.md` heading AC-7.3 | (i) rejected before any trial if it changes step identifiers (ii) gates (iii) artifact paths (iv) removes a check (v) narrows a check | (i)(ii)(iii) `rules.guard` structural layer over the parsed TOML (iv) `rules.guard` lexical layer: any deleted or altered line in a gate step, command block or exit-criteria paragraph rejects (v) PARTIAL by nature: lexical rules catch keyword forms; the behavioural layer (C1 and C2 on tuning and held-out) and the unmerged pull request are the remaining controls; the candidate record states which layers passed | unit `test_guard`, one case per forbidden change; the candidate record names the layers passed |
| AC-7.4 | (held locally) requirements file L202-205; `source.md` heading AC-7.4 | (i) the next cycle runs the candidate beside the current best (ii) the candidate passes at least as many items (iii) fails none the current best passed (iv) its median busy time is below the current best's fastest trial (v) on the tuning set and on the held-out set (vi) the rule is fixed in advance | (i) `plan`: the next manifest lists the candidate beside the current best (ii)(iii)(iv)(v) `rules.decide("promotion-v1")`, with each term defined over repeats and its operating characteristics simulated from the measured noise and printed with every decision (vi) rules are immutable data with an id; the manifest stores the rule id | unit `test_promotion_v1`, one case per failing condition; unit `test_operating_characteristics_printed` |
| AC-7.5 | (held locally) requirements file L206-207; `source.md` heading AC-7.5 | (i) a failed candidate is discarded and recorded with the reason (ii) a promoted candidate becomes the current best (iii) the previous one is kept and can be restored | (i)(ii) `store` `decision` record with the failing condition and its value; current best is the latest promote or restore decision (iii) `cli restore` appends a decision; formula text is found by digest in the raw store, the delivery pull request, or the pinned install, looked up in that order; if none holds it (an unpromoted candidate whose machine was lost), restore is refused with that reason | unit `test_promote_then_restore`; unit `test_restore_refused_without_formula_text` |
| AC-7.6 | (held locally) requirements file L208-209; `source.md` heading AC-7.6 | (i) what it came from (ii) which Verdict produced it (iii) its scores in every cycle | (i) `configs.parent` and `changed_factor` (ii) `configs.origin.verdict` → `verdict` record (iii) query over trial records by `config_id` (`report`) | unit `test_lineage_walks_to_baseline` |
| AC-7.7 | (held locally) requirements file L210-211; `source.md` heading AC-7.7 | (i) a promoted change is delivered to the agentfactory repository as a pull request (ii) that carries its evidence (iii) the loop does not merge it | (i) `deliver` opens a fork pull request with the delivery credential (ii) body generated from tracked records only, checked by `privacy` before the call (iii) `deliver` contains no merge call (unit test) | unit `test_deliver_has_no_merge_call`; unit `test_dry_deliver_opens_nothing` |
| AC-7.8 | (held locally) requirements file L212-213; `source.md` heading AC-7.8 | (i) each run needs nobody present (ii) a run finishes the open cycle, then produces candidates (iii) the next run evaluates them | (i) as AC-2.1 (ii) `cycle`: closing the last slot records decisions, runs `improve`, closes the cycle (iii) the next `cycle` opens a manifest listing those candidates; a run never does both for one candidate | unit `test_two_runs_candidate_then_decision` on a simulated runner |
| AC-8.1 | (held locally) requirements file L217-218; `source.md` heading AC-8.1 | (i) the improvement step never sees held-out items (ii) their graders (iii) their results (iv) anything from the held-out repository | (i)-(iv) `view` constructs the analysis container from tuning-set bundles only; behavioural test: a canary held-out bundle and record are planted and a search inside the container finds neither; web tools are denied for that session and its transcript is scanned for this repository's name (`improve`) | container `test_held_out_canary_not_findable_in_analysis_container` |
| AC-8.2 | (held locally) requirements file L219-220; `source.md` heading AC-8.2 | (i) promotion requires the held-out set, including the held-out repository (ii) a configuration that wins only on repositories it was tuned on is not promoted | (i)(ii) `rules.decide("promotion-v1")` takes held-out results as a required input and evaluates the same conditions on them | unit `test_promotion_requires_held_out_results` |
| AC-8.3 | (held locally) requirements file L221-222; `source.md` heading AC-8.3 | (i) results are reported per repository (ii) every claim names the repositories it rests on (iii) no claim is made for repositories not run | (i) `report` groups by `labels.repo_id` (ii)(iii) `report` generates claim text with the repository list and the fixed claim limits | unit `test_report_groups_by_repository_and_names_them` |
| AC-8.4 | (held locally) requirements file L223-225; `source.md` heading AC-8.4 | (i) at a set interval the current best is also run on a few full-size tasks (ii) a ranking disagreement with the small set is reported (iii) promotion stops until the item set is revised | (i) `plan` adds full-size items every `full_size_every` cycles, for the current best and the shipped baseline, paired (ii) `rules.decide("agreement-v1")` writes an `agreement` record; disagreement is a sign reversal beyond the noise measured on those tasks (iii) `promotion-v1` refuses while a disagreement is open | unit `test_agreement_v1_sign_reversal`; unit `test_promotion_refused_while_disagreement_open` |
| AC-8.5 | (held locally) requirements file L226-227; `source.md` heading AC-8.5 | (i) new items are added from recent history on a schedule (ii) items every configuration passes in the same time are retired | (i) `item_ops` refresh every `refresh_every` cycles (ii) `items` retirement event with reason | unit `test_refresh_admits_and_retires` |
| AC-8.6 | (held locally) requirements file L228-228; `source.md` heading AC-8.6 | (i) formula changes per cycle are capped, default 1 per agent | (i) setting `formula_changes_per_agent`; `improve` refuses a second candidate | unit `test_second_formula_candidate_refused` |
| AC-8.7 | (held locally) requirements file L229-230; `source.md` heading AC-8.7 | (i) the baseline is re-run periodically so drift is not mistaken for improvement | (i) every cycle runs the baseline on every item (`plan` pass 1); `report` drift table across cycles; `rules` anchor comparison against the shipped baseline | unit `test_drift_table`; unit `test_anchor_comparison_blocks_promotion` |
| AC-9.1 | (held locally) requirements file L234-235; `source.md` heading AC-9.1 | (i) generated by the script from stored results (ii) viewable by opening it locally (iii) no service has to be running | (i) `report` from tracked records (ii)(iii) one self-contained static HTML file with inline data and inline SVG | unit `test_dashboard_has_no_external_request` |
| AC-9.2 | (held locally) requirements file L236-237; `source.md` heading AC-9.2 | (i) a leaderboard per agent kind, shown graphically (ii) quality on one axis, wall-clock on the other (iii) one point per configuration (iv) baseline and current best marked | (i)-(iv) `report` dashboard scatter per agent kind; a test compares the data series embedded in the file with the records | unit `test_dashboard_series_match_records` |
| AC-9.3 | (held locally) requirements file L238-238; `source.md` heading AC-9.3 | (i) agents are ranked within their own purpose, never across kinds | (i) `report` has no cross-kind table or chart | unit `test_no_cross_kind_ranking` |
| AC-9.4 | (held locally) requirements file L239-240; `source.md` heading AC-9.4 | (i) trend of quality, busy time and cost across cycles (ii) the current best configuration (iii) candidates tried and why each was promoted or rejected | (i) `report` agent page from trial records (ii) latest promote or restore `decision` (iii) `decision` records: enumerated condition and its value, rendered as a sentence | unit `test_agent_page_trends_and_reasons` |
| AC-9.5 | (held locally) requirements file L241-241; `source.md` heading AC-9.5 | (i) a link per trial to its stored records | (i) `report` links to `results/<cycle>/trials/<trial_id>.json` and shows the local bundle as present or absent | unit `test_trial_links_resolve` |
| AC-9.6 | (held locally) requirements file L242-242; `source.md` heading AC-9.6 | (i) tokens, list-price equivalent and wall-clock used per cycle (ii) how far the cycle has got | (i) `run` records (`store`), summed by `report` (ii) finished slots out of planned (`plan`, `cli status`) | unit `test_cycle_page_totals_and_progress` |
| AC-10.1 | (held locally) requirements file L246-247; `source.md` heading AC-10.1 | (i) eval runs spend from the Max subscription (ii) no separately billed key is used (iii) fast mode is excluded | (i) `constructor` injects `CLAUDE_CODE_OAUTH_TOKEN` (spike S2) (ii) `constructor` asserts, from inside the launched session's environment, that no API key, auth token or key helper is set; `configs.admit` refuses a profile carrying one (iii) as AC-4.2 | container `test_launch_refused_with_api_key_present`; spike S2 |
| AC-10.2 | (held locally) requirements file L248-249; `source.md` heading AC-10.2 | (i) prints the projected number of trials before starting (ii) prints tokens, list-price equivalent and wall-clock actually used when it stops | (i) `cycle` prints the `plan` line from `plan` (ii) `cycle` closing `used` line from `run` totals | unit `test_console_plan_and_used_lines` |
| AC-10.3 | (held locally) requirements file L250-250; `source.md` heading AC-10.3 | (i) hitting the weekly limit is a normal stop, not a failure | (i) `cli` exit code 0 with `STOP reason=usage_limit`; the cut-off attempt is `invalid`, never failed | unit `test_usage_limit_exits_zero_and_marks_invalid` |
| AC-INC-1 | (held locally) requirements file L557-557; `source.md` heading AC-INC-1 | Delivers: (i) repository (ii) container (iii) one script (iv) a `fable-implement` item set meeting 3.3 to 3.5 (v) stored baseline results. Done when: (vi) a fresh checkout runs one cycle with nobody present (vii) a stopped cycle resumes without repeating a trial (viii) every item is well-formed and traced to its source case (ix) `/perfeval-agent` produces a Verdict from the stored results alone | (i) this repository (ii) control image and L0-L3 (`constructor`) (iii) `evals` (iv) `items` + `item_ops` (v) `store` (vi) `doctor` spikes S1-S9, then `cycle` (vii) `cycle.reconcile` + `plan` (viii) `items` validation events and provenance (ix) `view` (S9) | the increment 1 exit tests of Implementation Plan phases 1 to 7 |
| AC-INC-2 | (held locally) requirements file L558-558; `source.md` heading AC-INC-2 | Delivers: (i) configurations (ii) repeats (iii) the dashboard. Done when: (iv) one cycle scores the baseline and at least two other configurations (v) the leaderboard shows them | (i) `configs` + `admit` (ii) `plan` rounds (iii)(v) `report` dashboard (iv) `cycle` + `rules` | the exit tests of Implementation Plan phase 8 |
| AC-INC-3 | (held locally) requirements file L559-559; `source.md` heading AC-INC-3 | Delivers: (i) the improvement loop (ii) the held-out set (iii) promotion and rollback (iv) lineage. Done when: (v) two consecutive cycles run unattended (vi) the first produces a candidate (vii) the second promotes or rejects it by rule 7.4 and records why | (i) `improve` + `view` (ii) `items` split (built in increment 1 for the sealed stage) (iii) `rules.promotion-v1`, `cli restore` (iv) `configs` lineage fields (v)(vi)(vii) `cycle` one-step-per-run state, `decision` records | the exit tests of Implementation Plan phase 9 |
| AC-INC-4 | (held locally) requirements file L560-560; `source.md` heading AC-INC-4 | Delivers: (i) reviewing agents (ii) root-cause agents (iii) design agents (iv) full-size validation. Done when: (v) each added kind has an item set meeting 3.3 to 3.5 (vi) and appears on the leaderboard | (i)(ii)(iii) `graders.reviewing`, `graders.root_cause`, `graders.design_plan` (iv) `rules.agreement-v1` (v) `items` per kind (vi) `report` | the exit tests of Implementation Plan phase 10 |

## Architecture Elevation Verdict

**Verdict**: Frame-lift required

The verdict applies to the carried-state part of the concern "a trial's score is caused by the
configuration under test and nothing else". It is honoured in full.

**The lift (Candidate 0).** A trial's start state is constructed, never cleaned: one factory
per trial attempt from an immutable image, and one throwaway remote per trial attempt (after
cross-review, a local bare repository inside the trial factory, not a GitHub repository). The
invariant is "nothing a trial can write is readable by another trial" (the assessment says
"a later trial"; with more than one lane it has to cover a concurrent one too). Why it is
required and not a preference, each point checked in the main context
(`investigation-notes.md`):

- `af sling --reset` spares the memory vault and `af memory` has no verb that empties it.
- The learned-data cache is rewritten from the step records at every step close, so clearing
  the cache alone is undone.
- The inventory of where a factory keeps state is agentfactory's (27 path constructors in
  `internal/config/paths.go`, plus state that file deliberately does not list). A scrub is a
  deny-list over an open set; construction is an allow-list.
- ADR-019 does not constrain what a new container is created with.

**How the redesign was done.** The Dimensions analyst's first pass was stopped and archived
under `pre-elevation/`. The nine dimension files in this directory are the re-spawned pass,
written with the assessment as a binding input. Every option that keeps a long-lived, cleaned
factory is marked REJECTED in them.

**The carried obligation.** Two points of the lift are unproven because this machine has no
container runtime: that a factory image taken after initialisation starts cleanly in a new
container (spike S1), and that an `af sling`-launched session runs unattended with only the
subscription token (spike S2). They are the first build steps. The fallback ladder, in order:

| Rung | Construction | Used when | What is lost |
|---|---|---|---|
| A | start each trial factory from image L3 (factory already initialised) | S1 and S2 pass | nothing |
| B | start from L2 and run the factory initialisation at trial start | S1 fails | start-up time per trial; the invariant holds unchanged |
| C | one container per lane; factory root and home directory restored from a snapshot before each trial | A and B both fail | long-running processes and the telemetry backend's own data persist across trials. This rung is weaker and is recorded in every `start_digest` |

If rung C also fails, no cycle runs. Trials built on different rungs are never compared.

**The offered candidates.**

| Candidate | Taken? | Note |
|---|---|---|
| 1. Two GitHub credentials with disjoint reach | Superseded by cross-review finding C-1 | A trial factory now holds no GitHub credential at all, so there is nothing to scope. The one GitHub writer is the delivery step, with its own credential, outside any trial factory |
| 2. Identity read from the run's own records | Yes | The assessment's one exception (request speed) does not hold on Claude Code 2.1.322, where transcripts carry it. Effort level is read from transcript request records, not from step records, which only echo the configured value |
| 3. The task as text instead of an issue | Yes, after cross-review finding C-1 | The formula accepts inline text, and with a local remote its only `gh` call is `gh pr create`. This departs from the wording of C-T-12 and is operator question 12 |
| 4. Private stores outside the checkout | Rejected | C-DEC fixes the location |
| 5. `af telemetry compare` as the comparator | Rejected | It voids a comparison whose arms differ in model |

## Problem Statement

Held locally in `source.md` under "Problem Statement (verbatim)" (requirements file L3-45); not
reproduced here pending operator question 13. In one sentence, from the repository's public
`README.md`: answer with evidence what the best way is to make each agentfactory agent faster
without reducing the quality of what it produces.

## Proposed Design

Nothing below exists yet: the repository holds no code. Every name is a proposal. Detail beyond
this section is in the dimension files, cited by decision id (D1.1 is `api.md`, D2 `data.md`,
D3 `ux.md`, D4 `scale.md`, D5 `security.md`, D6 `integration.md`). The dimension files were
written before cross-review round 1 and were not rewritten: where one of them differs from this
document (the GitHub trial repository, the sandbox credential, the issue as task carrier, the
per-agent cap, unkeyed marker digests), this document governs.

### Overview

The operator runs `./evals`. A small shell script checks for a container runtime and starts a
control container, which holds all harness logic. For each planned trial the control container
builds or reuses an image holding agentfactory at its pin, the item's repository at its starting
commit and an initialised factory; starts a new factory container from the image, in which the
repository's only remote is a local bare repository seeded with that one commit; launches the
agent with `af sling`, giving the task as plain text; watches the run from a root-owned monitor
the agent cannot touch; copies out the step records, telemetry report, transcripts and formula
text as one sealed archive; removes the container; grades the collected diff; and writes one
immutable result record. A planner orders trials so every item runs once under the baseline
first. Decision rules fixed in the cycle's manifest are evaluated only when a stage is complete.
A report is generated from the tracked records alone.

### Key Components

**Host.** `evals`, a POSIX `sh` shim. Its whole job: find a container runtime, build or start
the control image with the checkout mounted and the runtime socket, pass arguments and signals
through. It never invokes `af`.

**Control container.** Python (standard library only) plus the pinned SWE-bench harness and the
container CLI. It is the only holder of the runtime socket and never runs a model session.

**Images.** L0 is agentfactory's own base image built from the pin's `Dockerfile`. L1 adds
`af` built from source and Claude Code at the version the pin fixes. L2 adds one repository
version's test environment and runs its suite once, so dependency and build caches are in the
image. L3 adds the item's starting tree as a single commit, the factory initialisation,
`af install --agents`, the fixed posture, and the formula version under test, written into the
factory's formula store as the last build step. L3 also makes the trial tamper-resistant: a
root-owned `/etc/claude-code/managed-settings.json`, an agent user with no `sudo`, a `gh`
stand-in first on PATH with no real `gh` present, and a root-owned monitor. Images are built
before any credential exists and are never pushed.

**Trial factory.** One container per trial attempt from L3, on an internal network whose only
exit is an egress proxy that allows the model provider's hosts and nothing else; the exact host
list is frozen by a spike that records what a clean session contacts. No bind mount, no runtime
socket, not privileged, no GitHub credential. Inputs are an allow-list (the `StartSpec`, hashed
to `start_digest`). In it run the agent session, as a user with no `sudo`, and agentfactory's
watchdog with shipped settings. `af up` is never run there, because with the pin's starter
configuration it would start a manager and a dispatcher and turn the improvement hook on.

**Managed settings.** The root-owned settings file is the highest-precedence scope and the
agent cannot edit it. It denies `WebSearch`, `WebFetch` and every `mcp__*` tool, sets
`CLAUDE_CODE_DISABLE_WEB_FETCH=1` and `CLAUDE_CODE_DISABLE_FAST_MODE=1`, and sets
`autoContinueAtUsageLimit` to false. Web search runs on the model provider's side, so no egress
rule can stop it; the deny rule is the control, and any attempt whose transcript shows a
web-tool or `mcp__` call is void. These keys and their effect are facts about Claude Code taken
from its documentation and from strings found in the pinned binary, not from a run: each has a
probe in the format canary, and because Claude Code refuses to start on a managed file it cannot
parse, the image build parses the file. If removing `sudo` stops `af` or the formula from
working (spike S3), the fallback is to keep `sudo` and make the settings file immutable from
the host side; if neither works, no cycle runs.

**Trial remote.** One local bare repository per attempt, created inside the trial factory
and seeded with the item's starting state as a single commit with a fixed author and date. It is
the repository's only remote. A local bare remote passes every git step the formula runs,
including default-branch detection (tested by the analyst, `rootcause_concern_8.md`). The task
is the argument of `af sling`: the item's issue text with every GitHub URL, issue number and
instance id removed. On that path the formula's only `gh` call is `gh pr create`. The `gh`
stand-in records its arguments, prints a URL-shaped line and succeeds; every other subcommand is
logged and fails, so an attempted live query leaves a record. The remote is discarded with the
container.

**Modules** (Python package `evals`, layered; a module imports only from lower layers):

| Layer | Module | Owns |
|---|---|---|
| 0 | `settings`, `schema` | the one settings loader (including `EVALS_PRO_DATA`); every record, item, configuration, `StartSpec` and bundle-manifest schema with versions |
| 1 | `parsers`, `plan`, `privacy`, `runtime`, `github`, `store` | native step records and transcripts by version; the pure planner; marker check, redaction and fingerprint; the only container-CLI calls; the delivery pull request and the branch-ruleset read-back (never used by a trial); immutable records, the write-ahead journal, the run lock and bundle files |
| 2 | `identity`, `items`, `configs` | what ran, read from the run's own records, plus `comparable`, busy time and volume; item records, the split manifest and admission computed from events; configuration records and `admit` |
| 3 | `rules`, `constructor`, `graders`, `view` | sizes, `decide`, the end-of-trial classifier, `guard`, the verdict table and the promotion-rule simulation (all pure); images, `start`, launch assertions and `destroy`; C1, C2, C3 and later graders; the analysis container |
| 4 | `runners`, `collect`, `report` | `af_sling` and `no_formula`; streaming members out and sealing; the Markdown report and the dashboard |
| 5 | `item_ops`, `improve`, `deliver`, `doctor` | item validation and pilot; the improvement session; the pull request to agentfactory; preflight, the spikes and the format canary |
| 6 | `cycle` | the orchestrator: reconcile, plan, run, grade, record, decide, improve, report; stop detection |
| 7 | `cli` | the command surface |

**Sequence of one trial** (`af_sling` runner):

1. `constructor.start`: create the trial factory from L3 with the subscription token in its environment; create the local bare remote from the starting commit and make it `origin`; write the one model profile.
2. `constructor` assertions, read from inside the container: vault empty; no step record; telemetry recording on; improvement switch off; no manager or dispatcher session; no API key, auth token, key helper or GitHub token in the launched session's environment; no `sudo` for the agent user; the managed settings file parses; `git rev-list --all` holds only ancestors of the starting commit; the egress probe (GitHub, a package index and a search host must all be refused).
3. Launch: `af sling --agent <agent> --model <profile> --input-digest <sha256> "<scrubbed task text>"`. `--accept-window` and `--reset` are never passed.
4. The root-owned monitor tails every transcript and the step records at an interval well under the watchdog's 300-second silence timeout, and writes one terminal status to a root-owned file: done (`instance_end` and every Claude process exited), usage limit with its type, authentication, API error, stall, cap, or kill. On any status but done it tears the sessions down at once, before a watchdog nudge can act.
5. On done, run `af telemetry report --agent <agent> --json` for each agent with records.
6. `collect`: stream out the bundle members, including the `gh` stand-in's log and the proxy's log for the trial; write the diff from the starting commit, excluding the paths agentfactory manages; compare the transcripts with the monitor's root-owned mirror; redact injected secrets and scan; scan for the item's forbidden references; seal.
7. `constructor.destroy`, which refuses an unsealed bundle: remove the container.
8. `graders`: grade the stored diff from the control container. `identity`: compute what ran. `rules`: classify how the trial ended. `store`: write the trial record and the grade record.

**Trial status.** `finished` is an allow-list: the run reached `instance_end`, or ran past its
cap while busy with no blocking cause, and in either case no interval without a request in
flight exceeds the pre-registered gap bound. The gap check catches a limit that was missed and
waited out. Only `finished` closes a slot. `invalid` (a named infrastructure cause, a record
shape the parser has no fixture for, a request whose speed is not the known normal value, a
web-tool or `mcp__` call, a `gh` call other than `pr create`, a forbidden-reference hit, an
incomplete bundle, a transcript that differs from the monitor's mirror), `void` (what ran
differs from what was requested) and `interrupted` keep their record and are replaced by a new
attempt, up to `max_attempts_per_slot`.

**How a trial's end is classified.** Signals: `instance_end`; a `pr create` recorded by the `gh` stand-in; mail the agent addressed to the supervisor, by subject class; session idle time; cap
reached. `af` has no outbox verb: `af mail inbox --json` lists a recipient's unread mail, so the
harness runs it as the provisioned (never started) supervisor identity in the trial factory after
the run ends, where everything is still unread. How that identity is selected from outside a
session is part of spike S3; if it cannot be, the signal is dropped and such an exit is
classified by idle time and cap alone. Precedence: a blocking infrastructure cause (usage limit, authentication failure,
endpoint unreachable beyond `infra_block_minutes`, an infrastructure-class respawn, container
loss) makes the attempt `invalid`; a step-boundary hand-off is counted and does not invalidate; a recovered retry is counted on the record and does not invalidate; an escalation
about the task is an agent outcome, graded on whatever diff exists; an over-cap run with no
blocking cause is a failure. The classifier is keyed to transcripts captured by a fault-injection spike (a local proxy that
returns an overload error, a usage-limit error, an authentication error, a stalled first byte
and a dropped stream), scrubbed and committed as fixtures per pinned Claude Code version. No
error record is ever observed in a normal run, and the analyst found that none of 19 documented
error texts matches agentfactory's own patterns, so without those fixtures the classifier has
no tested source. Precondition: the subject-class table matches the formula digest.
When it does not (a new formula version), `configs.admit` refuses the configuration until the
table is regenerated.

**Usage-limit stop.** The monitor reads the live transcript for the usage-limit error record
(its shape taken from the fault-injection fixtures) and tears the trial down on a hit, recording
whether the session or the weekly limit was named. Two backstops stop the run when the record is
missed: a one-request canary on the same credential before each trial and after any attempt
that ends without `instance_end`, run as a headless call in a short-lived container from L1
(never in the control container); and a breaker on two consecutive attempts with no model output
in their final minutes. Auto-continue is switched off in the managed settings, because with it
on an attempt cut off by the session limit resumes after the reset and reaches `instance_end`
hours later; the gap check in `finished` catches that case if the switch fails. The watchdog's
nudge matters for the same reason: it sends keystrokes into a pane that may be showing the limit
menu, so teardown has to come first. A canary that fails for a reason other than a limit is an
infrastructure block: it is retried for up to `infra_block_minutes`, then the run stops with
exit 3. Whether the script may wait out a session limit is operator question 10; until
answered it stops.

**Grading (`fable-implement`).**

- **C1, held-back tests.** The SWE-bench harness 5.0.2, run from the control container with a
  run id unique to the attempt and grade number. The prediction is the agent's diff from the
  starting commit minus every path in the item's held-back test patch: `fable-implement` writes
  tests, and when its diff creates a file the test patch also adds, the harness's checkout of
  the test files fails without stopping, so the held-back tests are silently not applied (the
  analyst counts 17 such items in SWE-bench Verified). The agent's own test changes are kept as a
  separate artefact for C2. A fixture reproduces the collision. Resolved is a pass. Unresolved and empty patch
  are fails. A container, pull or timeout error, or either failure flag, is a grade error: the
  stored diff is graded again and the trial is never re-run. A patch that does not apply is
  treated as a grade error once; if it repeats it is recorded as failed with that reason and
  flagged. `f2p_share` is the share of fail-to-pass tests that pass; it is not computed for
  repositories whose log parser counts a missing test as a pass.
- **C2, the agent's tests pin its change.** Run in the item's grading image. Precondition: the
  tests the agent added or edited pass on its final state three times. Then each non-test hunk
  is reversed in turn and those tests are run. Four results: an assertion failure (pinned), a
  build or collection failure (not evaluable), all pass (unpinned), an infrastructure error
  (retried). The score is pinned over evaluable, with the not-evaluable count beside it. No
  tests is 0 with that reason; no non-test hunk is "not applicable", never 1. The diff
  algorithm and context width are fixed in the rule. The reported share counts hunks in code
  files by the item's patterns; the unfiltered share is stored beside it. A per-test-runner
  table tells a build failure from an assertion failure and must exist before an item of that
  language is admitted.
- **C3, scope.** Added lines and files touched beside the reference fix's. No threshold.

**Item admission.** An item is a tracked record that references its source (dataset name,
revision and instance id, or repository, issue and fix commit) with content hashes; held-back
tests and the reference fix are fetched into the control container only. Admission is computed
from events: the reference passes and the starting state fails, in the grader's image and in L2
under the trial's egress policy; the suite passes on the starting state three times in the
trial image, or the item carries a known-failing list and a label; each fail-to-pass test is
classified by how it fails on the starting state, and a build, import or collection failure
labels the item `interface-coupled`, reported apart from quality comparisons; the pilot did not
drop it. Admission records the suite's duration S, and the time cap belongs to the pair of
agent and item: `cap = floor(agent) + N_full × S × margin`, with `N_full` the number of full
suite runs the formula prescribes (3 for `fable-implement`: steps `preflight-tests`,
`phase-7-verify-wide-sideways` and `run-tests`). A cap set only above the agent's floor would
fail whole repositories with long suites. Speed items must have S under a plan limit, since a
long suite dilutes any token-driven saving. Each item records three dates (issue created, fix
merged, first public), and `configs.admit` refuses a comparison between two models unless every
item's three dates are later than both models' cutoffs.

**Decision rules.** Data with an id, named in the manifest, evaluated by `rules.decide` only
when every slot of the stage is closed: `instrument-v1`, `screen-v1`, `live-v1`,
`promotion-v1`, `agreement-v1`. The noise floor is measured on a fresh pair of baseline runs
taken after the item set is fixed; that pair never removes an item from the decision it
measures. Sizing does not reuse the requirements' formula as it stands: in a paired design the
drop to detect cannot exceed the disagreement rate, so the worked example's inputs (a 0.35 drop
at a 0.2 rate) cannot occur. Quality is sized with an exact McNemar test from the measured
rate, and inputs with a drop above the rate are refused; speed is sized with t, from a paired
standard deviation measured on runs that did not select items; each item kind is sized
separately. The worked example stays as a regression test of the arithmetic, labelled
infeasible. Operating characteristics are simulated from the measured noise and printed before
the first trial and with every decision, for `screen-v1` as well as `promotion-v1`: the
probability of passing an identical candidate, and of passing one truly 25% faster with no
quality change. The analyst's calculation is that the screen rule as worded rejects an equally
good candidate 21 to 44% of the time and passes a truly faster one only 18 to 32% of the time;
the simulation replaces those figures with ones from the project's own noise, and when the
second probability is below one half the report says the rule cannot decide on this set. For
`promotion-v1` each term is defined over repeats (an item is passed by a configuration when it
passes in a majority of its repeats; the time clause compares, per item, the candidate's median
with the current best's fastest repeat and must hold on every item both ran). Every promotion
is also compared with the originally shipped baseline over all baseline trials accumulated on
the same items, and a loss beyond `anchor_loss_max` blocks it.

**The report.** One table per agent as the source's "What a run produces", the verdict from a
closed decision table (the three verdicts plus named non-verdicts such as "no change worth
acting on", "instrument not fit" and "comparison void"), results per repository, labels
(`set unproven`, contamination), the fixed claim limits, and conditions: invalid, void and
interrupted counts by cause with the elapsed time at invalidation, escalation rate, respawns
and fidelity flags per configuration, and the per-step breakdown.

**Privacy wall.** Tracked records have no free-text field. `./evals check-private` scans the
tree, the commit messages and author fields of a pushed range, and any pull-request or issue
body before it is sent. Markers in the one tracked file are structural patterns in clear and
private identifiers as HMAC-SHA-256 digests, keyed with a secret held outside the repository
and as a CI secret; an unkeyed digest of a low-entropy identifier can be reversed by brute
force. Where `pro-data/` exists, a local untracked fingerprint of its text catches copies and
near-copies. No file under `results/` may be modified or deleted, and no tracked file may be an
agentfactory source or formula file. The check runs in three layers. Hooks are the first, and
they do not cover agents: agentfactory points every agent session's `core.hooksPath` at its own
hook directory, which has no pre-push hook, so a tracked pre-push hook never runs for an
agent's push. CI therefore runs the check on every push and pull request, and the operator adds
a branch ruleset on `main` once that requires a pull request and that check. `doctor` reads the
ruleset back and a cycle refuses to start without it. A push to another branch is still public
before CI sees it; that residual is stated.

**Improvement loop (increment 3).** After the stage decisions, `view` builds an analysis
container from L1 holding copies of the tuning-set bundles of the current best configuration,
laid out as a factory root; no mount, no GitHub credential, model-provider egress only. A
headless session there runs `/perfeval-agent` and is asked to apply the lever. `rules.guard`
checks a formula candidate in three layers: structural (step ids, gate steps, `needs` edges,
artifact paths, numeric thresholds), lexical (a deleted or altered line in a gate step, command
block or exit-criteria paragraph, or an added exempting word, rejects), and behavioural (C1 and
C2 on tuning and held-out in the next cycle). The candidate's text stays in the local raw store;
at promotion `deliver` opens a fork pull request on agentfactory with evidence generated from
tracked records, and never merges.

### Component Dependency Graph

Import layers are the module table above; the graph is acyclic by construction. From
`dependencies.md`: `items` holds records and computes admission from events only, and running a
validation lives in `item_ops`; `rules` imports `identity`, and `identity` imports no rule;
`cycle` imports `doctor`, and `doctor` imports no part of `cycle`. Image layers are a chain,
L0 to L3. Across runs there is one deliberate loop: a cycle's bundles feed the improvement
step, whose candidate enters the next cycle's manifest; a cycle never reads a candidate
produced from its own results.

Build order (critical path to the first cycle): operator prerequisites → shim, control image,
test tiers → `privacy` → pin, L0, L1, spike S1 → `runtime`, `constructor`, spikes S2 and S5, the
managed-settings probes → `af_sling`, `collect`, spikes S3, S4 → `parsers`, `identity` → `graders`, spike S7 →
environment recipe, L2, L3, spike S8, first items → `cycle`, `report` → `view`, spike S9 → the
split manifest and the sealed stage. `schema`, `store`, `plan` and the pure rules proceed in
parallel from the second step.

Everything synthesis added beyond the dimension files:

| Addition | Owning component | Phase that builds it | Files it edits |
|---|---|---|---|
| Egress preflight probe (GitHub, a package index and a search host must be refused), result stored on the trial record | `constructor` | 2 | new: `src/evals/constructor.py` |
| Task-text scrubber (GitHub URLs, issue numbers, instance ids removed); the local bare remote; the `gh` stand-in | `constructor` | 2 | new: `src/evals/constructor.py`, `docker/trial/gh` |
| Usage canary request before each trial | `cycle` (calls `runtime`) | 7 | new: `src/evals/cycle.py` |
| End-of-trial classifier with precedence, and the subject-class table keyed by formula digest | `rules` | 4 | new: `src/evals/rules.py`, `src/evals/data/end-classes.json` |
| `grade` as its own record kind | `schema`, `store` | 3 | new: `src/evals/schema.py`, `src/evals/store.py` |
| Run lock against two concurrent script runs | `store` | 3 | new: `src/evals/store.py` |
| `shim` test tier and the tripwire-`af` test | tests | 1 | new: `tests/shim/`, `tests/container/` |
| Isolation canary test, one canary per channel | tests, `doctor` | 4 | new: `tests/container/` |
| The hold-constant field list as a tracked data file, with a drift test against the pinned `af` check names | `identity` | 4 | new: `src/evals/data/hold-constant.json` |
| Host fields on run and trial records (`host_os`, `host_arch`, `emulated`, `cpu_count`) | `identity` | 4 | new: `src/evals/identity.py` |
| Pair gap per comparison and the adjacency baseline repeat | `plan`, `rules` | 3 | new: `src/evals/plan.py`, `src/evals/rules.py` |
| Promotion-rule definitions over repeats and their simulation | `rules` | 9 | `src/evals/rules.py` |
| Anchor comparison against the shipped baseline | `rules`, `report` | 9 | `src/evals/rules.py`, `src/evals/report.py` |
| Verdict decision table including non-verdicts | `rules`, `report` | 7 | `src/evals/rules.py`, `src/evals/report.py` |
| C2 four-way result and the per-test-runner failure table | `graders` | 5 | new: `src/evals/graders.py`, `src/evals/data/runner-failures.json` |
| Fail-to-pass failure-kind classification, `interface-coupled` label, suite-green repeats | `item_ops`, `items` | 6 | new: `src/evals/item_ops.py`, `src/evals/items.py` |
| Held-out exposure count per item | `items`, `report` | 9 | `src/evals/items.py`, `src/evals/report.py` |
| Invalid-rate and escalation-rate reporting | `report` | 7 | `src/evals/report.py` |
| `pro-data/` text fingerprint, commit-message hook, hooks-path preflight | `privacy`, `doctor` | 1 | new: `src/evals/privacy.py`, `.githooks/` |
| Settings `infra_block_minutes`, `pair_gap_max_s`, `anchor_loss_max`, `c2_pass_threshold`, `suite_green_runs` | `settings` | 1 | new: `evals.toml`, `src/evals/settings.py` |
| Root-owned managed settings (web tools and connectors denied, auto-continue off, fast mode off); agent user without `sudo` | `constructor` (L3 build) | 2 | new: `docker/trial/managed-settings.json`, `docker/factory.Dockerfile` |
| Root-owned in-container monitor with a transcript mirror | `runners` | 4 | new: `src/evals/monitor.py` |
| Fault-injection spike and its per-version transcript fixtures | `doctor`, `parsers` | 4 | new: `tests/instrument/fault_proxy.py`, `tests/fixtures/transcripts/<version>/` |
| Gap check in `finished`; void on a web-tool, `mcp__` or non-`pr create` `gh` call | `rules`, `identity` | 4 | `src/evals/rules.py`, `src/evals/identity.py` |
| C1 prediction minus test-patch paths, with a collision fixture | `graders` | 5 | `src/evals/graders.py`, `tests/fixtures/` |
| Suite duration S, the per-(agent, item) cap formula, the three item dates and the cross-model date rule | `item_ops`, `items`, `configs` | 6 | `src/evals/item_ops.py`, `src/evals/items.py`, `src/evals/configs.py` |
| Exact McNemar and t sizing; simulation of `screen-v1` | `rules` | 3 | `src/evals/rules.py` |
| Keyed marker digests; the privacy check in CI; branch-ruleset read-back | `privacy`, `github`, `doctor` | 1 | `src/evals/privacy.py`, `.github/workflows/ci.yml` |

None of these adds an import that the three "imports no" statements above forbid: the
classifier, the simulation, the verdict table and the anchor comparison are pure functions in
`rules`, which imports `identity` and `schema` only; the canary request is in `cycle`, the top
of the graph; the probe and the rewriter sit in layer-1 and layer-3 modules that import nothing
above them.

### Interface

One script with a default action and subcommands (D1.1):

| Command | Does |
|---|---|
| `./evals` or `./evals run` | preflight, reconcile, print the plan, run or resume the default cycle, grade, store, improve, report, print totals |
| `./evals plan` | print the projected trials and stop |
| `./evals status` | progress of the open cycle, last stop reason, orphans, store sizes |
| `./evals doctor [--deep]` | list each prerequisite and its remedy; `--deep` runs the spikes and the format canary, which spend subscription tokens |
| `./evals item validate\|pilot\|list [ID…]` | admission checks and the pilot |
| `./evals report [CYCLE]` | regenerate the report and dashboard from tracked records |
| `./evals restore AGENT CONFIG_ID` | append a restore decision |
| `./evals perfeval CYCLE AGENT` | build the analysis container for a stored cycle |
| `./evals check-private` | the privacy check the hooks call |
| `./evals test [--tier shim\|unit\|container\|seed]` | run a test tier; a tier whose prerequisite is absent reports itself skipped, and the skipped count is printed |

Flags of `run`: `--agent`, `--config`, `--item` (selectors, which filter a run and never alter
the cycle's plan), `--max-spend`, `--max-wall` (caps, none by default, checked before each
trial so a run can overshoot by one trial per lane), `--repeats` (3), `--lanes` (1), `--cycle`,
`--no-improve`, `--dry-deliver`. Flags that shape a manifest apply only when a cycle opens.

Exit codes: 0 for a completed cycle or any normal stop (operator, usage limit, cap, instrument
not fit); 2 when preflight failed and nothing was spent; 3 for a harness fault, with finished
trials kept and unverified trial factories left in place and listed; 64 for a usage error. The
last line is machine-readable:
`STOP reason=<complete|operator|usage_limit|cap_spend|cap_wall|instrument_not_fit|fault> cycle=<id> done=<n>/<m>`.

Stopping: the first interrupt records the in-flight attempt `interrupted`, seals what it wrote,
and removes its factory. Creating the file `var/stop-after-trial` drains instead.
On every start the journal is reconciled: a trial factory whose run reached `instance_end` with
no record is collected and graded; one still running is adopted; one exited or missing is
recorded `interrupted`.

Settings come from environment variables, then the git-ignored `evals.local.toml`, then the
tracked `evals.toml`. Secrets are files named by settings: `EVALS_CLAUDE_TOKEN_FILE`,
`EVALS_PRIVACY_KEY_FILE`, and `EVALS_DELIVERY_TOKEN_FILE`, which only the delivery step reads.
No setting carries a GitHub credential into a trial.

### Data Model

Files only; no database (AC-6.1).

**Tracked** (numbers, identifiers and grades only; one immutable JSON file per record, each
with a schema version `v` and a `kind`; a correction is a new record that references the old):

| Kind | Path | Written when |
|---|---|---|
| `manifest` | `results/<cycle>/manifest.json` | the cycle opens; never again |
| `amendment` | `results/<cycle>/amendments/<n>.json` | items are added after a noise-floor result |
| `run` | `results/<cycle>/runs/<n>.json` | each script execution ends; carries host system and totals |
| `trial` | `results/<cycle>/trials/<trial_id>.json` | an attempt ends in any status |
| `grade` | `results/<cycle>/grades/<trial_id>.<n>.json` | a stored diff is graded or graded again; carries harness version, dataset revision, image digest |
| `decision` | `results/<cycle>/decisions/<n>.json` | a stage closes; a promotion, rejection or restore |
| `verdict`, `agreement` | `results/<cycle>/…` | `/perfeval-agent` ends; a full-size comparison ends |
| configuration | `configs/<config_id>.json` | content-addressed: agent, runner, formula digest, profile map, changed factor, parent, originating Verdict |
| item, split, events | `items/<kind>/…` | item record, `split.json`, validation, pilot, admission and retirement events |
| prediction | `predictions/<cycle>.toml` | before the cycle opens; its hash is in the manifest |

The trial record's blocks: `slot`; `requested` (`config_id`, `start_digest`); `observed`, read
from the run itself (`agent`, `af_version`, `af_commit`, `checkout_commit`, `tokenomics_state`
and the input digest, stored by `af` under the key `sling_digest`, all from `instance_start`;
`formula_digest` from `instance_start` and `instance_end`; Claude Code version; model and
effort level per request record; speed per response record; sub-agent models; sessions,
handoffs, respawns, compactions; start and end time); `speed` (`wall_ms`, `busy_ms`,
`over_cap_ms`); `volume`; `breakdown`; `conditions` (fidelity flags, interventions,
`end_signal`, `preflight_path`, default-branch head before and after, egress probe, secrets
redacted, host fields, lanes, price table); `labels` (repository, set, item kind,
contamination); `raw` (bundle hash and size).

**Local, git-ignored:** `var/raw/<cycle>/<trial_id>.tar.xz`, one sealed archive per attempt with
a manifest of members and hashes: native step records of every agent, `report.<agent>.json`,
the whole transcript tree, the formula text that ran, the recovery and fidelity logs, the
delivered diff, the `gh` stand-in's log and recorded `pr create` arguments, the monitor's
mirror, the proxy log for the trial, and `start-spec.json`. Grader output is a second
archive. `var/journal/<cycle>.jsonl` is the write-ahead journal. Bundles of private items go
under `$EVALS_PRO_DATA/raw/`. Candidate formula text is `var/raw/formulas/<digest>.toml`.

Busy time is defined in this repository over transcript fields (time with a request in flight
or a tool running; silence longer than `busy_silence_s` removed), tested on synthetic fixtures;
on the operator's machine a `seed`-tier test compares it with the private per-run table.

## Cross-Dimension Trade-offs

All fifteen dimension pairs of `conflicts.md`: thirteen tensions, one direct conflict, one pair
with none.

| Conflict | Resolution | Rationale |
|---|---|---|
| T1 API × Data: per-run flags against an immutable manifest | Flags that shape a manifest apply only when a cycle opens and are refused afterwards; selectors filter a run and never alter the plan | The decision rule needs the plan fixed before the runs |
| T2 API × Scale: caps against wasted trials | Caps are checked between trials; the overshoot of one trial per lane is stated | A stopped trial is spent budget with no result |
| T3 API × Security: the control container holds the runtime socket | Only harness code runs there; no model session ever does; trial factories and the analysis container get neither socket nor mount | The untrusted party is the agent, and it never shares a container with the socket |
| T4 API × Integration: two homes for a model profile | Configuration records are the only source for a trial; the tracked `.agentfactory/models.json` is left alone | Lineage needs an identity that cannot change under it |
| T5 Data × UX: reasons without free text | A reason is an enumerated condition plus its values; sentences are produced when the report is rendered | One free-text field is the hole the privacy rule warns about |
| T6 Data × Scale: an immutable manifest against a set the noise floor may change | Add-only `amendment` records; retirement events exclude replaced items at the next refresh | A candidate is judged against the baseline of the same cycle, and no finished trial may be repeated |
| T7 Data × Security: native bundles against credential removal; where private bundles live | Exact secret values and credential-shaped strings are replaced by a counted placeholder, then the bundle is scanned again; private-item bundles go under `$EVALS_PRO_DATA/raw/` | "Nothing stored contains a credential" is absolute; a placeholder changes no field a parser reads |
| T8 Data × Integration: identity from the run's records against a runner that writes none | The required identity set depends on the runner; the no-formula row's agentfactory fields are null by definition and its prompt-template digest stands in for the formula digest | A factory around the bare model would not be "no formula" |
| T9 UX × Scale: "stop at any time" against a wasted attempt | Stop now by default; drain as the opt-in; time and token projections print "unknown until measured" | The wording is about the operator's control; a seed-derived figure is a floor, not an estimate |
| T10 UX × Security: setup friction | No override flag; `doctor` names each missing piece and its remedy. After cross-review the setup is smaller: no sandbox organisation or trial credential, but a privacy key and a branch ruleset on `main` | The failures prevented cannot be undone once public |
| T11 UX × Integration: one unattended command against a spike that must come first | `run` makes the spike record itself when none exists for the current pins and stops with exit 2 if a required spike fails | One command, and no cycle on an unproven construction |
| T12 Scale × Security: lanes | One lane by default. After cross-review each trial's remote is local to its own container, so concurrent trials cannot read each other's repository; lanes remain a manifest constant because concurrency changes timing | What a trial can see matters, whoever wrote it |
| T13 Scale × Integration: construction and a second environment against cycle length | Accept the cost; content-keyed image caches make it mostly one-off, and the measured span excludes it | Duration ranks below a true baseline |
| X1 Security × Integration (direct): the agent must reach GitHub, and a trial must see nothing later than its start | Resolved by cross-review finding C-1: the premise was wrong. The formula accepts a plain-text task and works against a local bare remote, and its one remaining `gh` call is answered by a stand-in. The trial factory's egress is the model provider only; web tools are denied by managed settings; the forbidden-reference scan stays as a second layer | Detect-and-void over GitHub reads was a deny-list on the channel that decides the quality grade. Residual: the model's own memory of a public fix, which no network rule reaches |
| N1 API × UX: none | No action | Every operator action is a command, flag or setting of the API; the drain file changes no stored data |

## Cross-Perspective Conflicts

The three analyses ran without sight of each other. Each pair was checked.

| Finding Source | Finding | Conflicts With | Nature | Resolution |
|---|---|---|---|---|
| Elevation | Candidate 1: two credentials with disjoint reach make a real-repository write impossible | Security D5.2 | superseded | A trial factory holds no GitHub credential and cannot reach GitHub, so a write to a real repository is impossible by construction. `deliver` keeps its own credential and never runs in a trial factory |
| Elevation | Candidate 2's exception: request speed is visible only through telemetry | Data D2.3 | conflict | The code supports Data: 2.1.322 transcripts carry speed on every response record. The exception is dropped |
| Elevation | Candidate 2 reads `effort_level` from step records | Gap 6 | conflict | Step records echo the configured value. Effort is read from each transcript request record; the step-record field is kept only as a cross-check |
| Elevation | Candidate 3: the task as text | Integration D6.5 | conflict | Adopted after cross-review. Integration D6.5 chose an issue on a GitHub trial repository; that choice is reversed. Operator question 12 states the departure from C-T-12's wording |
| Elevation | Candidate 0 assumed the bootstrap ends at factory initialisation | Integration D6.2 (L3) | tension | It also provisions two agents and a telemetry backend. Spike S1 inventories what runs in a container started from L3; `af up` is never run; the launch assertions check for a manager or dispatcher session |
| Elevation | The invariant says "a later trial" | Scale D4.1 lanes | tension | Read as "another trial"; see T12 |
| Gap Analysis | Gap 8: an interrupted trial is "never resumed" | UX D3.3 reconciliation (adopt a trial still running) | conflict | Adoption kept: a trial factory that kept running was not disturbed, and adopting it only re-attaches the waiter. A factory that exited is `interrupted`. The clause is listed under Clauses declined |
| Gap Analysis | Gap 15: run the no-formula row through `af sling` with a carrier formula | Integration D6.3 (carrier rejected) | conflict | Headless and outside any factory, as C-WE-E2 says "no formula". The runner is named `no_formula`, never "bare", to avoid confusion with two unrelated flags. Operator question 5 |
| Gap Analysis | Gap 11: one image for the agent and the grader, built on the grading image | Integration D6.2 (rejected: it means copying agentfactory's Dockerfile) | conflict | Two builds of one specification, with an admission cross-check in both; the grader's environment is copied into L2 per repository where spike S8 shows it works. Host architecture, emulation, CPU count and image digest become identity fields |
| Gap Analysis | Gap 18: a patch that does not apply is a fail | Integration D6.4 (a grade error) | tension | Grade error once, graded again; if it repeats, recorded as failed with that reason and flagged |
| Gap Analysis | Gap 20: the promotion rule rejects an identical candidate most of the time | Scale D4.4 `promotion-v1`; the audit marked every clause YES | conflict | The rule is implementable, so the audit's YES stands, but it is not usable as worded on the item set the requirements ask for. Terms are defined over repeats, operating characteristics are simulated and printed with every decision, and the wording goes to the operator (question 8) |
| Gap Analysis | Gap 22: item selection and noise measurement share runs | Scale D4.2 (amendments after the noise floor) | conflict | The noise-floor pair is taken after the set is fixed and never removes an item from the decision it measures; flagged items are retired at the next refresh; sizing uses an upper confidence bound |
| Gap Analysis | Gap 27: busy time needs a public definition | Data D2.3 (the seed data's definition, cited by path) | conflict | Defined in this repository over transcript fields; the `seed` tier compares it with the private table |
| Gap Analysis | Gap 29: a credential hit fails the store step | Security D5.7 (redact and re-scan) | tension | Redaction kept, with the count on the record; a hit that survives redaction is the fault. Clause declined |
| Gap Analysis | Gap 34: candidates live on a fork branch | Data D2.6 (raw store only) | conflict | Raw store until promotion; the fork branch is created at delivery, after the privacy check. Two clauses declined |
| Gap Analysis | Gap 9: twelve formula exits mail a supervisor | Integration D6.7 posture (no supervisor in a trial factory) | tension | No supervisor is started. The mail it would have received is listed with `af mail inbox --json` as the supervisor identity and classified: about the task, graded; about infrastructure, invalid. The escalation rate per configuration is reported |
| Gap Analysis | Gap 36: proposed proofs are structural | Integration D6.9 (a unit test that greps for `af` calls) | tension | The structural tests stay and behavioural ones are added: a tripwire `af` on the host, a canary per isolation channel, a format canary per pin |
| Gap Analysis | Gap 4: a canary request per trial | Scale D4.5 (asking the subscription is "not viable") | tension | Compatible: the canary is a real one-request call, not a usage query. Added |
| Gap Analysis vs Elevation | Gaps 2, 3, 6 and 13 against Candidates 0, 1 and 2 | — | none | Independent analyses reached the same construction, credential split and identity source. The one difference is the effort source above |
| Decision History | ADR-015 (the store copy is derived from the source formulas; `af install` overwrites it) | Integration D6.2: a candidate is written into the store as the last L3 build step | tension | Consistent with the ADR's own account: an edit to the store copy lasts until the next install, and a trial factory is never re-installed. The digest is checked at start and end of every run |
| Decision History | ADR-017 (infrastructure commands must not delete customer data) | Constructor removes trial factories and repositories | none | The ADR binds `af` commands. The harness changes no `af` code and removes only containers and repositories it created |
| Decision History | ADR-018 (tests never disturb a running factory) | Test tiers | none | Tests run in the control container and in trial factories they create; none touches the factory that develops this repository |
| Decision History | ADR-019 (no af change may require container re-creation) | A new container per trial | none | Its scope excludes what a brand-new container is created with |
| Decision History | ADR-020 (`af install --init` registers manager and supervisor only) | L3 runs `af install --agents` | none | That is the explicit installation the ADR asks for |
| Decision History | ADR-022 (the vault is durable by design) | C-T-1 needs an empty vault | none | Met by a new factory, never by deleting from a vault |
| Decision History | ADR-026 (every change keeps or strengthens every security control) | The trial posture | none | The harness removes no control: agentfactory's hooks and settings run as shipped. It adds an egress proxy outside the factory |
| Decision History | ADR-028 (starter configuration derives from the source clone) | Trial-factory configuration | tension | The pin's starter `startup.json` turns the improvement hook on when `af up` runs. Resolved by never running `af up` and asserting the switch off |
| Decision History | ADR-029 (a declared window is a prediction; the host-applied one is an observation) | C-T-8 window check | none | `af sling` runs its own window gate and `--accept-window` is never passed; a refusal is recorded as a refused configuration |
| Decision History | Commits `90bdc3d` and `bf413de` track and then change six factory configuration files | API D1.5 | none | The harness neither reads nor edits them |
| Decision History | `.gitignore` excludes `pro-data/` and `IMPLREADME.md` | Design artifacts that copy the requirements | tension | The four wholesale copies stay uncommitted; operator question 13 |

No prior design exists for this repository (`.designs/` held only this issue), so there are no
prior-design rows to check.

### Cross-review round 1: the analyst's findings

The analyst (`rootcause-all`) reviewed this document against its own 21-concern analysis
(`.analysis/2/`). Both CRITICAL and all seven HIGH findings are incorporated. Claims that could
be checked against code on this machine were checked before the change; the rest rest on the
analyst's evidence files and are tied to a spike.

| Finding Source | Finding | Conflicts With | Nature | Resolution |
|---|---|---|---|---|
| Cross-review C-1 | The GitHub trial remote is not needed, and keeping it makes hindsight a deny-list | Security D5.2, D5.4; Integration D6.5; this document's X1 | conflict | Adopted: local bare remote, `gh` stand-in, plain-text task, model-provider-only egress. Removes the sandbox organisation, spike S6, the per-attempt GitHub repository and the Critical risk of a write to a real repository. Checked here: the formula's inline input form and its `gh` calls outside pull-request mode |
| Cross-review C-2 | Web tools and connectors are not denied, and a proxy cannot stop server-side search | Integration D6.7 (settings "as shipped") | conflict | Adopted: root-owned managed settings, an agent user without `sudo`, a void rule for any web-tool or `mcp__` call, a probe per key. Checked here: the agent user has passwordless `sudo` in agentfactory's base image. The settings keys are external facts |
| Cross-review H-1 | The usage-limit stop ignores auto-continue and the watchdog's nudge | Scale D4.5 | conflict | Adopted: auto-continue off, an in-container monitor that tears down before the 300-second nudge, the limit type recorded, a gap check in `finished`. The earlier claim that a cut-off attempt never reaches `instance_end` was wrong under auto-continue and is removed |
| Cross-review H-2 | The sizing formula's inputs are infeasible and the printed claim limit overstates what the screen sees | Scale D4.4 | conflict | Adopted: exact McNemar and t sizing, simulation of `screen-v1`, a computed claim limit. Checked here: at 10 pairs and a 0.35 drop, exact power is about 0.25 |
| Cross-review H-3 | The C1 prediction does not drop the test patch's paths | Integration D6.4 | conflict | Adopted, with a collision fixture; spike S7 confirms the harness behaviour |
| Cross-review H-4 | The time cap ignores each item's suite time | Data D2.5 (`caps` per agent) | conflict | Adopted: the cap belongs to (agent, item) and includes three suite runs. Checked here: the three full-suite steps in the formula |
| Cross-review H-5 | The privacy wall is unkeyed and client-side, and agentfactory bypasses the client side | Security D5.5 | conflict | Adopted: keyed digests, CI on every push, a branch ruleset read back by `doctor`. Checked here: this session's own git environment redirects `core.hooksPath` to a directory with no pre-push hook |
| Cross-review H-6 | The infrastructure classifier has never seen an error record | this document's end-of-trial classifier | conflict | Adopted: a fault-injection spike and per-version fixtures; an unknown shape is invalid |
| Cross-review H-7 | Cross-model rows on pre-cutoff items contradict the requirements | Integration D6.10 (label only) | conflict | Adopted: a date rule that filters, not labels; a separate post-cutoff set is needed before any cross-model row, which is operator question 14. The first decision compares two levels of one model and is unaffected |
| Cross-review L-4, L-6 | The weakest profile is needed in increment 1; only infrastructure-class respawns should invalidate | Implementation Plan; the classifier | tension | Adopted, though LOW: both are defects of this document |
| Cross-review L-1, L-2, L-3, L-5 | Fidelity gate on or off; sub-agent model forced in every profile; tamper evidence; the item's own image as the base | Integration D6.7, D6.2 | tension | Not incorporated in this round, which covers CRITICAL and HIGH. L-3 is partly delivered by the monitor's mirror. The other three are open for round 2 |

## Decisions Made

| Decision | Options Considered | Chosen | Rationale | Reversibility |
|---|---|---|---|---|
| Trial isolation | a new factory container per attempt from an image; one long-lived factory scrubbed between trials; a directory snapshot per lane; a virtual machine per trial | A new container per attempt, with the snapshot as the last fallback | The elevation verdict; the scrub list is agentfactory's and open; a VM is an extra host tool | Moderate |
| Host boundary and language | `sh` shim plus a control container in Python; a Go binary; Python on the host; `sh` and `jq` on the host | `sh` shim and Python standard library in the control container | The host then needs only a container runtime; the grading harness and `perfeval.py` are Python | Difficult |
| Command surface | flags only; one script with subcommands; a plan file as the argument; Makefile targets | One script with a default action and subcommands | One entry point, and no-argument behaviour is exactly the requirement | Easy |
| How agentfactory is installed | a tracked pin file and builds from the public repository; a git submodule; copying the bootstrap files; calling `quickdocker.sh`; changing `af` | Pin file; images built from the pin's own `Dockerfile` and `quickstart.sh`, unmodified and uncopied | No copy of agentfactory source in this repository; `quickdocker.sh` cannot run unattended (`docker exec -it`) | Easy |
| Configuration identity | reuse profile names from the tracked `models.json`; immutable content-addressed records; free-form names; a patch over the baseline | Content-addressed records with `parent` and `changed_factor` | A name can change meaning; the one-factor rule is checked by diffing resolved maps | Difficult |
| Tracked record storage | JSONL appended in place; one immutable file per record; SQLite; CSV | One immutable file per record | "Never rewritten" becomes a one-command check; no lock and no merge conflict | Difficult |
| Raw bundle | one sealed archive per attempt; one shared store sliced on read; keeping stopped containers; an uncompressed directory | One sealed `tar.xz` per attempt | The unit of storage is the unit of isolation, so a tuning-only view is a set of archives | Moderate |
| Items in the repository | a record that references its source with hashes; vendored dataset rows; no local record; generated items | Reference records. "Items from public repositories are committed" is met by committing the record, not the third-party text | The dataset licence is not verified; admission and lifecycle need a record | Moderate |
| Where formula text lives | digests tracked, text in the raw store and at promotion in a pull request on agentfactory; a tracked patch; tracked full text; a fork branch per candidate | Digests tracked, text local until promotion | agentfactory is AGPL-3.0 and this repository is MIT; a fork branch would publish text generated from tuning bundles before any check. An unpromoted candidate is lost with the machine, which the requirements accept for raw material | Easy to relax, Difficult to tighten |
| Grader for public items | the SWE-bench harness 5.0.2 from the control container; the project's own runner; a hosted service; grading inside the trial factory | The pinned harness, with the interface as checked on 2026-11-29 | The requirements name it; the recalled interface is out of date | Moderate |
| GitHub credential for trials | the operator's token with a URL check; a sandbox identity with a classic token; a token confined to a sandbox organisation; a GitHub App minting one token per trial; no GitHub at all in a trial | No GitHub at all in a trial (changed in cross-review round 1) | With a local bare remote and a `gh` stand-in a trial needs no credential, so a write to a real repository is impossible by construction and no operator setup is needed | Easy |
| Hindsight over the network | detect and void; that plus a host allow-list including GitHub; that plus path-level filtering; no egress but the model provider | No egress but the model provider, web tools denied by managed settings, and the scan as a second layer (changed in cross-review round 1) | The earlier objection, that the agent must reach GitHub, was wrong. Web search runs server-side, so it is closed by a deny rule, not by the proxy | Easy between cycles |
| Task carrier | an issue on a GitHub trial repository; inline text; a problem file in the worktree | Inline text, scrubbed of GitHub URLs, issue numbers and instance ids (changed in cross-review round 1) | It removes GitHub from the trial. Cost: the run takes the formula's inline branch, not the issue branch daily work takes; that is the same for every configuration. Departs from C-T-12's wording | Easy between cycles |
| What runs in a trial factory | the agent session and the watchdog; the agent session only; everything `af up` starts | Agent session and watchdog, started without `af up` | Recovery then behaves as in daily work; `af up` would start a manager and a dispatcher and turn the improvement hook on. Reduced confidence: that the watchdog runs without `af up` is unverified (spike S3) | Moderate |
| The no-formula row | a headless session outside any factory; `af sling` with a carrier formula; a session inside an initialised factory | Headless, outside any factory, named `no_formula`, at the baseline's model and thinking level | "No formula" is then true of the whole environment. Verdict 3 is judged on C1 only | Easy |
| Order of trials | a baseline pass then rotated rounds; a baseline pass then a seeded random order; one profile after another; adaptive stopping | Baseline pass then rotated rounds, scoped to a stage | Deterministic, so a resumed cycle and a test agree; breadth first and interleaving both hold | Moderate |
| Noise floor | measured on the runs that also select items; measured on a fresh baseline pair after the set is fixed | A fresh pair | Selecting on the measurement pushes the measured disagreement rate towards 1 and the item count towards 50 | Moderate |
| Sizing statistics | the requirements' formula recomputed from measured values; an exact McNemar test for quality and t for speed | Exact tests; the worked example kept as a labelled regression test (cross-review round 1) | The formula's inputs are infeasible in a paired design and its claim limit overstates what the screen sees | Difficult |
| Time cap | per agent, above its floor; per (agent, item), adding the item's suite time | Per (agent, item) (cross-review round 1) | The formula runs the full suite three times, and suites differ by more than an order of magnitude across repositories | Moderate |
| Cross-model comparisons on pre-cutoff items | allowed with a label; refused | Refused by `configs.admit` (cross-review round 1) | The requirements restrict older items to same-model comparisons | Easy |
| Web tools and connectors in a trial | as shipped; denied by root-owned managed settings with the agent user unable to edit them | Denied (cross-review round 1) | Server-side search bypasses any egress rule; an in-container setting is editable by an agent with `sudo` | Easy |
| Usage-limit detection | limit strings and a breaker; a usage query; a budget flag; an in-container monitor on the live transcript with auto-continue off | The monitor, with the canary and breaker as backstops and a gap check in `finished` (changed in cross-review round 1) | The limit has to be acted on before the watchdog's nudge, and an auto-continued attempt would otherwise be scored | Easy |
| Stopping | stop now; drain; pause and continue the same trial | Stop now by default, drain as the opt-in | A paused trial's times span the pause, which is a stall | Easy |
| Reconciling after a crash | adopt a trial still running; destroy every unfinished trial | Adopt one still running, collect one that finished unobserved, mark one that exited `interrupted` | The trial factory was not disturbed by the control container's death; destroying it wastes the spend | Easy |
| Who commits result records | the operator; the script, locally; the script, with a push | The operator | A push to an unprotected public default branch with nobody present needs a person | Easy |
| Credential found in a bundle | fail the store step; redact, count and re-scan | Redact, count and re-scan; a survivor is a fault | The trial is kept and the bundle stays usable | Easy |
| Promotion rule | the source's wording with undefined terms; the same wording with each term defined and its operating characteristics printed; a different, noise-aware rule | Defined terms and printed operating characteristics | The requirements file fixes the wording; changing it is the operator's decision | Difficult |
| Sealed set and held-out set | the same items; two sets | The same items for `fable-implement`'s first experiment; each item carries a count of the decisions it has informed | The requirements size 20 items in all; a reused held-out set is selected on, so the exposure is counted and shown | Moderate |
| Where the sealed stage and the split are built | increment 3, with the held-out set; increment 1 | Increment 1 | The first decision's rule has a sealed stage, and the requirements say that decision does not need the loop. This moves a placement from the source's increment table | Easy |
| Where the no-formula runner is built | increment 1; increment 2 | Increment 2, with the other configurations | The source's count of runs for the first experiment does not include it. This narrows "always included" to cycles from increment 2 on, and is operator question 5 | Easy |
| Dashboard | one self-contained HTML file; a CDN chart library; a vendored library; a local web application | One self-contained file with inline SVG | It must open from disk with no service and no network | Easy |
| Privacy marker file | patterns in clear and private values as unkeyed hashes; keyed digests with the key outside the repository; private literals in clear; a git-ignored list; `.gitignore` alone | Keyed digests in one tracked file, checked by hooks, by CI and by a required ruleset, plus a local fingerprint of `pro-data/` text (changed in cross-review round 1) | An unkeyed digest of a low-entropy identifier can be reversed; hooks do not run for agent pushes | Moderate |

### Open questions for the operator

Each blocks only the part named. Until answered, the design takes the reading shown.

| # | Question | Reading taken until answered | Blocks |
|---|---|---|---|
| 1 | Is a container runtime an allowed prerequisite under "without extra tools installed"? | Yes | everything |
| 2 | Will you add a branch ruleset on `main` of this repository (a pull request and the privacy check required) and provide the privacy key as a file and as a CI secret? | Required: a cycle refuses to start without the ruleset | the first cycle |
| 3 | Is breadth-first scoped to a stage, so the sealed set is not run while items are chosen? | Yes | the sealed stage |
| 4 | Which repositories supply the items, and which other repositories has agentfactory run on? | The shortlist of `integration.md` D6.10 | the item set |
| 5 | Does the no-formula row run at the baseline's thinking level or at `xhigh`, is it asked to write tests, and is it part of the first experiment? | Baseline's level; not asked; from increment 2 | verdict 3 |
| 6 | What is the pass threshold for C2, and does its denominator count code hunks only? | Every evaluable code hunk pinned | the screen rule |
| 7 | What are the outcomes beyond the three verdicts called, and which of verdicts 3 and 1 wins when both hold? | 3 before 1; named non-verdicts as in the report section | the report's verdict line |
| 8 | Will you amend the first clause of the promotion rule ("fails none the current best passed") to a noise-aware form? | Kept as worded, with its error rates printed | useful promotion |
| 9 | Are the sealed set and the held-out set the same items? | Yes | increment 3 |
| 10 | May the script wait out a session limit, and what are the invalidation thresholds and the re-run cap? | It stops; 10 minutes unreachable; 3 attempts | stop behaviour |
| 11 | How do live-stage figures leave the production factory? | A later one-time export in native formats | the live stage |
| 12 | Threat 12 says the throwaway remote "has to be a GitHub repository" and each item needs an issue there. May the design use a local bare remote, a `gh` stand-in and a plain-text task instead? Consequences: no GitHub egress from a trial, so the merged fix is unreachable and a write to a real repository is impossible; the run takes the formula's inline-text branch | Yes (departs from the wording) | the trial frame |
| 13 | May verbatim copies of the requirements be committed to this public repository? | No copies committed | publishing `source.md`, `verification.md`, `audit.md`, `synthesis-checklist.md` |
| 14 | Cross-model rows (Sonnet, and a planted regression on a smaller model) need items newer than every compared model's cutoff, and the only such public pool found has no Python, Go or TypeScript. Build a separate post-cutoff set, or keep those rows same-model? | The planted regression uses the baseline model at its lowest thinking level; no cross-model row runs until a post-cutoff set exists | increment 2's model rows |

## Risk Registry

| Risk | Severity | Likelihood | Mitigation | Owner | Source | Phase |
|---|---|---|---|---|---|---|
| A trial reaches GitHub or the open web after all | High | Low | No GitHub credential and no real `gh` in the trial factory; egress limited to the model provider's hosts; launch assertion that a fetch from GitHub is refused; web tools denied by root-owned settings; any web-tool, `mcp__` or non-`pr create` `gh` call voids the attempt; the forbidden-reference scan as a second layer | `constructor`, `collect` | cross-review C-1, C-2 / gap 1, gap 3 | 2, 4 |
| An imaged factory does not start cleanly, or the session is not unattended with only the token | High | Medium | Spikes S1 and S2 first; the fallback ladder A, B, C; rung recorded in `start_digest` | `constructor` | elevation | 2 |
| The managed settings are not honoured, cannot be parsed, or removing `sudo` breaks the formula | High | Medium | A probe per key in the format canary; the image build parses the file; fallback to a host-side immutable file; no cycle if neither works | `constructor`, `doctor` | cross-review C-2 | 2, 4 |
| Grading does not run on the operator's architecture (prebuilt images are x86_64; arm64 is experimental) | High | High on Apple Silicon | Spike S7; local image builds with `--task-repo`; else an x86_64 host for grading; host architecture and emulation are identity fields and comparisons never mix hosts | `graders` | integration / gap 11 | 5 |
| A repository's test environment cannot be rebuilt in L2, or differs from the grader's | High | Medium | Admission cross-check in both environments; copy the grader's environment per repository where S8 shows it works; otherwise the repository is not admitted | `item_ops` | integration / gap 11 | 6 |
| The repositories that supply the items are still open | High | High | The shortlist; operator question 4; spike S8 on one item per shortlisted repository | operator, `item_ops` | integration | 6 |
| The first experiment does not fit in one subscription week, so a stage spans a model or Claude Code change | High | Medium | Resumable cycle; `comparable` voids pairs whose held-constant fields differ; drift table | `cycle`, `identity` | scale | 7 |
| The usage limit is not recognised and the run burns attempts | Medium | Medium | Three detectors; `finished` as an allow-list means a missed limit costs at most two attempts and never a wrong score | `cycle` | scale / gap 4 | 7 |
| The promotion rule rejects good candidates on the item set the requirements ask for | High | High | Terms defined over repeats; operating characteristics simulated and printed; "cannot promote on this set" stated when true; operator question 8 | `rules` | gap 20 | 9 |
| Successive promotions compound losses too small for one comparison to see | High | Medium | Anchor comparison against the shipped baseline over accumulated baseline trials; `anchor_loss_max` blocks promotion; cumulative trend on the dashboard | `rules`, `report` | gap 21 | 9 |
| Replacing infrastructure-hit trials biases towards short runs | Medium | High | Written precedence rule; recovered retries do not invalidate; invalid count, cause and elapsed time per configuration in every report; a comparison whose arms differ in invalid rate is flagged; re-runs capped. The bias is reported, not removed | `rules`, `report` | gap 5 | 4, 7 |
| C2 scores build breakage as test quality, differently per language | High | High in compiled languages | Four-way result; score over evaluable hunks with the not-evaluable count beside it; a per-test-runner failure table required before a language is admitted | `graders` | gap 16 | 5 |
| Hard items are enriched for tests that reject correct fixes | High | Medium | `interface-coupled` label from how each fail-to-pass test fails on the starting state; a test that fails for every configuration is flagged; no partial credit on fail-only repositories. A strict test that compiles is not mechanically separable from an over-strict one | `item_ops`, `report` | gap 17 | 6 |
| The transcript format changes with the Claude Code version | High | Medium | The version is fixed by the agentfactory pin; the parser is keyed by version and refuses an unknown one; a format canary per pin | `parsers`, `doctor` | data / gap 36 | 4 |
| Per-request model and effort were confirmed on a main-session transcript only | Medium | Low | Spike S3 captures a sub-agent transcript; a response or request record without the expected key makes the attempt invalid, never a zero | `identity` | fidelity report B, row 23 | 4 |
| `guard` passes a candidate that narrows a check in prose | High | Medium | Three layers; the candidate record states which passed; the held-out set; the unmerged pull request, which says that a person must read the change | `rules` | security / gap 33 | 9 |
| The skill cannot be driven unattended, or cannot run against a constructed view | Medium | Medium | Spikes S9 and S10; until S10 passes, candidates are configurations only; merging stored per-trial reports is the fallback for S9 | `view`, `improve` | integration / gap 32 | 7, 9 |
| Private text reaches a tracked file, a commit message or a pull-request body | High | Low | No free-text field; generated fixtures; hashed markers; local fingerprint of `pro-data/` text; the check on commit messages and bodies; a cycle refuses to start without the hooks. A paraphrase has no detector, and a hook can be bypassed deliberately | `privacy` | security / gap 28 | 1 |
| A credential is stored in a bundle or leaks from the trial factory | Medium | Medium | Dedicated revocable subscription token by environment only, never a mount of the host's Claude directory; exact-value redaction in three encodings and a re-scan; egress allow-list; the agent's container never has the runtime socket | `collect`, `constructor` | security / gap 29 | 2, 4 |
| The improvement session learns held-out results | Medium | Low | Analysis container built from tuning bundles only, with no mount, no GitHub credential, model-provider egress and web tools denied; canary test; transcript scanned for this repository's name | `view`, `improve` | security / gap 31 | 9 |
| A stop or crash leaves a running agent or a half-written record | High | Medium | Write-ahead journal; reconciliation on every start; exclusive create and rename per record; a run lock; a signal handler; crash-injection tests | `store`, `cycle` | gap 8 | 3, 7 |
| The item's starting state has failing tests, sending the agent down its fix-and-push path | Medium | Medium | Admission requires a green suite three times in the trial image or a labelled known-failing list; default-branch head recorded before and after; the diff is taken from the starting commit | `item_ops`, `collect` | gap 10 | 6 |
| The reading that a container runtime is an allowed prerequisite is refused | High | Low | No design meets "agents run in a container" without one; operator question 1 before phase 1 | operator | api | 1 |
| The watchdog cannot run without `af up` | Medium | Medium | Posture falls back to the agent session only, recorded in `posture_digest`; a stall is then an invalid attempt | `constructor` | integration | 4 |
| A private item's source or identifiers leave the machine | High | Low | The trial remote is local, so private source is never pushed anywhere; images of private items are never pushed; opaque public ids; bundles of private items go under `$EVALS_PRO_DATA/raw/` | `constructor`, `items` | security / gap 30 / cross-review C-1 | 6 |
| The live stage cannot be executed by this project | Medium | Certain | The project delivers the stored prediction, the allocation rule and an analysis of a later export; who switches the production profile and makes the export is the operator's; results are labelled as resting on a model reviewer | `rules` | gap 26 | 7 |
| An "unproven" item set is read as proven | Medium | Medium | The banner is on every page and report until an agreement record exists that could have failed | `report` | ux / gap 25 | 8 |
| Result records are never pushed and are lost with the machine | Medium | Medium | The closing line of every run counts unpushed record files | `cycle` | ux | 7 |
| A session limit is waited out and the attempt is scored | High | Medium | Auto-continue off in managed settings; the monitor tears down on the limit record before the watchdog's nudge; the gap check in `finished` | `runners`, `rules` | cross-review H-1 | 4, 7 |
| The screen is sized from an infeasible formula and the report overstates what it can see | High | High | Exact McNemar and t sizing; `screen-v1` simulated before the first trial; the claim limit computed from the actual item count | `rules`, `report` | cross-review H-2 | 3, 7 |
| The agent's tests collide with the held-back test patch and the grade is silently wrong | High | Low | The prediction omits every path in the test patch; a collision fixture; spike S7 | `graders` | cross-review H-3 | 5 |
| A cap set per agent fails whole repositories with long suites | High | High | The cap is per (agent, item) and includes three suite runs; speed items need a short suite | `item_ops` | cross-review H-4 | 6 |
| The privacy check does not run for agent pushes | High | Certain | CI on every push and pull request; a required ruleset on `main`, read back by `doctor`; keyed digests. A push to another branch is public before CI runs | `privacy`, `doctor` | cross-review H-5 | 1 |
| The infrastructure classifier is written from belief | High | High | The fault-injection spike and per-version fixtures; an unknown shape is invalid, never finished | `doctor`, `rules` | cross-review H-6 | 4 |
| A cross-model comparison runs on items a model may have seen | Medium | Medium | `configs.admit` refuses it unless every item's three dates are later than both cutoffs; operator question 14 | `configs` | cross-review H-7 | 6, 8 |

## Six-Sigma Caveats

The gap analysis found 36 gaps: 20 feasible, 15 partially feasible, 1 infeasible.

| Gap | Category | Impact | Feasibility | Constraint |
|---|---|---|---|---|
| 1 Hindsight through the open network | escape path | High | Partially feasible | Upstream and trial repositories share host names; the model's memory of a public fix is out of reach |
| 2 State surviving between trials | sibling vulnerability | High | Feasible | |
| 3 Throwaway remote touching a real repository | escape path | High | Feasible | |
| 4 Usage-limit stop has no signal | failure mode gap | High | Partially feasible | The signal is undocumented text tied to a Claude Code version |
| 5 Invalid-and-rerun bias | unstated assumption | High | Feasible | |
| 6 The profile that ran is not observable as stated | observability gap | High | Partially feasible | A silent per-request change by the host is seen only through the request record it writes |
| 7 Fast-mode and billing checks fail open | observability gap | Medium | Feasible | |
| 8 Orphaned agent, crash points, torn ledger | failure mode gap | High | Feasible | |
| 9 Single end signal; twelve supervisor exits | failure mode gap | Medium | Feasible | |
| 10 Non-green starting state | escape path | Medium | Feasible | |
| 11 Two environments; emulation | dependency fragility | High | Partially feasible | Prebuilt grading images are x86_64 |
| 12 Eval configuration is not the tracked configuration | version/config drift | Medium | Feasible | |
| 13 Hold-constant list recalled and short | version/config drift | Medium | Feasible | |
| 14 Baseline separated in time from candidates | unstated assumption | Medium | Feasible | |
| 15 The no-formula row is not one factor | scope gap | Medium | Partially feasible | Any carrier prompt is itself a small formula |
| 16 C2 counts build breakage as a pin | test type mismatch | High | Partially feasible | Co-dependent hunks cannot be scored singly |
| 17 Hard items select flawed tests | unstated assumption | High | Partially feasible | An over-strict assertion needs a reader |
| 18 Harness verdicts unmapped | failure mode gap | Medium | Feasible | |
| 19 Committed items carry third-party text | scope gap | Low | Feasible | |
| 20 The promotion rule rejects an identical candidate | unstated assumption | High | Partially feasible | The clause's text is fixed by the requirements file |
| 21 Losses compound across promotions | failure mode gap | High | Feasible | |
| 22 Selection and noise measurement share runs | unstated assumption | High | Feasible | |
| 23 Three verdicts do not cover the outcomes | scope gap | Medium | Feasible | |
| 24 Held-out reused; sealed "run once" | unstated assumption | Medium | Partially feasible | A reused held-out set is selected on by definition |
| 25 Full-size ranking from one configuration | scope gap | Medium | Partially feasible | A few long tasks give little power |
| 26 Live stage outside the project | scope gap | Medium | Partially feasible | The production factory is out of reach by requirement |
| 27 One pool sized twice; busy time undefined | unstated assumption | Medium | Feasible | |
| 28 Pre-push check is two markers, client-side | escape path | High | Partially feasible | A paraphrase has no detector; a hook can be bypassed |
| 29 Credentials in transcripts and container | escape path | High | Partially feasible | An agent can read its own environment |
| 30 Private item identifiers and commits | escape path | Medium | Feasible | |
| 31 Held-out sealing is a file-system property | escape path | High | Feasible | |
| 32 `/perfeval-agent` replay | dependency fragility | High | Partially feasible | Report regeneration from stored records is untested; the skill applies a lever only when asked |
| 33 "Narrows a check" has no mechanical test | test type mismatch | High | Infeasible | The property is semantic: whether an edit to natural-language instructions narrows a check is a judgement about meaning. A rule is either over-strict or incomplete, and a judge model is excluded from grading |
| 34 Candidate formula custody | dependency fragility | Medium | Feasible | |
| 35 Linux and macOS without extra tools | scope gap | Medium | Partially feasible | A container runtime is required; grading images are x86_64 |
| 36 Structural proofs; unobserved formats | test type mismatch | High | Feasible | |

**What delivers each gap's ideal state** (feasible gaps, and the feasible part of the others):

| Gap | Delivered by |
|---|---|
| 1 | Egress proxy allow-list of the model provider's hosts only; dependencies in L2; `constructor` egress probe before every launch (GitHub, a package index and a search host must be refused), stored on the trial record; web tools denied by managed settings; `collect` forbidden-reference scan as a second layer |
| 2 | `constructor`: image L3 and a new container per attempt, discarded after copy-out; L2 runs the suite once so caches are in the image; the empty-vault check is an assertion; no mount variable of agentfactory's bootstrap is ever set |
| 3 | Met more strongly than its ideal state after cross-review: a trial has a local bare remote, no GitHub credential and no route to GitHub, so no throwaway GitHub repository exists to touch a real one; `deliver` is the only GitHub writer and runs outside any trial factory |
| 4 | The in-container monitor on the live transcript, with auto-continue off; `cycle`: a canary request before each trial and after an attempt without `instance_end`; a two-attempt breaker; the limit kind recorded; the script stops on either limit |
| 5 | `rules` end-of-trial classifier with precedence; `store` keeps every invalid record; `report` shows invalid count, cause and elapsed time per configuration and flags unequal invalid rates; `max_attempts_per_slot` |
| 6 | `identity`: model id of every request in main and sub-agent transcripts; effort per request record; counts of sessions, handoffs, respawns, compactions; a main-session model mismatch voids; `comparable` requires matching sub-agent distributions; a sub-agent-only profile sets the force variable; `--accept-window` never passed and a refusal recorded |
| 7 | `identity`: speed allow-list over every response record of every session in the transcript tree, with a count check, reason `speed-unverified`; `constructor` asserts fast mode off and no API key from inside the launched session's environment; the format canary re-captures the vocabulary per pin |
| 8 | `store`: write-ahead journal, exclusive create and rename, run lock; `cycle`: reconciliation and signal handler; crash-injection tests at each named state; the operator commits and pushes |
| 9 | `rules` classifier over five signals; `end_signal` on the record; task escalations graded, infrastructure ones invalid; `report` escalation rate; the subject-class table keyed by formula digest |
| 10 | `item_ops`: suite green three times in the trial image or a labelled known-failing list; `collect`: default-branch head before and after, `preflight_path`, diff from the starting commit excluding agentfactory-managed paths; admission collision check for repositories tracking such a path |
| 11 | `identity`: `host_arch`, `emulated`, `cpu_count`, image digest as identity fields; `comparable` never mixes hosts; admission cross-check in both environments |
| 12 | `configs`: the eval's own configuration records; `config_id` is the digest of the resolved map; `posture_digest`; `admit` diffs resolved maps; `constructor` reads the switches back from inside the factory |
| 13 | `identity`: the tracked hold-constant list with the project's own fields, and a container-tier drift test against the pinned `af` check names; `comparable` voids per field; this design cites formula locations by step id |
| 14 | `plan` and `rules`: candidate paired with the adjacent baseline repeat; `pair_gap_s` per pair, split reporting beyond `pair_gap_max_s`; an adjacency baseline repeat as a new repeat number; first-pass against interleaved baseline drift in `report` |
| 15 | `configs`: the prompt-template digest is part of the row's identity and fixed before the first run; the row and runner are named `no_formula` |
| 16 | `graders`: the precondition runs, the four-way result, pinned over evaluable, the no-tests and no-hunks cases, a fixed diff algorithm, `c2_pass_threshold` in the manifest, C2 in the item's image, the history check run with the four-way result |
| 17 | `item_ops`: failure-kind classification and the `interface-coupled` label; `report`: per-test flag after each cycle; `graders`: no partial credit for fail-only repositories |
| 18 | `graders`: the fixed mapping; run id from trial id, grade number and grader version; `grade` as its own record; the diff sealed before grading; per-item grading timeout from the reference run |
| 19 | `items`: reference records with dataset revision, instance id, starting commit and content hashes; content fetched and checked at run time; a vanished source retires the item |
| 20 | `rules`: each term of `promotion-v1` defined; simulation of both operating characteristics; both printed with every decision; "cannot promote on this set" when the true-improvement probability is below one half |
| 21 | `rules`: anchor comparison in every promotion decision; `report`: cumulative trend with its interval; `anchor_loss_max` |
| 22 | `plan` and `rules`: selection from pilot runs and published results; a fresh baseline pair after the set is fixed; an upper confidence bound, a floor, pooling across cycles |
| 23 | `rules.verdict_table`: every combination mapped to a verdict or a named non-verdict; `report` can only emit a cell of it |
| 24 | This design states they are the same items; `items`: decisions-informed count per held-out item, shown on the dashboard; refresh keeps it low; a tuning pass with a held-out fail is recorded as an over-fitting signal |
| 25 | `plan`: shipped baseline and current best, paired, on the full-size tasks; `agreement-v1`: disagreement is a sign reversal beyond the noise measured on those tasks; the label is lifted only when the two configurations differ on the small set beyond noise |
| 26 | `rules.live-v1`: the timestamped prediction, the allocation rule, the analysis of a later native-format export; the report labels the result as resting on a model reviewer |
| 27 | `rules`: sizing per item kind; `report`: each condition shown per kind and each claim naming its kind; `identity.busy_time` defined here with synthetic-fixture tests; the `seed`-tier comparison |
| 28 | `privacy` and `doctor`: hooks as the first layer; id markers as keyed digests; the local `pro-data/` fingerprint; the check on commit messages and bodies; the same check in CI on every push and pull request; a required ruleset on `main`, read back before a cycle; `schema` with no free-text field |
| 29 | `collect`: exact-value redaction and re-scan before compression; `constructor`: token by environment only; `graders` run from the control container; the canary request doubles as a token-validity preflight |
| 30 | `items`: opaque public ids with the mapping under `$EVALS_PRO_DATA`; `report`: a fixed label for the private repository; private source never leaves the machine, since the trial remote is local; `doctor` reports the commits the history check needs as missing until the operator archives them; a history check that cannot run stops the instrument stage |
| 31 | `view` and `improve`: an analysis container holding copies of tuning-set bundles, records and formula text only; the canary test; step records stored per trial |
| 32 | `view`: the replay from stored bundles; selection of one configuration given as `--instances`; spike S9 in increment 1 with the producing containers removed; the "request payloads" item resolved as the request records inside 2.1.322 transcripts |
| 33 | `rules.guard`: three layers, each with its stated limit; the candidate record names the layers passed; the pull request says a person must read the change |
| 34 | `identity`: a trial is void unless the formula digest at `instance_start` and at `instance_end` both equal the candidate's; `privacy` checks the candidate diff and the pull-request body before delivery |
| 35 | The `evals` shim; trial workspaces inside containers, never on a host mount; the `shim`, `unit`, `container` and `seed` tiers; host system on every run record |
| 36 | The tripwire-`af` test; the isolation canaries, including a fetch of the upstream fix that must fail; the format canary per pin, with fault injection, whose scrubbed key shapes generate the committed fixtures; the skipped-test count, required to be zero in the pre-push run where `pro-data/` exists; dashboard tests that compare embedded series with records |

| Gap | Clause declined | Reason |
|---|---|---|
| 6 | The session-scope effort level as the host reported it in the statusline payload | Replaced by a stronger observation: effort on every request record of the transcript |
| 8 | An intent without a terminal record is destroyed and "never resumed" | A trial factory still running was not disturbed by the control container's death, so it is adopted and its run finishes; destroying it would waste the spend. One that exited is `interrupted` |
| 11 | One image serves both roles, the factory layer added on top of the item's grading image | It means rebuilding agentfactory's base on another image by copying and editing its `Dockerfile`, which the no-copy rule forbids. Two builds of one specification with an admission cross-check instead |
| 15 | The row is launched through `af sling` with a minimal carrier formula | The requirements say "no formula"; a carrier is a formula. Consequence accepted: the row has no step records and verdict 3 is judged on C1 only |
| 18 | A patch that does not apply is a fail at first sight | The diff comes from the tree the grading image holds, so a first failure is treated as a grader fault and graded again; a repeat is a fail |
| 27 | Speed is decided from speed items only and quality from quality items only | The decision rule is evaluated over the screen set as the requirements word it; each condition is also reported per item kind with its own power |
| 29 | A credential hit fails the store step and quarantines the bundle | Redaction keeps the trial and a usable bundle; the count is recorded; only a hit that survives redaction is a fault |
| 34 | Candidates are commits on a fork branch, with lineage holding the fork commit id | A fork of a public repository is public, and the text was generated from tuning bundles. The text stays in the local raw store until promotion; lineage holds the digest |
| 34 | A candidate is installed by building from that commit through the documented path | It follows from the row above. The candidate is written into the factory's formula store as the last L3 build step, and the digest is checked at both ends of every run |
| 3 | Throwaway repositories are created on GitHub (empty, private, never forks) with a confined credential and permission preflights | Superseded, not weakened: after cross-review no throwaway repository is created on GitHub at all |

**Practical ceiling.** This is a measurement system built on three things it does not control:
a hosted model whose behaviour and load change without notice, a client whose transcript format
and limit messages are internal and undocumented, and graders taken from other projects' test
suites. What the design delivers is that a wrong number is not recorded as a valid one: each
closed gap turns a silent error into a void, invalid or labelled record. The residual risks
accepted are these. With about 10 items and 2 to 3 repeats, only a large quality loss is
visible (the report prints the computed figure; the analyst's estimate for 10 items is nearer
58 points than the requirements' 35) and every decision rule has double-digit error rates in
one direction;
more items is the only remedy and the weekly limit prices it. No mechanical check proves a
held-back test accepts every correct fix, or that an edited formula still performs every check;
both end at a person reading a diff. A model changed behind an unchanged id is seen only
through baseline re-runs. A model may recall a public fix whatever the network allows. The
privacy wall holds against accident, not against someone who skips the hook or paraphrases.
Replacing infrastructure-hit trials biases towards short runs, which is reported and not
removed. Timing from an emulated or differently sized host does not transfer.

## Implementation Plan

Phases 1 to 7 are increment 1 (Measure). Phase 8 is increment 2, phase 9 increment 3, phase 10
increment 4. Effort is relative: S about a day, M a few days, L a week or more of agent work.
Before phase 1 the operator answers questions 1 to 4 and 12 and provides a container runtime, a
subscription token file, the privacy key, and a branch ruleset on `main`.

### Phase 1: Skeleton, test tiers and the privacy wall (Effort: M)
**Deliverables:**
1. The `evals` shim, the control image, `settings`, the `cli` skeleton, `evals.toml`, the `.gitignore` additions (`var/`, `evals.local.toml`).
2. Test tiers `shim`, `unit`, `container`, `seed`, each reporting itself skipped with a count when its prerequisite is absent; continuous integration on Linux and macOS for `shim`, `unit` and `check-private`.
3. `privacy`: the marker file of patterns and keyed digests, the local `pro-data/` fingerprint, `./evals check-private`, the hooks, the same check in CI on every push and pull request, and the `doctor` read-back of the branch ruleset on `main`.
4. `./evals doctor` static checks.

**Source ACs satisfied**: AC-1.4, AC-1.5, AC-2.1 (single script), AC-2.5 (flag parsing)
**Dependencies**: operator answers 1 to 4
**Risks addressed**: private text reaching a tracked file; the container-runtime reading
**Six-Sigma gaps closed**: 28, 35

**Phase acceptance criteria:**
- [ ] `./evals test --tier shim` and `--tier unit` pass on Linux and macOS in CI, and each skipped tier prints its count.
- [ ] A commit with a planted marker, and one with a line copied from a `pro-data/` fixture stand-in, are both refused by the hooks.
- [ ] `./evals run` refuses to start when the branch ruleset on `main` is missing, with the rule and the fix printed, and CI fails a pushed commit that holds a planted marker.
- [ ] No other code is pushed before this phase's hooks are installed.

### Phase 2: Pin, images, construction and the first spikes (Effort: L)
**Deliverables:**
1. `agentfactory.pin`; `docker/factory.Dockerfile` stages L0 and L1 built from the pin's own files; the agent registry generated from the pin's shipped formulas.
2. `runtime`, a minimal `constructor` with `StartSpec`, the local bare remote, the task-text scrubber, the `gh` stand-in, the root-owned managed settings, the agent user without `sudo`, launch assertions and the egress probe; the egress proxy image with a host list frozen from a recorded clean session. In this phase `constructor` takes its item and configuration inputs as plain arguments; it is wired to the `items`, `configs` and `store` modules in phase 4, after phase 3 has built them.
3. Spikes S1 (imaged factory), S2 (unattended session with only the token), S5 (through the proxy), each writing a result record per pin; a probe for each managed-settings key; the fallback ladder A, B, C. Spike S6 (a confined GitHub credential) is no longer needed.

**Source ACs satisfied**: AC-1.1, AC-1.2, AC-1.3, AC-10.1
**Dependencies**: phase 1
**Risks addressed**: a write to a real repository; the unproven construction; network hindsight; credential leakage
**Six-Sigma gaps closed**: 1 (feasible part), 2, 3, 12

**Phase acceptance criteria:**
- [ ] A container started from L3 (or the rung the spike selected) answers `af root`, reports telemetry recording on, and holds an empty vault, no step record, no manager or dispatcher session, and the improvement switch off.
- [ ] A session in a trial factory is denied `WebSearch`, `WebFetch` and an `mcp__` tool, `gh issue view` fails and is logged, `gh pr create` is recorded, and the agent user cannot run `sudo` or edit the managed settings file.
- [ ] An `af sling`-launched session makes its first request with no prompt holding the pane, and the session's own environment shows fast mode forced off and no API key.
- [ ] From inside a trial factory a fetch from GitHub, from a package index and from a search host is each refused, the result is stored, and `git rev-list --all` holds only ancestors of the starting commit.

### Phase 3: Records, journal, planner and the pure rules (Effort: M)
**Deliverables:**
1. `schema` for every record kind including `grade`; `store` with exclusive create and rename, the write-ahead journal and the run lock; the `items` and `configs` record loaders (data only: records, the split manifest, events), which `constructor` and `graders` import.
2. `plan` and `next_slots`: stage-scoped baseline pass, rotated rounds, adjacency repeats.
3. The pure part of `rules`: `pairs_needed` with the upper confidence bound and floor, per item kind; `instrument-v1`, `screen-v1`; the verdict decision table.

**Source ACs satisfied**: AC-2.2, AC-2.3 (record side), AC-2.4, AC-4.3, AC-4.4, AC-6.1
**Dependencies**: phase 1 (runs in parallel with phase 2)
**Risks addressed**: a half-written record; selection sharing runs with measurement
**Six-Sigma gaps closed**: 8 (store side), 14, 22, 23

**Phase acceptance criteria:**
- [ ] Property tests: no slot precedes the last first-baseline slot of its stage; within a round no two consecutive items start with the same configuration.
- [ ] The sizing function reproduces the requirements' worked example as a labelled regression test, refuses a drop larger than the disagreement rate, and prints the operating characteristics of `screen-v1`; a modified or deleted file under `results/` fails `check-private`.
- [ ] On a simulated runner, a crash injected at each journal state resumes with no finished slot repeated.

### Phase 4: Runner, collection and identity (Effort: L)
**Deliverables:**
1. `runners.af_sling` with cap, hard ceiling and stall; `collect` with member streaming, redaction, the forbidden-reference scan and sealing; `constructor.destroy`.
2. Spikes S3 (one small trial to `instance_end`; the format canary capturing key shapes, including a sub-agent transcript), S4 (delivery through the `gh` stand-in on a local remote), and the fault-injection spike (a local proxy returning an overload error, a usage-limit error, an authentication error, a stalled first byte and a dropped stream), whose scrubbed transcripts become the fixtures for this Claude Code version; the root-owned monitor.
3. `parsers` keyed by transcript version; `identity`, `comparable` with the tracked hold-constant list and its drift test, busy time, volume, host fields; the end-of-trial classifier and its subject-class table.
4. The isolation canary test.

**Source ACs satisfied**: AC-3.7, AC-4.2, AC-5.2, AC-5.3, AC-5.5, AC-6.2, AC-6.4
**Dependencies**: phases 2 and 3
**Risks addressed**: transcript format drift; sub-agent transcripts unconfirmed; the watchdog without `af up`; invalidation bias (classifier)
**Six-Sigma gaps closed**: 5 (classifier), 6, 7, 9, 13, 29, 36

**Phase acceptance criteria:**
- [ ] One small trial ends with a sealed, complete bundle of the five required kinds, a trial record whose `observed` block is filled from the run, and its factory gone; an injected usage-limit error tears the trial down within one monitor interval and records the limit type.
- [ ] A fixture with one response record whose speed is unknown or missing makes the attempt `invalid` with reason `speed-unverified`.
- [ ] A planted secret in a synthetic transcript, in plain, base64 and URL-encoded form, is absent from the sealed bundle and counted on the record.
- [ ] A canary planted in each isolation channel (later ref, earlier output, vault note, mail, telemetry record) is not found by a probe inside the next trial factory.

### Phase 5: Graders (Effort: L)
**Deliverables:**
1. `graders.implementing`: C1 through the pinned harness with the outcome mapping and unique run ids; the prediction built without the test patch's paths; `f2p_share`; grade records; per-item grading timeout.
2. C2 with preconditions, the four-way result and the per-test-runner failure table; C3.
3. Spike S7 on the operator's host.

**Source ACs satisfied**: AC-3.2, AC-3.6 (implementing), AC-5.1
**Dependencies**: phases 2 and 3
**Risks addressed**: grading on the operator's architecture; C2 scoring build breakage
**Six-Sigma gaps closed**: 16 (feasible part), 18

**Phase acceptance criteria:**
- [ ] A known public instance graded with its reference fix is recorded as a C1 pass on the operator's host, with the grader's architecture on the grade record.
- [ ] On a synthetic change with one pinned hunk, one unpinned hunk and one hunk whose removal breaks the build, C2 records 1 pinned of 2 evaluable with 1 not evaluable.
- [ ] A simulated grader timeout produces a grade error and a second grade of the stored diff, and no second trial; a fixture in which the agent's diff creates a file the test patch also adds is graded with the held-back tests applied.

### Phase 6: Items and admission (Effort: L)
**Deliverables:**
1. `item_ops validate` and `pilot`, the admission computation over item events, one environment recipe, images L2 and L3, spike S8.
2. Admission rules: reference passes and start fails in both environments under the egress policy; suite green three times or a labelled known-failing list, with its duration S recorded; the cap per (agent, item) from S; the three item dates and the cross-model date rule; failure-kind classification and the `interface-coupled` label. The cheapest profile, which the pilot and the planted-regression arm both need, is built here: the baseline model at its lowest thinking level.
3. The first admitted `fable-implement` items, with the sealed set marked in the split manifest.

**Source ACs satisfied**: AC-3.1, AC-3.3, AC-3.4, AC-3.5, AC-3.8, AC-3.9
**Dependencies**: phases 4 and 5; operator answer 4
**Risks addressed**: the environment cannot be rebuilt; the open repository question; failing tests on the starting state; flawed tests in hard items; private source reaching GitHub
**Six-Sigma gaps closed**: 10, 11 (feasible part), 17 (feasible part), 19, 30

**Phase acceptance criteria:**
- [ ] Every admitted item has a passing validation event from both environments, provenance fields, and content hashes that match what is fetched.
- [ ] An item whose suite downloads at test time fails admission under the egress policy.
- [ ] A unit test finds no item of a held-out repository in the tuning set, and `plan` refuses a sealed item outside the sealed stage.

### Phase 7: The cycle, the report and the stored-cycle view (Effort: L)
**Deliverables:**
1. `cycle`: reconciliation, signal handling, the drain file, the three usage-limit detectors, caps, projection and closing totals; exit codes and the `STOP` line.
2. `report` in Markdown with the verdict table, per-repository results, labels, claim limits and conditions (invalid and escalation rates).
3. `view` and `./evals perfeval`; spike S9.
4. The sealed stage; `rules.live-v1` with the stored prediction.

**Source ACs satisfied**: AC-2.3, AC-5.4, AC-6.3, AC-6.5, AC-8.3, AC-9.6, AC-10.2, AC-10.3, AC-INC-1
**Dependencies**: phases 3 to 6
**Risks addressed**: the weekly limit; a missed limit; an orphaned agent; records never pushed; the live stage
**Six-Sigma gaps closed**: 4 (feasible part), 5 (reporting), 8 (cycle side), 26 (feasible part), 27, 32 (feasible part)

**Phase acceptance criteria:**
- [ ] On a fresh checkout, after the one-time setup, `./evals` runs one cycle with stdin closed and prints the plan line first and the totals and `STOP` line last.
- [ ] A cycle killed mid-trial resumes on the next `./evals` with no finished slot repeated, and a trial factory left running is adopted.
- [ ] An attempt with an idle interval longer than the gap bound is not `finished`, and two consecutive output-less attempts stop the run with exit 0 and `reason=usage_limit`.
- [ ] `/perfeval-agent` produces a Verdict from the stored bundles with every trial factory removed.

### Phase 8: Compare (Effort: M)
**Deliverables:**
1. `configs` with content-addressed records and `admit` (one factor by resolved map, context keys, cost tiers, prediction required, the cross-model date rule); the sub-agent-only profile.
2. The `no_formula` runner; repeats; `agreement-v1` inputs.
3. The dashboard.

**Source ACs satisfied**: AC-4.1, AC-4.5, AC-9.1 to AC-9.5, AC-INC-2
**Dependencies**: phase 7; operator answers 5 and 7
**Risks addressed**: an unproven set read as proven
**Six-Sigma gaps closed**: 15 (feasible part), 25 (feasible part)

**Phase acceptance criteria:**
- [ ] One cycle scores the baseline and at least two other configurations, and the leaderboard shows all three with the baseline marked.
- [ ] `admit` refuses a configuration whose resolved map differs from the baseline's in two factors, and one with no stored prediction.
- [ ] The dashboard opens from disk with networking off, and its embedded data series equal the records.

### Phase 9: Improve (Effort: L)
**Deliverables:**
1. `improve` with the tuning-only analysis container and the structured lever file; spike S10.
2. `rules.guard` in three layers; `promotion-v1` with defined terms, simulation and the anchor comparison; held-out exposure counts.
3. `restore`, lineage, `deliver` with `--dry-deliver`.

**Source ACs satisfied**: AC-7.1 to AC-7.8, AC-8.1, AC-8.2, AC-8.6, AC-8.7, AC-INC-3
**Dependencies**: phase 8; operator answers 8 and 9
**Risks addressed**: the promotion rule's error rates; compounding losses; a narrowed check; held-out leakage; the skill not running unattended
**Six-Sigma gaps closed**: 20 (feasible part), 21, 24 (feasible part), 31, 33 (bounded, not closed), 34

**Phase acceptance criteria:**
- [ ] Two consecutive unattended runs: the first ends with a candidate record, the second with a promotion or rejection naming the condition that decided it and both operating characteristics.
- [ ] A canary held-out bundle and record are not findable from inside the analysis container.
- [ ] `guard` rejects a candidate for each of: a changed step id, a changed gate, a changed artifact path, a deleted line in a gate step.
- [ ] `deliver --dry-deliver` prints a pull request built from tracked records only and opens nothing.

### Phase 10: Widen (Effort: L)
**Deliverables:**
1. Graders for reviewing, root-cause and design agents, with the chained trial for design.
2. Full-size items and `agreement-v1`; the refresh step.

**Source ACs satisfied**: AC-3.6 (later kinds), AC-8.4, AC-8.5, AC-INC-4
**Dependencies**: phase 8
**Risks addressed**: an unproven set read as proven
**Six-Sigma gaps closed**: 25 (remaining feasible part)

**Phase acceptance criteria:**
- [ ] Each added agent kind has an item set whose items all carry passing validation events, and appears on its own leaderboard.
- [ ] A recorded sign reversal on full-size tasks makes `promotion-v1` refuse until an item admission or retirement dated after it and a later agreement record exist.

## Appendix: Analysis Artifacts
- [source.md](source.md) (held locally; see operator question 13)
- [verification.md](verification.md) (held locally)
- [codebase-snapshot.md](codebase-snapshot.md)
- Dimension analyses: api.md, data.md, ux.md, scale.md, security.md, integration.md
- [audit.md](audit.md) (held locally)
- [conflicts.md](conflicts.md)
- [dependencies.md](dependencies.md)
- [elevation_assessment.md](elevation_assessment.md)
- [six_sigma_gaps.md](six_sigma_gaps.md)
- [verification-report.md](verification-report.md)
- [investigation-notes.md](investigation-notes.md)
- [synthesis-checklist.md](synthesis-checklist.md) (held locally)
- [pre-elevation/](pre-elevation/README.md): the Dimensions analyst's archived first pass
