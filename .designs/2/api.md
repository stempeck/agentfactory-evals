# D1 — API & Interface Design

The repository holds no code (snapshot section 1), so every name below is a proposal, not an
existing symbol. Existing interfaces are cited by file and line; `$A` is
`/home/dev/projects/agentfactory`, `$S` the installed formula store, `$SK` the `perfeval-agent`
skill directory (the shorthand of `elevation_assessment.md`). Constraint and AC ids are those of
`source.md`.

This is the post-elevation pass. `elevation_assessment.md` is binding: a trial's start state is
constructed, never cleaned (Candidate 0). An option that keeps a long-lived factory cleaned
between trials is marked REJECTED with the assessment section that lifts it.

Vocabulary used by all nine files:

| Term | Meaning |
|---|---|
| control container | the one container that runs the harness code; holds the container-runtime socket; never runs an agent |
| trial factory | one container per trial attempt, created from an image, removed after its bundle is verified |
| L0, L1, L2, L3 | image layers: L0 agentfactory's own base image; L1 `af` and Claude Code at their pins; L2 a repository's test environment; L3 the item's start commit, an initialised factory, the agents, the fixed posture and the formula version under test |
| trial repository | one private GitHub repository per trial attempt under the sandbox owner |
| sandbox owner | a GitHub identity that owns only throwaway repositories (Candidate 1) |
| analysis container | a container built from L1 holding a constructed view of stored bundles, for `/perfeval-agent` |
| slot, attempt | a slot is (cycle, item, configuration, repeat number); an attempt is one execution of a slot |

Decision points: D1.1 command surface, D1.2 host boundary and language, D1.3 internal seams,
D1.4 trial-factory contract, D1.5 configuration identity, D1.6 settings, D1.7 exit codes and
messages.

## D1.1 Command surface

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Flags only | `./evals [flags]`; every side function is a flag | Literal "single script"; verbs and selectors share one flag space; exclusive flags need hand-written checks | Not recommended |
| B. One script, default action, subcommands | `./evals` is `./evals run`; other verbs are subcommands of the same file | One entry point (AC-2.1); no-argument behaviour is exactly AC-2.5; verbs exist for the non-cycle jobs the requirements imply (admission AC-3.3, restore AC-7.5, preflight AC-1.4) | **Recommended** |
| C. Plan file as the argument | `./evals cycles/default.toml` | Reproducible, but AC-2.5's no-argument case needs an implicit file anyway, and selectors become file edits | Not recommended; the plan file survives as the cycle manifest (D2.3) |
| D. Makefile targets over several scripts | `make cycle`, `make dashboard` | Familiar; splits the entry point; `make` on a stock macOS is [UNVERIFIED] | REJECTED: fails AC-2.1 ("A single script starts a cycle") |

Subcommands of option B. Only `run`, `item pilot` and `doctor --deep` spend subscription tokens.

| Command | Does | Requirement |
|---|---|---|
| `./evals` / `./evals run` | preflight, reconcile orphans, print the plan, run or resume the open default cycle, grade, store, improve, report, print totals | AC-2.1, AC-2.3, AC-2.5, AC-7.8, AC-10.2 |
| `./evals plan` | print the projected trials and stop | AC-10.2 |
| `./evals status` | how far the open cycle has got, the last stop reason, orphaned containers and repositories, raw-store size | AC-9.6 |
| `./evals doctor` | list each prerequisite, where it was found, the remedy when missing | AC-1.4 |
| `./evals doctor --deep` | run the construction spike (integration.md D6.2) on demand and write its result record. `run` does the same by itself when no passing record exists for the current pins, and stops with exit 2 if the spike fails | elevation verdict, "first build step"; AC-INC-1 |
| `./evals item validate\|pilot\|list [ID…]` | admission checks and pilot | AC-3.3, AC-3.4, C-WE-G |
| `./evals report [CYCLE]` | regenerate the report and dashboard from tracked records only | AC-9.1, C-WE-Z |
| `./evals restore AGENT CONFIG_ID` | append a restore decision making an earlier best current | AC-7.5 |
| `./evals perfeval CYCLE AGENT` | build the analysis container for a stored cycle and print how to enter it | AC-6.3 |
| `./evals check-private` | the private-marker check the pre-push hook calls | C-SEED-5 |
| `./evals test [--tier unit\|container\|seed]` | run the test suite | AC-1.4, C-SEED-7 |

