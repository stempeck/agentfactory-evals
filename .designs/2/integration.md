# D6 — Integration

How the harness meets the systems it does not own: agentfactory, Claude Code, the container
runtime, GitHub, the SWE-bench harness and the `/perfeval-agent` skill. Vocabulary and path
shorthand (`$A`, `$S`, `$SK`) are in `api.md`.

This repository holds no code (snapshot section 1), so "call sites that change" are files to
create (D6.9). The existing tracked files are six factory configuration files, `.gitignore`,
`LICENSE` and `README.md`.

Decision points: D6.1 the pin, D6.2 construction and the spike, D6.3 runners and collection,
D6.4 grading, D6.5 the task carrier, D6.6 `/perfeval-agent` on a stored cycle, D6.7 posture and
the per-threat controls that remain, D6.8 delivery, D6.9 files and tests, D6.10 item sources.

## D6.1 The pin

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. A tracked pin file; images are built from the public repository at that commit using its own `Dockerfile` and `quickstart.sh`, unmodified and uncopied | `agentfactory.pin`: repository URL, commit id, expected `af version` string | AC-1.1 in one file. The Claude Code version follows from the pin (`$A/quickstart.sh:105`), so one pin fixes both | **Recommended** |
| B. A git submodule | — | Standard tooling. A checkout then holds the AGPL tree beside MIT code, on the host, where nothing needs it | Not recommended |
| C. Copy the bootstrap files into this repository and adapt them | — | Full control of the build | REJECTED: fails AC-1.1 ("contains no copy of agentfactory's source") |
| D. Call agentfactory's `quickdocker.sh` | — | It is the documented path. It prompts (`$A/quickdocker.sh:499`, `:540`), runs the bootstrap on a terminal (`:716`), and names one container per repository | REJECTED: fails AC-2.1 (cannot run with nobody present) |
| E. Change `af` to add what the harness lacks (a vault-clearing verb, a fresh-start flag) | — | Would make a reused factory cleanable | REJECTED: contradicts ADR-022 (the vault is durable by design, Decision L26-48) and fails AC-1.1 (a pinned, unmodified install) |

First pin: commit `54e6f11`, the build installed on this machine, which exists in the public
repository (snapshot 7b). "Records which one" (AC-1.1) is met twice: the pin file, and
`af_version` and `af_commit` on every trial record, read from the run itself (data.md D2.3).

The list of agents in scope is generated at L1 build from the formulas the pin ships
(`internal/cmd/install_formulas/`, 26 files at this pin: snapshot 6h). `tdd-implement` is not
among them (snapshot fact 1), so AC-3.6's mention of it has no effect.

## D6.2 Construction and the spike

### Layers

| Layer | Built from | Holds | Never holds |
|---|---|---|---|
| L0 | the pin's own `Dockerfile` (`$A/Dockerfile:1-61`), with the pinned repository as build context | base system, `gh`, Go, Python 3.12, Node, user `dev` | — |
| L1 | L0, a clone at the pin, the pin's `quickstart.sh` | `af` built from source (`$A/quickstart.sh:3587`), Claude Code at its pin | any project, any credential |
| L2 | L1 and the repository's environment recipe (`items/envs/<env_id>/`) | what the repository's test suite needs | the repository's later history |
| L3 | L2, the item's starting tree as one commit under `~/af/<repo>`, the bootstrap's factory initialisation (`af install --init`, `$A/quickstart.sh:1802-1803`), `af install --agents`, the posture of D6.7, the formula version under test | an initialised factory with an empty vault and no records | the held-back tests, the reference fix, any credential |

Two facts shape the build. `quickstart.sh` configures the first git repository it finds under
`~/af` (`$A/quickstart.sh:49`, `:1775-1789`), so the factory initialisation belongs to L3, where
the repository is, and L1 has to run the tool-installing part against a placeholder repository
that the same build step removes. And `af install` overwrites the store copy of a formula on
any byte difference (snapshot section 4), so a candidate formula is written into the store as
the last build step of L3 (ADR-015: the store copy is what a factory runs).

