# D1 — API & Interface Design

The repository holds no code (snapshot section 1), so every name below is a proposal, not an
existing symbol. Existing interfaces this dimension builds on are cited by file and line.
Constraint and AC ids are those of `source.md`.

Decision points: D1.1 command surface, D1.2 host boundary and language, D1.3 internal seams,
D1.4 configuration identity and naming, D1.5 settings, D1.6 exit codes and messages.

## D1.1 Command surface

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Flags only | `./evals [flags]`; every side function is a flag (`--validate-item`, `--restore`, `--dashboard-only`) | Literal "single script"; flag space mixes selection with verbs; mutually exclusive flags need hand-written checks; hard to discover | Not recommended |
| B. One script, default action, subcommands | `./evals` is `./evals run`; other verbs are subcommands of the same file | One entry point (AC-2.1); no-argument behaviour is exactly AC-2.5; verbs for the non-cycle jobs the requirements imply (item admission AC-3.3, restore AC-7.5, preflight AC-1.4) | **Recommended** |
| C. Plan file as the argument | `./evals cycles/default.toml` | Reproducible, but "with no arguments it runs or resumes the default cycle" needs an implicit file anyway, and selectors (AC-2.5) become file edits | Not recommended; the plan file survives as B's `cycle manifest` (D2) |
| D. Makefile targets over several scripts | `make cycle`, `make dashboard` | Familiar; splits the entry point | REJECTED: fails AC-2.1 ("A single script starts a cycle") |

Subcommands of option B. Only `run` spends subscription tokens, except `item pilot` and the
improvement step inside `run`.

| Command | Does | Requirement |
|---|---|---|
| `./evals` / `./evals run` | preflight, print the plan, run or resume the open default cycle, grade, store, improve, report, print totals | AC-2.1, AC-2.3, AC-2.5, AC-7.8, AC-10.2 |
| `./evals plan` | print the projected trials and stop; starts nothing | AC-10.2 |
| `./evals status` | how far the open cycle has got; last stop reason | AC-9.6 |
| `./evals doctor` | list each prerequisite, where it was found, and the exact remedy when missing | AC-1.4 |
| `./evals item validate\|pilot\|list [ID…]` | admission checks and pilot | AC-3.3, AC-3.4, C-WE-G |
| `./evals report [CYCLE]` | regenerate the report and dashboard from tracked records only | AC-9.1, C-WE-Z |
| `./evals restore AGENT CONFIG_ID` | append a restore decision making an earlier best current | AC-7.5 |
| `./evals perfeval CYCLE AGENT` | build the stored-cycle view `/perfeval-agent` reads | AC-6.3 |
| `./evals check-private` | the private-marker check the pre-push hook calls | C-SEED-5 |
| `./evals test` | run the test suite | AC-1.4 |

Flags of `run` (and `plan`, which accepts the same selectors):

| Flag | Meaning | Default |
|---|---|---|
| `--agent NAME` (repeatable) | restrict to agents | all agents with an admitted item set |
| `--config ID` (repeatable) | restrict to configurations | all in the cycle manifest |
| `--item ID` (repeatable, glob) | restrict to items | whole set (AC-2.2) |
| `--max-spend USD` | stop before starting a trial once list-price-equivalent spend in this run reaches the value | none (AC-2.5) |
| `--max-wall DURATION` | same for wall-clock of this run (`90m`, `12h`) | none (AC-2.5) |
| `--repeats N` | repeats per item-configuration pair | 3 (AC-4.4); the first-experiment template sets its own counts (verification reading 9) |
| `--cycle NAME` | run a named side cycle instead of the default one | the default cycle |
| `--no-improve` | skip the improvement step of this run | improvement runs once increment 3 exists |
| `--dry-deliver` | print the pull request a promotion would open, open nothing | off |

Selector semantics, which AC-2.5 leaves open and which decide whether a selective run can damage
a baseline: with the default cycle, a selector **filters which pending slots this run executes**
and never alters the cycle's plan. A filtered run therefore cannot close the cycle, and AC-2.4's
ordering still applies inside the filter (a non-baseline slot is refused while any first-baseline
slot of the whole set is pending, unless `--cycle NAME` is given). A side cycle has its own
records, is excluded from trends (AC-9.4) and from promotion (AC-7.4), and exists for
development.

Cap semantics: a cap is checked before each trial starts, against actuals of this run. A running
trial is never killed for a cap, so a run can overshoot by one trial; the closing summary states
the overshoot. Reaching a cap is a normal stop (verification, AC-2.5 evidence).

## D1.2 Host boundary and implementation language