Flags of `run` (and `plan`, which accepts the same selectors):

| Flag | Meaning | Default |
|---|---|---|
| `--agent NAME` (repeatable) | restrict to agents | all agents with an admitted item set |
| `--config ID` (repeatable) | restrict to configurations | all in the cycle manifest |
| `--item ID` (repeatable, glob) | restrict to items | whole set (AC-2.2) |
| `--max-spend USD` | stop before starting a trial once list-price-equivalent spend of this run reaches the value | none (AC-2.5) |
| `--max-wall DURATION` | same for wall-clock of this run | none (AC-2.5) |
| `--repeats N` | repeats per item-configuration pair | 3 (AC-4.4); a cycle manifest may set its own counts (verification reading 9) |
| `--lanes N` | trial factories running at once | 1 (D4.1) |
| `--cycle NAME` | run a named side cycle | the default cycle |
| `--no-improve` | skip the improvement step of this run | improvement runs once increment 3 exists |
| `--dry-deliver` | print the pull request a promotion would open; open nothing | off |

Selector semantics, which AC-2.5 leaves open: on the default cycle a selector filters which
pending slots this run executes and never alters the cycle's plan. A filtered run cannot close
the cycle, and AC-2.4 still applies inside the filter: a non-baseline slot is refused while any
first-baseline slot of the whole set is pending. A side cycle has its own records and is excluded
from trends (AC-9.4) and promotion (AC-7.4).

Flags that shape a manifest (`--repeats`, `--lanes`, and the configuration set of a side cycle)
take effect when a cycle opens. On an open cycle a different value is refused, because the
manifest is immutable (data.md D2.3) and lanes are a condition held fixed for the whole cycle
(scale.md D4.1).

Cap semantics: a cap is checked before each trial starts, against actuals of this run. A running
trial is never killed for a cap, so a run can overshoot by one trial per lane; the closing
summary states the overshoot. Reaching a cap is a normal stop.

## D1.2 Host boundary and implementation language

AC-1.4 and AC-1.2 meet here. Verification reading 2 takes the prerequisite set as a container
runtime plus what the operating system ships, pending the operator's confirmation.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. POSIX `sh` shim on the host, all logic in the control container, Python standard library only | `./evals` checks prerequisites, builds or starts the control image, and `exec`s `python3 -m evals` inside it | The host needs `sh` and a container runtime. The SWE-bench harness is Python >= 3.10 and needs Docker (snapshot 8a), and `perfeval.py` is Python, so there is no second language. `tomllib` needs 3.11+ (`$SK/SKILL.md:222`); agentfactory's own base is `ubuntu:24.04` (`$A/Dockerfile:1`), whose Python is 3.12 (`$A/Dockerfile:33-37` comment). Tests run in the same image on both systems | **Recommended** |
| B. Go binary | `go build` inside the control image; shim as in A | Matches agentfactory and the tracked `.gitignore` template; static types help the record schemas. Costs a second language beside the Python harness and `perfeval.py` | Viable, not recommended |
| C. Python on the host | `python3 evals.py` | No shim. The host interpreter version is uncontrolled, and whether a stock macOS has Python 3.11+ is [UNVERIFIED] | REJECTED: fails AC-1.4 under reading 2 (a host tool beyond the container runtime) |
| D. `sh` + `jq` for everything on the host | — | Statistics, schema validation and a dashboard in shell are not testable to the level verification.md asks; `jq` on a stock macOS is [UNVERIFIED] | REJECTED: fails AC-1.4 (extra tool) |

The control container is the only holder of the runtime socket. It creates trial factories as
sibling containers. Consequence: every file moves between control and a trial factory as a
stream (`docker cp`, `docker exec` with tar on stdin or stdout), never through a bind mount, so
no host path has to be translated and no directory is shared between two trials (D1.4).