Whether `quickstart.sh` runs to completion inside an image build step is [UNVERIFIED]: it is
written for a running container and starts tmux-hosted services. That is spike S1.

### The repository environment (L2)

C-WE-G: the suite "must run inside the factory container on the starting state".

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. A recipe per repository version, applied on L1 | a build fragment and the test commands, in `items/envs/<env_id>/` | Fully under the project's control and on the host's architecture. The agent's environment and the grader's are then two builds of one specification and can differ | **Recommended**, with the cross-check below |
| B. Copy the repository's prepared environment out of the grader's instance image into L2 | a multi-stage copy | One environment for agent and grader. Depends on the instance image's layout, base system and architecture [UNVERIFIED]; prebuilt instance images are x86_64 (snapshot fact 3) | Adopt per repository where spike S8 shows it works |
| C. Rebuild agentfactory's base on top of the grader's instance image | — | One environment. The base image of agentfactory's `Dockerfile` is fixed (`$A/Dockerfile:1`), so this means copying and editing that file | REJECTED: fails AC-1.1 |
| D. A second container holding the environment, reached from the factory | — | No environment work in L2. The agent would need the runtime socket, which security.md D5.1 withholds | REJECTED: violates C-WE-G (the suite must run "inside the factory container") |

Cross-check for option A, part of item admission: the item's fail-to-pass tests fail on the
starting state and pass with the reference fix in L2 as well as in the grader (AC-3.3 run in
both places). The L2 run is made under the trial's egress policy (security.md D5.4), so a suite
that downloads at test time is caught at admission, not in a trial. An item whose two
environments disagree is not admitted.

### The spike: first build step

One result record is written per pin. `run` makes it before its first trial when none exists,
and stops with exit 2 when a required spike fails; `./evals doctor --deep` runs the same checks
on demand (api.md D1.1).

| Id | Question | Pass | If it fails |
|---|---|---|---|
| S1 | Does an initialised factory survive being imaged? (assessment Q2) | a container from L3 answers `af root` and `af telemetry status` with recording on, an empty step-record directory and an empty vault | rung B of scale.md D4.3 |
| S2 | Does an `af sling`-launched session run unattended with only the token? (assessment Q2) | no login, onboarding or trust prompt holds the pane; the first request is made | the credentials-file fallback of security.md D5.3; else stop |
| S3 | Does a small trial reach `instance_end`, and what do the records hold? (snapshot fact 14) | the record exists; the shapes of `instance_end` and of the recorded input digest are captured as synthetic fixtures; `af telemetry report --json` returns rows before removal | none: C-WE-C's runner depends on it |
| S4 | Does delivery work on a private trial repository from an issue link? | a pull request exists on the trial repository; the formula's lock step is skipped for a private repository (`$S/fable-implement.formula.toml:1317-1318`) | revisit D6.5 |
| S5 | Do Claude Code and `gh` work through the egress proxy? | S3 repeats under the proxy | detection only (security.md D5.4 A) |
| S6 | Is there a token that cannot write outside the sandbox organisation? At what rate can repositories be created and removed? | security.md D5.2 preflight probes 1 to 3 pass | no cycle starts (security.md R5.1) |
| S7 | Does the pinned grading harness, run from the control container, grade one known instance with the reference fix on this host? | resolved | local image build with `--task-repo` (snapshot 8a); else grading needs an x86_64 host |
| S8 | Does one shortlisted repository's suite run in L2 on the starting state? | the cross-check above passes for one item | the repository is not admitted |
| S9 | Does the analysis view work? | `perfeval.py selftest` passes and its `steps` and `tokens` commands return rows for two concatenated bundles | D6.6 option B |
| S10 (increment 3) | Can the skill apply a formula lever when the harness's prompt asks (source, "Not known")? | an edited store copy and a Verdict come out of the analysis container | candidates are configuration-only until it does |