AC-1.4 ("run on Linux and on macOS without extra tools installed") and AC-1.2 (a container the
project creates) meet here. Verification reading 2 takes the prerequisite set as a container
runtime plus what the operating system ships, pending the operator's confirmation.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. POSIX `sh` shim on the host, all logic in a control container, Python standard library only | `./evals` checks prerequisites, builds or starts the control image, and `exec`s `python3 -m evals` inside it | Host needs `sh`, `git` and a container runtime only. Python 3.12 is the container's (agentfactory's own `Dockerfile:1` is `FROM ubuntu:24.04`, and Python 3.12 is an agentfactory prerequisite, `USING_AGENTFACTORY.md:13-20`). `tomllib` needs 3.11+ (`SKILL.md:222`). The SWE-bench harness (Python ≥ 3.10, snapshot 8a) and `perfeval.py` are Python, so no second language. Tests run in the same image on both systems, and directly under any Python 3.12 where no container runtime exists (the agent development container: snapshot section 5 shows no runtime there, section 7b shows Python 3.12.3) | **Recommended** |
| B. Go binary | `go build` inside the control image; shim as in A | Matches agentfactory and the tracked `.gitignore` Go template; static types help the record schemas. Costs a second language beside the Python harness and `perfeval.py`, and a build step before the first trial | Viable, not recommended |
| C. Python on the host | `python3 evals.py` | No shim. But the host interpreter version is uncontrolled, and whether a stock macOS has Python 3.11+ is [UNVERIFIED] | REJECTED: fails AC-1.4 under reading 2 (adds a host tool beyond the container runtime) |
| D. `sh` + `jq` for everything on the host | — | No container needed for the logic; statistics, schema validation and a dashboard in shell are not testable to the level the verification table asks; `jq` on a stock macOS is [UNVERIFIED] | REJECTED: fails AC-1.4 (extra tool) |

Consequence for tests: three tiers, named so a skipped tier is visible (C-SEED-7).
`unit` needs Python only and committed fixtures; `container` needs a runtime and reports itself
skipped without one; `seed` needs the `pro-data` setting and reports itself skipped without it.

The shim's whole contract (it must stay small enough to read in one sitting, because it is the
only code that runs on the host):

1. Resolve the checkout root from its own path; refuse to run from inside an agent worktree's
   `.agentfactory/` tree.
2. Find a container runtime (`docker`, else a Docker-compatible CLI named by `EVALS_RUNTIME`);
   on failure print the `doctor` line and exit 2.
3. Never invoke `af`. A unit test greps the shim and the package for an `af` invocation outside
   the trial-exec wrapper (verification, AC-1.2 evidence).
4. Build the control image when its inputs' digest changed; start it with the checkout mounted,
   the runtime socket, and the user's uid; pass through arguments, `EVALS_*` variables and the
   signal that stops it.

## D1.3 Internal seams

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Registry by agent kind: `Runner`, `Grader`, pure `planner`, pure `rules`, `Store`, `Guard` | Each agent kind registers a grader; each launch mode registers a runner | Increment 4 adds a kind by adding a grader (AC-3.6, AC-INC-4); rules and planner are pure functions over records, so they are property-testable (verification, AC-2.4 and AC-7.4 evidence) | **Recommended** |
| B. Adopt a general eval framework and write the agent as a "solver" | — | Reuses reporting and scoring code | REJECTED: violates C-WE-C ("A general eval framework is not used to run the agent") |
| C. One module specialised to `fable-implement` | — | Fastest to increment 1; the grader, the GitHub flow and the purpose measure are welded together | REJECTED: fails AC-3.6 (one grader per agent kind) |
| D. Runner and grader as separate executables joined by files | `evals-run`, `evals-grade` reading and writing JSON | Strong isolation, any language; multiplies entry points | Not recommended; the file contract between run and grade is kept inside A as `Collected` |

Signatures (Python typing notation; proposals):