Test tiers, named so a skipped tier is visible (C-SEED-7): `unit` needs Python and committed
synthetic fixtures; `container` needs a runtime and reports itself skipped without one; `seed`
needs the `EVALS_PRO_DATA` setting and reports itself skipped without it. Where no runtime exists
(the machine this design was written on: snapshot section 5), `unit` runs directly under any
Python 3.12 as `python3 -m evals test --tier unit`.

The shim's whole contract (it is the only code that runs on the host):

1. Resolve the checkout root from its own path.
2. Find a container runtime (`docker`, else the Docker-compatible CLI named by `EVALS_RUNTIME`);
   on failure print the `doctor` line and exit 2.
3. Never invoke `af`. A unit test greps the shim and the package for an `af` invocation outside
   the one function that executes commands in a trial factory or analysis container (AC-1.2).
4. Build the control image when its inputs' digest changed; start it with the checkout mounted,
   the runtime socket, and the user's uid; pass through arguments, `EVALS_*` variables and
   signals.

## D1.3 Internal seams

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. `Constructor`, `Runner`, `Grader` registries; pure `plan`, `decide`, `identity`, `comparable`; `Store` | Construction is its own seam; each agent kind registers a grader; each launch mode registers a runner | Increment 4 adds a kind by adding a grader (AC-3.6, AC-INC-4). The invariant "nothing a trial can write is readable by a later trial" has one owner, `Constructor`. Rules and planner are pure functions over records, so they are property-testable | **Recommended** |
| B. A general eval framework with the agent as a "solver" | — | Reuses reporting code | REJECTED: violates C-WE-C ("A general eval framework is not used to run the agent") |
| C. One module specialised to `fable-implement` | — | Fastest to increment 1; grader, GitHub flow and purpose measure are welded together | REJECTED: fails AC-3.6 (one grader per agent kind) |
| D. `Runner` with a `reset()` step against one long-lived factory (`af sling --reset`, vault and telemetry scrub) | the pre-elevation shape | Fewest containers. The scrub is a deny-list over state locations that belong to agentfactory and move with each pin | REJECTED: `elevation_assessment.md`, Verdict "Required (Candidate 0)" and Elimination Candidates row 0, deletion ledger items (a) to (h) |

Signatures (Python typing notation; proposals):

```python
class Constructor(Protocol):                  # sole owner of trial start state
    def image(self, item: Item, config: Config) -> ImageRef: ...        # build or reuse L0..L3; returns a digest
    def start(self, slot: TrialSlot, image: ImageRef, secrets: TrialSecrets) -> TrialEnv: ...
        # creates the trial repository and the trial factory; returns their ids and the StartSpec
    def destroy(self, env: TrialEnv, bundle: BundleManifest) -> None: ...
        # refuses unless bundle.sealed (data.md D2.4); removes the trial repository, then the container

class Runner(Protocol):                       # one per launch mode: "af_sling", "bare_claude"
    def launch(self, env: TrialEnv, slot: TrialSlot) -> RunHandle: ...
    def wait(self, h: RunHandle, cap_s: int, stall_s: int) -> RunEnd: ...
        # RunEnd.reason: instance_end | over_cap | stall | infra:<class> | interrupted
    def collect(self, h: RunHandle) -> Collected: ...                  # diff + raw material, as streams

class Grader(Protocol):                       # one per agent kind (AC-3.6)
    kind: str                                 # implementing | reviewing | root_cause | design_plan
    def validate(self, item: Item) -> Validation: ...                  # AC-3.3, C-WE-G
    def grade(self, item: Item, c: Collected) -> Grade: ...            # no model call (AC-3.2)

def plan(manifest: CycleManifest, records: Records) -> list[TrialSlot]: ...   # pure, ordered (D4.2)
def next_slots(plan: list[TrialSlot], records: Records, lanes: int) -> list[TrialSlot]: ...
def identity(bundle: BundleManifest) -> Identity: ...        # read from the run's own records (Candidate 2)
def comparable(a: Identity, b: Identity, factor: Factor) -> list[Mismatch]: ...  # the one hold-constant list
def decide(rule_id: str, records: Records) -> Decision: ...  # pure; C-WE-F, AC-7.4
def guard(parent: FormulaShape, candidate: FormulaShape, text_diff: Diff) -> list[Violation]: ...  # AC-7.3
def admit(config: Config, baseline: Config, records: Records) -> list[Refusal]: ...  # AC-4.1, AC-4.5, C-T-8
```