No container runtime exists on the machine this design was written on (snapshot section 5), so
none of S1 to S10 could be run here.

## D6.3 Runners and collection

### `af_sling`

| # | Step | Where | Requirement |
|---|---|---|---|
| 1 | create the private trial repository; push the starting commit; open the issue that carries the task | control container, sandbox credential | C-T-12, C-T-13, AC-3.7 |
| 2 | create the trial factory from L3 on the egress network; log `gh` in from standard input and configure git, as the bootstrap does (`$A/quickdocker.sh:625-635`); point `origin` at the trial repository | control container | AC-1.2, AC-1.3 |
| 3 | write the one profile, with fast mode forced off | trial factory | AC-4.1, AC-4.2 |
| 4 | assert the construction (security.md D5.1) and the absence of any billing key (security.md D5.3) | trial factory | C-T-1, C-T-16, AC-10.1 |
| 5 | start the watchdog as shipped (D6.7); run the launch line of api.md D1.4 | trial factory | C-T-5 |
| 6 | wait: poll the step records for `instance_end` of the instance that `instance_start` named; enforce cap, ceiling and stall (scale.md D4.5) | control container | C-WE-C, AC-3.1 |
| 7 | stop the sessions; run `af telemetry report --agent <agent> --json` | trial factory | AC-6.2 |
| 8 | stream out the bundle members (data.md D2.4); fetch the delivered head from the trial repository and write `diff.patch` as the difference from the starting commit | control container | AC-6.2, C-WE-C |
| 9 | redact, scan, seal (security.md D5.7); scan for `forbidden_refs` (security.md D5.4) | control container | AC-6.4, AC-3.7 |
| 10 | `Constructor.destroy`: remove the trial repository, then the trial factory | control container | the invariant |
| 11 | grade (D6.4); compute identity and breakdown; write the trial record | control container | AC-5.1 to AC-5.5 |

"Transcripts are copied out before anything can delete them" (AC-6.2) holds by order: a trial
factory lives for hours, far inside Claude Code's retention period (30 days by default,
snapshot 8b); nothing starts another Claude Code process in it after step 7; and step 10 cannot
run before step 9 sealed the bundle.

The diff is taken from the starting commit, not from the trial repository's default branch at
collection time, so a push to the default branch on the formula's quick-fix path
(`$S/fable-implement.formula.toml:310-316`) stays inside the diff and is flagged as
`default_branch_moved` (C-T-13).

### `bare_claude` (the no-formula row, C-WE-E2)

Starts from a variant of L3 that has the starting tree but no initialised factory, so no
agentfactory hook can fire. Runs one headless session in the repository directory with the
task text under a fixed prompt template, the baseline's model and effort level, and the same
token and egress policy. `--print`, `--output-format`, `--model`, `--effort` and
`--dangerously-skip-permissions` exist in Claude Code 2.1.322 (snapshot 4b). The template is
the harness's own text; its digest takes the place of the formula digest. There are no step
records: identity, time and tokens come from the transcript alone, the breakdown block is
empty, and the diff is the working tree against the starting commit. Because the two runners
deliver differently (a pull request against a working tree), the report names the runner on the
row. One discrepancy goes to the operator: C-WE-E2 puts this row at "the baseline model and
thinking level", while the table in the source's "Intended outcome" names it at `xhigh`, which
is not the baseline's level. The design follows C-WE-E2, the more specific text; the other
reading is one more configuration record.

| Option for the bare row | Trade-offs | Verdict |
|---|---|---|
| A. Headless session outside any factory, as above | "No formula" is true of the whole environment | **Recommended** |
| B. `af sling` with a one-step formula written for the purpose | Step records exist. It is a formula, and an invented one, so the row no longer tests "the bare model" | REJECTED: violates C-WE-E2 ("no formula") |
| C. A session inside an initialised factory | One image. Factory hooks may fire in that directory [UNVERIFIED], adding turns the bare model did not choose | Not recommended |