```python
class Runner(Protocol):                       # one per launch mode: "af_sling", "bare_claude"
    def launch(self, slot: TrialSlot, env: TrialEnv) -> RunHandle: ...
    def wait(self, h: RunHandle, cap_s: int, stall_s: int) -> RunEnd: ...
        # RunEnd.reason: instance_end | over_cap | stall | infra:<class> | interrupted
    def collect(self, h: RunHandle, dest: Path) -> Collected: ...   # diff + raw material, scrubbed

class Grader(Protocol):                       # one per agent kind (AC-3.6)
    kind: str                                 # implementing | reviewing | root_cause | design_plan
    def validate(self, item: Item) -> Validation: ...               # AC-3.3, C-WE-G
    def grade(self, item: Item, c: Collected) -> Grade: ...         # no model call (AC-3.2)

def plan(manifest: CycleManifest, records: Records) -> list[TrialSlot]: ...   # pure, ordered
def next_slots(plan: list[TrialSlot], records: Records, lanes: int) -> list[TrialSlot]: ...
def decide(rule_id: str, records: Records) -> Decision: ...                   # pure; C-WE-F, AC-7.4
def guard(parent: FormulaShape, candidate: FormulaShape, text_diff: Diff) -> list[Violation]: ...  # AC-7.3
def admit(config: Config, baseline: Config, records: Records) -> list[Refusal]: ...  # AC-4.1, AC-4.5, C-T-8
```

`af_sling` is the runner the source describes: "start a run, wait for `instance_end`, and collect
the diff" (C-WE-C). `bare_claude` is the no-formula row (C-WE-E2 "The model alone is a profile");
D6.3 gives both. `FormulaShape` is the step identifiers, gates and artifact paths of a formula,
taken from `af formula show <name> --json` (snapshot section 4) inside a container; the fields of
that JSON were not inspected in this session [UNVERIFIED].

`guard` and AC-7.3's last clause. Step identifiers, gates and artifact paths compare
mechanically. "Removes or narrows a check" does not: it is a judgement about meaning. The
recommended interface makes the guard conservative instead of clever. A candidate is rejected if
its diff against the parent deletes or alters any line inside a fenced command block, any line of
an exit-criteria paragraph, or any numeric threshold. The guard will reject some harmless edits;
that is the safe direction for a check that runs "before any trial". It cannot prove the absence
of narrowing done by prose alone. D5 records this as a residual risk; `/perfeval-agent`'s own
rule ("Never verify less", `SKILL.md:235`) is the generating-side control.

## D1.4 Configuration identity and naming