`identity` and `comparable` are Candidate 2 of the assessment, adopted: every field the system
under test reports is projected from its own records, and one function owns C-T-17's list with
the factor under test as its single exemption. `af telemetry compare` is not that function: it
voids on a model difference (`$A/internal/cmd/telemetry_compare.go:374`; Candidate 5, rejected).

`af_sling` is the runner the source describes ("start a run, wait for `instance_end`, and collect
the diff", C-WE-C). `bare_claude` is the no-formula row (C-WE-E2). D6.3 gives both.

`guard` and AC-7.3's last clause. Step identifiers, gates and artifact paths compare
mechanically. "Removes or narrows a check" is a judgement about meaning, so the guard is
conservative instead of clever. A candidate is rejected if, against its parent:

1. any line inside a fenced command block, any line of an exit-criteria paragraph, any numeric
   threshold, or any line containing a word from a tracked list of checking words is missing.
   Such a line may move, since the skill allows a lever to "move, pipeline or shard a check"
   (`$SK/SKILL.md:235`), but it must survive unaltered somewhere in the same step;
2. any added line contains a word from a tracked list of exempting words (of the kind "skip",
   "unless", "optional").

It will reject some harmless edits; that is the safe direction for a check that runs "before any
trial". It still cannot prove the absence of narrowing done by new prose that avoids both lists:
no mechanical guard can, and the design says so in every candidate's decision record
(security.md R5.6). The controls behind it are the skill's own rule on the generating side, the
held-out set, and the unmerged pull request.
`FormulaShape` is read from the formula TOML with `tomllib`; the fields `af formula show --json`
emits were not inspected in this session [UNVERIFIED], so the design does not depend on them.

## D1.4 Trial-factory contract

What may enter a trial factory at start and how material leaves it.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Allow-listed inputs at start; tar streams out; nothing mounted | inputs are exactly the `StartSpec` (D2.1); outputs are read by `docker exec`/`docker cp` into the control container | The allow-list is the invariant in executable form. No host paths. Works the same from a control container on Linux and macOS | **Recommended** |
| B. One host directory bind-mounted into every trial factory for results | — | Simple collection. A directory two trials can both read is the channel Candidate 0 removes | REJECTED: `elevation_assessment.md`, Candidate 0 invariant ("nothing a trial can write is readable by a later trial") |
| C. A fresh host directory bind-mounted per trial | — | Meets the invariant; needs host-path translation from inside the control container, and lets the agent write arbitrary files into the raw store | Not recommended |
| D. `docker commit` the finished container as the stored bundle | — | Keeps everything. The committed image carries the container's environment, which holds the injected credentials | REJECTED: fails AC-6.4 |

Inputs (complete list; anything else is a defect):

| Input | Carrier | Note |
|---|---|---|
| L3 image | digest | built before any credential exists (D5.8) |
| subscription token | container environment at creation | `CLAUDE_CODE_OAUTH_TOKEN` (snapshot fact 17); how it reaches the tmux-launched session is spike S2 |
| trial GitHub token | stdin to `gh auth login --with-token` | the mechanism agentfactory's own bootstrap uses (`$A/quickdocker.sh:625`) |
| trial repository URL | `git remote set-url origin` in the factory root | |
| model profile | one profile written into the trial factory's `models.json` | a profile is "a plain map of environment exports" and a launch emits its keys (`$A/USING_MODELS.md:20-21`) |
| task | the argument of `af sling` | an issue link on the trial repository (D6.5) |
| input digest | `af sling --input-digest` | recorded on `instance_start` (snapshot section 4) |

Launch line, the only `af` verb that starts work:

```
af sling --agent <agent> --model <profile> --input-digest <sha256> "<trial issue URL>"
```

`--accept-window` is never passed: `af sling` then refuses a profile whose window falls short
(snapshot section 4), which is C-T-8's check done by the system under test. `--reset` is never
used (rejected option D1.3-D).

## D1.5 Configuration identity and naming

A configuration is "an agent's formula version plus a model profile" (source, Terms).

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Reuse the tracked `.agentfactory/models.json` profile names as configuration ids | `--config opus-5-5-medium` | No new vocabulary. That file configures the factory that develops this repository and was edited the day after it was tracked (`bf413de`, snapshot Decision History), so an edit would change what an id means; it has no place for a formula version or the no-formula row | REJECTED: fails AC-7.6 (lineage needs an identity that does not change under it) |
| B. Immutable, content-addressed configuration records with structured factors and a generated display name | `configs/<id>.json`: `{agent, runner, formula_digest, profile, changed_factor, parent}`; the id is a short hash of the content | An id can never change meaning; "one factor at a time" (AC-4.1) is computed by `admit`; a sub-agent-only row is a distinct profile by construction (C-T-9) | **Recommended** |
| C. Free-form names in the cycle manifest | `name = "cheap-try-2"` | Nothing ties a name to what ran | REJECTED: fails AC-4.1 (the changed factor cannot be validated) |
| D. Configuration as a patch over the baseline | `{base: <id>, set: {effort: medium}}` | Makes the single factor explicit; the id then depends on a mutable notion of "baseline" | Not recommended; B stores `parent` and `changed_factor` |

A configuration record is the request. The label on a result row is generated from the observed
identity of the trials behind it (D2.3), so a row can never be named after a profile that did not
run (C-T-2). Display-name grammar:
`<agent> · <model> <effort> [· sub=<model>] · <formula: shipped | cand-<n> | none>`. A row that
changes the model names both models when sub-agents follow the main session (C-T-9).

Profile keys a configuration may set are an allow-list: `ANTHROPIC_MODEL`,
`CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS`,
`CLAUDE_CODE_AUTO_COMPACT_WINDOW` (all in snapshot 6c or 6g). `Constructor` adds
`CLAUDE_CODE_DISABLE_FAST_MODE=1` to every profile it writes (AC-4.2; snapshot fact 15); it is not
a configuration key, so no configuration can omit it. `admit` refuses a profile carrying
`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_BASE_URL` with a value (AC-10.1;
snapshot fact 17) and a profile whose two context keys differ from the baseline's (C-T-8;
snapshot fact 12).