## D6.4 Grading

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The SWE-bench harness as published, pinned to 5.0.2, run from the control container; custom rows for items that are not in a public set | C1 and partial credit from its per-test report | What C-WE-C asks for public items. The interface is the checked one of snapshot 8a, not the recalled one | **Recommended** |
| B. The project's own test runner for every item | — | One code path. Replaces the harness C-WE-C names | REJECTED: violates C-WE-C ("uses the SWE-bench evaluation harness as it stands") |
| C. A hosted grading service | — | No local images. Needs its own key (snapshot 8a) and sends diffs off the machine | REJECTED for private items: violates C-WE-G ("run only on the operator's machine"). Not recommended for public items |
| D. Grade inside the trial factory before removing it | — | No second environment. The agent controlled that container | REJECTED: violates C-WE-C (the harness "as it stands" grades in the instance's own container, not the agent's: snapshot 8a) |

Outcome mapping (the harness verdict is not binary, snapshot fact 2):

| Harness outcome | Recorded as |
|---|---|
| resolved | C1 pass |
| unresolved | C1 fail; `f2p_share` from the per-test status |
| empty patch | C1 fail |
| error because the patch did not apply | a grade error, investigated: the diff is taken from the same tree the instance image holds, so this is a harness defect until shown otherwise |
| error from a timeout or container failure; an infrastructure-failure flag | no grade; the attempt stays collected and is graded again. The trial is not run again |

Each grade uses a run id unique to the attempt and grade number, because the harness returns a
cached verdict for a repeated id (snapshot 8a). Items from repositories whose log parser counts
a missing test as a pass (snapshot 8a) are labelled and left out of partial-credit comparisons.

C2 (C-WE-C item 2), run in the item's grading image: apply the agent's diff; the tests the
agent added or edited must pass as delivered; then, one hunk at a time, reverse that hunk, run
those tests, and count the hunk pinned if at least one fails. C2 passes when every hunk is
pinned; the measure is the share. Two definitions need the operator's confirmation, because the
source does not give them:

- Which files are tests is decided by the item's test-file patterns.
- A hunk in a file no test can pin (prose, an evidence report the formula commits) would
  penalise the formula against the bare model. The recorded share therefore counts hunks in
  code files, by the item's code-file patterns, and the unfiltered share is stored beside it.

C3 is the added lines and files touched of the agent's diff beside the reference fix's,
reported with no threshold (C-WE-C item 3).

Graders for the later kinds (AC-3.6, increment 4). Each registers under `Grader` (api.md D1.3)
and needs no change to the frame; the start state gains what the agent kind reads.

| Kind | Start state adds | The agent's output, as found | Mechanical measure |
|---|---|---|---|
| Reviewing (`fable-review`, `ultra-review`) | a pull request on the trial repository. A planted defect is a real merged fix applied in reverse inside a real change, so it is a real bug at a known file and line range (AC-3.5); a clean change is a real merged change | both formulas use the pull request's reviews and review-comments endpoints (`$S/fable-review.formula.toml:1125`, `:1181`; `$S/ultra-review.formula.toml:360`, `:764`). That findings arrive there with a path and a line is [UNVERIFIED] | defects found: planted ranges overlapped by a finding; false alarms: findings at the two serious grades on a clean change |
| Root cause (`rootcause-all`) | the issue, as for implementing | `rootcause_analysis.md` (`$S/rootcause-all.formula.toml:302`) | whether the file, and the function, that the known fix touched are named in it |
| Design and plan (`design-v7`, `design-plan-impl`) | the requirements text as the issue | `design-doc.md` with a required traceability section (`$S/design-v7.formula.toml:1521`, `:2138`); `implementation_plan_outline.md` (`$S/design-plan-impl.formula.toml:1018`) | every acceptance-criterion id of the item appears in the traceability section; every cited file and line exists in the starting tree; and a chained trial: an implementing agent at a fixed configuration, given the output, is graded by C1 |