A configuration is "an agent's formula version plus a model profile (model, thinking level, model
used by its sub-agents)" (source, Terms). Profiles exist today as flat maps of environment
variables in the tracked `.agentfactory/models.json` (snapshot 6c).

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Reuse `models.json` profile names as configuration ids | `--config opus-5-5-medium` | Zero new vocabulary. But that file configures the factory that develops this repository and was edited the day after it was tracked (`bf413de`, snapshot Decision History); an edit would silently change what an id means. It also has no place for formula version or the no-formula row | REJECTED: fails AC-7.6 (a configuration's lineage needs an identity that does not change under it) |
| B. Immutable, content-addressed configuration records with structured factors and a display name | `configs/<id>.json`: `{agent, runner, formula, profile, changed_factor, parent}`; id is a short hash of the content; display name is generated from the factors | An id can never change meaning; "one factor at a time" (AC-4.1) is a field the admission check computes; the sub-agent-only row is a distinct profile by construction (C-T-9); works for formula versions | **Recommended** |
| C. Free-form names in the cycle manifest | `name = "cheap-try-2"` | Flexible; nothing ties a name to what ran | REJECTED: fails AC-4.1 (the changed factor cannot be validated) |
| D. Configuration = a patch over the baseline | `{base: <id>, set: {effort: medium}}` | Makes the single factor explicit; an id then depends on a mutable notion of "baseline" | Not recommended; B stores `parent` and `changed_factor`, which gives the same reading without the dependency |

Display-name grammar, generated, never typed:
`<agent> · <model> <effort> [· sub=<model>] · <formula: shipped | cand-<n> | none>`. The source's
table rows map onto it one to one ("Opus 5.5 `high` with the formula (today's setting)" is the
baseline row). A row that changes the model names both models when the sub-agents follow the
main session (C-T-9), so the reader cannot take a two-effect row for a one-effect row.

Profile keys a configuration may set are an allow-list: `ANTHROPIC_MODEL`,
`CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS`,
`CLAUDE_CODE_AUTO_COMPACT_WINDOW` (all five appear in snapshot 6c or 6g). Admission refuses a
profile that carries `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_BASE_URL` with a
value (AC-10.1; snapshot fact 17), and a profile whose two context keys differ from the
baseline's (C-T-8; snapshot fact 12). Every launch adds `CLAUDE_CODE_DISABLE_FAST_MODE=1`
(AC-4.2; snapshot fact 15); it is not a profile key, so no configuration can omit it.

Profiles that do not exist yet and must be created as configuration records (snapshot fact 11):
the weakest profile for the planted regression (C-WE-D), a sub-agent-only profile (AC-4.1), and
the no-formula row. The model id of the smallest model was not checked in this session
[UNVERIFIED].

## D1.5 Settings

One settings loader; precedence is environment variable, then the git-ignored
`evals.local.toml` at the checkout root, then the tracked `evals.toml` defaults.

| Setting | Purpose | Default | Source |
|---|---|---|---|
| `EVALS_PRO_DATA` | location of the seed data; read in one function only | unset: seed-dependent features and tests report skipped | C-SEED-6, C-SEED-7 |
| `EVALS_RAW_DIR` | git-ignored raw store | `<checkout>/var/raw` | AC-6.1 |
| `EVALS_RUNTIME` | container CLI | `docker` | AC-1.2 |
| `EVALS_CLAUDE_TOKEN_FILE` | file holding the subscription OAuth token | none; `doctor` explains | AC-10.1 |
| `EVALS_SANDBOX_ORG`, `EVALS_SANDBOX_AUTH_FILE` | throwaway GitHub organization and its credential | none; `doctor` explains | AC-1.3, C-T-12 |
| `repeats` | repeats per pair | 3 | AC-4.4 |
| `speed_gain_min` | smallest speed gain worth acting on | 0.25 | C-WE-A |
| `formula_changes_per_agent` | cap on formula candidates per cycle | 1 | AC-8.6 |
| `full_size_every`, `refresh_every` | intervals, counted in cycles | set at increment 3/4 | AC-8.4, AC-8.5 |
| `max_attempts_per_slot` | invalid attempts before a slot is reported unresolved | 3 | C-T-6 |

No default points `EVALS_PRO_DATA` beside the working directory: C-SEED-6 forbids the assumption,
and the directory is absent from every worktree.

## D1.6 Exit codes and messages

AC-10.3 makes the weekly limit "a normal stop, not a failure". A wrapper that treats non-zero as
failure must therefore see zero.

| Exit | Meaning |
|---|---|
| 0 | cycle complete, or a normal stop: operator, usage limit, cap reached, instrument judged not fit (C-WE-F stage 1 is a finding, not a fault) |
| 2 | preflight failed; nothing was started and nothing was spent |
| 3 | harness fault during a run (store write failed, private-marker or credential scan failed); finished trials are kept |
| 64 | usage error |

The last line of every run is machine-readable and mirrors `var/status.json`:
`STOP reason=<complete|operator|usage_limit|cap_spend|cap_wall|instrument_not_fit|fault> cycle=<id> done=<n>/<m>`.

Messages follow one template: what was refused, the rule that refused it (AC or constraint id),
and the one command that fixes it. Examples of refusals the interface must be able to state:
a non-baseline slot requested while first-baseline slots are pending (AC-2.4); a configuration
differing from the baseline in two factors (AC-4.1); a configuration with no stored prediction
(C-T-10); a sealed item requested while items or profiles are being chosen (C-WE-G); a remote
URL outside the sandbox organization (AC-1.3); an API key present in the launch environment
(AC-10.1).

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D1.1 command surface | Easy | no stored data depends on flag names |
| D1.2 language and host boundary | Difficult | every later module is written in it |
| D1.3 seams | Moderate | graders and runners are swappable; the `Collected` file contract is stored in raw bundles |
| D1.4 configuration identity | Difficult | ids are written into every append-only record |
| D1.5 settings | Easy | names only |
| D1.6 exit codes | Moderate | operators script against them |

## Dependencies

Provides: the command and flag vocabulary (to D3); `Runner`, `Grader`, `guard`, `admit`
signatures (to D6, D5); configuration id scheme (to D2); the settings loader (to D5, D6).

Requires: record schemas and the cycle manifest (D2); ordering and stage rules behind `plan` and
`decide` (D4); the container topology the shim starts (D5); what `af sling` and the harness
accept (D6).

## Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Reading 2 of AC-1.4 (a container runtime is an allowed prerequisite) is unconfirmed | High | `doctor` states the prerequisite; the design has no fallback without a runtime, because AC-1.2 requires a container. Ask the operator before increment 1 is planned |
| `guard` cannot mechanise "narrows a check" completely | High | conservative line-level rejection; the residual is stated in every candidate's decision record; a candidate reaches agentfactory only as an unmerged pull request (AC-7.7) |
| Selector misuse leaves the default cycle half-filtered | Medium | selectors never alter the plan; `status` prints pending slots outside the filter |
| A cap overshoots by one trial | Low | stated in help text and in the closing summary |
| `af formula show --json` lacks a field `guard` needs | Medium | read the formula TOML directly with `tomllib` inside the control container (formula text is available there from the pinned install; it is not committed) |