The first cycle's manifest is fixed by C-WE-A: the agent is `fable-implement`; the baseline is
the Opus 5.5 profile at `high` (today's assignment, snapshot fact 11); the first candidate is the
same model at `medium`, one factor changed. Both profiles' environment maps exist today in the
tracked `models.json` and are re-created as configuration records, not read from that file.

Configurations to create that have no profile today (snapshot fact 11): the weakest profile for
the planted regression (C-WE-D), a sub-agent-only profile (AC-4.1), and the no-formula row. The
model id of the smallest model was not checked in this session [UNVERIFIED].

## D1.6 Settings

One loader; precedence is environment variable, then the git-ignored `evals.local.toml` at the
checkout root, then the tracked `evals.toml`.

| Setting | Purpose | Default | Source |
|---|---|---|---|
| `EVALS_PRO_DATA` | location of the seed data; read in one function only | unset: seed-dependent features and tests report skipped | C-SEED-6, C-SEED-7 |
| `EVALS_RAW_DIR` | git-ignored raw store | `<checkout>/var/raw` | AC-6.1 |
| `EVALS_RUNTIME` | container CLI | `docker` | AC-1.2 |
| `EVALS_CLAUDE_TOKEN_FILE` | file holding the subscription OAuth token | none; `doctor` explains | AC-10.1 |
| `EVALS_SANDBOX_OWNER`, `EVALS_SANDBOX_TOKEN_FILE` | sandbox owner and the trial credential | none; `doctor` explains | AC-1.3, C-T-12 |
| `EVALS_DELIVERY_TOKEN_FILE` | credential for the AC-7.7 pull request; read only by the delivery step | none; delivery prints a dry run without it | AC-7.7 |
| `repeats` | repeats per pair | 3 | AC-4.4 |
| `speed_gain_min` | smallest speed gain worth acting on | 0.25 | C-WE-A |
| `lanes` | concurrent trial factories | 1 | C-T-14, D4.1 |
| `formula_changes_per_agent` | cap on formula candidates per cycle | 1 | AC-8.6 |
| `full_size_every`, `refresh_every`, `baseline_rerun_every` | intervals, counted in cycles | set at increments 3 and 4 | AC-8.4, AC-8.5, AC-8.7 |
| `max_attempts_per_slot` | attempts before a slot is reported unresolved | 3 | C-T-6 |
| `hard_ceiling_factor`, `stall_s`, `limit_breaker` | where a run past its cap is stopped; silence that makes an attempt a stall; consecutive output-less attempts that stop the run | first values chosen from the spike's runs (scale.md D4.5) | AC-3.1, AC-5.2, C-T-6, AC-2.3 |
| `busy_silence_s` | silence removed from busy time | the seed data's value (`pro-data/README.md`) | AC-5.2 |

No default points `EVALS_PRO_DATA` beside the working directory (C-SEED-6). The two GitHub
credentials are separate settings so that no code path can hand the delivery credential to
`Constructor.start` (D5.2).

## D1.7 Exit codes and messages

AC-10.3 makes the weekly limit "a normal stop, not a failure", so a wrapper that treats non-zero
as failure must see zero.

| Exit | Meaning |
|---|---|
| 0 | cycle complete, or a normal stop: operator, usage limit, cap reached, instrument judged not fit (C-WE-F stage 1 is a finding, not a fault) |
| 2 | preflight failed; nothing was started and nothing was spent |
| 3 | harness fault during a run (store write failed, marker or credential scan failed, a bundle could not be verified); finished trials are kept, and unverified trial factories are left in place and listed |
| 64 | usage error |

The last line of every run is machine-readable and mirrors `var/status.json`:
`STOP reason=<complete|operator|usage_limit|cap_spend|cap_wall|instrument_not_fit|fault> cycle=<id> done=<n>/<m>`.

Messages follow one template: what was refused, the rule that refused it (AC or constraint id),
and the one command that fixes it. Refusals the interface must be able to state: a non-baseline
slot while first-baseline slots are pending (AC-2.4); a configuration differing from the baseline
in two factors (AC-4.1); a configuration with no stored prediction (C-T-10); a sealed item
requested outside the sealed stage (C-WE-G); a trial token that can write to a real repository
(AC-1.3); an API key in the launch environment (AC-10.1); a failed spike for the current pins
(integration.md D6.2).

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D1.1 command surface | Easy | no stored data depends on flag names |
| D1.2 language and host boundary | Difficult | every later module is written in it |
| D1.3 seams | Moderate | graders and runners are swappable; `Constructor` is the frame |
| D1.4 trial-factory contract | Moderate | the input list is hashed into every record's `start_digest`; adding an input is a schema change |
| D1.5 configuration identity | Difficult | ids are written into every immutable record |
| D1.6 settings | Easy | names only |
| D1.7 exit codes | Moderate | operators script against them |

## Dependencies

Provides: the command and flag vocabulary (to D3); `Constructor`, `Runner`, `Grader`,
`identity`, `comparable`, `guard`, `admit` signatures (to D5, D6); the configuration id scheme
and the input list (to D2); the settings loader (to D5, D6).

Requires: record schemas, `StartSpec` and the cycle manifest (D2); ordering and stage rules
behind `plan` and `decide` (D4); the credential split and the egress rule `Constructor.start`
applies (D5); what `af sling`, the bootstrap and the grading harness accept (D6).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R1.1 | Reading 2 of AC-1.4 (a container runtime is an allowed prerequisite) is unconfirmed | High | `doctor` states the prerequisite; AC-1.2 leaves no design without a runtime. Ask the operator before increment 1 is planned |
| R1.2 | `guard` cannot mechanise "narrows a check" completely | High | conservative line-level rejection; the residual is written into every candidate's decision record; a candidate reaches agentfactory only as an unmerged pull request (AC-7.7) |
| R1.3 | The control container holds the runtime socket, which is root-equivalent on the host | Medium | only harness code runs there; no model session ever runs in it (D5.1) |
| R1.4 | Selector misuse leaves the default cycle half-filtered | Medium | selectors never alter the plan; `status` prints pending slots outside the filter |
| R1.5 | A cap overshoots by one trial per lane | Low | stated in help text and in the closing summary |