The chained trial of the last row is two trial factories, the second constructed with the
first's delivered files as part of its start state. It is the most expensive grade in the
project, which is what AC-4.5's ordering is for.

The history check of C-WE-D uses the C2 and C3 code on commits of the private repository. It
needs that repository (C-SEED-11), runs in the `seed` tier on the operator's machine, involves
no agent run and no trial repository, and writes a decision record of booleans.

## D6.5 The task carrier

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. An issue on the trial repository; the task argument is its link | the formula's second input form (`$S/fable-implement.formula.toml:147-148`) | The path daily work takes, and C-T-12's wording ("each item needs an issue there"). The intake read touches only constructed state, so it carries no hindsight | **Recommended** |
| B. The task as inline text | the fourth input form (`:150`); the assessment's Candidate 3 | One less GitHub call. The run then takes a branch of intake and delivery that issue-driven work does not (assessment, Candidate 3, Q4), and C-T-12 as written asks for the issue | Not adopted; a question for the operator |
| C. A problem file in the worktree | the third input form (`:149`) | No GitHub call for intake. The file can enter the agent's diff and distort C3 (assessment, Candidate 3, Q4) | REJECTED: `elevation_assessment.md`, Self-Challenge, Candidate 3, Q4 |

## D6.6 `/perfeval-agent` on a stored cycle

The skill reads one step-record file, one report file and any number of transcript roots
(`$SK/scripts/perfeval.py:1022-1027`), and expects a factory root under `~/af/<project>`
(`$SK/SKILL.md:23-45`). Trials now come from many factories, so the view has to be built
(assessment, Candidate 0, addition ledger item 3).

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. An analysis container from L1 holding a factory-shaped view: step records of the selected bundles concatenated, their transcript trees side by side, the formula text that ran in the store path; the report regenerated there by the pinned `af` | `./evals perfeval CYCLE AGENT` | The report format keeps one owner, `af` (`$A/internal/cmd/telemetry.go:439` builds its rows from step records). The skill runs as written. Meets AC-6.3 literally: the producing containers are gone | **Recommended** |
| B. Merge the stored per-trial `report.json` files by joining their rows | no `af` needed | Works anywhere. The harness would own knowledge of the report's envelope (`$A/internal/cmd/telemetry_json.go:96-99`) | Fallback if S9 fails |
| C. Keep the trial factories | — | Nothing to build | REJECTED: fails AC-6.3 ("without the container that produced it") |
| D. Change `perfeval.py` to accept many roots | — | A cleaner interface | REJECTED: fails AC-1.1 (the skill ships with agentfactory; editing it is carrying a modified copy) |

Details the builder owns:

- Instance ids are bead ids (`$A/internal/cmd/sling.go:994`) and worktree ids are random
  (`$A/internal/worktree/worktree.go:399-402`). That two fresh factories cannot issue the same
  instance id is [UNVERIFIED], so the builder checks for collisions and refuses a colliding set
  instead of renaming native records (C-SEED-1).
- The skill warns never to run `claude` in the factory environment because a launch can purge
  the transcripts it measures (`$SK/SKILL.md:19-21`). In the analysis container the transcripts
  are copies; the session that runs the skill uses its own configuration directory
  (`CLAUDE_CONFIG_DIR`, snapshot 8b), so its retention sweep cannot reach the view, and the
  stored bundles are outside the container.
- One view holds runs of one formula digest. A cycle that ran two formula versions gets two
  views.
- AC-5.4's breakdown is produced by running the pinned `perfeval.py` (`steps`, `tokens`, with
  `--json`, `$SK/scripts/perfeval.py:1029`) over a one-trial view. Its JSON shape was not
  inspected [UNVERIFIED]; S9 fixes it.

For the improvement step (AC-7.1) the same builder is given the tuning-set bundles only
(security.md D5.6), and the harness starts one headless session in the analysis container whose
prompt invokes the skill and asks for the lever to be applied. The skill applies a lever "only
when asked" (`$SK/SKILL.md:209-212`); the prompt is the asking. The session must also write a
small structured file (controller, lever kind, target), which is how AC-7.2 tells a formula
candidate from a configuration candidate without parsing prose. That file is a contract of the
harness's prompt, not a change to the skill.

A formula candidate is the edited store copy (`$SK/SKILL.md:214-219`). `guard` then applies
AC-7.3, and additionally rejects a change to a step title or to the formula's own description.
A generated agent identity marks gate steps by their titles and embeds the formula's
description (both visible in this factory's generated `CLAUDE.md` for `design-v7`), so either
change would need the agent regenerated, and the comparison would no longer differ in one
factor.

## D6.7 Posture and the per-threat controls that remain

The assessment leaves C-T-4 to C-T-12, C-T-14, C-T-15 and C-T-17 with "the per-threat controls
the source prescribes". Every threat, with where it is now handled:

| Threat | By construction | Fixed, and asserted at launch | Recorded per trial |
|---|---|---|---|
| C-T-1 vault | a new factory | the vault holds no note | — |
| C-T-2 learned data, tokenomics | a new factory has no learned data and no tokenomics switch file, which leaves the effort arm off (`$A/USING_MODELS.md:101-103`) | `af tokenomics status` | `tokenomics_state`; effort level per request |
| C-T-3 improvement hook | never seeded by initialisation (snapshot section 4) | the switch file is absent | formula digest at start and end |
| C-T-4 fidelity gate | — | the shipped default, on (snapshot section 4), inside `posture_digest` | flags per step; the gate's log in the bundle |
| C-T-5 watchdog, recovery | — | settings inside `posture_digest` | respawns from the recovery log; intervention records |
| C-T-6 infrastructure | — | — | status `invalid` with its class |
| C-T-7 provider load | — | the order of scale.md D4.2 | timestamps |
| C-T-8 context window | — | the profile's two context keys equal the baseline's; `af sling` runs its own window check | context figures on step records |
| C-T-9 sub-agents | — | — | `subagent_models`; a sub-agent-only profile is its own configuration |
| C-T-10 expected saving | — | a prediction entry is required | the prediction's hash in the manifest |
| C-T-11 where time is | — | — | the per-step breakdown |
| C-T-12 GitHub | a GitHub trial repository with an issue | — | — |
| C-T-13 repository state | a repository per trial | — | `default_branch_moved` |
| C-T-14 one session per agent | one agent, one factory, one trial | `lanes` | — |
| C-T-15 telemetry | `af install --agents` turns recording on (snapshot fact 10) | `af telemetry status` reports recording on | a sealed bundle requires step records |
| C-T-16 hindsight | three of four channels | the egress policy | the `forbidden_refs` scan |
| C-T-17 hold constant | the image digest fixes the `af` build and the Claude Code version | — | every identity field; `comparable` |

Which agentfactory processes run in a trial factory is a posture decision:

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The agent session and the watchdog with its shipped settings; no manager, no supervisor | — | Recovery behaves as in daily work, so a profile that stalls more is slower, not silently re-run. No other model session spends tokens or acts in the factory. That the watchdog runs without `af up` is [UNVERIFIED] (S3) | **Recommended** |
| B. The agent session only | — | Fewest moving parts. A stall becomes an invalid attempt, which hides a real cost of a cheaper profile | Fallback if A cannot be started |
| C. Everything `af up` starts | — | Closest to a production factory. Manager and supervisor are model sessions that spend from the same limit and act on their own | Not recommended |

## D6.8 Delivery (AC-7.7)

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. A pull request on agentfactory from a fork branch, opened by the delivery step with the delivery credential; never merged | the change is applied to the formula's source path at the pin, with an evidence table generated from tracked records | The one sanctioned write to a real repository (verification reading 1). agentfactory's `main` already requires a pull request (snapshot 7c) | **Recommended** |
| B. Push a branch to agentfactory itself | — | No fork. Needs write access to the real repository | Not recommended |
| C. Open an issue carrying the patch | — | No fork, no branch | REJECTED: fails AC-7.7 ("delivered … as a pull request") |
| D. Merge when checks pass | — | Closes the loop | REJECTED: fails AC-7.7 ("The loop does not merge it") |

The pull request's body is built from tracked records only, so it can hold nothing private; the
marker check runs on the body and the diff before the request is opened. `--dry-deliver` prints
both and opens nothing. The formula text itself is agentfactory's and goes to agentfactory,
which is where AC-1.1 lets it live.

## D6.9 Files and tests

Nothing below exists. The six tracked `.agentfactory/*.json` files configure the factory that
develops this repository (commits `90bdc3d`, `bf413de`, snapshot Decision History); the harness
does not read them and no option edits them. A trial factory's configuration is built from the
pin's own starter configuration plus the posture.

| Path | Purpose |
|---|---|
| `evals` | the shim (api.md D1.2) |
| `evals.toml`, `agentfactory.pin`, `private-markers.txt`, `prices/<date>.json` | tracked settings, the pin, the marker file, the price table |
| `docker/control.Dockerfile`, `docker/factory.Dockerfile`, `docker/egress/` | control image; L1 to L3 stages; the proxy |
| `src/evals/` | `constructor`, `runners`, `graders`, `plan`, `rules`, `identity`, `store`, `view`, `report`, `privacy`, `cli` |
| `items/`, `configs/`, `cycles/`, `predictions/` | data.md |
| `results/`, `dashboard/` | tracked, generated |
| `tests/unit/`, `tests/container/`, `tests/seed/`, `tests/fixtures/` | three tiers; synthetic fixtures |
| `.gitignore` | add `var/` and `evals.local.toml` beside the existing `pro-data/` and `IMPLREADME.md` lines (snapshot section 2) |
| `.github/workflows/` | the `unit` tier and `check-private` on Linux and macOS |

Tests the design depends on, by tier:

| Tier | Test | AC |
|---|---|---|
| unit | `plan` order properties | AC-2.4, C-T-7 |
| unit | kill-and-resume on a simulated runner: no finished slot repeats | AC-2.3 |
| unit | each rule in `decide`, one test per failing condition | C-WE-F, AC-7.4 |
| unit | `pairs_needed` reproduces the source's worked example | C-WE-E |
| unit | parsers on synthetic step records and transcripts; unknown transcript version refused | AC-5.x, C-SEED-1 |
| unit | a fast-speed request in a fixture makes the attempt invalid | AC-4.2 |
| unit | the marker check fails on a planted marker; a modified file under `results/` fails | C-SEED-5, AC-6.1 |
| unit | no `af` invocation outside the container-exec function; no merge call in delivery | AC-1.2, AC-7.7 |
| unit | `guard`, one test per forbidden change | AC-7.3 |
| unit | no item of a held-out repository in the tuning set; the tuning view omits a planted held-out bundle | AC-3.8, AC-8.1 |
| container | S1 to S9 | the elevation verdict |
| seed | native parsers over the seed files; the history check | C-SEED-1, C-WE-D |

Whether hosted macOS continuous-integration runners offer a container runtime is [UNVERIFIED];
the `unit` tier needs only Python there.

ADRs of the system under test that the design leans on: ADR-019 does not constrain what a new
container is created with (investigation-notes.md, row 6); ADR-022 keeps the vault durable, and
this design never deletes from one; ADR-015 makes the store copy the formula a factory runs;
ADR-020 makes agent installation explicit, which is the `af install --agents` step of L3;
ADR-018 forbids tests that disturb a running factory, and no test here touches the factory at
the factory root.

## D6.10 Item sources

C-WE-G leaves open which repositories supply the items (verification reading 10). A shortlist,
with what would settle each:

| Source | Role | For | Against | Settled by |
|---|---|---|---|---|
| SWE-bench Verified | quality items for the tuning set, picked by the `difficulty` column and the published per-instance results (snapshot 8a) | the harness C-WE-C names; per-test results | every issue predates every model under test, so only same-model comparisons, labelled (snapshot fact 4); a published warning about flawed tests; dataset licence NOT VERIFIED, so items reference it and do not copy it | S7, S8, the noise-floor band |
| SWE-bench Multilingual | other languages and test tooling (AC-3.5); one of its repositories as the held-out repository (AC-3.8) | the same harness; MIT (snapshot 8a) | also pre-cutoff | S7, S8 |
| The public agentfactory repository's history | "agentfactory's own history as one source among them"; speed items in Go | real small changes | needs custom grader rows; how varied its small changes are is not known here | S8 on one item |
| The private agentfactory history | cases where an agent's output was wrong, reworked or discarded (AC-3.5); the history check | not in any model's training data (C-WE-G) | private; operator's machine only; blocked on security.md R5.4 | the operator |
| SWE-bench-Live/MultiLang, SWE-rebench | the only public sets with 2026 issues (snapshot 8a) | nearer the cutoff | not on the upstream harness; none newer than a mid-2026 cutoff | needed only when a cross-model row must be unlabelled |

The first comparison changes the thinking level of one model (C-WE-A), which C-WE-G permits on
pre-cutoff public items with a label. "Other repositories where agentfactory has run" (AC-3.5)
are not known to this analysis; the operator would name them.

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D6.1 pin file | Easy | a pin bump is a new baseline, by design |
| D6.2 layers | Moderate | the fallback ladder is designed in |
| D6.2 environment recipes | Moderate | one per repository version |
| D6.3 collection order | Difficult to get wrong twice | a bundle lost to a wrong order is a lost trial, not a corrupt one |
| D6.4 grader | Moderate | stored diffs can be graded again by a new grader (`regrade`) |
| D6.5 task carrier | Easy between cycles | part of `start_digest` |
| D6.6 view | Easy | built from bundles on demand |
| D6.8 delivery | Difficult | a pull request on a real repository is public |

## Dependencies

Provides: what the run's records contain and where (to D2); the spike results that select the
construction rung (to D4) and the credential and egress mechanics (to D5); the launch and
collection sequence behind `Runner` and `Constructor` (to D1).

Requires: the seams and the trial-factory contract (D1); bundle and record schemas (D2); order,
lanes and caps (D4); the credential split, egress policy and tuning-only rule (D5).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R6.1 | S1 or S2 fails | High | the ladder of scale.md D4.3; every rung keeps the invariant except the last, which is named weaker |
| R6.2 | A repository's environment cannot be rebuilt on the factory base, or differs from the grader's | High | the admission cross-check; option B per repository; such repositories are not admitted |
| R6.3 | Grading does not run on the operator's architecture (snapshot fact 3) | High | S7; local builds; the grader's architecture is recorded on every grade |
| R6.4 | A pin bump changes record or transcript formats | Medium | parsers refuse unknown versions; the spike record is per pin, so a bump re-runs S1 to S9 |
| R6.5 | The watchdog cannot run without `af up` | Medium | posture option B, recorded |
| R6.6 | The skill cannot be driven unattended (source, "Not known") | Medium | S10; until then candidates are configurations only, which AC-7.2 allows |
| R6.7 | Starting tests fail on an item's starting state, so the formula takes its quick-fix path | Medium | admission runs the suite as the formula's preflight would see it; `default_branch_moved` is recorded |
| R6.8 | The definition of C2's denominator is not the operator's | Medium | both shares are stored; the reported one is a setting of the rule, fixed in the manifest |
