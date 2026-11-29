# Implementation Plan Outline: agentfactory-evals — measuring which model profile each agent should run on

**Date**: 2026-11-29
**Source**: .designs/2/design-doc.md
**Purpose**: Self-contained phase extraction guide for creating focused
             IMPLREADME_PHASE{X}.md files
**Usage**: Phases are extracted one at a time by the design-phase-impl agent
           (`af sling --agent design-phase-impl "<PR-or-branch with this file>"`),
           which always extracts the NEXT pending phase

---

## How To Use This Document

Each phase below is a **self-contained extraction unit**. Workflow:

1. `af sling --agent design-plan-impl "<PR-or-branch with design-doc.md>"` — produces this outline (Mode A)
2. Human reviews this outline (optionally `/peer-review .designs/2/implementation-plan/implementation_plan_outline.md` first)
3. `af sling --agent design-phase-impl "<PR-or-branch containing this file>"` — extracts the NEXT pending phase into an IMPLREADME (Mode B)
4. Use the phase's **Recommended Skill** to implement
5. Repeat steps 3-4 until every phase has an IMPLREADME and an implementation
   (Skill-level equivalent of step 3, used by automated loops like soldesign-engineer: `/design-plan-impl .designs/2/implementation-plan/implementation_plan_outline.md {N}`)

**Conventions used in every phase**

- The repository is greenfield. Today it tracks only `.agentfactory/{dispatch,factory,messaging,models,startup,telemetry}.json`, `.gitignore` (40 lines), `LICENSE` and `README.md`, plus `.designs/` and `.analysis/`. Every phase therefore creates files. A "modify" always means a file that an earlier phase of this outline creates.
- External sources are named by placeholder, never by a home-directory path:
  - `$A`: a clone of agentfactory at the pin `54e6f114fd54ee3555d34593c11331fd14f6208d` (`af version v0.5.0-1-g54e6f11`).
  - `$S`: the factory's formula store `.agentfactory/store/formulas/`, byte-identical to `$A/internal/cmd/install_formulas/`.
  - `$CC`: the installed Claude Code 2.1.322 binary.
  - `$SK`: the factory's `.claude/skills/perfeval-agent/` skill directory.
- Test runner (defined in Phase 1): `./evals test --tier <shim|unit|container|seed> [-k <pattern>]`.
  - It runs stdlib `unittest` under `python3 -I -S`, never pytest. `-I` ignores `PYTHONPATH` (verified on Python 3.12.3), so the shim and every direct `python3` call put `src` on the path themselves: `python3 -I -S -c 'import sys; sys.path.insert(0, "src"); ...'`.
  - Its final line is `tier=<t> ran=<n> failed=<n> skipped=<n>`, and it exits 0 only when `failed=0`.
  - A tier whose prerequisite is absent reports itself skipped with its count.
- Acceptance criteria labelled `[container tier — needs B1]` need a container runtime (blocker B1). Those that also spend subscription tokens say `B2`. Every other criterion runs on any Linux or macOS checkout.
- Operator questions 1-14 (design-doc.md L713-732) are **not** blockers. "Until answered, the design takes the reading shown" (L715). Where this outline adds a reading of its own, it is marked **Proposed reading (for human outline review)**.
- Phase numbers follow dependency order. Design phases 2 and 3 are merged into Phase 2 (see Scope proportionality), so outline Phase N is design phase N+1 from Phase 3 on.

**Phase dependency chain:**

```
                         ┌──────────────── increment 1 (Measure, AC-INC-1) ────────────────┐   inc 2       inc 3       inc 4
Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4 ──► Phase 5 ──► Phase 6 ──► Phase 7 ──► Phase 8 ──► Phase 9
skeleton,   pin, images, runner,     graders     items and   cycle,      compare     improve     widen
test tiers, construction, collection,             admission   report,     (configs,   (guard,     (later agent
privacy     records,      identity                            stored-     no_formula, promotion,  kinds, agreement,
wall        pure rules    (+ S3/S4)  (+ S7)      (+ S8)       cycle view  dashboard)  restore,    refresh)
            (+ S1/S2/S5)                                      (+ S9)                  deliver,S10)
                                                                            │                       ▲
                                                                            └───────────────────────┘
                                                              (Phase 9 also reads Phase 7's agreement inputs)
```

The chart draws the transitive reduction. These are the direct edges, exactly as each phase's own Prerequisites name them; they govern where the chart and this list differ:
- 1→2
- 2→3
- 3→4
- 3→5, 4→5
- 2→6, 3→6, 4→6, 5→6
- 6→7
- 6→8, 7→8
- 7→9, 8→9

The critical path is the full chain 1→2→3→4→5→6→7→8→9. Every edge on it is a direct edge above, so no phase can start before its predecessor merges.

There is no parallel track. Design phases 2 and 3 were the only parallel pair (design-doc.md L938: "runs in parallel with phase 2"), and they are merged into Phase 2. Inside Phase 2 the pure part has no runtime dependency, so it can be built and unit-tested before the spikes: `schema`, `store`, the journal, `plan`, `rules` and the minimal `configs.admit`.

Every later phase depends on the one before it through real file dependencies:
- Phase 3's runner builds on Phase 2's construction rung, `runtime` and `constructor`.
- Phase 4's prediction builder reads Phase 3's sealed `delivered/diff.patch` and host fields (investigation phase-5 D11).
- Phase 5's admission calls Phase 4's `graders.validate` and `runner-failures.json` (phase-6 G11).
- Phase 6's cycle needs Phases 2-5.
- Phase 7 extends Phase 2's `configs` and Phase 6's `report`.
- Phase 8 needs Phase 7's configurations and Phase 6's view.
- Phase 9 needs Phase 8's `promotion-v1` (phase-10 F8).

Corrections to the design's dependency lines:
- Design phase 5 (graders) also needs design phase 4, so it follows Phase 3 here.
- Design phase 10 also needs design phase 9.

**Scope proportionality** (MANDATORY — the outline is rejected by GATE 0 without this):
- The design narrates **10** phases; this outline has **9**.
- 9 ≤ 10, so there are no extra phases.
- Right-sizing merged design phases 2 and 3. No hard boundary separates them: they are parallel units in one repository and package. Merging them also removes a coupling: design phase 2 claims AC-10.1 ("`configs.admit` refuses a profile carrying one", design-doc.md L150), and only the records and configuration layer can provide that refusal.
- The domain splits considered under workstream classification (Python | Dockerfile | CI | spike) and the parity candidates from the deployment audit were all folded back into their parent phase. They share files and a service, and land in the same PR.
- The remaining boundaries and why each one holds:
  - 1 | 2 — merge-gate. The hooks, CI `check-private` and the ruleset's required check must be on `main` before any other code is pushed (design-doc.md L911; bootstrap order from the deployment audit).
  - 2 | 3, 3 | 4, 4 | 5 and 5 | 6 — merge-gate. Each later phase's code rests on a record that a spike in the earlier phase produces on the runtime host:
    - S1, S2 and S5 choose the construction rung (L921-928, L274-276);
    - S3 fixes the bundle and transcript shapes (L949-950);
    - S7 confirms the grading harness interface (phase-5 D13);
    - S8 proves the environment recipe (L982-984).
    Each phase is authored as its own review unit.
  - 6 | 7, 7 | 8 and 8 | 9 — deferrable-ticket. Increments 2, 3 and 4 each ship on their own AC-INC row (L152-156). Each waits on operator answers that increment 1 does not need (5, 7 and 14; 8 and 9; 12) and on records only a previous increment produces.
- Out-of-repo follow-ups (NOT counted as in-repo merge phases): none. The pull request on agentfactory that Phase 8's `deliver` opens is produced at run time by the tool, not authored as part of this plan.

## Blockers

Work this design needs that no agent can automate. Each line stops the plan: no phase is dispatched while one is
listed. One `- ` line per blocker with why no agent can automate it, or the single word none.

- B1: a container runtime that the factory can reach.
  - What is needed: the Docker Engine API and `buildx`, plus amd64 emulation (Rosetta or qemu binfmt) or an x86_64 host for SWE-bench grading.
  - Why no agent can do it: the factory runs inside a Docker Desktop container with no runtime, no socket and no binfmt registration (deployment audit; phase-5 G1). Providing one means changing the host, which is outside anything the factory can reach.
  - Gates: every container-tier criterion and spike from Phase 2 on.
- B2: the Claude subscription token file (one of the three secret files, design-doc.md L545-547).
  - Why no agent can do it: only the account holder can mint and place it, and an agent must not copy a credential.
  - Gates: spikes S2 and S5 (Phase 2) and every trial from Phase 3 on.
- B3: the privacy key file outside the repository, and the same key as a GitHub Actions secret (design-doc.md L428-441).
  - Why no agent can do it: an agent that generated the key could also leak it into tracked text, and adding repository secrets is an owner action.
  - Gates: Phase 1's marker file, hooks and CI `check-private`.
- B4: a ruleset on `main` of this repository (operator question 2).
  - What is needed: a pull request with 0 approvals, the required status check `check-private`, and `bypass_actors` `[]`.
  - Why no agent can do it: it is a governance control over the repository the agents push to, so a person sets it.
  - Bootstrap order: merge Phase 1 first, then add the required check after `check-private` has reported once.
  - Gates: Phase 1 criterion 3 and the first cycle.
- B5: a read-only GitHub credential for the control container.
  - What is needed: a fine-grained token that can read rulesets.
  - Why no agent can do it: `doctor`'s ruleset read-back needs `bypass_actors`, which GitHub shows only with write or admin access (phase-1 D19). Phase 9's refresh miner needs authenticated reads (phase-10 F29). The design's credential inventory has no such token, and only the owner can issue one.
  - Gates: Phase 1's ruleset refusal and Phase 9's refresh.
- B6: a delivery identity, meaning a second GitHub account or organisation that owns a fork of `stempeck/agentfactory`, with its token in `EVALS_DELIVERY_TOKEN_FILE`.
  - Why no agent can do it: today the repository has no forks, and the only identity is its owner, which cannot fork its own repository (phase-9 D1). Creating an account is a person's act.
  - Gates: Phase 8's live `deliver` only. `--dry-deliver` works without it.
- B7: the operator's private seed data, meaning `EVALS_PRO_DATA` set to the local pro-data directory that holds the private busy-time table (design-doc L120, C-SEED-6).
  - Why no agent can do it: the table is private material held only on the operator's machine and never tracked (C-SEED-4). An agent must not create, copy or fabricate it.
  - Gates: seed-tier criteria only (Phase 3 criterion 13). Without it the seed tier prints its skipped count, and every other criterion is unaffected.

## Deployment Coverage

| Target | Scripts/Config | Covered By Phase | Gap? |
|--------|---------------|-----------------|------|
| Linux x86_64 host with Docker Engine | `evals` (POSIX shim), `docker/control.Dockerfile`, `docker/factory.Dockerfile`, `docker/egress/` | Phase 1, Phase 2 | No |
| Linux arm64 host | same files. Images are built for the host architecture, identity is the image digest, and Claude Code is checked by its per-architecture sha256 (`$A/quickstart.sh:105-107`) | Phase 1, Phase 2 | No |
| macOS arm64, Docker Desktop (the operator's likely host) | the shim under `dash` and bash 3.2, a `DOCKER_HOST` and socket-permission probe, uid/HOME/`safe.directory` on bind mounts, the worktree git-common-dir mount | Phase 1, Phase 2 | No |
| This factory container (no runtime) | the shim refuses `run` with exit 2; the `container` tier reports skipped with its count | Phase 1 | Yes — blocker B1 for container-tier criteria |
| GitHub Actions ubuntu (x86_64, docker) | `.github/workflows/ci.yml`: `shim`, `unit`, `check-private` (single non-matrix job), and token-free container tests | Phase 1, Phase 3 | No |
| GitHub Actions macOS (arm64, no docker) | `ci.yml` host-Python lane (Python 3.12 via setup-python; `python3 -I -S -c 'import sys, runpy; sys.path.insert(0, "src"); runpy.run_module("evals", run_name="__main__", alter_sys=True)'`) | Phase 1 | No |
| SWE-bench grading host (x86_64, or arm64 with amd64 emulation) | `docker/control.Dockerfile` with `swebench==5.0.2` pinned by wheel hash, docker CLI and `buildx`; grade records carry `host_arch`, image platform and `emulated` | Phase 4 | Yes — blocker B1 (emulation or an x86_64 host) |
| Trial factory container (L0/L1/L3) | `docker/factory.Dockerfile`, `docker/trial/gh`, `docker/trial/managed-settings.json`, `src/evals/monitor.py` copied root-owned | Phase 2, Phase 3, Phase 5 | No |
| Egress proxy and fault proxy | `docker/egress/`, `tests/instrument/fault_proxy.py` | Phase 2, Phase 3 | No |
| Item environments (L2 per `env_id`) | `items/envs/<env_id>/`, the L2 stage | Phase 5 | No |
| Analysis container (stored-cycle view) | the analysis stage (L1 plus factory init, skill, separate `CLAUDE_CONFIG_DIR`) | Phase 6, Phase 8 | No |
| `no_formula` image variant | the `docker/factory.Dockerfile` variant with no factory initialised, keeping every L3 control | Phase 7 | No |

---

## Phase 1: Skeleton, test tiers and the privacy wall (design phase 1)

### Objective
Stand up the one entry point (`evals` shim + control image + `cli`/`settings` skeleton), the four self-reporting test tiers with their CI lanes on Linux and macOS, and the three-layer privacy wall (hooks, CI `check-private`, ruleset read back by `doctor`). The wall goes first because nothing else may be pushed before it is installed (design-doc L911; Op 9 merge gate).

### Prerequisites
None. This is the first phase, and the Op 6 chain starts here. Operator questions 1 (a runtime is an allowed prerequisite: yes) and 2 (ruleset and key: required) are taken as read (design-doc L713-720). Only Q1 and Q2 bear on this phase, not Q3/Q4 (phase-1.md D14).
Blockers gating container-tier ACs: B1. B3 (privacy key file + CI secret), B4 (ruleset on `main`) and B5 (GitHub read credential) gate the live CI and `doctor` behaviour after merge. No AC below depends on them: unit ACs use a synthetic key and a stubbed GitHub.

### Recommended Skill or Agent
`*implement`: this is one workstream (Op 7). It covers stdlib Python (`src/evals/`), POSIX `sh` (shim and hooks), one Dockerfile and one GitHub Actions workflow, all in one repo and one PR. No cloud resources, so no `*terraform`. The work is security-sensitive (privacy wall), so the implementer runs the unit tier under `python3 -I -S` and reviews every pattern against the tracked tree.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 1: Skeleton, test tiers and the privacy wall | L895-911 | deliverables 1-4, source ACs AC-1.4/1.5/2.1/2.5, gaps 28 and 35, the four phase ACs |
| design-doc.md | Implementation Plan (preamble) | L888-893 | operator prerequisites before phase 1 (runtime, token file, privacy key, ruleset) |
| design-doc.md | Proposed Design: Interface | L510-547 | command table L514-525, `run` flags L527-530, exit codes 0/2/3/64 and STOP line L532-536, settings precedence and secret files L544-547 |
| design-doc.md | Key Components: **Privacy wall.** | L428-441 | scan scope (tree, messages, authors, bodies), HMAC-SHA-256 keyed markers, local `pro-data/` fingerprint, add-only `results/`, no agentfactory source, three layers, stated residual |
| design-doc.md | Key Components: **Host.** / **Control container.** | L241-246 | shim's whole job; control image = Python stdlib + container CLI (+ harness later) |
| design-doc.md | Key Components: **Modules** (layer table) | L288-299 | layer 0 `settings`; layer 1 `privacy`, `github`; layer 5 `doctor`; layer 7 `cli` |
| design-doc.md | Component Dependency Graph: additions table rows | L481, L493, L494, L502 | `shim` tier + tripwire test; fingerprint, commit-msg hook, hooks-path preflight; five extra settings; keyed digests, CI check, ruleset read-back |
| design-doc.md | Constraints Respected: C-SEED-4..7 | L55-58 | nothing from `pro-data/` tracked; `check-private` run by hooks + CI + required ruleset, cycle refuses without it; `EVALS_PRO_DATA` read in one function; seed tier skips with count |
| design-doc.md | AC Traceability: AC-1.4, AC-1.5, AC-2.1, AC-2.5 rows | L98-100, L104 | fixed test names `test_check_private_fails_on_planted_marker`, `test_run_with_stdin_closed`, `test_no_scheduler_installed`, `test_cli_selectors_and_caps`, `test_no_cap_by_default`; L95-96 `test_no_agentfactory_source_tracked`, `test_af_calls_only_in_runtime_exec`, `test_tripwire_af_never_invoked_on_host` |
| design-doc.md | Six-Sigma Caveats: delivery rows 28 and 35 | L848, L855-856 | what closes gaps 28 and 35; skipped count must be zero in the pre-push run where `pro-data/` exists |
| design-doc.md | Risk Registry: "The privacy check does not run for agent pushes" | L770 | the risk this phase mitigates |
| api.md | D1.1 Command surface | L29-83 | subcommands, `run` flag table L54-67, selector and cap semantics L69-82 (L51-52 tier list superseded by design-doc L525) |
| api.md | D1.2 Host boundary and implementation language | L84-117 | option A (POSIX shim + control container, stdlib Python), tier prerequisites L101-105, shim contract L107-116 |
| api.md | D1.6 Settings | L252-277 | settings table (sandbox rows L263 superseded by design-doc L544-547, M17) |
| api.md | D1.7 Exit codes and messages | L278-300 | exit table; three-line refusal template L293-299 |
| security.md | D5.5 The privacy wall | L135-166 | structure + marker-file option A; digest-only generation command L153; add-only and source-digest asserts L154-156 (unkeyed SHA-256 at L148 superseded by design-doc L431-432) |
| ux.md | D3.1 Setup | L10-33 | `doctor` line order and texts L23-29 (sandbox row L27 dropped) |
| ux.md | D3.6 Getting records into git | L139-149 | hook install/report (L147-148 superseded: install is `./evals hooks install`, see File 11) |
| ux.md | D3.7 Refusal messages | L150-174 | `refused:` / `rule:` / `fix:` layout |
| integration.md | D6.9 Files and tests | L298-343 | file map L305-315 (`private-markers.txt`, `docker/control.Dockerfile`, `.gitignore` additions), unit test list L319-332, macOS CI caveat L334-335 |
| data.md | D2.2 Tracked record storage | L34-52 | one immutable file per record; add-only rule L41 (filter corrected to `--no-renames --diff-filter=MDT`, phase-1.md D11) |
| dependencies.md | Component dependencies (code level) | L6-51 | import table (L33 `doctor` and L35 `cli` imports cut to phase-1 modules, phase-1.md D10) |
| dependencies.md | Build order (critical path) | L74-109 | steps 1-2: shim, tiers, CI, `privacy` before any other code is pushed (L82-83) |
| six_sigma_gaps.md | Gap 28: The pre-push check is a two-marker denylist on a hook that a clone does not have | L616-644 | ideal state (2)-(5) and the residual (paraphrase undetectable, low-entropy paths) |
| six_sigma_gaps.md | Gap 35: "Linux and macOS without extra tools" is not reachable for the whole system | L789-810 | host-shim vs container tests; macOS CI limited to what a runtime-less runner can run |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `evals`, `docker/control.Dockerfile`, `evals.toml`, `private-markers.txt` | n/a | absent (greenfield; phase-1.md "Target files" table) |
| `src/evals/{__init__,__main__,settings,cli,privacy,github,doctor}.py` | n/a | absent; no `src/` |
| `.githooks/`, `.github/workflows/ci.yml`, `.github/ruleset-main.json` | n/a | absent; GitHub reports 0 workflows, 0 secrets, rulesets `[]`, `main` unprotected (phase-1.md "GitHub" section) |
| `tests/{shim,unit,container,seed,fixtures}/` | n/a | absent; no `tests/` |
| `.gitignore` | L1-40 | Go template L1-34; L36-37 `pro-data/`; L39-40 `IMPLREADME.md` (last line). `__pycache__/`, `*.pyc` and `.jidoka-scratch/` are not ignored (phase-1.md L42-53, G16) |
| `.agentfactory/{dispatch,factory,messaging,models,startup,telemetry}.json` | whole files | six tracked factory configs the harness never reads or edits (design-doc L649). `messaging.json` (1 line) has the same blob id as the pin's `.agentfactory/messaging.json`. Four others exist in the pin with other content. `telemetry.json` is not in the pin (phase-1.md D16) |
| `README.md` | L20-21, L23-25 | "Raw agent transcripts are not published…"; status "nothing runs yet" |
| `.designs/2/.gitignore` | L4-8 | keeps the five requirement copies untracked (operator question 13) |
| `.designs/2/*`, `.analysis/2/*` (46 tracked docs) | whole files | the first scan must pass these: 5 files name identity key names in prose, 1 UUID-shaped token, 16 files contain home-directory paths, 31 mention `pro-data`. The 30 commits carry 48 email-shaped trailer tokens (phase-1.md G9, G10) |
| `$A/internal/cmd/install_hooks/pre-commit` | L12-18 | af's delegating pre-commit: `exec`s `$(git rev-parse --git-common-dir)/hooks/pre-commit` when executable, so a hook there runs for agent commits (phase-1.md D12) |
| `$A/internal/cmd/install.go` | L284-291, L393-408 (L397) | `renderGitHooks` writes only `prepare-commit-msg` and `pre-commit`. No `pre-push` or `commit-msg` runs for agents |
| `$A/internal/session/session.go` | L48-54, L709-721 | agent sessions export `GIT_CONFIG_COUNT=1`, `GIT_CONFIG_KEY_0=core.hooksPath`, `GIT_CONFIG_VALUE_0=<af githooks dir>`, plus `AF_COAUTHOR_*` |
| `$A/internal/config/models.go` | L202-216 | `GIT_CONFIG_PARAMETERS` outranks af's `GIT_CONFIG_COUNT` entries |
| factory root `.agentfactory/githooks/` | `pre-commit` (19 lines), `prepare-commit-msg` (32 lines) | byte-identical to the pin's `install_hooks/` copies; no `pre-push`, no `commit-msg` (phase-1.md L91-93) |
| `$A/.github/workflows/test.yml` | L39-44, L56-61, L69, L86-88 | trigger `push: branches: [main]` + `pull_request` (do NOT copy the branch filter); concurrency + `permissions: contents: read`; `actions/checkout@v4` with default depth; `actions/setup-python@v5` 3.12; every job `ubuntu-latest` (no macOS precedent, deployment.md §3) |
| `$A/Dockerfile` | L1, L19-31, L33-41 | `FROM ubuntu:24.04` (tag); per-arch sha256-checked binary download pattern; distro `python3` = 3.12 |
| `$SK/SKILL.md` | L222 | `tomllib` needs Python 3.11+ |
| `$S/*.toml` | whole files | 26 installed formulas, all byte-identical to pin blobs (phase-1.md G22) |
| pin tree `54e6f114fd54ee3555d34593c11331fd14f6208d` | n/a | 1512 entries, 1389 unique blobs, 4 empty files (blob `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391`) (phase-1.md G8, L431-434) |

### Required Changes

Scope moves that land here: **M17** (settings registry names, File 4). **M4** (add-only scope is `results/` only; `reports/` and `dashboard/` are regenerated outside it, File 6). Work moved OUT of design phase 1:
- **NP2** owns the pin blob list for the source-digest sub-check (with `agentfactory.pin`, A-31) and the real-runtime `af` tripwire (AC-1.2).
- **NP3** consumes the host facts the shim passes (`identity`).
- **NP4** adds `swebench==5.0.2` + buildx to the control image (M9).
- **NP5** owns `item`. **NP6** owns `run` beyond preflight, the STOP line, runtime exit-code mapping 125-127 and the signal path (A-16, A-17), and also `plan`/`status` (M14) and `report`/`perfeval`. **NP8** owns `restore` and the delivery body scan.
- `doctor --deep` spikes belong to NP2/NP3.

**Interpreter bootstrap (applies to Files 1, 10 and 12).** `python3 -I` implies `-E` and ignores `PYTHONPATH`. Verified here: exporting `PYTHONPATH` as `src` and running `python3 -I -S -m pkg` fails with "No module named pkg". Never combine a `PYTHONPATH` prefix with `python3 -I` anywhere. `-E` also ignores `PYTHONDONTWRITEBYTECODE` and `PYTHONHASHSEED`. Verified here (GATE 0): with `PYTHONDONTWRITEBYTECODE=1` exported, `python3 -I -S` still reports `sys.flags.dont_write_bytecode == 0` and writes `src/evals/__pycache__/*.pyc`. So `-B` is what keeps bytecode out of the checkout. Every host and container invocation uses:
```sh
python3 -B -I -S -c 'import sys, runpy; sys.path.insert(0, sys.argv.pop(1)); runpy.run_module("evals", run_name="__main__", alter_sys=True)' "$ROOT/src" "$@"
```
`-I -S` means no site packages, so pytest is unimportable (phase-1.md G7). `alter_sys=True` keeps `sys.argv[1:]`. Exit codes propagate (64 verified). Direct calls in ACs use the same `python3 -B -I -S -c` form with `sys.path.insert(0, "src")` from the checkout root.

**File 1: `evals`** (new, mode 0755, POSIX `sh`, first line `#!/bin/sh`)
- **new file**: the whole host side. It never invokes `af` (api.md L112-113). It resolves the root with `ROOT=$(cd "$(dirname "$0")" && pwd -P)`, never `readlink -f` (G18). `RT=${EVALS_RUNTIME:-docker}`. Proposed reading (for human outline review): `EVALS_RUNTIME`, when set, names the CLI, and the default is `docker` (api.md L110 is ambiguous).
- **Lane selection**:
  1. `test` with `--tier shim` (or `--tier=shim`) always runs in the **host lane** (A-21).
  2. Otherwise, `command -v "$RT"` failing means "no runtime", and `"$RT" version` failing means "daemon unreachable" (A-4).
  3. With no runtime, only `test`, `check-private` and `hooks` fall back to the host lane, and only when `python3` is 3.11 or newer (`python3 -c 'import sys; sys.exit(sys.version_info < (3, 11))'`). This is the macOS CI lane (phase-1.md D15, deployment.md A-20/P1).
  4. Every other command prints the doctor line and exits 2. The line is `runtime: not found. Install Docker, or set EVALS_RUNTIME.` (ux.md L25), or `runtime: <cli> is installed but its daemon is not reachable. Start it, or check DOCKER_HOST.`.
  5. If the shim tier lacks a usable host python, the shim prints `shim: skipped <n> (host python3 >= 3.11 not found)` and `tier=shim ran=0 failed=0 skipped=<n>`, then exits 0. `<n>` is the count of `def test_` lines in `tests/shim/test_*.py`.
- **Host lane**: `EVALS_LANE=host` plus the host facts below, then `exec python3 -B -I -S -c '<bootstrap>' "$ROOT/src" "$@"`. Under `-I` the package must not depend on any `PYTHON*` env var.
- **Container lane**: build the image only when the inputs change. `key=$(cksum < "$ROOT/docker/control.Dockerfile" | awk '{print $1"-"$2}')` (POSIX `cksum`, not `sha256sum`/`shasum`, G18). The shim compares the key with the label `evals.inputs` from `"$RT" image inspect`. On a mismatch it runs `"$RT" build -q --label evals.inputs=$key -t evals-control:local -f docker/control.Dockerfile docker/`, and a failed build exits 2. Then it runs `exec "$RT" run …` (exec, so the CLI proxies signals). Positional parameters are built by prepending with `set --`, since POSIX sh has no arrays:
```sh
set -- evals-control:local python3 -B -I -S -c "$BOOT" "$ROOT/src" "$@"
[ -t 0 ] && [ -t 1 ] && set -- -t "$@"                      # -t only with a TTY (A-16)
[ -n "$common" ] && set -- -v "$common:$common" "$@"         # worktree git-common-dir, same absolute path (G1/P8)
[ -n "$gid" ] && set -- --group-add "$gid" "$@"              # socket group, gid=$(ls -lnL "$sock" | awk '{print $4}') (P6)
# secret files: host path -> fixed read-only container path; value rewritten (A-8)
for v in EVALS_CLAUDE_TOKEN_FILE EVALS_PRIVACY_KEY_FILE EVALS_DELIVERY_TOKEN_FILE EVALS_GITHUB_READ_TOKEN_FILE; do
  eval "f=\${$v:-}"; [ -n "$f" ] && [ -f "$f" ] && set -- -v "$f:/run/evals/secrets/$v:ro" -e "$v=/run/evals/secrets/$v" "$@"
done
[ -n "${EVALS_PRO_DATA:-}" ] && set -- -v "$EVALS_PRO_DATA:/run/evals/pro-data:ro" -e EVALS_PRO_DATA=/run/evals/pro-data "$@"
# every other EVALS_* by name only (value never in argv), plus git hook context (G2)
for v in $(env | sed -n 's/^\(EVALS_[A-Z0-9_]*\)=.*/\1/p') GIT_INDEX_FILE GIT_DIR GIT_WORK_TREE; do …; set -- -e "$v" "$@"; done
set -- run --rm -i --init --user "$(id -u):$(id -g)" -e HOME=/tmp -e EVALS_LANE=container \
  -e EVALS_HOST_OS="$(uname -s)" -e EVALS_HOST_ARCH="$(uname -m)" -e EVALS_HOST_UID="$(id -u)" \
  -e EVALS_HOST_NCPU="$(getconf _NPROCESSORS_ONLN)" -e EVALS_HOST_MEM_BYTES="$("$RT" info --format '{{.MemTotal}}')" \
  -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0="$ROOT" \
  -v "$ROOT:$ROOT" -w "$wd" -v "$sock:/var/run/docker.sock" -e DOCKER_HOST=unix:///var/run/docker.sock "$@"
exec "$RT" "$@"
```
- **Supporting values**:
  - `common` comes from parsing `$ROOT/.git` (`gitdir:` line) and then `<gitdir>/commondir` in sh. It is empty for a plain clone.
  - `sock` is `${DOCKER_HOST#unix://}` when `DOCKER_HOST` is `unix://…`, else `/var/run/docker.sock`. A `tcp://` value exits 2 with a doctor line.
  - `wd` is `$(pwd -P)` when it is under `$ROOT`, else `$ROOT`. Hooks run at the worktree top, so a relative `GIT_INDEX_FILE` still resolves.
  - **Raw store**: the default `EVALS_RAW_DIR` (`<checkout>/var/raw`) is inside the checkout mount. When the setting names a path outside `$ROOT`, the shim runs `mkdir -p` on it and mounts it read-write at the same absolute path, as it does the git-common-dir. The forwarded value then needs no rewrite, and Phases 3 and 4 find the raw store at the path the setting names.
- **Pro-data mount**: the whole `EVALS_PRO_DATA` mount is read-only in this phase. The phase that first writes each of the two subtrees (C-SEED-8, design-doc L585) adds its read-write sub-mount. Phase 3 adds the `raw/` sub-mount for private bundles (its File 23). The private-items subtree's sub-mount belongs to the phase that first writes private items. The shim is the second reader of `EVALS_PRO_DATA` (phase-1.md D20); the one-reader test scans `src/evals/` only.

**File 2: `docker/control.Dockerfile`** (new)
- **new file**: `FROM ubuntu:24.04` (tag for now; NP2 moves image identity to the digest, Op 8 NP2/P14). It installs `python3` (3.12 from the distro, `$A/Dockerfile:33-41`), `git` and `ca-certificates` (for `urllib` to api.github.com), then cleans the apt lists, and sets `ENV PYTHONDONTWRITEBYTECODE=1`.
- The **container CLI only, no daemon**, is installed from Docker's static release tarball with `ARG DOCKER_CLI_VERSION`, `ARG DOCKER_CLI_SHA256_AMD64` and `ARG DOCKER_CLI_SHA256_ARM64`. The arch comes from `dpkg --print-architecture`, the tarball is checked with `sha256sum -c`, and only `docker/docker` is extracted to `/usr/local/bin/`. This follows the sha256-checked multi-arch download at `$A/Dockerfile:19-31`, and the implementer fills in the version/sha values.
- It is needed now because NP2's `runtime` builds L0/L1 from this container (design-doc L245-246). NP4 (M9) adds only `swebench==5.0.2` and the buildx plugin.
- No `USER` (the shim passes `--user`), no `ENTRYPOINT` (the shim passes the bootstrap), and no `COPY` of sources (the checkout is mounted, so a source edit needs no rebuild, G18).

**File 3: `src/evals/__init__.py`, `src/evals/__main__.py`** (new)
- `__init__.py`: a non-empty docstring + `__all__ = []`. An empty file would be the empty blob `e69de29…`, which the pin also holds (G8).
- `__main__.py`: `from evals.cli import main` / `raise SystemExit(main())`.

**File 4: `src/evals/settings.py`** (new, layer 0, imports stdlib only)
- **new file**: the one settings loader and the registry (M17).
```python
@dataclass(frozen=True)
class Setting:
    name: str          # TOML key, or the env name for env-only settings
    env: str           # EVALS_<NAME.upper()> for TOML keys (proposed reading); == name for env-only
    type: type         # int | float | str | Path
    default: object    # None = unset; Settings.get() raises SettingUnset(name) -> refusal, exit 2
    toml: bool         # allowed in evals.toml / evals.local.toml
    secret_file: bool  # value is a path to a secret file; env-only (a TOML value is refused)
    source: str        # AC / constraint id, e.g. "C-SEED-6"
REGISTRY: dict[str, Setting]
PRO_DATA_ENV = "EVALS_PRO_DATA"            # the only literal occurrence in src/evals/
def load(checkout: Path, environ: Mapping[str, str]) -> Settings   # env > <checkout>/evals.local.toml > <checkout>/evals.toml
def pro_data_dir(s: Settings) -> Path | None                       # the one reader of EVALS_PRO_DATA; no default (C-SEED-6)
def git_common_dir(checkout: Path) -> Path                         # `git rev-parse --git-common-dir`, made absolute
def privacy_key_path(s: Settings) -> Path   # EVALS_PRIVACY_KEY_FILE, else <git-common-dir>/evals/privacy.key
def fingerprint_path(s: Settings) -> Path   # <git-common-dir>/evals/pro-data.fp
```
- **Registry contents**:
  - Env-only settings: `EVALS_PRO_DATA`, `EVALS_RUNTIME` (`docker`), `EVALS_RAW_DIR` (`<checkout>/var/raw`), and the secret files `EVALS_CLAUDE_TOKEN_FILE`, `EVALS_PRIVACY_KEY_FILE`, `EVALS_DELIVERY_TOKEN_FILE` and `EVALS_GITHUB_READ_TOKEN_FILE`. The last one is new; proposed reading for B5/D19: a read-only GitHub credential that is read in the control container only. Its readers are `github.read_ruleset` (this phase) and Phase 9's refresh miner through `github.py`. It is never passed into a trial factory (design-doc L547).
  - Shim-provided facts: `EVALS_LANE`, `EVALS_HOST_OS`, `EVALS_HOST_ARCH`, `EVALS_HOST_NCPU`, `EVALS_HOST_MEM_BYTES`, `EVALS_HOST_UID`.
  - CI facts: `GITHUB_ACTIONS`, `GITHUB_EVENT_NAME`, `GITHUB_EVENT_PATH`.
  - TOML keys with a registry `default` (the same values are written to `evals.toml`, File 5): `repeats`=3, `speed_gain_min`=0.25, `lanes`=1, `formula_changes_per_agent`=1, `max_attempts_per_slot`=3.
  - TOML keys registered with `default=None`; the phase that first reads each sets its value (M17, design-doc L494): `busy_silence_s`, `infra_block_minutes`, `pair_gap_max_s`, `anchor_loss_max`, `c2_pass_threshold`, `suite_green_runs`, `cap_margin`, `cap_floor_s`, `suite_s_limit`, `hard_ceiling_factor`, `stall_s`, `limit_breaker`, `gap_bound_s`, `full_size_every`, `refresh_every`.
  - **Dropped** (M17): `baseline_rerun_every`, `EVALS_SANDBOX_OWNER`, `EVALS_SANDBOX_TOKEN_FILE`.
- **Refusals**: an unknown key in either TOML file, or an unparsable value, exits 2 with a refusal.
- **Pro-data rule**: `busy_silence_s` gets no tracked default derived from `pro-data/` (C-SEED-4; phase-1.md D3).
- Proposed reading (for human outline review): the privacy key and fingerprint default to `<git-common-dir>/evals/`. That directory is untracked by construction, shared by every worktree of a clone, and mounted at the same path by the shim. This fixes phase-1.md G4: per-checkout ignored files do not exist in af worktrees.

**File 5: `evals.toml`** (new)
- **new file**: the five valued keys above. A comment lists the registered-but-unset names and says the reading phase sets them. The comment never mentions `pro-data/` content.

**File 6: `src/evals/privacy.py`** (new, layer 1, imports `settings`)
- **new file**: the check behind `./evals check-private`.
```python
EMPTY_BLOB = "e69de29bb2d1d6434b8b29ae775ad8c2e48c5391"; EMPTY_TREE = "4b825dc642cb6eb9a060e54bf8d69288fbee4904"
FACTORY_CONFIGS = frozenset(f".agentfactory/{n}.json" for n in
                            ("dispatch", "factory", "messaging", "models", "startup", "telemetry"))   # D16 allow-list
@dataclass(frozen=True)
class Hit: where: str; line: int; marker: str            # never carries the matched text
def load_markers(path: Path) -> Markers                 # kinds: pattern|hmac|exempt; unknown kind/bad hex/dup id -> error
def digest(key: bytes, token: str) -> str               # hmac.new(key, token.encode(), hashlib.sha256).hexdigest()
def candidate_tokens(text: str) -> Iterator[str]        # r"[A-Za-z0-9][A-Za-z0-9._@+:-]{5,}" raw + lower, and every
                                                        # "/"-boundary prefix of each path-shaped token
def scan_text(where, text, markers, key, fp) -> list[Hit]          # patterns + keyed digests + fingerprint shingles
def scan_authors(commit, fields, markers, key) -> list[Hit]        # keyed digests ONLY on author/committer (G10)
def add_only_hits(repo, base, head) -> list[Hit]                   # per commit, results/ only (H20)
def staged_add_only_hits(repo) -> list[Hit]
def source_digest_hits(repo, pin_blobs: frozenset[str]) -> list[Hit]   # tracked blob ids vs pin blob ids
def build_fingerprint(pro_data: Path, key: bytes, tracked_text: Iterable[str]) -> set[str]
def resolve_ci_range(event_name: str, event: dict, repo) -> tuple[str, str]   # raises RangeUnresolved (fail closed)
def check(mode, settings) -> int                        # 0 clean | 1 hits | 2 cannot run
```
- **Git commands**:
  - Tracked tree: `git ls-files -z -s`, with contents read through `git cat-file --batch`.
  - Staged mode: the whole index, honouring `GIT_INDEX_FILE` (G2).
  - Messages and authors: `git log --format=%H%x00%an%x00%ae%x00%cn%x00%ce%x00%B%x00 <base>..<head>`.
  - **Add-only** (phase-1.md D11/G17; phase-3.md H20/H26 say this is Phase-1 privacy code):
    - staged: `git diff --cached --no-renames --diff-filter=MDT --name-only -z HEAD -- results/`, with `EMPTY_TREE` when there is no `HEAD`.
    - range: `git diff --no-renames --diff-filter=MDT --name-status <base>...<head> -- results/`, plus per commit `git log --format=%H -m --no-renames --diff-filter=MDT --name-status <base>..<head> -- results/`. The per-commit log catches modify-then-revert, and `-m` catches merges.
- **Pre-push**: read stdin lines `<local ref> <local sha> <remote ref> <remote sha>`. A zero local sha means skip. A zero remote sha means the base is `git merge-base <local sha> refs/remotes/<remote>/main`. An unresolvable base exits 2 (fail closed).
- **CI event** (`--ci`):
  - push: `before..sha`; when `before` is zeros or not an ancestor, `merge-base origin/main` (G11).
  - pull_request: `base.sha...head.sha`.
  - The PR body is read from the event JSON, never through shell interpolation.
- **Source digest**: exclude `EMPTY_BLOB` (G8) and the six `FACTORY_CONFIGS` (D16). The pin blob list `src/evals/data/pin-blobs.txt` is created by **NP2** with `agentfactory.pin` (A-31). Until then the sub-check prints `source-digest: pending (no src/evals/data/pin-blobs.txt)` and does not fail. Its unit tests use a fixture list.
- **Fingerprint**:
  - Text is lowercased, whitespace is collapsed, and the words are split into 8-word shingles. Each shingle is stored as `hmac(key, shingle)[:32]`.
  - `--build-fingerprint` subtracts shingles that already occur in the tracked tree at `HEAD` (for example LICENSE text) and writes `fingerprint_path()`.
  - When `pro_data_dir()` is set and the fingerprint is absent, the check exits 2 with `fix: ./evals check-private --build-fingerprint`.
- **Missing key**: proposed reading (for human outline review): fail closed. `check-private` exits 2 `refused: privacy key absent` locally and in CI, because a skipped keyed layer is invisible. `./evals hooks install` refuses until `privacy_key_path()` resolves. Fork PRs get no secret, so they are unmergeable until a maintainer pushes the branch to this repo (G12, A-22). State this in the README of the check output.
- **Exit codes**: proposed reading (for human outline review): `check-private` exits 0 when clean, 1 on hits, 2 when it cannot run, and 64 on a usage error. Exit 1 lets hooks and CI tell "leak found" from "check could not run". Hits print as `hit: <file|commit>:<line> marker=<id>` and never echo matched text.
- **Scope**: only `results/` is add-only (M4). `configs/`, `items/<kind>/events/` and `predictions/` are out of the rule for now (phase-3.md H20, final paragraph).

**File 7: `private-markers.txt`** (new): the one tracked marker file (C-SEED-5; integration.md L308)
```
# kind  id                    value
exempt  private-markers.txt                             # exempt from `pattern` entries only, never from hmac/fingerprint
pattern canary                EVALS-PRIVACY-CANARY-[0-9a-f]{16}
pattern anthropic-credential  sk-ant-[A-Za-z0-9_-]{20,}
pattern github-token          gh[pousr]_[A-Za-z0-9]{36,}
pattern private-key           -----BEGIN [A-Z ]*PRIVATE KEY-----
pattern identity-key-value    (?i)"(?:account|org(?:anization)?)_?(?:uuid|id)"\s*:\s*"[0-9a-f-]{8,}"
# hmac <id> <64 lowercase hex> lines are added by the operator from `./evals check-private --digest` (B3)
```
- The patterns match key-plus-value shapes only, never bare key names, bare UUIDs, emails or home-directory paths (G9, G10).
- The canary is a clear structural pattern, so the planted-marker test and AC L910 work with any key (G15).
- Production paths and ids appear only as `hmac` entries. Gap 28 L641-643: list specific literals, never a prefix that the tracked design docs' paths share.

**File 8: `src/evals/github.py`** (new, layer 1, imports `settings`; stdlib `urllib`, no `gh` in the control image)
```python
Fetch = Callable[[str, Mapping[str, str]], tuple[int, bytes]]     # injectable; unit tests stub it
@dataclass(frozen=True)
class RulesetState: status: str; detail: str   # ok|missing|no_required_check|bypass|bypass_hidden|inactive|unreadable
def repo_slug(checkout: Path) -> str           # parse `git remote get-url origin` (https or ssh form)
def read_ruleset(slug: str, token: str | None, expected: dict, fetch: Fetch = urllib_fetch) -> RulesetState
```
- **Requests**: `GET /repos/{slug}/rules/branches/main`. It must hold a `pull_request` rule and a `required_status_checks` rule whose `parameters.required_status_checks[].context` contains `check-private`. Then, for each `ruleset_id`, `GET /repos/{slug}/rulesets/{id}`, which must return `enforcement == "active"` and **`bypass_actors == []`** (G14/P10).
- A missing `bypass_actors` key means the token lacks write access, so the status is `bypass_hidden`. Any status other than `ok` fails closed.
- The token comes from `EVALS_GITHUB_READ_TOKEN_FILE` (B5).
- `expected` is loaded from `.github/ruleset-main.json`, so the check name has one source.

**File 9: `src/evals/doctor.py`** (new, layer 5, imports `settings`, `privacy`, `github` only, phase-1.md D10)
- `static_checks(settings, checkout, fetch) -> list[Check]`. `Check` has `name`, `ok`, `line`, `rule` and `fix`. Lines come in ux.md D3.1 order, without the sandbox row:
  - `runtime` (from `EVALS_LANE`: the shim owns the probe)
  - `subscription token`
  - `privacy key`
  - `seed data` (`seed data: not set (seed-tier tests and seed starting values are skipped).`)
  - `fingerprint` (only when seed data is set)
  - `hooks`
  - `github read token`
  - `ruleset`
- **Hooks check**, which replaces the "hooks-path preflight" of design-doc L493 (phase-1.md D13): `pre-commit`, `commit-msg` and `pre-push` exist under `<git-common-dir>/hooks/`, are executable, and are byte-identical to `.githooks/*`. It also reports a repo/global `core.hooksPath` that would bypass them, read with `GIT_CONFIG_COUNT/KEY_*/VALUE_*` and `GIT_CONFIG_PARAMETERS` stripped from the environment.
- `./evals doctor` prints one line per check and exits 0 when all are ok, else 2. `--deep` refuses with exit 2; the spikes arrive in NP2/NP3.

**File 10: `src/evals/cli.py`** (new, layer 7)
- **Parser**: `class Parser(argparse.ArgumentParser)` overrides `error()` to print the usage and `raise SystemExit(64)` (G6). `add_subparsers` inherits the class, and `prog="./evals"`.
- **Subcommands**: those of design-doc L514-525, plus `hooks install|status` (D18). No arguments means `run`.
- **`run` flags**: `--agent`/`--config`/`--item` (repeatable), `--max-spend USD` (float), `--max-wall DURATION` (`<n>s|m|h`), `--repeats N` (default 3), `--lanes N` (default 1), `--cycle`, `--no-improve`, `--dry-deliver`. `--max-spend` and `--max-wall` default to `None`; they are flags, not settings (AC-2.5 iv).
- **`run` in this phase**: it parses the flags (bad value: 64), then runs `doctor.static_checks`. It never reads stdin. A missing or differing hook is a failed `hooks` check, so a cycle never starts without the hooks (Risk Registry, design-doc L755).
  - It prints one three-line refusal per failed check and exits 2. For the ruleset that is:
    - `refused: branch ruleset on main is missing`
    - `rule:    C-SEED-5 (a cycle starts only while main requires check-private)`
    - `fix:     gh api -X POST repos/<owner>/<repo>/rulesets --input .github/ruleset-main.json`
  - If every check passes, it prints:
    - `refused: no cycle in this build`
    - `rule:    implementation plan phase 6`
    - `fix:     ./evals doctor`
    and exits 2.
  - Proposed reading (for human outline review): a preflight refusal prints no STOP line, because the enum has no preflight value; NP6 adds the STOP line (phase-1.md D17).
- **Stubs**: `plan`, `status`, `item`, `report`, `restore` and `perfeval` refuse with exit 2, and the `rule:` line names their owning new phase (Op 1 list above).
- **`check-private`** takes these mutually exclusive flags: (none: tracked tree + range `merge-base(origin/main)..HEAD`), `--staged`, `--message-file PATH`, `--pre-push REMOTE` (stdin), `--range BASE..HEAD`, `--body-file PATH`, `--ci`, `--digest` (literals on stdin, prints only `hmac <n> <hex>` lines), and `--build-fingerprint`.
- **`test`** takes `--tier {shim,unit,container,seed}` (repeatable; default all four, in that order) and `-k PATTERN` (repeatable).
- **Test runner** (the contract every later phase's ACs use):
```python
def run_tier(tier: str, patterns: list[str], s: Settings) -> tuple[int, int, int]:
    sys.path.insert(0, str(ROOT / "src")); sys.dont_write_bytecode = True     # inserts src itself (bootstrap note)
    loader = unittest.TestLoader(); loader.testNamePatterns = [f"*{p}*" for p in patterns] or None
    suite = loader.discover(str(ROOT / "tests" / tier), pattern="test_*.py", top_level_dir=str(ROOT))
    reason = missing_prerequisite(tier, s)    # shim: lane != host; container: lane != container or daemon unreachable;
    if reason:                                # seed: settings.pro_data_dir() is None (message via settings.PRO_DATA_ENV)
        n = suite.countTestCases(); print(f"{tier}: skipped {n} ({reason})"); return 0, 0, n
    r = unittest.TextTestRunner(stream=sys.stderr, verbosity=1).run(suite); sys.stderr.flush()
    skipped = len(r.skipped); failed = len(r.failures) + len(r.errors) + len(r.unexpectedSuccesses)
    return r.testsRun - skipped, failed, skipped
# after each tier, stdout:  tier=<t> ran=<n> failed=<n> skipped=<n>   (last line = last tier); exit 0 iff every failed == 0
```
- **Skip reasons** are exactly `no container runtime`, `EVALS_PRO_DATA is unset` and `host-only tier; run ./evals test --tier shim`.
- **Test environment**: before discovery the runner sets `TMPDIR=<checkout>/var/tmp/test-<pid>` and removes it afterwards, so the suite writes only inside the checkout. It also exports `PYTHONDONTWRITEBYTECODE=1` for child interpreters started without `-I`. A child started with `-I` ignores that variable, so tests start Python children as `python3 -B -I -S`.

**File 11: `.githooks/pre-commit`, `.githooks/commit-msg`, `.githooks/pre-push`** (new, mode 0755, `#!/bin/sh`)
- `pre-commit`: `top=$(git rev-parse --show-toplevel)`. If `$top/evals` is absent (an older branch), it prints a note to stderr and exits 0. Otherwise it runs `exec "$top/evals" check-private --staged`.
- `commit-msg`: makes `$1` absolute (`case $1 in /*) …; *) f=$(pwd -P)/$1`), then runs `exec "$top/evals" check-private --message-file "$f"`.
- `pre-push`: `exec "$top/evals" check-private --pre-push "$1"` (stdin is inherited; the shim keeps `-i`).
- **Install**: `./evals hooks install` copies all three to `$(git rev-parse --git-common-dir)/hooks/` with mode 0755. It never sets `core.hooksPath`, which the agent session's command-line value outranks (D12/D13).
  - The af delegating pre-commit `exec`s that path, so `pre-commit` covers agent commits too. `commit-msg` and `pre-push` there run for the operator's shell only.
  - The command refuses with exit 2 when a different file already sits at a target, or when the privacy key does not resolve.
  - `hooks status` prints `<hook>: installed|missing|differs`.

**File 12: `.github/workflows/ci.yml`** (new)
```yaml
name: ci
on:
  # no filter on push: agent work is pushed to af/* refs, never only to main (G21, A-25)
  push:
  pull_request:
    # `edited` re-scans a changed PR body (A-24)
    types: [opened, edited, synchronize, reopened]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
env:
  PYTHONDONTWRITEBYTECODE: "1"
jobs:
  # single non-matrix job: the context the ruleset requires (G13)
  check-private:
    name: check-private
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }          # range + merge-base need history (G11, A-23)
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - name: privacy key to a file
        env: { KEY: "${{ secrets.EVALS_PRIVACY_KEY }}" }
        run: umask 077; printf '%s' "$KEY" > "$RUNNER_TEMP/privacy.key"
      - name: check-private
        env: { EVALS_PRIVACY_KEY_FILE: "${{ runner.temp }}/privacy.key" }
        run: python3 -B -I -S -c 'import sys, runpy; sys.path.insert(0, "src"); runpy.run_module("evals", run_name="__main__", alter_sys=True)' check-private --ci
  tiers:
    name: tiers (${{ matrix.os }})
    strategy: { fail-fast: false, matrix: { os: [ubuntu-latest, macos-latest] } }
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }   # host lane on macOS (no docker there) and for the shim tier
      - run: ./evals test --tier shim
      - run: ./evals test --tier unit       # ubuntu: control image; macOS: host-python fallback lane
      - run: ./evals test --tier container --tier seed   # macOS: both print skipped counts; ubuntu: token-free container tests (A-33)
```
- There is no `schedule:` (AC-2.1 iii, `test_no_scheduler_installed`) and no `pull_request_target`. An empty secret makes `check-private` exit 2 (fail closed).

**File 13: `.github/ruleset-main.json`** (new)
- **new file**: the exact ruleset body.
```json
{"name": "main-privacy-wall", "target": "branch", "enforcement": "active", "bypass_actors": [],
 "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
 "rules": [{"type": "pull_request", "parameters": {"required_approving_review_count": 0, "dismiss_stale_reviews_on_push": false,
            "require_code_owner_review": false, "require_last_push_approval": false, "required_review_thread_resolution": false}},
           {"type": "required_status_checks", "parameters": {"strict_required_status_checks_policy": false,
            "required_status_checks": [{"context": "check-private"}]}}]}
```
- Zero approvals, because a one-person repo with no bypass could never merge otherwise (G14).
- `doctor` compares the read-back against this file. The `fix:` line of the `run` refusal posts it.

**File 14: `.gitignore`** (modify: existing tracked file, L1-40)
- **after L40**: append a blank line, then a comment, then these lines: `var/`, `evals.local.toml`, `__pycache__/`, `*.pyc`, `.jidoka-scratch/` and `.runtime`. The `.runtime` line has no trailing slash because the path is a symlink (G16). L37 `pro-data/` and L40 `IMPLREADME.md` stay unchanged (integration.md L314).

**File 15: `tests/`** (new; `tests/__init__.py` and `tests/<tier>/__init__.py` for discovery)
- `tests/unit/gitenv.py`: the hermetic env for every git subprocess (G5). It drops `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_*`, `GIT_CONFIG_VALUE_*`, `GIT_CONFIG_PARAMETERS`, `AF_COAUTHOR_*`, `GIT_INDEX_FILE`, `GIT_DIR` and `GIT_WORK_TREE`. It sets `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_NOSYSTEM=1`, explicit author and committer, and `EVALS_RUNTIME=evals-no-such-runtime`, so a shim called from a test never starts a container on a runtime host. `af_env(dir)` reproduces the af session for the af-path tests.
- `tests/shim/test_shim.py`: `test_no_runtime_prints_doctor_line_and_exits_2`, `test_daemon_unreachable_is_distinguished`, `test_host_python_lane_without_runtime`, `test_exec_argv_mounts_checkout_and_git_common_dir_at_same_path`, `test_secret_files_mounted_read_only_and_rewritten`, `test_pro_data_mounted_read_only_at_fixed_path`, `test_socket_from_docker_host_and_group_add`, `test_host_facts_passed`, `test_tty_flag_only_with_tty`, `test_image_rebuilt_only_when_inputs_change`, `test_raw_dir_outside_checkout_mounted_at_same_path`, `test_tripwire_af_never_invoked_on_host` (stub runtime; tripwire `af` first on `PATH`; the real-runtime variant is NP2's), `test_parses_under_dash_and_bash_posix` (always `sh -n`; dash and `bash --posix` as subTests when present, never a skip). These use a stub runtime directory on `PATH` that logs argv. They set `EVALS_RUNTIME` to the stub's name themselves. The guard value `evals-no-such-runtime` from `gitenv.py` would send the shim down the no-runtime path, so only the no-runtime tests use it.
- `tests/unit/test_cli.py`: `test_usage_errors_exit_64`, `test_cli_selectors_and_caps`, `test_no_cap_by_default`, `test_run_with_stdin_closed`, `test_unbuilt_subcommands_refuse_with_owner_phase`, `test_test_runner_summary_line`, `test_runner_has_no_site_packages` (asserts `sys.flags.no_site == 1`, `sys.flags.dont_write_bytecode == 1` and that pytest cannot be imported).
- `tests/unit/test_settings.py`: `test_registry_has_m17_names`, `test_dropped_settings_absent`, `test_settings_precedence_env_local_tracked`, `test_unknown_toml_key_refused`, `test_secret_file_settings_are_env_only`, `test_pro_data_read_in_one_function`, `test_no_default_pro_data_beside_checkout`.
- `tests/unit/test_privacy.py`: `test_check_private_fails_on_planted_marker`, `test_canary_pattern_refused`, `test_keyed_digest_matches_without_literal_in_marker_file`, `test_author_fields_keyed_only`, `test_fingerprint_catches_copied_line_from_standin`, `test_results_files_are_add_only`, `test_no_agentfactory_source_tracked`, `test_empty_file_is_not_flagged`, `test_factory_configs_allow_listed`, `test_missing_key_fails_closed`, `test_ci_event_range_resolution`, `test_ci_range_scan_fails_on_canary_commit`, `test_body_file_scanned`, `test_hits_never_echo_matched_text`, `test_baseline_tree_passes`, `test_digest_mode_prints_only_digests`.
  - `test_results_files_are_add_only` has subTests for M, D, rename, type change, modify-then-revert and merge.
  - `test_baseline_tree_passes` scans the real tracked tree with a random key.
- `tests/unit/test_hooks.py`: `test_precommit_refuses_planted_marker_under_af_hookspath`, `test_precommit_refuses_line_copied_from_pro_data_standin`, `test_commit_msg_refuses_marker`, `test_prepush_refuses_marker_in_range`, `test_hooks_install_targets_git_common_dir`, `test_hooks_install_refuses_foreign_hook`. These use temp repos under `TMPDIR`, with `evals`, `src/` and `private-markers.txt` copied in. Each sets `EVALS_PRIVACY_KEY_FILE` to a random key under `TMPDIR` and unsets `EVALS_PRO_DATA`. A refusal test asserts the `hit:` line in git's stderr, not only a failed commit or push, so the fail-closed exit 2 of a missing key cannot pass it.
- `tests/unit/test_doctor.py`: `test_run_refuses_without_ruleset` (asserts the exact three lines above and exit 2), `test_run_refuses_without_hooks` (no hook under `<git-common-dir>/hooks/`: a `refused:` line naming the hooks, then exit 2), `test_run_refuses_not_built_when_preflight_passes`, `test_doctor_lines_in_setup_order`, `test_hooks_check_ignores_session_hookspath`.
- `tests/unit/test_github.py`: `test_ruleset_readback_requires_empty_bypass_actors`, `test_ruleset_readback_requires_check_private_context`, `test_ruleset_readback_refuses_hidden_bypass_actors`, `test_ruleset_readback_requires_active_enforcement`, `test_repo_slug_from_origin`.
- `tests/unit/test_layout.py`: `test_module_layering` (an `ast` import scan against the layer table), `test_af_calls_only_in_runtime_exec` (zero allowed call sites until NP2 adds `runtime.exec`; Phase 2 moves this test to `tests/unit/test_runtime.py`, so one test carries the name at any time), `test_no_scheduler_installed`, `test_no_bytecode_tracked`, `test_ci_workflow_shape`.
- `tests/container/test_control_image.py` (runs inside the control container): `test_control_image_has_python312_git_and_container_cli`, `test_git_works_on_worktree_checkout` (G1/P8), `test_written_files_owned_by_host_uid` (P7), `test_socket_reachable_as_host_uid` (P6), `test_host_facts_present` (P9).
- `tests/seed/test_seed_fingerprint.py`: `test_fingerprint_builds_from_pro_data`. It asserts only counts, never content.
- **Fixtures** (`tests/fixtures/`, all synthetic, no generator reads a seed file):
  - `pro-data-standin/` holds invented text.
  - `af-githooks/pre-commit` is a freshly written stand-in of the af delegator. It is **not** a byte copy of `$A/internal/cmd/install_hooks/pre-commit`, which the source-digest check would flag.
  - `github/*.json` holds REST responses for each `RulesetState`.
  - `pin-blobs.sample.txt` is a fixture blob list.
- Canary tokens and keyed literals are built at runtime in test code (`"EVALS-PRIVACY-" + "CANARY-" + "0" * 16`), so no tracked file trips the tree scan (G15).

### Acceptance Criteria
```bash
# 1. Shim: POSIX sh, executable, no af invocation; shim tier green on the host lane; no runtime -> doctor line + exit 2 (L897, L908, AC-1.4, api.md L110-113)
{ head -1 evals; test -x evals && sh -n evals && echo syntax-ok; grep -v '^[[:space:]]*#' evals | awk '/(^|[;&|[:space:](])af([[:space:]]|$)/{n++} END{print n+0}'; } | paste -sd' ' -
# Expected: #!/bin/sh syntax-ok 0
./evals test --tier shim 2>&1 | tail -1 | grep -cE '^tier=shim ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
{ EVALS_RUNTIME=evals-no-such-runtime ./evals doctor 2>&1 || true; } | head -1
# Expected: runtime: not found. Install Docker, or set EVALS_RUNTIME.
rc=0; EVALS_RUNTIME=evals-no-such-runtime ./evals >/dev/null 2>&1 || rc=$?; echo "rc=$rc"
# Expected: rc=2
```
```bash
# 2. Unit tier green under python3 -I -S (stdlib only; host lane here, control image on a runtime host) (L908, AC-1.4)
./evals test --tier unit 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
./evals test --tier unit -k test_runner_has_no_site_packages -k test_module_layering -k test_af_calls_only_in_runtime_exec 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 3. Each skipped tier prints its count when its prerequisite is absent (L898, L908, C-SEED-7)
env -u EVALS_PRO_DATA EVALS_RUNTIME=evals-no-such-runtime ./evals test --tier container --tier seed 2>&1 | grep -cE '^(container: skipped [1-9][0-9]* \(no container runtime\)|seed: skipped [1-9][0-9]* \(EVALS_PRO_DATA is unset\)|tier=(container|seed) ran=0 failed=0 skipped=[1-9][0-9]*)$'
# Expected: 4
```
```bash
# 4. Usage errors exit 64; selectors and caps parse; no cap by default; run never reads stdin (AC-2.5, AC-2.1, G6)
r=""; for a in "--bogus" "run --repeats x" "run --max-spend" "run --lanes" "test --tier nope"; do python3 -B -I -S -c 'import sys, runpy; sys.path.insert(0, "src"); runpy.run_module("evals", run_name="__main__", alter_sys=True)' $a >/dev/null 2>&1 </dev/null && r="$r 0" || r="$r $?"; done; echo $r
# Expected: 64 64 64 64 64
./evals test --tier unit -k test_usage_errors_exit_64 -k test_cli_selectors_and_caps -k test_no_cap_by_default -k test_run_with_stdin_closed -k test_no_scheduler_installed 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 5. Settings registry carries the M17/L494 names and drops the sandbox/baseline names; EVALS_PRO_DATA read in one place (L494, M17, C-SEED-6)
python3 -B -I -S -c 'import sys; sys.path.insert(0, "src"); from evals import settings as s
need = {"c2_pass_threshold","suite_green_runs","cap_margin","cap_floor_s","suite_s_limit","limit_breaker","stall_s","gap_bound_s","busy_silence_s","anchor_loss_max","repeats","formula_changes_per_agent","full_size_every","refresh_every","infra_block_minutes","pair_gap_max_s","EVALS_PRO_DATA","EVALS_RUNTIME","EVALS_RAW_DIR","EVALS_CLAUDE_TOKEN_FILE","EVALS_PRIVACY_KEY_FILE","EVALS_DELIVERY_TOKEN_FILE","EVALS_GITHUB_READ_TOKEN_FILE"}
names = set(s.REGISTRY) | {x.env for x in s.REGISTRY.values()}
gone = {"baseline_rerun_every","EVALS_SANDBOX_OWNER","EVALS_SANDBOX_TOKEN_FILE"}
print(len(need - names), len(gone & names), s.REGISTRY["repeats"].default, s.REGISTRY["lanes"].default)'
# Expected: 0 0 3 1
grep -rlF --include='*.py' 'EVALS_PRO_DATA' src/evals
# Expected: src/evals/settings.py
```
```bash
# 6. Hooks refuse a planted marker and a line copied from the pro-data stand-in, including under af's core.hooksPath; commit-msg and pre-push refuse too; install targets <git-common-dir>/hooks (L909, L911, D12)
./evals test --tier unit -k test_precommit_refuses -k test_commit_msg_refuses_marker -k test_prepush_refuses_marker_in_range -k test_hooks_install 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
{ for h in pre-commit commit-msg pre-push; do head -1 .githooks/$h; done | sort -u; test -x .githooks/pre-commit && test -x .githooks/commit-msg && test -x .githooks/pre-push && echo exec; } | paste -sd' ' -
# Expected: #!/bin/sh exec
```
```bash
# 7. Add-only results/: modify, delete, rename, type change, modify-then-revert and merge edits all refused (L434, D11/G17, phase-3.md H20/H26)
./evals test --tier unit -k test_results_files_are_add_only 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
grep -qF -- '--no-renames' src/evals/privacy.py && grep -qF -- '--diff-filter=MDT' src/evals/privacy.py && grep -qF -- 'results/' src/evals/privacy.py && echo OK
# Expected: OK
```
```bash
# 8. The day-one tree passes check-private (factory configs allow-listed, empty blob excluded, prose key names and trailer emails not flagged); a planted marker fails; a missing key fails closed (L899, AC-1.5, D16, G8-G10)
mkdir -p var/tmp && head -c 32 /dev/urandom > var/tmp/ac-privacy.key && env -u EVALS_PRO_DATA EVALS_PRIVACY_KEY_FILE="$PWD/var/tmp/ac-privacy.key" ./evals check-private >/dev/null 2>&1; echo "rc=$?"
# Expected: rc=0
./evals test --tier unit -k test_baseline_tree_passes -k test_check_private_fails_on_planted_marker -k test_no_agentfactory_source_tracked -k test_empty_file_is_not_flagged -k test_factory_configs_allow_listed -k test_missing_key_fails_closed -k test_hits_never_echo_matched_text -k test_author_fields_keyed_only 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 9. run refuses without the ruleset (rule + fix printed, exit 2); doctor's read-back demands active enforcement, the check-private context and bypass_actors == [] (L910, C-SEED-5, D17, D19, G14)
./evals test --tier unit -k test_run_refuses_without_ruleset -k test_run_refuses_without_hooks -k test_run_refuses_not_built_when_preflight_passes -k test_ruleset_readback -k test_doctor_lines_in_setup_order -k test_hooks_check_ignores_session_hookspath 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
python3 -I -S -c 'import json; r = json.load(open(".github/ruleset-main.json")); print(r["enforcement"], r["bypass_actors"], [c["context"] for x in r["rules"] if x["type"] == "required_status_checks" for c in x["parameters"]["required_status_checks"]], [x["parameters"]["required_approving_review_count"] for x in r["rules"] if x["type"] == "pull_request"])'
# Expected: active [] ['check-private'] [0]
```
```bash
# 10. CI: every push (no branch filter) + pull_request incl. edited; single non-matrix check-private job; ubuntu + macOS tier lanes; full history; no scheduler; the CI range scan fails a pushed canary commit (L898, L910, G11, G13, G21, A-24)
W=.github/workflows/ci.yml; echo "$(awk '/^on:/{f=1;next} /^[^ #]/{f=0} f' $W | grep -c 'branches') $(grep -cE '^  check-private:$' $W) $(awk '/^  check-private:$/{f=1;next} /^  [A-Za-z]/{f=0} f' $W | grep -cE 'matrix|strategy') $(grep -c 'pull_request_target' $W) $(grep -cE '^ +types: \[opened, edited, synchronize, reopened\]$' $W) $(grep -c 'schedule:' $W)"
# Expected: 0 1 0 0 1 0
W=.github/workflows/ci.yml; grep -q 'fetch-depth: 0' $W && grep -q 'ubuntu-latest' $W && grep -q 'macos-latest' $W && grep -qF 'check-private --ci' $W && grep -qF 'secrets.EVALS_PRIVACY_KEY' $W && echo OK
# Expected: OK
./evals test --tier unit -k test_ci_event_range_resolution -k test_ci_range_scan_fails_on_canary_commit -k test_body_file_scanned -k test_ci_workflow_shape 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 11. .gitignore additions after L40 (var/, evals.local.toml, bytecode, scratch) with L37/L40 intact; results/ stays tracked; the phase ships only phase-1 modules, so no later code rides ahead of the hooks (L897, L911, G16)
git check-ignore var/raw/c1/t.tar.xz evals.local.toml src/evals/__pycache__/cli.cpython-312.pyc .jidoka-scratch/x | wc -l | tr -d ' '
# Expected: 4
rc=0; git check-ignore -q results/c1/trials/t.json || rc=$?; echo "rc=$rc"; sed -n '37p;40p' .gitignore | paste -sd' ' -
# Expected: rc=1
# Expected: pro-data/ IMPLREADME.md
LC_ALL=C ls src/evals/*.py | sed 's#.*/##' | paste -sd' ' -
# Expected: __init__.py __main__.py cli.py doctor.py github.py privacy.py settings.py
```
```bash
# 12. [container tier — needs B1] control image builds; python 3.12 + git + container CLI inside; git works on a worktree checkout; files owned by the host uid; socket reachable as that uid; host facts present (L897, P6-P9)
./evals test --tier container 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```

### Gotchas (from codebase investigation)

**Interpreter and test environment**
- **`-I` drops `PYTHONPATH`.** Verified in this worktree on 2026-11-29: with `PYTHONPATH` exported as `src`, `python3 -I -S -m <pkg>` still gives "No module named", because `-I` implies `-E`. The runpy bootstrap above works and propagates exit 64. Every phase must write direct calls as `python3 -B -I -S -c 'import sys; sys.path.insert(0, "src"); …'`.
- **`-I` also drops `PYTHONDONTWRITEBYTECODE` and `PYTHONHASHSEED`.** Verified here (GATE 0): with the first exported, `python3 -I -S` writes `src/evals/__pycache__/*.pyc`. GNU `grep -rlF` then lists the `.pyc` beside the `.py`, which is why AC 5 passes `--include='*.py'`. With the second, two `-I` children get different random hash seeds. Use `-B` for the first. A test that needs a fixed hash seed starts its child without `-I`/`-E` (Phase 2 `test_plan_deterministic_across_hash_seeds`).
- **ACs run under `set -euo pipefail`.** A command that is expected to exit non-zero (`./evals` refusing with 2, `git check-ignore -q` on a tracked path, a usage error giving 64) is written `rc=0; cmd || rc=$?` or `cmd && r=0 || r=$?`. A `grep -c` whose expected count is 0 is written as an `awk` count. Otherwise a correct tree aborts the block before it prints its Expected line (GATE 0 probe, AC 1, 4 and 11).
- **pytest is importable under plain `-I` in this factory** (system dist-packages), but not under `-I -S`. Tests use `unittest` only (phase-1.md G7).
- **argparse exits 2 on bad arguments**, which collides with "preflight failed". Only an `error()` override gives 64 (phase-1.md G6, verified on 3.12.3).
- **Test git calls inherit af's environment.** They inherit `GIT_CONFIG_COUNT/KEY_0/VALUE_0` (core.hooksPath to the af dir), `GIT_EDITOR=true` and `AF_COAUTHOR_*` (`$A/internal/session/session.go:709-721`). That silently bypasses the hook under test and can append trailers. `GIT_CONFIG_PARAMETERS` outranks them (`$A/internal/config/models.go:202-216`). Hence `tests/unit/gitenv.py` and one deliberate af-env test (phase-1.md G5).
- **No container runtime on this machine.** The factory is itself a Docker Desktop container with no socket (deployment.md b2, P3). Here only the shim tier (stub runtime), the unit tier (host lane) and greps can run, and AC 12 needs B1. On ubuntu CI the unit tier runs in the control image. Tests that call the shim must force `EVALS_RUNTIME=evals-no-such-runtime`, or they start containers from inside the control container (phase-1.md G3; deployment.md A-33).
- **macOS hosted runners have no Docker** (GitHub "About service containers", phase-1.md D15; deployment.md A-19/A-20). The macOS lane therefore exercises the host-python fallback, never the control image (P2). A stock Mac `python3` is 3.9 without `tomllib` (`$SK/SKILL.md:222`, phase-1.md G19). On such a Mac the shim tier reports itself skipped with its count, and the unit tier still runs in the control image.

**Hooks and git**
- **af reaches `<git-common-dir>/hooks/pre-commit` only.** The af-managed pre-commit delegates to it (`$A/internal/cmd/install_hooks/pre-commit` L12-18), so a hook there runs for agent commits. af renders no `pre-push`/`commit-msg` (`$A/internal/cmd/install.go:397`). A `core.hooksPath=.githooks` setting never wins in an agent session, because the command-line value outranks it, and a `core.hooksPath` preflight fails in every agent session (phase-1.md D12, D13; deployment.md P13, A-29).
- **Worktree checkouts carry an absolute `gitdir:` pointer.** It points outside the checkout, so mounting only the checkout breaks every git call in the control container. A uid mismatch triggers `safe.directory` (phase-1.md G1; deployment.md P7, P8).
- **Hooks see `GIT_INDEX_FILE` and a gitdir-relative message path.** git exports `GIT_INDEX_FILE` to pre-commit, and commit-msg receives a path inside the gitdir, hence the forwarded vars and the absolute message path (phase-1.md G2).
- **The af worktree has no per-checkout private files.** `evals.local.toml`, `var/`, a key file and `pro-data/` exist only where the operator made them. The factory root holds `pro-data/` while this worktree does not, and no `EVALS_*` variable reaches agent sessions (count 0). That is why the key and fingerprint default to `<git-common-dir>/evals/` (phase-1.md G4).
- **On a Mac every hooked commit needs Docker running** (A-30). If the daemon is down and host python is under 3.11, the hook fails closed and the commit is refused. That is intended, and stated.
- **Add-only must not use `--diff-filter=MD`.** It misses renames, because rename detection has been on by default since git 2.9, and it misses type changes. Endpoint diffs miss modify-then-revert, and `git log` hides merge diffs without `-m` (phase-1.md G17; phase-3.md H20). The rule is Phase-1 privacy code, not phase 3's (phase-3.md H26).

**Privacy check content**
- **Day-one source-digest false positives.** The tracked `.agentfactory/messaging.json` shares its blob id with the pin, and the pin holds 4 empty blobs (`e69de29…`). Without the allow-list and the empty-blob exclusion the check fails on HEAD (phase-1.md D16, G8).
- **The digest check is exact.** All 26 `$S/*.toml` are byte-identical to pin blobs and are caught, but a one-line-edited formula is not. That residual is stated (phase-1.md G22). The test fixture for af's delegating hook must not be a byte copy of the pin file for the same reason.
- **The tracked tree already contains shapes a naive pattern would flag.** Identity key names appear in prose in 5 files, 1 UUID-shaped token sits in a scratchpad path, 16 files carry home-directory paths, 31 files mention `pro-data`, and 30 commits carry 48 trailer emails. A further 6 commits have a non-noreply author address. Patterns must be key+value shapes, author fields get keyed digests only, and the `hmac` literals must not be prefixes of those tracked paths (phase-1.md G9, G10; six_sigma_gaps.md L641-643).
- **A planted marker becomes public.** A pushed commit stays reachable in a public repo after branch deletion, so the planted marker is the synthetic canary only, built at runtime in tests, never a real identifier (phase-1.md G15).

**CI and GitHub**
- **CI history and range.** `actions/checkout` defaults to depth 1, and the first push of a branch has an all-zero `before`. A force push's `before` may be unfetchable. Resolve to the merge-base with `origin/main`, and fail closed when unresolvable (phase-1.md G11; phase-3.md H20(c); deployment.md A-23).
- **Do not copy the agentfactory CI triggers.** Its `push: branches: [main]` (`$A/.github/workflows/test.yml:39-44`) would skip agent branches. The default `pull_request` types exclude `edited` (phase-1.md G21; deployment.md A-24, A-25).
- **Secrets on fork PRs.** Fork PRs get no secrets and the repo is public, so fail-closed makes them unmergeable until re-pushed in-repo. `actions/secrets` total_count is 0 today, so CI is red until B3 (phase-1.md G12; deployment.md P11, A-22).
- **Use a single non-matrix job.** A matrix job reports `name (os)` contexts. The ruleset's `required_status_checks[].context` and `doctor` must use the same literal `check-private` (phase-1.md G13; deployment.md A-26).
- **Admin bypass would make the ruleset advisory for agents.** The same owner's agentfactory ruleset grants admin `bypass_mode: always`, and agents push with the operator's admin credential. A copied ruleset would let every agent push skip the check. `bypass_actors` is returned only to a write-access identity, so the read-back needs B5, and a `bypass_hidden` result fails closed (phase-1.md G14, D19; deployment.md P10, A-27).
- **Bootstrap order (deployment.md A-28).** The required `check-private` context does not exist until this phase's `ci.yml` has reported on `main`, and the open design PR has no workflow. The sequence is: merge the design PR; the ruleset requires a PR only; merge NP1; apply `.github/ruleset-main.json` with the required check. NP2 starts only after `doctor` reads it back `ok` (Op 9 merge gate, design-doc L911).

**Superseded dimension-doc text**
- api.md L263/L274-276/L297-298, ux.md L12-13/L27/L155-157 and dependencies.md L18/L49/L81 still describe the GitHub sandbox. security.md L148 has unkeyed SHA-256, ux.md L147-148 has `doctor` installing a pre-push hook, and integration.md L313/L315 has three tiers. design-doc.md governs (L218-223), so do not implement any of these (phase-1.md D1, D4, D6, D7, D9).

**Residuals and shim facts**
- **Stated residuals** (design-doc L440-441; six_sigma_gaps.md L638-643): a push to a non-`main` branch is public before CI runs, and a paraphrase of `pro-data/` has no mechanical detector. On a Mac the shim's `-v /var/run/docker.sock` resolves inside the Docker Desktop VM. The rootless Docker, Podman and colima socket paths are honoured only through `DOCKER_HOST` (deployment.md A-2, P6, P16; unverified until B1).
- **`exec` passes the CLI's exit code through unmapped.** That includes 125-127 for the CLI's own failures, so the mapping to 2/3 is NP6's (deployment.md A-17). `--init` plus `-t` only with a TTY is this phase's half of the signal path (A-16).

---

## Phase 2: Pin, images, construction, records and the pure rules (design phases 2 + 3)

### Objective
Pin agentfactory and Claude Code, build the L0, L1 and minimal L3 images and a tamper-resistant trial factory proven by spikes S1, S2 and S5, and build the pure layer of records, journal, planner and decision rules, so that every later phase runs trials on a proven construction and writes immutable, resumable, correctly ordered records.

### Prerequisites
Phase 1 (settings loader, `cli` skeleton, `./evals test` tiers, `./evals doctor`, `./evals check-private`, hooks and CI must be on `main` first: design-doc L911).
Blockers gating container-tier ACs: B1 (a container runtime the factory can reach; AC 9-12), B2 (subscription token file; AC 11-12 only).

### Recommended Skill or Agent
`*implement` — the workstream is stdlib Python (`schema`, `store`, `plan`, `rules`, `items`, `configs`, `runtime`, `constructor`, spike code in `doctor`), two Dockerfiles, two small trial-side files and unit/container tests, all in one repository and one package, with a clear spec and no cloud resources (synthesis Op 7). The spikes run inside the same code (`./evals doctor --deep`), not as a separate workstream.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 2: Pin, images, construction and the first spikes | L913-928 | deliverables 1-3; source ACs AC-1.1, AC-1.2, AC-1.3, AC-10.1; four phase acceptance criteria (L925-928) |
| design-doc.md | Phase 3: Records, journal, planner and the pure rules | L930-944 | deliverables 1-3; source ACs AC-2.2, AC-2.3 (record side), AC-2.4, AC-4.3, AC-4.4, AC-6.1; three phase acceptance criteria (L942-944) |
| design-doc.md | Architecture Elevation Verdict | L158-207 | a new factory per attempt; S1 and S2 are the first build steps; fallback ladder A, B, C (L191-197) |
| design-doc.md | Proposed Design > Key Components (Host, Control container, Images, Trial factory, Managed settings, Trial remote) | L239-286 | L0-L3 contents; internal network + egress proxy; managed-settings keys (L266-276); local bare remote, scrubbed task, `gh` stand-in (L278-286) |
| design-doc.md | Key Components > Modules | L288-299 | layer table: who may import whom |
| design-doc.md | Key Components > Sequence of one trial | L301-310 | `constructor.start`, the assertion list (L304), the launch line (L305) |
| design-doc.md | Key Components > Trial status; How a trial's end is classified | L312-338 | `finished` allow-list, `invalid`/`void`/`interrupted`, `max_attempts_per_slot` |
| design-doc.md | Key Components > Decision rules | L398-419 | rule ids; fresh noise pair; exact McNemar + t sizing; worked example labelled infeasible; operating characteristics printed |
| design-doc.md | Key Components > Privacy wall | L428-441 | no file under `results/` may be modified or deleted; CI layer |
| design-doc.md | Component Dependency Graph > additions table | L471-508 | phase-2/3 rows L475-476, L479-480, L485, L495, L501; "imports no" statements L504-508 |
| design-doc.md | Interface | L510-547 | `./evals doctor [--deep]`, `check-private`, `test --tier`, `--repeats (3)`, `--lanes (1)`, secrets as files |
| design-doc.md | Data Model | L549-590 | record kinds and paths (L556-567); trial record blocks (L569-578); `var/journal/<cycle>.jsonl` (L585) |
| design-doc.md | AC Traceability rows AC-1.1, AC-1.2, AC-1.3, AC-2.2, AC-2.3, AC-2.4, AC-4.3, AC-4.4, AC-6.1, AC-10.1 | L95-97, L101-103, L116-117, L124, L150 | the fixed test names used below |
| design-doc.md | Constraints Respected: C-WE-D, C-WE-E | L45-46 | `instrument-v1` inputs; worked arithmetic kept as a regression test, labelled infeasible |
| design-doc.md | Open questions for the operator (Q3, Q6, Q7, Q10, Q12) | L713-732 | readings taken until answered (stage scoping, C2 threshold, verdict names, 3 attempts, local remote) |
| design-doc.md | Six-Sigma Caveats, closure table rows 1, 2, 3, 8, 12, 14, 22, 23 | L821-843 | egress probe; per-attempt factory; `config_id` = digest of the resolved map (L832); adjacency repeat (L834); bound, floor, pooling (L842); `rules.verdict_table` (L843) |
| integration.md | D6.1 The pin | L15-32 | pin file contents; registry from `install_formulas/` (26 files, no `tdd-implement`) |
| integration.md | D6.2 Construction and the spike | L33-92 | layer table (L37-42); placeholder repo in L1 (L44-49); spike table S1, S2, S5 (L77-83); S4/S6 rows superseded by design-doc C-1 |
| integration.md | D6.7 Posture and the per-threat controls that remain | L251-283 | per-threat controls; process posture A (session + watchdog, L280) |
| security.md | D5.1 The isolation boundary | L40-56 | assertions are checks, never cleaners (L49-52) |
| security.md | D5.3 The subscription credential | L95-109 | token in the container environment; billing keys absent or empty (L104-108) |
| security.md | D5.4 Hindsight and egress | L110-134 | three open channels; option D (model provider only) is what design-doc L691 adopts |
| security.md | D5.8 Images and supply chain | L196-205 | images built before any credential; never pushed; pinned by commit |
| api.md | D1.3 Internal seams | L118-183 | `plan`, `next_slots`, `decide` signatures (`bare_claude` is `no_formula` per design-doc L694) |
| api.md | D1.4 Trial-factory contract | L184-216 | allow-listed inputs (GitHub token/URL/issue rows superseded by design-doc L664) |
| api.md | D1.5 Configuration identity and naming | L217-251 | content-addressed configuration records; profile-key allow-list (L234-241) |
| scale.md | D4.2 Ordering | L37-78 | pass 1, rotated rounds, property statements (L56-58), stages (L60-65), first experiment (L67-72), amendments (L74-77) |
| scale.md | D4.3 Construction cost and the fallback ladder | L79-117 | rung order; cache keys (L100-108) |
| scale.md | D4.4 Sizes and statistics | L118-160 | rule ids and inputs (L126-134); verdict order (L149-155); spread (L157-159) |
| data.md | D2.1 The start state as data | L11-33 | `StartSpec` fields; `input_digest` = hash(item_id, start_tree, task_digest) |
| data.md | D2.3 Record kinds and the trial record | L53-132 | statuses (L79-94); trial record fields (`regrade` superseded by `grade`, design-doc L562) |
| six_sigma_gaps.md | Gap 1: Hindsight through the open network | L30-54 | egress closed, probe stored |
| six_sigma_gaps.md | Gap 2: State that survives between trials | L55-75 | construction, not cleaning |
| six_sigma_gaps.md | Gap 3: The throwaway remote can still touch a real repository | L76-100 | local remote, no GitHub credential |
| six_sigma_gaps.md | Gap 8: A stopped script leaves a running agent, and a crash leaves a half-written ledger | L213-236 | journal states, torn last line (L218-225) |
| six_sigma_gaps.md | Gap 12: The eval factory's configuration is not this repository's tracked configuration | L298-319 | own configuration records; switches read back |
| six_sigma_gaps.md | Gap 14: The breadth-first baseline is separated in time from what it is compared with | L342-358 | adjacency baseline repeat as a new repeat number |
| six_sigma_gaps.md | Gap 22: Items are selected on the same runs that measure the noise | L514-533 | fresh noise pair; upper bound, floor, pooling |
| six_sigma_gaps.md | Gap 23: The three verdicts do not cover the outcomes | L534-547 | five-dimension decision table with named non-verdicts |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `agentfactory.pin`, `docker/factory.Dockerfile`, `docker/trial/`, `docker/egress/` | — | absent (phase-2.md "Target files") |
| `src/evals/{runtime,constructor,schema,store,plan,rules,items,configs}.py`, `src/evals/data/{agent-registry,rules,verdict-table}.json` | — | absent (phase-2.md, phase-3.md "Target files"); `src/evals/{settings,cli,privacy,doctor}.py`, `evals.toml`, `docker/control.Dockerfile`, `tests/{shim,unit,container,seed,fixtures}/` come from Phase 1 |
| `results/`, `configs/`, `items/`, `predictions/`, `var/journal/`, `var/spikes/` | — | absent (phase-3.md "Target files") |
| `.gitignore` | L1-40 | Go template, `pro-data/` (L37), `IMPLREADME.md` (L40); no `var/`, `__pycache__/` (Phase 1 adds them: phase-1.md G16) |
| `.agentfactory/models.json` (tracked) | whole file | 17 profiles incl. `opus-5-5-high` and `opus-5-5-medium`; the harness must not read it (design-doc L602 T4); configuration records re-create the maps (api.md L243-246) |
| `$A/Dockerfile` | L1-61 | `FROM ubuntu:24.04` (L1); apt incl. `git curl sudo tmux jq` (L7-10); `gh` from apt (L12-17); Go (L19-31); `python3` 3.12 (L33-41); `COPY py/requirements.txt` needs the pinned repo as build context (L42-43); Node 22 (L45-52); user `dev` + `NOPASSWD:ALL` in `/etc/sudoers.d/dev` (L54-57); `~/af` (L59-61); no `USER`/`ENTRYPOINT`/`CMD` (phase-2.md "Current state") |
| `$A/quickstart.sh` | L88, L105-107, L533-559, L1221-1272, L1778-1803, L1993-2011, L3016-3060, L3503-3505, L3588 | `GH_VERSION` 2.103.2 (L88); `CLAUDE_CODE_VERSION="2.1.322"` + per-arch sha256 (L106 arm64 = `f220ca50ea4f3222043ff83cc224a1262e0196e9897acc0871efa94235b0c1fd`, L107 amd64); managed drop-in `{"env":{"DISABLE_AUTOUPDATER":"1"}}` (function L533-559, printf L547, call L3553); gh install/link/retire (L1221-1222, L1236, L1269-1272); first git repo under `~/af` or exit (L1778-1787); `af install --init` (L1802-1803); webui guard (L1993-2011) and OpenObserve guard (L3016-3025) in `~/.bash_profile`; telemetry credential generated (L3034-3060); `sudo` root layer (L3503-3505); `install_af` call at L3588 (not L3587) |
| `$A/Makefile` | L18-19 | `VERSION := git describe --tags --always --dirty`; `COMMIT := git rev-parse --short HEAD` (7 chars) |
| `$A/internal/cmd/root.go` | L16-19 | cobra `Version` field only; there is no `af version` verb; `af --version` prints `af version v0.5.0-1-g54e6f11` |
| `$S/` (= `$A/internal/cmd/install_formulas/`) | directory | 26 formula files: design, design-plan-impl, design-v3, design-v7, fable-implement, fable-increment, fable-review, fable-secure, factoryworker, gherkin-breakdown, github-issue, gpt-fable-review, gpt-rootcause-all, investigate, lineage, marketing-cycle, mergepatrol, minimalworker, multi-agent, rapid-implement, rapid-increment, rapid-soldesign, rapid-soldesign-plan, rootcause-all, ultra-review, web-design; no `tdd-implement` (phase-2.md "Shipped formulas") |
| `$S/fable-implement.formula.toml` | L114-150, L219, L1089, L1185, L1252, L1287-1292, L1314-1318 | input forms (`/pull/` → pr, `/issues/` → issue, file path L149, inline L150); `/pull/` anywhere in the bead → `gh pr view` (L219, L1185, L1252); issue-path extraction (L1287-1288); the only inline-path `gh` call is `gh pr create` (L1292); L1314-1318 only when `ISSUE_URL` is non-empty; `run-tests` `git checkout {{default_branch}}` (L1089) |
| `$A/internal/cmd/install.go` | L58-91, L980-998, L1042, L1058-1065, L1075-1081, L1096-1102, L1689-1699 | `--init` seeds from the clone (L58-64); `--agents` re-runs the whole bootstrap (L69-91, L980) and writes `.telemetry-gate`=on (L991-998); refuses in a worktree (L1042) and in an agent session (L1075-1081); needs the source tree (L1058-1065); copies formulas by mtime (L1096-1102); needs `python3` 3.12 on PATH (L1689-1699) |
| `$A/.agentfactory/{dispatch,startup,agents,models}.json` | whole files | `dispatch.json` `repos` names the upstream repository; `startup.json` fidelity/improvement/telemetry "on", `watchdog_agents` includes `fable-implement`; no `agents.json` entry sets `continuous_improvement`; `models.json` has no `opus-5-5-medium` (phase-2.md "Pin's starter configs") |
| `$A/internal/cmd/sling.go` | L100-115, L199, L212-221, L297-305, L799-807, L835-862, L1321-1329 | flags incl. `--model`, `--var`, `--input-digest`; digest must match `^[0-9a-f]{64}$`; same agent refused without `--reset`; `--var default_branch=` override (L799-800), sentinel `main` fallback (L804-807); `instance_start` only when telemetry is on, `SlingDigest` at L861 (key `sling_digest`) |
| `$A/internal/cmd/detect_default_branch.go` | L52-73 | method 1 `symbolic-ref refs/remotes/origin/HEAD` (L54), method 2 `ls-remote --symref origin HEAD` (L60), method 3 `gh repo view` (L67) |
| `$A/internal/config/models.go` | L265-281, L299-316, L341-445, L950-959 | `ANTHROPIC_API_KEY` never cleared (L265-266); redirect family (L271-281); every profile validated at load (L299-316, L341-445); empty registry makes `--model X` a raw model id (L956-959) |
| `$A/internal/session/session.go` | L503, L571, L605-679, L757 | panes are login shells (L503); profile keys emitted (L605-623); `KEY=''` for unset redirect keys (L636-648); telemetry env (L657-679); `claude --dangerously-skip-permissions` (L757) |
| `$A/internal/cmd/improvement.go`, `watchdog.go`, `harness_window.go`, `$A/internal/tmux/tmux.go` | improvement.go L93-119; watchdog.go L40, L48, L118-119, L712-760, L1044-1051; harness_window.go L43-132; tmux.go L743-771 | improvement hook AND-gated with `continuous_improvement`; `af watchdog` foreground verb, 30 s / 300 s defaults, telemetry backend relaunch per tick; window-gate probe `claude --version` / `claude -p ok` against a loopback stub; af answers only the Bypass Permissions dialog |
| `$A/internal/config/paths.go` | L21, L24, L72, L82 | `models.json` path; `telemetry/` (step records `telemetry/steps/<agent>.jsonl`); `memory/` vault |
| `$CC` (Claude Code 2.1.322) | byte offsets (phase-2.md #15, #16, #12; phase-4.md G14) | managed file `/etc/claude-code/managed-settings.json` (`@283828993`, `@283857439`) and merged `managed-settings.d/` (`@283828564`, `@283864684`); `CLAUDE_CODE_DISABLE_WEB_FETCH` (`@295323220`); `CLAUDE_CODE_DISABLE_FAST_MODE` (`@286440731`); `autoContinueAtUsageLimit` default on when absent (`@283703797`, `@300703165`); `disableClaudeAiConnectors` (`@283652133`); `switchModelsOnFlag` (phase-4.md G14); no `CLAUDE_CODE_DISABLE_WEB_SEARCH`; unparseable managed file refuses start only if not user-writable (`@283873105`); its own `gh pr view`, `gh auth token`, `gh api graphql` calls (`@291888482`, `@291866887`, `@291892421`, `@304299040`) |
| `/etc/claude-code/` on this factory | directory | only `managed-settings.d/agentfactory.json` (root:root 0644, `env.DISABLE_AUTOUPDATER`); no `managed-settings.json` (phase-2.md "Managed settings on this machine") |
| `$SK/scripts/perfeval.py` | L13-28, L1070 | pattern to follow, not copy: stdlib only, a `selftest()` against hand-computed values (phase-3.md "Already exists") |
| Python 3.12.3 stdlib | `statistics` | only `NormalDist` among distributions; no t, chi-squared or beta (phase-3.md H1) |

### Required Changes
This phase merges design phases 2 and 3. Op 9 found no hard boundary between them: they are parallel units in one repository and package, and merging removes the AC-10.1 coupling, where design phase 2 claims an admit refusal ("`configs.admit` refuses a profile carrying one", design-doc L150) that only the configs layer can give (phase-8.md #8). Scope moves that land here: M1 (the `config_id` scheme and a minimal `configs.admit`, moved from design phase 8), M2 (the reading of `invalid` for tool and `gh` calls), M3 (quality on the grade record), M4 (the report path outside `results/`), M5 (an L3 over a placeholder repository), M6 (more managed-settings keys, a bare remote with `origin/HEAD` set, and `--var default_branch`). Work this phase does NOT do, and who owns it: wiring `constructor` to `items`/`configs`/`store` and `constructor.destroy`: Phase 3 (design-doc L916, L948); the trial record's `observed` fill and `test_trial_record_carries_af_commit`: Phase 3 (needs S3); the root-owned monitor and the `gh`-call classifier: Phase 3 (M7, M2); item L2 and item L3: Phase 5 (M5); rendering the verdict table: Phase 6 (design-doc L488, phase-3.md D5); `cycle.reconcile`: Phase 6; full `admit` (one factor, cost tiers, date rule): Phase 7 (M1).

**File 1: `agentfactory.pin`** (new)
- **new file**: `key=value` lines, read by `settings.read_pin()` (File 17). Values come from phase-2.md "Pin commit" and `$A/quickstart.sh:105-107`:
```
url=<the public agentfactory repository URL: the origin of $A>
commit=54e6f114fd54ee3555d34593c11331fd14f6208d
af_version=af version v0.5.0-1-g54e6f11
claude_code_version=2.1.322
claude_code_sha256_arm64=f220ca50ea4f3222043ff83cc224a1262e0196e9897acc0871efa94235b0c1fd
claude_code_sha256_amd64=<CLAUDE_CODE_SHA256_AMD64 from $A/quickstart.sh:107>
```
- Validation in `read_pin`: `commit` is 40 lowercase hex; `af_version` matches `^af version v\d+\.\d+\.\d+(-\d+-g[0-9a-f]{7})?$` and its `g<7>` equals `commit[:7]`; each sha256 is 64 hex.

**File 2: `src/evals/data/agent-registry.json`** (new) and **`tests/fixtures/pin/install_formulas.txt`** (new)
- **new file**: `{"pin": "<commit>", "source": "internal/cmd/install_formulas/", "agents": [26 sorted names above]}`. The fixture holds the 26 `*.formula.toml` file names, as `git ls-tree --name-only <commit> internal/cmd/install_formulas/` prints them (names only, no content).
- `constructor.registry_from_listing(lines: list[str]) -> list[str]` strips `.formula.toml` and sorts. The L1 build writes the in-image listing (File 3), and S1 compares it with this file. `configs.admit` refuses an agent that is not listed (AC-1.1 (v)).
- **`src/evals/data/pin-blobs.txt`** (new; Phase 1 File 6 hands this list to this phase, A-31). It is the sorted, unique blob ids of `git ls-tree -r <commit>` in the pinned clone, one 40-hex id per line, with no header. That is 1389 ids (phase-1.md G8). The empty blob is one of them, and Phase 1's check excludes it. `doctor --deep` S1 regenerates the list from the clone and fails on any difference. Once the file exists, Phase 1's source-digest sub-check stops printing `pending` and compares.

**File 3: `docker/factory.Dockerfile`** (new) and **`docker/trial/placeholder-seed/README`** (new, one line)
- L0 is NOT a stage here. `runtime.build_l0()` runs `build -f <clone>/Dockerfile <clone>` with the pinned clone (`var/cache/agentfactory/<commit>/`, full clone with tags) as context, because `$A/Dockerfile:42` copies `py/requirements.txt` from its context (phase-2.md #2).
- Global `ARG L0_IMAGE`, `ARG L1_IMAGE` (image digests, never tags: phase-2.md G12).
- **stage `l1`** `FROM ${L0_IMAGE}`, as `dev` with `HOME` = dev's home:
  - full clone (tags kept, never shallow, never edited) at `~/projects/agentfactory`, checked out at `AF_COMMIT`;
  - a placeholder git repository under `~/af/placeholder`, then `./quickstart.sh` run from the clone (needs `sudo -n` and network; phase-2.md G11), then the placeholder removed;
  - the build fails unless `af --version` equals the pin's `af_version`, `claude --version` starts `2.1.322`, and the sha256 of the resolved `~/.local/bin/claude` equals the pin's value for `uname -m`;
  - as root: write `/opt/evals/install_formulas.txt` from `git ls-tree --name-only HEAD internal/cmd/install_formulas/`;
  - label `evals.l1.key` = digest of (commit, upstream `Dockerfile` blob, `quickstart.sh` blob) (scale.md L104).
- **stage `l3`** `FROM ${L1_IMAGE}`, a minimal L3 over a placeholder repository (M5). Phase 5 adds the item L2 and item L3 on the same recipe.
  - **Build context**: `constructor.l3_image(seed_dir, *, formula_toml=None) -> str` (File 8) assembles one staging directory, `var/cache/l3-context/<l3 key>/`. It holds `seed/` (here a copy of `docker/trial/placeholder-seed/`), an optional `formula.toml`, `trial/gh` and `trial/managed-settings.json`. From Phase 3 on it also holds `src/evals/monitor.py` (M7), which does not exist in this phase. The `COPY` sources below are relative to that directory.
  - It uses a single context and only classic-builder features: global `ARG` before `FROM`, `--target`, `--build-arg` and `--label`. There are no named build contexts and no `RUN --mount`, so no `buildx` is needed before Phase 4 (M9; File 10).
  - Steps, in this order (phase-2.md #9):
  1. As `dev`: copy the build context's `seed/` to `~/af/<repo>` and commit it as one commit, with a fixed author, committer and date (constants in `constructor`). It must be the first and only git repository under `~/af` (phase-2.md G10).
  2. `cd ~/af/<repo> && af install --init && af install --agents`.
  3. Rewrite `.agentfactory/dispatch.json` with `"repos": []`.
  4. Copy the formula under test into the store, as the last `dev` step (only when the build context has `formula.toml`; the shipped `fable-implement` needs nothing).
  5. As root: `rm -f /etc/sudoers.d/dev`; delete every real `gh` (`~dev/.local/bin/gh`, `/usr/local/bin/gh`, `/usr/bin/gh`); install context `trial/gh` (from `docker/trial/gh`) as `/usr/local/bin/gh` (root:root 0755); install context `trial/managed-settings.json` (from `docker/trial/managed-settings.json`) as `/etc/claude-code/managed-settings.json` (root:root 0644, directory root 0755).
  6. As root: `RUN python3 -I -c` parse `managed-settings.json` and every `managed-settings.d/*.json`, failing the build on any error (phase-2.md #16).
  7. Create `/var/log/evals/` (root 0755) holding `gh.jsonl` (owner `dev`, 0644).
  8. Label `evals.l3.key` = digest(L1 digest, `start_tree`, formula digest, posture inputs) (scale.md L106).
- Proposed reading (for human outline review): keep the quickstart `~/.bash_profile` webui and OpenObserve guards (daily-work posture; phase-2.md #8). S1's process inventory allows the `telemetry` tmux session and the webui process, and the guard lines go into `posture_digest`. Do not pre-seed `~/.claude.json` unless S2 finds an onboarding or trust screen (phase-2.md G3). If it does, the `l3` stage writes it and it becomes a posture input.

**File 4: `docker/trial/gh`** (new)
- **new file**: an executable Python stand-in (`#!/usr/bin/python3 -I`) with `def main(argv: list[str], log_path: str = "/var/log/evals/gh.jsonl") -> int`. It is imported by the tests through `importlib.machinery.SourceFileLoader`, and there is no environment override of the log path.
- Behaviour:
  - `--version` prints `gh version 2.103.2 (evals stand-in)` and returns 0, so a quickstart `check_gh` never replaces it (phase-2.md G5).
  - `pr create ...` appends a log line, prints `http://gh-stand-in.invalid/pull/1` and returns 0.
  - Every other subcommand (including `auth token`, `auth status`, `issue view`, `repo view`, `api`) appends a log line, prints `gh stand-in: refused` to stderr and returns 1.
- Log line: `{"at": <RFC3339Z>, "argv": [...], "sub": "<a> <b>", "ppid_comm": <comm of the parent>, "rc": 0|1}`. Attribution to the agent comes from transcript Bash `tool_use` records in Phase 3 (M2; phase-4.md G1). The log is agent-writable, and Phase 3's root-owned monitor mirrors it (phase-2.md G6, M7).

**File 5: `docker/trial/managed-settings.json`** (new)
```json
{"permissions": {"deny": ["WebSearch", "WebFetch", "mcp__*"]},
 "env": {"CLAUDE_CODE_DISABLE_WEB_FETCH": "1", "CLAUDE_CODE_DISABLE_FAST_MODE": "1"},
 "autoContinueAtUsageLimit": false,
 "switchModelsOnFlag": false,
 "disableClaudeAiConnectors": true}
```
- Never set `allowManagedHooksOnly`, `disableAllHooks`, `disableBypassPermissionsMode` or `allowManagedPermissionRulesOnly`. They switch off af's hooks, break `--dangerously-skip-permissions`, or drop af's own deny rule (phase-2.md G1).

**File 6: `docker/egress/Dockerfile`, `docker/egress/proxy.py`, `docker/egress/allowed-hosts.txt`** (new)
- `Dockerfile`: `FROM ${L0_IMAGE}` (it has `python3`), copies `proxy.py` and the host list, `USER nobody`, `CMD ["python3","-I","/opt/egress/proxy.py","--listen","0.0.0.0:3128","--allow","/opt/egress/allowed-hosts.txt","--mode","enforce"]`.
- `proxy.py` (stdlib `socketserver`/`select`):
  - HTTP `CONNECT` tunnels only, to an exact host match on the list; plain HTTP and any other host get `403`.
  - `--mode record` allows any host except the probe deny set (github.com, pypi.org, duckduckgo.com) and logs everything.
  - One log line per connection to stdout: `{"at", "host", "port", "decision": "allow"|"deny", "up_bytes", "down_bytes"}`. That log is the per-trial proxy log member for Phase 3's `collect`.
- `allowed-hosts.txt`: line 1 `# pin=<commit>`, then one host per line. The initial content is `api.anthropic.com`. It is frozen to the host set S5 records from a clean session with the fidelity gate on (phase-2.md G19), and committed in this phase's PR.
- One proxy container per trial attempt, on two networks: the attempt's internal network (`internal=true`) and the default bridge. The trial container is on the internal network only.

**File 7: `src/evals/runtime.py`** (new, layer 1; the only module that runs the container CLI)
```python
def build(context: Path, dockerfile: Path, *, target: str | None, build_args: dict[str, str], labels: dict[str, str]) -> str  # image id "sha256:..."
def build_l0(clone: Path) -> str
def image_by_label(key: str, value: str) -> str | None
def network_create(name: str, *, internal: bool) -> None; def network_rm(name: str) -> None
def run(image: str, *, name: str, network: str, env_from_parent: list[str], env: dict[str, str], cmd: list[str], init: bool = True,
        managed_settings_ro: Path | None = None) -> str
    # detached; argv never holds a secret value (token passed as `-e NAME` with the value only in the child's env);
    # refuses -v/--mount/--privileged/--cap-add/the runtime socket in any caller-supplied argument. The one mount it
    # adds itself: with managed_settings_ro, exactly `-v <that path>:/etc/claude-code/managed-settings.json:ro`
def exec(container: str, argv: list[str], *, user: str = "dev", workdir: str | None = None, env_from_parent: list[str] = (), stdin: bytes | None = None, timeout: float = 600) -> Completed
def cp_out(container: str, path: str) -> bytes; def cp_in(container: str, path: str, tar: bytes) -> None
def rm(container: str) -> None
```
- Every call is `subprocess.run([CLI, ...], shell=False)`. A non-zero CLI exit raises `RuntimeFault(cmd, rc)`, with exit codes 125-127 kept distinct for Phase 6's exit mapping (deployment.md A-17).
- `managed_settings_ro` exists for one case: the design's fallback when removing `sudo` breaks `af` or the formula, which is to keep `sudo` and make the settings file immutable from the host side (design-doc L274-276; Risk Registry L740). Phase 3's S3 decides whether that fallback is used, and Phase 3's `constructor.start` passes the argument only then. A cycle path never passes it otherwise. The path is `<checkout>/docker/trial/managed-settings.json`. The shim mounts the checkout at the same absolute path, so the daemon resolves the bind source.
- `CLI = "docker"` is a module constant. It is the only container CLI the control image has, and it talks to the forwarded `DOCKER_HOST` socket. `EVALS_RUNTIME` names the host-side CLI for Phase 1's shim only, so `runtime` never reads it. The shim does forward `EVALS_*` names, so a host value such as `podman` would otherwise name a CLI the control image lacks. `test_runtime_argv_with_fake_cli` points `CLI` at `tests/fixtures/fakecli/docker`.

**File 8: `src/evals/constructor.py`** (new, layer 3; takes item and configuration inputs as plain arguments, and Phase 3 wires it to `items`/`configs`/`store`, design-doc L916)
- `StartSpec` (schema type, File 11). Fields: `construction` (A|B|C), `image_digest`, `af_commit`, `claude_code_version`, `env_digest` (null until Phase 5), `start_tree`, `repo_seed_commit`, `formula_digest`, `posture_digest`, `profile` (the written map), `task_digest`, `default_branch`, `egress_policy_id`, `proxy_hosts_digest`, `credentials: {"CLAUDE_CODE_OAUTH_TOKEN": "present"}` (data.md L22-28). It never holds a GitHub token, a GitHub URL or an issue link (phase-3.md D11). `start_digest = schema.digest(spec)`.
- `input_digest(item_id, start_tree, task_digest) -> str`: 64 hex (data.md L30-32), passed as `--input-digest`.
- `scrub_task(text: str) -> str` removes the patterns below, then raises `ScrubError` if `/pull/`, `/issues/`, `github.com` (any case), `#\d` or `__\S*-\d` remain. It also raises if the first line is a single path-like token, because the formula reads it as a problem file path (`$S/fable-implement.formula.toml:149`):
```python
SCRUB = [r"(?:https?://)?(?:www\.)?github\.com/\S*", r"\S*/(?:pull|issues)/\S*", r"(?<![\w&])#\d+\b",
         r"\bGH-\d+\b", r"\b[\w.-]+__[\w.-]+-\d+\b"]   # instance ids such as owner__repo-12907
```
- `bare_remote_steps(repo: str, branch: str, home: str) -> list[list[str]]` (run as `dev` through `runtime.exec`, M6). `home` is dev's home, read once from inside the container (`runtime.exec(c, ["printenv", "HOME"])`). The argv runs without a shell, so a `~` would never expand, and every path is absolute under `<home>`. The unit test passes its temp dir as `home`. In order:
  1. `git clone --bare <home>/af/<repo> <home>/remotes/<repo>.git` (off the `noexec` `/tmp`: phase-2.md G22);
  2. `git -C <home>/remotes/<repo>.git symbolic-ref HEAD refs/heads/<b>`;
  3. `git -C <home>/af/<repo> remote add origin <home>/remotes/<repo>.git`;
  4. `git -C <home>/af/<repo> fetch origin`;
  5. `git -C <home>/af/<repo> remote set-head origin <b>`;
  6. `git -C <home>/af/<repo> branch -u origin/<b>`.
- `write_profile(agent, name, env_map) -> bytes`: a populated, valid `models.json`, `{"default": name, "models": {name: {**env_map, "CLAUDE_CODE_DISABLE_FAST_MODE": "1"}}, "agents": {agent: name}}`. The name is `evals-<config_id>`, written with `cp_in` (phase-2.md G14).
- `launch_line(agent, profile, input_digest, branch, task) -> list[str]` returns `["af","sling","--agent",agent,"--model",profile,"--input-digest",input_digest,"--var",f"default_branch={branch}",task]`. It asserts no `--accept-window` and no `--reset` (design-doc L305, M6).
- `assert_before_launch(container) -> StartReport`. It reads state from inside the container and raises `LaunchRefused(reason)` on the first failure. It never repairs anything (security.md L49-52). Checks:
  - `af root` prints the factory root;
  - `af telemetry status` line 1 is `telemetry: on`;
  - no file under `.agentfactory/memory` and none under `.agentfactory/telemetry/steps`;
  - `.agentfactory/.improvement-hook` absent or not `on`, and no `agents.json` entry has `continuous_improvement: true` (both halves: phase-2.md #10);
  - no tmux session named `af-manager`, `af-supervisor` or `af-dispatch`;
  - `dispatch.json` repos `[]`;
  - `sudo -n true` fails;
  - the managed files parse, and are root-owned and not dev-writable;
  - `command -v -a gh` is exactly `/usr/local/bin/gh`;
  - `git rev-list --all` in the root and in the bare remote lists only ancestors of the start commit;
  - the container env has `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, `GH_TOKEN` and `GITHUB_TOKEN` absent or empty (reason `billing-key-present` / `github-credential-present`);
  - the profile holds no key outside the allow-list (via `configs.admit`).
- `egress_probe(container) -> dict` runs `curl -sS -o /dev/null -m 10 -w '%{http_code}'` against `https://github.com`, `https://pypi.org/simple/` and `https://duckduckgo.com`, once through the proxy env and once with `--noproxy '*'`. A non-zero curl exit or a `403` gives `refused`. It returns `{"github": ..., "package_index": ..., "search": ...}`, and any `reachable` value refuses the launch. The result is carried on `StartReport.egress_probe`, which Phase 3 copies into the trial record's `conditions.egress_probe`.
- `assert_session_env(container) -> None`, run after launch: as root, it reads `/proc/<pid>/environ` of the `claude --dangerously-skip-permissions` process. It requires `CLAUDE_CODE_DISABLE_FAST_MODE=1`, and `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` and `ANTHROPIC_BASE_URL` absent or empty (af emits `KEY=''`: phase-2.md G15). It requires no `apiKeyHelper` in any settings file and no `GH_TOKEN`/`GITHUB_TOKEN`. On failure it raises `LaunchRefused` and removes the container.
- `l3_image(seed_dir: Path, *, formula_toml: Path | None = None) -> str` assembles the File 3 build context and builds target `l3`. It returns the image digest, reused through `runtime.image_by_label("evals.l3.key", key)` when present. S1 calls it with `docker/trial/placeholder-seed/`. Phase 3 wraps it as `image(item, config)`, and Phase 5 changes that wrapper.
- `start(spec, *, image, token_file, lane) -> Trial` builds the factory and stops before any `af` session exists:
  1. Create the attempt network and the proxy.
  2. `runtime.run` the trial container `--init`, `sleep infinity`, env `HTTPS_PROXY`/`HTTP_PROXY=http://<proxy>:3128`, `NO_PROXY=localhost,127.0.0.1,::1` (window-gate stub: phase-2.md G16), with `CLAUDE_CODE_OAUTH_TOKEN` read from `EVALS_CLAUDE_TOKEN_FILE` into the child env.
  3. Set up the bare remote, write the profile, run `assert_before_launch` and the egress probe. The `StartReport` is carried on the returned `Trial`.
- `launch(trial, *, agent, profile, input_digest, branch, task) -> None` starts the agent:
  4. Start `tmux new-session -d -s af-watchdog 'af watchdog'` with `AF_ROOT` (posture A, integration.md L280; launch line in `posture_digest`, phase-2.md G18).
  5. Run `launch_line` through `runtime.exec`, then `assert_session_env`.
  - S2 and S5 call `start` then `launch`. Phase 3's runner starts its root-owned monitor between the two calls, so `start` and `launch` stay separate functions.
- `posture_digest(container) -> str` is the digest of what is read back from inside: `startup.json`, `factory.json`, `dispatch.json`, `.telemetry-gate`, `.improvement-hook`, `.tokenomics`, `.fidelity-gate`, `.quality-gate` (phase-2.md G23), both managed-settings files, the stand-in digest, the proxy host-list digest, `sudo` state, `~/.bash_profile` guard lines, `~/.claude.json` if pre-seeded, and the watchdog launch line. Proposed reading (for human outline review) of the posture list (phase-2.md #14 on data.md L25-26).
- **Frame-lift invariant** (design-doc L158-207, elevation verdict "Frame-lift required"): nothing a trial can write is readable by another trial, earlier, later or concurrent. It is met by construction, never by cleaning. Every trial attempt gets a new factory from an immutable image and its own local bare remote. No code path reuses, resets or scrubs a factory between trials. The one exception is rung C's restore-from-snapshot, which is recorded on the trial. Phase 3's `test_isolation_canaries` (six channels) enforces the invariant, and Phase 3's `test_comparable_voids_across_construction_rungs` enforces "never compared across rungs".
- Fallback ladder: `RUNGS = ("A", "B", "C")` and `select_rung(s1: dict, s2: dict) -> str | None`.
  - Rung B: create from L1 with no token, on the build network; run File 3's `l3` steps 1-8 through `runtime.exec`; disconnect it from the build network and attach the internal one; pass the token on the exec that starts dev's tmux server (`env_from_parent`, phase-2.md G4). S2 is then re-run on rung B.
  - Rung C: one container per lane, with dev's home and the factory root restored from a `cp_out` snapshot (`var/cache/snapshots/<l3 key>.tar`) through `cp_in` before each trial, recorded as `construction=C`.
  - `None` means no cycle runs (design-doc L197).
  - Trials built on different rungs are never compared (design-doc L197). `StartSpec.construction` is copied onto the trial record (Phase 3 File 12, `conditions.construction`), and Phase 3's hold-constant list makes `comparable` void any comparison that mixes rungs.

**File 9: `src/evals/doctor.py`** (modify — created by Phase 1)
- **`--deep`**: `run_spikes()` writes `var/spikes/<commit>/{S1,S2,S5,managed-keys}.json`. These are schema kind `spike`: `{v, kind, id, pin, claude_code_version, host_arch, result: pass|fail, rung, checks: [{name, ok}], started_at, ended_at}`.
  - `id` is an enum of spike ids (`S1`, `S2`, `S5`, `managed-keys`; each later phase adds the ids of its spikes). `result` is `pass|fail` and is the field every later spike reader uses.
  - Every spike record is written through **the spike-record writer** `store.write_spike(root, pin, spike_id, record) -> Path` (File 12), never through `write_record`. A `--deep` run replaces a spike record atomically, since `var/` is outside the add-only rule. Phase 6's `run` makes them only when absent (design-doc L609).
  - **S1**: build L0, L1 and the placeholder L3, then start a container. Pass = `assert_before_launch` passes, `/opt/evals/install_formulas.txt` maps to `agent-registry.json`, and the blob list regenerated from the pinned clone equals `src/evals/data/pin-blobs.txt`. On a fail, try rung B, then C, and record the rung. If the L0 build fails because the upstream `Dockerfile` needs BuildKit (for example an automatic `TARGETARCH`), S1 records `fail` with check `l0-needs-buildkit`, and the `buildx` install moves from Phase 4 forward into this phase (File 10).
  - **S2**: write a profile and launch a short scrubbed task. Pass = within 180 s an `assistant` record with `message.usage` exists under `~/.claude/projects/*/*.jsonl`, and `tmux capture-pane` of the agent session (socket `/tmp/tmux-1001/default`, uid 1001: phase-2.md G21) matches none of `log in|theme|trust this folder`. af itself answers `Bypass Permissions` (`tmux.go:743-771`).
  - **S5**: run S2 behind the proxy, first in `record` mode, storing `hosts`, then in `enforce` mode. Pass = the first request is made, `hosts` ⊆ `allowed-hosts.txt`, and the egress probe gives three `refused`. The full S3-under-proxy repeat that integration.md L83 asks for happens in Phase 3, because every trial there runs behind the proxy.
  - **managed-keys**: for each key of File 5, `grep -a -c -F <key>` on the resolved `claude` binary inside L1 is non-zero. In the trial factory, a `claude -p --output-format stream-json --verbose` session's `init` record lists no `WebSearch`, no `WebFetch` and no `mcp__` tool, although the item repo's `.mcp.json` registers `tests/fixtures/mcp/probe_server.py` as `evals_probe`.

**File 10: `docker/control.Dockerfile`** (unchanged in this phase — created by Phase 1)
- `runtime` is the first caller of the container CLI from inside the control container (design-doc L245; deployment.md A-35). Phase 1 File 2 already installs that CLI (static tarball, sha256-checked). M9 gives the `buildx` plugin and the `swebench==5.0.2` wheel to Phase 4. This phase's builds use only classic-builder features (File 3), so it does not edit the control image.
- The one trigger that changes this is S1's `l0-needs-buildkit` check (File 9). If it fires, the buildx lines of Phase 4's File 6 land here instead, and Phase 4 only verifies them.

**File 11: `src/evals/schema.py`** (new, layer 0; imports nothing from `evals`)
- `SCHEMA_VERSION = 1`. `KINDS = ("manifest","amendment","run","trial","grade","decision","verdict","agreement","configuration","item","split","event","prediction","start_spec","start_report","bundle_manifest","journal","spike")`. `grade` is its own kind (design-doc L562 governs data.md's `regrade`, phase-3.md D1).
- `validate(record) -> list[Violation]` enforces no free text (data.md L49-51; design-doc L428). The schema types every string field as one of four kinds, and checks each value only against its field's kind (data.md L49-50: "an enum, a digest, an id matching a fixed pattern, or a timestamp"):
  - **enum**: a member of the field's closed list. Enum values may contain `:` (Phase 3's `infra:usage_limit` and `held-constant:<field>`, Phase 9's `dropped:<reason>` and `skipped:<reason>`). A parametrised value is expanded into one list member per parameter, so the list stays closed. The id pattern is never applied to an enum field.
  - **digest**: `^[0-9a-f]{64}$`, or a 16-hex id `^[0-9a-f]{16}$`.
  - **id**: `^[a-z0-9][a-z0-9._-]{0,127}$` (lowercase: phase-3.md H22). This pattern applies to id-typed fields only. It has no `:`, so an id can never be mistaken for an enum value.
  - **timestamp**: `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d{1,6})?Z$`.

  A string field with no declared kind, or a value outside its kind, is a violation. Every float must be finite.
  - The four kinds are the whole rule for tracked kinds (`manifest`, `amendment`, `run`, `trial`, `grade`, `decision`, `verdict`, `agreement`, `configuration`, `item`, `split`, `event`, `prediction`). data.md L48-50 states the rule for tracked records.
  - Local kinds (`start_spec`, `start_report`, `bundle_manifest`, `journal`, `spike`) live under `var/` or inside a bundle. Their fields may also use a fifth kind, **relpath**: `^[A-Za-z0-9._@+-][A-Za-z0-9._/@+-]{0,4095}$` with no `..` segment. Phase 3's bundle `members[].path` is one.
- `canonical_json(obj) -> bytes`: `sort_keys=True, separators=(",",":"), ensure_ascii=False, allow_nan=False`, UTF-8. `digest(obj) -> str`: sha256 hex. `upcast(record) -> dict` (phase-3.md H18).
- Status enum: `finished|invalid|void|interrupted`, and slot state adds `unresolved`.
  - Proposed reading (for human outline review), M2: a web-tool, `mcp__` or non-`pr create` `gh` call, and a forbidden-reference hit, are `invalid`, with reasons `web-tool`, `mcp-tool`, `gh-call`, `forbidden-ref` (design-doc L316-317 over L111/L270/L498; phase-3.md D7). `void` is kept for "what ran differs from what was requested".
  - Other invalid reasons: `refused-configuration`, `incomplete-bundle`, `format-unknown`, `transcript-mirror-mismatch`, `speed-unverified`, `infra:usage_limit`, `infra:auth`, `infra:api_error`, `infra:stall`, `infra:respawn`, `infra:container_loss`, `infra:gap`, `infra:escalation`, `unclassified-end`.
  - Void reasons: `model-mismatch`, `effort-mismatch`, `formula-digest-changed`, `held-constant:<field>` (one enum value per field of Phase 3's `hold-constant.json`).
  - The `interrupted` status carries the reason `interrupted`.
  - This is the closed list Phase 3 File 12 restates and its classifier emits. `reasons` is an enum field, so its `:` values pass `validate` as enum members (the id pattern is not applied to them). Any new value needs a version bump.
- Configuration kind: `changed_factor` is an enum, `effort|model|subagent_model|formula_version|no_formula`, or `null` for a baseline (AC-4.1 (ii): the four factors plus the named fifth kind, design-doc L114). `effort` names the thinking-level factor. It is the value Phase 5's cheapest record writes before Phase 7 exists, and the value Phases 6-8 use. Phase 7 reads this enum, and its `admit` checks it.
- Trial record blocks per design-doc L569-578. The `observed` field is `input_digest`, read from af's `instance_start` key `sling_digest` (design-doc L571-572; phase-3.md D12). Phase 3 File 12 fixes the `observed` field list, and the block stays versioned until S3. No `quality` block on the trial.
  - Proposed reading (for human outline review), M3: `quality` (`c1`, `f2p_share`, `c2`, `c3`, `over_cap`) lives on the `grade` record, and the report reads the latest successful grade (phase-3.md D2). AC-5.1's design-fixed test `test_trial_record_quality_block` (design-doc L119) keeps its name. It is Phase 4's test in `tests/unit/test_graders.py`, because it needs `graders`, and under M3 it asserts the block on the grade record. This phase defines the grade kind's `quality` fields and adds no second test of that block.
- Types (frozen dataclasses): `TrialSlot(cycle, stage, item_id, config_id, repeat, round, kind)` with `key()`, `CycleManifest`, `Records` (records plus `journal: dict[slot_key, state]`), `StartSpec`, `StartReport`, `BundleManifest`, `Item`, `Config`.
  - `CycleManifest` (kind `manifest`) fields in this phase: `cycle` (an id), `cycle_kind` (`main|pilot`), `items` (item ids, in manifest order), `rows`, `repeats` and `opened_at`.
  - `rows: [{config_id, roles: [<role>, …]}]` is the configuration list, in the order `plan` rotates over (File 13).
  - Each `<role>` is an enum member of `baseline | candidate | planted_regression | no_formula`. These are Phase 6's role words: `baseline` from its side-cycle `roles` and the other three from its prediction `role`. Phase 7 reads the same field.
  - Exactly one row has the role `baseline`. A row holds a list, so one `config_id` can take two roles (the planted arm and an equal step-down candidate, File 15).
  - Later phases add manifest fields and values, each with a version bump:
    - Phase 6 adds `prediction_path` and `prediction_sha256`, and the `cycle_kind` value `side` for `--cycle NAME` side cycles.
    - Phase 9 adds `cycle_index`, which counts earlier `main` manifests only, so side and pilot cycles never count.
- Paths: `RESULTS = "results/"`, `REPORT = "reports/<cycle>.md"`, `DASHBOARD = "dashboard/index.html"`.
  - Proposed reading (for human outline review), M4: the report and the dashboard are regenerated outside `results/`, and the add-only scope is `results/` only (phase-3.md D17).
- Ids. Proposed reading (for human outline review), phase-3.md H21:
  - each `<n>` in `runs/`, `amendments/`, `decisions/` and `items/<kind>/events/` is `<yyyymmddthhmmssz>-<8 hex>`;
  - `trial_id` is the first 16 hex of digest(cycle, agent, item_id, item digest, config_id, repeat) plus `-a<attempt>`;
  - `grades/<trial_id>.<n>.json` keeps a grade number;
  - verdict and agreement files are `verdicts/<agent>.<n>.json` and `agreements/<n>.json` (phase-3.md D21);
  - a cycle id is an id (the pattern above). It names `results/<cycle>/`, `var/journal/<cycle>.jsonl`, `var/raw/<cycle>/` and `predictions/<cycle>.toml`. This phase fixes no naming scheme for cycles, because no record of this phase opens one. Phase 6's `open_cycle` names cycles (a side cycle is its `--cycle` NAME, the default cycle is the `default_cycle` setting). The successor cycle that the second run of AC-7.8 opens (design-doc L136; scale.md L210) is named where that run is built, Phase 8 File 15.

**File 12: `src/evals/store.py`** (new, layer 1; imports `schema`, `settings`)
- `write_record(root, relpath, record) -> Path`. It validates, then writes a temp file in the target directory, `fsync`s it, `os.link(tmp, final)` (an existing record raises `FileExistsError`), unlinks the temp file and `fsync`s the directory. It never uses `os.replace` or `os.rename` onto a record (phase-3.md H4), and refuses a path outside `results/`, `configs/`, `items/`, `var/`.
- `publish_file(s: Settings, dest: Path, src: Path) -> Path` is the same no-clobber publish for a file that is not a record, such as a sealed bundle or a grader archive.
  - It does not validate the content. It copies `src` to a temp file in `dest`'s directory, `fsync`s it, `os.link`s it onto `dest` (an existing file raises `FileExistsError`), unlinks the temp file and `fsync`s the directory.
  - It refuses a `dest` outside the raw store (`EVALS_RAW_DIR`, default `<checkout>/var/raw`) and outside `<settings.pro_data_dir()>/raw/`. Private items' bundles go to the second location (design-doc L585-586).
  - Phase 3's `collect.seal` uses it. It also fits Phase 4's grader archive `<raw>/<cycle>/<trial_id>.grade-<n>.tar.xz`.
- `load_records(root, cycle) -> Records`.
- `class Journal` over `var/journal/<cycle>.jsonl`:
  - `append(entry)` writes one canonical line, flushes and `fsync`s, after truncating a torn tail;
  - `replay() -> dict[attempt_id, JournalState]` ignores an unterminated last line (phase-3.md H6);
  - states, in order: `intent`, `created`, `launched`, `ended`, `sealed`, `destroyed`, `graded`, `recorded` (phase-3.md H7).
- `run_lock(root)` is a context manager: `fcntl.flock(LOCK_EX|LOCK_NB)` on `var/run.lock`, raising `LockHeld` (phase-3.md H5).
- `write_spike(root, pin, spike_id, record) -> Path` is the spike-record writer that Phases 3-9 use for `var/spikes/<pin>/<spike_id>.json`. It validates kind `spike`, writes a temp file in the target directory, `fsync`s it and `os.replace`s it onto the target. It refuses any path outside `var/spikes/`. This is the one replace-in-place publish, so the `write_record` "never `os.replace`" rule still holds for every record under `results/`, `configs/` and `items/`.

**File 13: `src/evals/plan.py`** (new, layer 1; imports `schema` only)
```python
def plan(manifest: CycleManifest, records: Records) -> list[TrialSlot]      # pure, deterministic, no set iteration (phase-3.md H3)
def next_slots(plan: list[TrialSlot], records: Records, lanes: int) -> list[TrialSlot]
```
- Pass 1 per stage: every item of the stage under baseline repeat 1, in manifest item order.
- Round r = 1..`repeats`: per item i, the owed arms are baseline repeat r+1 and repeat r of each other configuration, ordered from position (i + r) mod k of the configuration list. The configuration list is the manifest's `rows` in order (k = number of rows), and the baseline is the row whose `roles` holds `baseline` (File 11).
  - Proposed reading (for human outline review), phase-3.md D18: the baseline is owed in every round, so it runs `repeats + 1` times per item. The literal rotation fails its own property at `repeats = 3`.
- First experiment. Proposed reading (for human outline review), phase-3.md D19: `repeats` defaults to 3, and the first-experiment manifest sets `repeats = 1`, which gives 40 slots for 10 items and 3 configurations. `screen-v1`'s "two baseline runs" are pass 1 plus the round-1 baseline.
- Stages. Proposed reading (for human outline review), phase-3.md H12, Q3:
  - stages are `screen` and `sealed`;
  - `sealed` opens only on a recorded passing screen decision, runs its own pass 1 plus one round, and never twice;
  - `plan` raises `SealedRefused` for a sealed item outside its stage (the test is Phase 5's AC, phase-3.md H27);
  - the manifest carries `cycle_kind` (`main` or `pilot`);
  - the stage enum is `screen|sealed` here. Later phases add members with a version bump: Phase 8 `promotion` and Phase 9 `full_size`.
- Adjacency. Proposed reading (for human outline review), phase-3.md H11: when a candidate and its same-round baseline started more than `pair_gap_max_s` apart, `plan` adds one baseline slot with the next unused repeat number, kind `adjacency`, right after that candidate. There is at most one per item per stage. Tests inject start times.
- `next_slots`:
  - returns up to `lanes` open slots in plan order, and only first-baseline slots while any is open (AC-2.4 (i));
  - never returns a slot that is `finished` or `unresolved`, or one whose latest journal state is `sealed`, `destroyed` or `graded` (collected, not yet graded: phase-3.md H8);
  - marks a slot `unresolved` after `max_attempts_per_slot` non-finished attempts and counts it closed for stage completion. Proposed reading (for human outline review), phase-3.md H9.
- Amendments append items, and properties hold over the recomputed plan (phase-3.md H10).

**File 14: `src/evals/rules.py`** (new, layer 3; imports `schema` only in this phase: phase-3.md D6), plus **`src/evals/data/rules.json`** and **`src/evals/data/verdict-table.json`** (new)
- Hand-written distributions (phase-3.md H1): `binom_cdf`, `clopper_pearson(k, n, conf)` (bisection on `math.comb`), `t_cdf`/`t_ppf` (regularised incomplete beta, Lentz), `chi2_ppf` (regularised incomplete gamma), `mcnemar_power(n, p10, p01, alpha=0.05)` (exact one-sided conditional binomial), `paired_t_power(n, delta, sd, alpha=0.05)` (noncentral t by Simpson over chi-squared), `smallest_detectable_drop(n, alpha=0.05, power=0.8) -> float` (p01 = 0).
- `pairs_needed_quality(discordant, pairs, drop, *, alpha=None, power=None, conf=None, floor=None) -> SizeResult`. Parameters default from `rules.json` `sizing-v1`.
  - It raises `Infeasible` when `drop > discordant / pairs` (design-doc L405).
  - Otherwise it sizes with ψ_U, the Clopper-Pearson upper bound, as p10 = (ψ_U + δ)/2, p01 = (ψ_U − δ)/2, and returns the smallest n ≥ floor with power ≥ target.
  - Proposed reading (for human outline review), phase-3.md H14, H15: feasibility uses the point estimate, sizing the upper bound; floor = 10 pairs; conf = 0.95. Pooling sums (discordant, pairs) over the baseline pairs passed in.
- `pairs_needed_speed(paired_diffs, gain, ...)` uses σ_U = s·√((n−1)/χ²(1−conf, n−1)). `pairs_needed(kind, inputs)` returns a result per item kind.
- `requirements_worked_example() -> int` returns `round((1.645 + 0.84)**2 * 0.2 / 0.35**2)` = 10, and `WORKED_EXAMPLE_LABEL = "infeasible"`, with a docstring saying drop 0.35 > rate 0.2 (phase-3.md D4).
- `instrument_v1(inputs) -> Decision` takes schema-typed per-item pass booleans per arm. Its conditions are `noise-pair-missing`, `planted-regression-not-detected` (the planted arm's pass count is not below the lower baseline run on C1 or C2), and `history-check-missing` (C-WE-D, design-doc L45).
- `screen_v1(inputs) -> Decision`. The candidate's pass counts on C1 and C2 (C2 passes at `c2_pass_threshold`) are at least the lower baseline run's. The median paired busy-time saving is at least `speed_gain_min` and above |median baseline-to-baseline paired difference|. Proposed reading (for human outline review), phase-3.md H16. `c2_pass_threshold` and `speed_gain_min` arrive inside `inputs` from the caller, because `rules` never imports `settings`.
- `comparison_items(records, config_ids)` returns only items every compared configuration finished (AC-4.3). The noise-floor pair never removes items from the decision it measures (design-doc L401-402).
- `simulate_oc(rule_id, noise, *, seed, reps)` builds every variate from `random.Random(seed).random()` only, through `NormalDist().inv_cdf` (phase-3.md H2). `main(argv)` with `oc RULE_ID --noise PATH` prints the two lines `P(pass | identical)=0.xxx` and `P(pass | 25% faster)=0.xxx`, each with three decimals. It adds a third line, `cannot-decide-on-this-set`, only when the second value is below 0.5.
- `rules.json`: `{"sizing-v1": {"alpha": 0.05, "power": 0.8, "conf": 0.95, "floor_pairs": 10}, "screen-v1": {"oc_reps": 20000, "oc_seed": 14, "decidable_min": 0.5}, "instrument-v1": {...}}`.
- `verdict-table.json` (`id: verdict-table-v1`):
  - dimensions: `quality_held` {yes,no}, `speed_gain_met` {yes,no}, `formula_beats_bare` {yes,no,not_run}, `instrument_valid` {yes,no}, `comparison_void` {yes,no}, `screen_decidable` {yes,no};
  - one cell per combination, mapped to one of `verdict-1`, `verdict-2`, `verdict-3`, `no-change-worth-acting-on`, `instrument-not-fit`, `comparison-void`, `cannot-decide-on-this-set`;
  - precedence: void > instrument > undecidable > 3 > 1 > 2 > no-change (Q7 reading "3 before 1"; names pending Q7; phase-3.md H13). Phase 6 renders it.

**File 15: `src/evals/configs.py`, `src/evals/items.py`** (new, layer 2; import `schema`, `store`, `settings`)
- `configs` (M1):
```python
ALLOWED_PROFILE_KEYS = ("ANTHROPIC_MODEL", "CLAUDE_CODE_EFFORT_LEVEL", "CLAUDE_CODE_SUBAGENT_MODEL",
                        "CLAUDE_CODE_SUBAGENT_MODEL_FORCE", "CLAUDE_CODE_MAX_CONTEXT_TOKENS", "CLAUDE_CODE_AUTO_COMPACT_WINDOW")
def config_id(cfg: dict) -> str   # schema.digest({"agent","runner","formula_digest"|"template_digest","profile"})[:16]
def load_config(root, config_id) -> Config
def admit(cfg, *, baseline, registry, predictions_path, prediction_hash) -> list[Refusal]
```
  - `runner` is `af_sling` or `no_formula` (phase-3.md D10).
  - `parent`, `changed_factor`, `origin` and the originating Verdict are stored but not hashed. Proposed reading (for human outline review), phase-3.md D9. The planted arm and the step-down configuration therefore share one id with two manifest roles.
  - `admit` refusal reasons:
    - `profile-key-not-allowed`;
    - `billing-key-present` (`ANTHROPIC_API_KEY`/`AUTH_TOKEN`/`BASE_URL` with a value);
    - `proxy-key-present` (phase-2.md G15);
    - `context-keys-differ` (both context keys vs the baseline's: C-T-8);
    - `prediction-missing` / `prediction-hash-mismatch` (C-T-10);
    - `agent-not-shipped` (AC-1.1 (v)).
  - Phase 7 extends `admit` with one-factor, cost-tier and date rules.
- `items`: `load_item(root, kind, item_id)`, `load_split(root, kind)`, `load_events(root, kind)` are data only. The item schema includes the three dates (phase-3.md D13), suite duration S and cap inputs per (agent, item) as optional until Phase 5 (phase-3.md D3), `forbidden_refs` as digests, and the `interface-coupled` label.

**File 16: `src/evals/privacy.py`** (modify — created by Phase 1)
- **add-only `results/` rule**: Phase 1 already implements it as `privacy.add_only_hits(repo, base, head)` and `privacy.staged_add_only_hits(repo)` (Phase 1 File 6, phase-1.md D11/G17), and this phase adds no second implementation. That code runs `git log -m --format=%H --no-renames --diff-filter=MDT --name-status <base>..<head> -- results/` per commit, so it catches a rename (shown as D), a modify-then-revert pair and an edit made while resolving a merge (phase-3.md H20). Staged, it checks `git diff --cached --no-renames --diff-filter=MDT HEAD -- results/`, with the empty tree on a first commit.
- This phase adds only the CLI-path tests of File 18, `tests/unit/test_privacy_add_only.py`, over Phase 1's code and base resolution (pre-push zero sha → merge-base with `origin/main`; deleted ref → skip; CI `before` zero or not an ancestor → merge-base; no base → fail closed).
- `reports/` and `dashboard/` are out of scope (M4).
- **source-digest sub-check**: read the pin commit through `settings.read_pin()` instead of any Phase 1 constant (phase-1.md D16).

**File 17: `src/evals/settings.py`, `evals.toml`** (modify — created by Phase 1)
- Add `read_pin(path="agentfactory.pin") -> Pin`.
- Set values for the names this phase reads first (M17): `repeats = 3` (AC-4.4), `lanes = 1`, `max_attempts_per_slot = 3` (Q10 reading, design-doc L728), `c2_pass_threshold = 1.0` (Q6 reading "every evaluable code hunk pinned", L724), `speed_gain_min = 0.25` (C-WE-A, L42). `pair_gap_max_s` is already registered by Phase 1 (design-doc L494), and this phase is its first reader, so it sets the value here: `pair_gap_max_s = 21600`. Proposed reading (for human outline review): the design gives no number (gap 14, design-doc L834). The six-hour value is provisional. It sits between a normal round at one lane and the multi-day gap a weekly-limit stop leaves, and it is reset from the first cycle's observed `pair_gap_s` values. The planner tests inject start times and their own bound, so no AC depends on the value. `plan` takes it as an argument and does not import `settings`.

**File 18: tests** (new)
- `tests/unit/test_pin.py`: `test_pin_file_fields`, `test_registry_matches_pin`, `test_pin_blobs_file_shape` (every line is 40 lowercase hex, the list is sorted and unique, and it holds the empty blob).
- `tests/unit/test_trial_files.py`: `test_managed_settings_keys`, `test_managed_settings_forbidden_keys_absent`, `test_gh_stand_in_pr_create_recorded`, `test_gh_stand_in_refuses_and_logs_other_subcommands`, `test_gh_stand_in_answers_version`.
- `tests/unit/test_constructor.py`: `test_scrub_task_removes_github_refs` (e.g. `"see https://github.com/o/r/issues/12 and github.com/o/r/pull/3 or /pull/9, #123, astropy__astropy-12907"` leaves none of `/pull/`, `/issues/`, `github.com`, `#\d`, `__`), `test_scrub_task_refuses_path_like_first_line`, `test_bare_remote_sets_head_and_origin_head` (real git in a temp dir: `ls-remote --symref origin HEAD` gives `ref: refs/heads/main\tHEAD` where `git init --bare` + push leaves `master`), `test_launch_line_shape`, `test_start_spec_has_no_github_token_or_url` (no `StartSpec` field and no scrubbed task text that `launch_line` receives holds a GitHub token, a GitHub URL or an issue link; Phase 9 extends it in place with one exception, its `SYNTHETIC_PR_URL` task text for `reviewing` items), `test_input_digest_same_across_configurations`, `test_profile_forces_fast_mode_off`, `test_select_rung`.
- `tests/unit/test_runtime.py`: `test_runtime_argv_with_fake_cli` (`tests/fixtures/fakecli/docker` logs argv), `test_run_never_mounts_or_privileges` (no `-v`/`--mount` without `managed_settings_ro`, and with it exactly one read-only bind onto `/etc/claude-code/managed-settings.json`), `test_token_never_on_argv`, `test_af_calls_only_in_runtime_exec` (AST: every argv literal starting `"af"` reaches only `runtime.exec`; AC-1.2; moved here from Phase 1's `tests/unit/test_layout.py`, which drops its zero-call-site version in this phase), `test_deliver_never_called_from_a_trial` (the import closure of `constructor`/`runtime` holds no `evals.github` or `evals.deliver`; AC-1.3).
- `tests/unit/test_schema.py`: `test_records_have_no_free_text` (also: `infra:usage_limit` passes in the `reasons` enum field and is refused in an id field), `test_canonical_json_rejects_nan`, `test_trial_record_schema_requires_identity` (an `af_sling` trial record is refused unless `observed` carries non-null `af_version` and `af_commit`, AC-1.1 (iv); Phase 7 extends it in place for the `no_formula` runner), `test_report_paths_outside_results`, `test_status_reasons_enum`.
- `tests/unit/test_store.py`: `test_write_record_never_clobbers`, `test_no_temp_file_left`, `test_run_lock_held_by_second_process`, `test_journal_append_replay`, `test_write_spike_replaces_only_under_var_spikes`, `test_publish_file_never_clobbers_and_stays_in_raw_roots`.
- `tests/unit/test_resume.py` with the helper `tests/unit/sim_runner.py` (a test-only driver over `plan`, `next_slots`, `store` and `Journal`; Phase 6 owns `cycle.reconcile`, phase-3.md H25): `test_kill_and_resume_repeats_no_finished_slot` (a crash after each of the 8 states and mid-append), `test_torn_journal_tail_ignored`.
- `tests/unit/test_plan.py` (seeded `random.Random` generators of 2-4 configurations, repeats 1-3, amendments; phase-3.md H24): `test_no_slot_precedes_last_first_baseline`, `test_no_consecutive_items_start_with_same_configuration`, `test_plan_covers_every_admitted_item`, `test_plan_is_full_cross`, `test_repeats_default_three` (fixture `tests/fixtures/manifests/three-arms-repeats3.json`: 100 slots, 4 baseline per item), `test_first_experiment_shape_is_forty_slots`, `test_plan_deterministic_across_hash_seeds` (two child interpreters with `PYTHONHASHSEED` 1 and 2. Each is started as `python3 -B -S -s` with an env of exactly `{PYTHONHASHSEED, PATH}`, never with `-I`/`-E`, because those ignore `PYTHONHASHSEED`: phase-1.md Gotchas. That env has no `PYTHONPATH`, so the child's `-c` code inserts the checkout's `src` into `sys.path` itself. GATE 0 checked these three facts on Python 3.12: `-B -S -s` children with seeds 1 and 2 hash `"x"` differently, two `-I` children with seed 1 also differ, and the `src` insert imports a package without writing `__pycache__`. The test asserts that `hash("x")` differs between the children, proof the seeds applied, and that the two plans are equal), `test_next_slots_never_returns_closed_slot`, `test_next_slots_skips_collected_ungraded`, `test_unresolved_slot_closes_stage`, `test_adjacency_repeat_is_new_repeat_number`.
- `tests/unit/test_rules.py`: `test_distribution_values`, `test_mcnemar_power_values`, `test_pairs_needed_refuses_drop_above_rate`, `test_requirements_worked_example_labelled_infeasible`, `test_pairs_needed_per_item_kind`, `test_screen_v1_operating_characteristics_printed`, `test_oc_reproducible_from_seed`, one `test_screen_v1_fails_on_<condition>` and one `test_instrument_v1_fails_on_<condition>` per condition, `test_verdict_table_covers_every_cell`, `test_comparison_only_over_common_items`, `test_noise_pair_never_removes_items_it_measures`. Fixture: `tests/fixtures/noise/synthetic.json` (`origin: "synthetic"`; per-item pass probabilities, paired-time CV; phase-3.md H17).
- `tests/unit/test_configs.py`: `test_config_id_ignores_lineage_fields`, `test_planted_arm_and_step_down_share_one_id`, `test_admit_refuses_api_key_with_value`, `test_admit_refuses_profile_key_outside_allow_list`, `test_admit_refuses_proxy_keys`, `test_admit_refuses_context_key_mismatch`, `test_admit_refuses_missing_prediction`, `test_admit_refuses_agent_not_in_registry`.
- `tests/unit/test_items.py`: `test_item_loaders_read_records_split_events`.
- `tests/unit/test_layering.py`: `test_layering_imports` (`schema` imports no `evals`; `store` imports `schema`/`settings`; `plan` imports `schema`; `rules` imports no `identity`; `runtime` imports no layer ≥ 2), `test_stdlib_only` (`sys.stdlib_module_names`).
- `tests/unit/test_privacy_add_only.py` (temp git repos with a hermetic git env: phase-1.md G5; runs `cli.main(["check-private","--range",...])`). Phase 1's check fails closed with exit 2 when the privacy key is absent, or when `EVALS_PRO_DATA` is set without a fingerprint. Each test therefore sets `EVALS_PRIVACY_KEY_FILE` to a random key under `TMPDIR` and unsets `EVALS_PRO_DATA`. Each modify, delete, rename, revert or merge test asserts exit 1 and a `hit:` line naming the `results/` path, never just a non-zero exit, so a fail-closed 2 cannot pass it. `test_results_add_only_fails_closed_without_base` asserts exit 2 with the key present, so its 2 can only come from the missing base. Tests: `test_results_add_only_modify_fails`, `test_results_add_only_delete_fails`, `test_results_add_only_rename_fails`, `test_results_add_only_modify_then_revert_fails`, `test_results_add_only_merge_edit_fails`, `test_results_add_only_fails_closed_without_base`, `test_results_add_only_ignores_reports_and_dashboard`.
- Container-tier tests use Phase 1's `tests/unit/gitenv.py` only for their own `git` subprocesses, never as the environment of a `runtime` call. Its `EVALS_RUNTIME=evals-no-such-runtime` is a shim guard, and `runtime` ignores `EVALS_RUNTIME` anyway (File 7).
- `tests/container/test_trial_factory.py` (container tier; B2 tests skip with a count when the token file is absent): `test_tripwire_af_never_invoked_on_host` (the real-runtime variant Phase 1 hands over, design-doc L96, AC-1.2; Phase 1's shim-tier test of the same name keeps its stub runtime). In this test a tripwire `af` that logs to a file comes first on the control container's `PATH`. The test builds the placeholder L3, starts a factory and runs every `constructor` assertion through `runtime.exec`, and the tripwire log stays empty. Then come `test_l3_factory_starts_clean`, `test_agent_user_has_no_sudo_and_cannot_edit_managed_settings`, `test_gh_stand_in_records_pr_create_and_refuses_the_rest`, `test_no_github_route_or_credential_in_trial`, `test_egress_probe_refuses_and_is_stored` (a `StartReport` written with `store.write_record` under `var/` and read back), `test_rev_list_holds_only_start_ancestors`, `test_launch_refused_with_api_key_present` (container env `ANTHROPIC_API_KEY=planted-not-a-key` → `LaunchRefused("billing-key-present")`, and no `claude` process ever starts), `test_run_lock_across_two_control_containers` (phase-3.md H5), and with B2 `test_session_first_request_without_prompt`, `test_fast_mode_forced_off_in_session_env`, `test_web_tools_denied`. `tests/fixtures/mcp/probe_server.py`: a stdlib stdio JSON-RPC stub with one tool, `ping`.

### Acceptance Criteria
```bash
# 1. The pin fixes the full commit, the af --version string and the Claude Code version (AC-1.1 iii, iv); the pin blob list Phase 1's source-digest check reads exists (AC-1.1 ii, A-31)
grep -cxE 'commit=54e6f114fd54ee3555d34593c11331fd14f6208d|af_version=af version v0\.5\.0-1-g54e6f11|claude_code_version=2\.1\.322' agentfactory.pin
# Expected: 3
python3 -B -I -S -c 'import re; L = open("src/evals/data/pin-blobs.txt").read().split(); print(len(L), L == sorted(set(L)), all(re.fullmatch(r"[0-9a-f]{40}", x) for x in L), "e69de29bb2d1d6434b8b29ae775ad8c2e48c5391" in L)'
# Expected: 1389 True True True
```
```bash
# 2. Construction-side unit tests: registry vs pin, managed settings, gh stand-in, scrubber, bare remote HEAD, launch line, runtime argv, af calls only via runtime.exec, deliver never from a trial (AC-1.1 v, AC-1.2, AC-1.3)
for k in test_pin test_trial_files test_constructor test_runtime; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 4
```
```bash
# 3. Records side: schema (no free text, grade record), no-clobber store and run lock, minimal admit (AC-10.1 ii), loaders, layering; crash injected at each journal state resumes with no finished slot repeated (design L944, AC-2.3)
for k in test_schema test_store test_configs test_items test_layering test_kill_and_resume_repeats_no_finished_slot test_torn_journal_tail_ignored; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 7
```
```bash
# 4. Planner property tests and coverage (design L942; AC-2.2, AC-2.4, AC-4.3, AC-4.4)
for k in test_no_slot_precedes_last_first_baseline test_no_consecutive_items_start_with_same_configuration test_plan_covers_every_admitted_item test_plan_is_full_cross test_repeats_default_three test_plan_deterministic_across_hash_seeds test_comparison_only_over_common_items; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 7
```
```bash
# 5. Hand-written statistics reproduce the verified values (phase-3.md H1)
python3 -B -I -S -c 'import sys; sys.path.insert(0, "src"); from evals import rules as r; print(round(r.mcnemar_power(10, 0.35, 0.0), 3), round(r.t_ppf(0.95, 9), 4), round(r.chi2_ppf(0.05, 1), 6), tuple(round(x, 4) for x in r.clopper_pearson(2, 10, 0.95)), [round(r.paired_t_power(n, 8, 10), 3) for n in (10, 11, 12)], round(r.smallest_detectable_drop(10), 3))'
# Expected: 0.249 1.8331 0.003932 (0.0252, 0.5561) [0.754, 0.795, 0.829] 0.581
```
```bash
# 6. Sizing reproduces the worked example as a labelled regression test and refuses a drop above the disagreement rate (design L943)
python3 -B -I -S - <<'EOF'
import sys; sys.path.insert(0, "src")
from evals import rules as r
try:
    r.pairs_needed_quality(discordant=2, pairs=10, drop=0.35); out = "accepted"
except r.Infeasible:
    out = "refused"
print(r.requirements_worked_example(), r.WORKED_EXAMPLE_LABEL, out)
EOF
# Expected: 10 infeasible refused
```
```bash
# 7. screen-v1 operating characteristics are printed, and are identical on a second run (design L943, L408-414)
a=$(python3 -B -I -S -c 'import sys; sys.path.insert(0, "src"); from evals import rules; rules.main(["oc", "screen-v1", "--noise", "tests/fixtures/noise/synthetic.json"])'); b=$(python3 -B -I -S -c 'import sys; sys.path.insert(0, "src"); from evals import rules; rules.main(["oc", "screen-v1", "--noise", "tests/fixtures/noise/synthetic.json"])'); [ "$a" = "$b" ] && printf '%s\n' "$a" | grep -cE '^P\(pass \| (identical|25% faster)\)=[01]\.[0-9]{3}$'
# Expected: 2
```
```bash
# 8. A modified, deleted, renamed or modify-then-reverted file under results/ fails check-private (design L943; AC-6.1 iv)
./evals test --tier unit -k test_results_add_only 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 9. [container tier — needs B1] A container from L3 answers af root, reports telemetry on, has an empty vault, no step record, no manager or dispatcher session, improvement switch off (design L925)
./evals test --tier container -k test_l3_factory_starts_clean 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
```
```bash
# 10. [container tier — needs B1] No sudo, managed settings not editable, gh issue view fails and is logged, gh pr create recorded, no GitHub route or credential, egress probe refused and stored, rev-list holds only start ancestors, launch refused with an API key present, run lock across two control containers, real-runtime af tripwire never fires outside a trial factory (design L926, L928; AC-1.2, AC-1.3, AC-10.1)
for k in test_agent_user_has_no_sudo_and_cannot_edit_managed_settings test_gh_stand_in_records_pr_create_and_refuses_the_rest test_no_github_route_or_credential_in_trial test_egress_probe_refuses_and_is_stored test_rev_list_holds_only_start_ancestors test_launch_refused_with_api_key_present test_run_lock_across_two_control_containers test_tripwire_af_never_invoked_on_host; do ./evals test --tier container -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 8
```
```bash
# 11. [container tier — needs B1 and B2] A sling-launched session makes its first request with no prompt holding the pane; its env shows fast mode off and no API key; WebSearch, WebFetch and an mcp__ tool are denied (design L926-927; AC-10.1, AC-4.2 i-ii)
for k in test_session_first_request_without_prompt test_fast_mode_forced_off_in_session_env test_web_tools_denied; do ./evals test --tier container -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3
```
```bash
# 12. [container tier — needs B1 and B2] Spikes S1, S2, S5 and the managed-key probes write one record per pin; S1 selects a rung, S2, S5 and the key probes pass (design L917)
./evals doctor --deep >/dev/null 2>&1 || true; python3 -B -I -S - <<'EOF'
import json, re, sys
pin = re.search(r"^commit=([0-9a-f]{40})$", open("agentfactory.pin").read(), re.M).group(1)
rec = {i: json.load(open(f"var/spikes/{pin}/{i}.json")) for i in ("S1", "S2", "S5", "managed-keys")}
ok = all(r["kind"] == "spike" and r["pin"] == pin for r in rec.values()) and rec["S1"]["rung"] in ("A", "B", "C") and all(rec[i]["result"] == "pass" for i in ("S2", "S5", "managed-keys"))
print("ok" if ok else "not-ok"); sys.exit(0 if ok else 1)
EOF
# Expected: ok
```
```bash
# 13. The rules unit module passes, including the design's AC-3.4 test that the noise pair never removes the items it measures (design-doc L108; File 18 test list)
./evals test --tier unit -k test_rules 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1
./evals test --tier unit -k test_noise_pair_never_removes_items_it_measures 2>&1 | tail -1 | grep -cE '^tier=unit ran=1 failed=0 skipped=0$'
# Expected: 1
```

### Gotchas (from codebase investigation)
- **L3 is needed here, not only in design phase 6.** Design phase 2's AC starts "a container started from L3" (design-doc L925) and S1 is defined on L3 (integration.md L79), but L2/L3 are listed in design phase 6 (L982). This phase builds a minimal L3 over a placeholder repository, and Phase 5 adds item L2/L3 (phase-2.md #1, phase-6.md D7, M5).
- **L0 cannot be a stage of `docker/factory.Dockerfile`.** `$A/Dockerfile:42` copies `py/requirements.txt` from its context, and copying the file would break AC-1.1 (phase-2.md #2). Build L0 from the pinned clone and `FROM` it by digest.
- **There is no `af version` verb.** Use `af --version` (`$A/internal/cmd/root.go:16-19`). quickstart's own probes call the missing verb and print nothing (`$A/quickstart.sh:974`, `:1180`, `:3668`; phase-2.md #3).
- **The version string depends on tags and a clean tree.** `af_commit` is 7 characters (`$A/Makefile:18-19`). A shallow or tag-less clone gives `54e6f11` instead of `v0.5.0-1-g54e6f11`, and any edit adds `-dirty` (phase-2.md #4).
- **Line drift in the design's citations.** The `install_af` call is `$A/quickstart.sh:3588`, not `:3587`. The every-run quickdocker prompt is L478, not L499. The sudo block is `$A/Dockerfile:54-57` (phase-2.md #5-#7).
- **`quickstart.sh` inside `docker build` is unverified (S1).** It needs `sudo -n`, network, `HOME` = dev's home, and the clone at `~/projects/agentfactory` (`$A/quickstart.sh:506`, `:1097-1101`, `:1798`; phase-2.md G11).
- **`af install --agents` is a full re-bootstrap.** It needs network and sudo, rebuilds `af`, re-installs real `gh`, and refuses in an agent session or worktree (`$A/internal/cmd/install.go:69-91`, `:980`, `:1042`, `:1075-1081`). The `l3` order is therefore fixed: init, agents, formula, then remove sudo and gh, then the stand-in and the managed file (phase-2.md #9, G5).
- **The pin's starter config names a real repository** (`dispatch.json` repos). The improvement hook is AND-gated with `continuous_improvement` (`$A/internal/cmd/improvement.go:106-119`), so assert both halves (phase-2.md #10).
- **A `git init --bare` remote with HEAD on `master` defeats detection.** Both git methods (`detect_default_branch.go:54`, `:60`) then fail and af calls `gh repo view` (`:67`), which the stand-in logs. `base_commit` is also empty without `refs/remotes/origin/HEAD` (phase-2.md #11, phase-4.md G3). Hence `clone --bare` + `symbolic-ref` + `remote set-head` + `--var default_branch` (M6).
- **Non-agent `gh` callers exist.** af detection method 3 and Claude Code itself (`$CC@291888482`, `@291866887`, `@291892421`, `@304299040`) call `gh`. Phase 3 therefore counts agent `gh` calls from transcript Bash `tool_use` only, and the stand-in log alone must not invalidate an attempt (phase-2.md #12, phase-4.md G1, M2).
- **The scrubber must also cover how the formula classifies the task.** It must remove `/pull/` and `/issues/` anywhere, scheme-less GitHub paths, `#N` and instance ids: `/pull/` anywhere sends the run into `gh pr view` (`$S/fable-implement.formula.toml:219`, `:1185`, `:1252`), and a scheme-less issue path makes L1288 mail for help and `exit 1` (phase-2.md #13). A path-like task text may be read as a problem file (L149; phase-2.md G7).
- **The stand-in prints a URL containing `/pull/`.** No formula step re-reads `PR_URL` into the bead on the inline path (L1314-1318 need `ISSUE_URL`), but S4 in Phase 3 must confirm that no later step classifies on it (phase-2.md "Every gh invocation" table).
- **Managed keys.** All the design's keys exist in the pinned binary, and no WebSearch env switch exists (phase-2.md #15). `autoContinueAtUsageLimit` defaults ON when absent, so write `false`, which turns a limit into a pane dialog that Phase 3's monitor classifies (phase-2.md G2). `switchModelsOnFlag` is a second model-change source (phase-4.md G14). Never set the four keys of phase-2.md G1.
- **Root ownership is load-bearing twice.** An unparseable managed file refuses start only when it is not user-writable; otherwise Claude Code warns and ignores it (`$CC@283873105`; phase-2.md #16). The build parses both the new file and quickstart's drop-in.
- **Onboarding and trust screens are unknown.** af answers only the Bypass Permissions dialog (`$A/internal/tmux/tmux.go:743-771`). The token reaches the pane through the env of dev's tmux server, so the first exec that starts it must carry the container env (phase-2.md G3, G4). That is what S2 tests.
- **Baked-in local secrets and leftovers.** The local OpenObserve credential is generated at build and shared by every L3 (`$A/quickstart.sh:3034-3060`), and Phase 3's redaction list must include it (phase-2.md G8). Build leaves `.runtime/webui_server.json`, OpenObserve data and a tmux socket directory in the layer, and S1 checks a fresh container tolerates them (phase-2.md G9).
- **Images are not reproducible.** `FROM ubuntu:24.04` is a tag, apt is unpinned, and quickstart applies updates (`$A/Dockerfile:1`, `:7-10`; `$A/quickstart.sh:3592`). Identity uses the image digest, and a rebuild changes it (phase-2.md G12; deployment.md P14).
- **Profiles.** `models.json` must be populated: an empty registry turns `--model X` into a raw model id (`$A/internal/config/models.go:956-959`). The pin's seed has no `opus-5-5-medium` (phase-2.md G14). af emits `KEY=''` for unset redirect keys (`$A/internal/session/session.go:636-648`), so "no API key" means absent or empty. `ANTHROPIC_API_KEY` is never cleared (`models.go:265-266`), so the container env must not carry it (phase-2.md G15).
- **Extra processes the assertions must allow for.** The window-gate probe runs a short `claude` against a loopback stub with a temp HOME before the session (`$A/internal/cmd/harness_window.go:43-132`), which is why `NO_PROXY` covers loopback (phase-2.md G16). The fidelity gate's Stop hook runs `claude -p --model haiku` (extra requests), so S5's host list is captured with the gate on (phase-2.md G19).
- **Telemetry.** `instance_start` is written only with telemetry on (`$A/internal/cmd/sling.go:835`), and the agent can run `af telemetry off` (phase-2.md G17). The watchdog's 30 s / 300 s are process flags (`watchdog.go:40`, `:118-119`), so the launch line is part of `posture_digest` (phase-2.md G18).
- **Trial-factory environment.** `dev` is uid 1001 (`ubuntu` holds 1000), so match ownership by name (phase-2.md G21). `/tmp` may be `noexec` (`$A/quickdocker.sh:603`), so keep the bare remote off it (phase-2.md G22). `run-tests` `git checkout {{default_branch}}` (`$S/fable-implement.formula.toml:1089`) fails while the root has it checked out; S3 in Phase 3 will hit it (phase-2.md G20).
- **The dimension docs are pre-cross-review.** api.md L20-21, L201-204, L210; integration.md D6.2 S4/S6 (L82, L84), D6.5; security.md L50-51, L124-126; scale.md L114-116 still describe a GitHub trial repository; design-doc L216-223 governs (phase-2.md #14).
- **Stdlib statistics.** Only `NormalDist` exists. The values the code must reproduce, verified in the investigation: power(10, 0.35, 0) = 0.249; t(0.95, 9) = 1.8331; chi2(0.05, 1) = 0.003932; CP(2, 10) = (0.0252, 0.5561); paired-t power 0.754 / 0.795 / 0.829; smallest drop at n = 10 = 0.581 (phase-3.md H1). Keep numerical error below 1e-4, because 0.7947 rounds near a boundary.
- **Worked example.** It gives 10.08, which rounds to 10, while ceil gives 11. `pairs_needed` must refuse (0.2, 0.35) and a separate labelled function returns 10 (phase-3.md D4; design-doc L402-408).
- **Reproducible simulation.** Only `random()` is reproducible across Python versions. Derive every variate from it, and store the seed and reps (phase-3.md H2). Never iterate a `set`, because `PYTHONHASHSEED` changes the order (H3).
- **No-clobber publish.** `os.replace` and `os.rename` silently clobber a record, so publish with `os.link`. The temp file must sit in the target directory, or the rename fails with `EXDEV` from `/tmp` into the bind mount (phase-3.md H4). `flock`, `link` and `fsync` across macOS virtiofs are unverified, hence the container-tier lock test (H5).
- **Journal and resume.** No design file lists the journal states (phase-3.md H7). The resume test is a test driver, because `cycle.reconcile` is Phase 6 (H25). A collected but ungraded attempt must not be re-run (H8). A slot that exhausts its attempts would block its stage for ever without the `unresolved` rule (H9).
- **Planner open points.** The rotation needs the baseline owed every round (phase-3.md D18), and the first experiment is one round against `repeats = 3` (D19). The adjacency trigger (H11), the stage model (H12) and amendments versus the property (H10) are open.
- **Sizing and screen open points.** Sizing conflates null and alternative (phase-3.md H14). The bound level, floor and pooling are unstated (H15). `screen-v1` terms are undefined (H16). The operating characteristics need a synthetic noise fixture, because CI has no `pro-data/` (H17; C-SEED-7 design-doc L58).
- **Verdict table.** Design phase 3 (L934) and the additions table (L488, design phase 7) both claim it. Here it ships as data, and Phase 6 renders it (phase-3.md D5, H13).
- **`rules` must not import `identity` yet** (design-doc L505-506 versus phase order; phase-3.md D6).
- **`config_id` content is contested.** design-doc L832 says the resolved map, while api.md L224 also hashes lineage. Trial records are immutable from the first trial, so the scheme is fixed here (phase-3.md D9, phase-8.md #9, M1).
- **The add-only rule as data.md L41 words it misses renames** (`--diff-filter=MD`) and modify-then-revert pairs. The pre-push hook never runs for agent pushes (design-doc L436-438), so CI is the layer that counts (phase-3.md D16, H20; phase-1.md G17). Merge commits need `-m`.
- **A report under `results/` would violate add-only on regeneration**, because ux.md L96 puts it at `results/<cycle>/report.md` (phase-3.md D17, phase-8.md #19, M4).
- **Sequential `<n>` names collide across branches** (phase-3.md H21). Ids must be lowercase, because APFS is case-insensitive (H22).
- **TOML.** The stdlib cannot write TOML (phase-3.md H19). This phase only reads `predictions/<cycle>.toml` with `tomllib` for the admit hash check. Proposed reading (for human outline review): Phase 6, the writer, adds a minimal emitter or switches the format.
- **Running Python directly.** `python3 -I` ignores `PYTHONPATH` (phase-3.md "Candidate acceptance-criteria commands" preface), so the direct ACs insert `src` into `sys.path`, and `-B` avoids `__pycache__` (H23; phase-1.md G16).
- **New-file markers in the additions table conflict with the phase order** (`rules.py` "new" in design phases 3 and 4, `items.py` "new" in 6). This phase creates both, and Phases 3 and 5 extend them (phase-3.md D20).
- **The schema must stay versioned.** `observed`, the grade fields and the bundle manifest are pending S3/S7 (phase-3.md H30, D12). `quality` placement follows M3 (D2).

---

## Phase 3: Runner, collection and identity (design phase 4)

### Objective
Run one `fable-implement` attempt end to end inside a Phase 2 trial factory. The steps are: launch it, watch it from a root-owned monitor, tear it down on any non-done status, collect it into a sealed, redacted, complete bundle, and destroy it. Then compute from the run's own records what ran, how long it was busy, what it cost and how it ended. Every later grade, comparison and decision then rests on observed identity and on a `finished` status that is an allow-list.

### Prerequisites
Phase 2, which now also holds design phase 3. It provides the pin, images L0-L3 and `docker/factory.Dockerfile`, `runtime`, `constructor.start` and its launch assertions, the `gh` stand-in, managed settings, the egress proxy, `schema`, `store`, the `rules` base and the minimal `configs.admit`. Phase 1 comes in through Phase 2: `settings`, `privacy`, `doctor`, the `./evals test` tiers and CI.
Blockers gating container-tier ACs: B1, B2

### Recommended Skill or Agent
`*implement`: fable-implement. The work is stdlib Python modules (`parsers`, `identity`, `rules`, `collect`, `runners`, `monitor`), one edit to an L3 Dockerfile stage, fixtures and one CI job, all in this one repository and one PR (synthesis Op 7). The spikes S3, S4, fault injection and the isolation canary are container-tier tests of the same code, not a separate workstream (synthesis Op 9 keeps NP2|NP3 apart only because NP3 rests on the construction rung chosen by NP2's spikes).

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 4: Runner, collection and identity | L946-962 | Deliverables 1-4 (runner with cap, hard ceiling and stall; collect; destroy; spikes S3, S4 and fault injection; monitor; parsers by version; identity, comparable, hold-constant drift test, busy time, volume, host fields; classifier and subject-class table; isolation canary); source ACs; gaps closed; the four phase ACs |
| design-doc.md | Key Components: Trial factory, Managed settings, Trial remote | L262-287 | The watchdog runs with shipped settings and `af up` never runs; managed keys are probed in the format canary; one local bare remote per attempt; the `gh` stand-in logs its arguments, prints a URL-shaped line, and fails and logs every other subcommand |
| design-doc.md | Key Components: Modules | L288-299 | Layers: `parsers` 1, `identity` 2, `rules`/`constructor` 3, `runners`/`collect` 4, `doctor` 5; a module imports only lower layers |
| design-doc.md | Key Components: Sequence of one trial; Trial status; How a trial's end is classified; Usage-limit stop | L301-353 | Launch line (L305); monitor statuses and teardown (L306); collect steps (L308); destroy refuses unsealed (L309); `finished` allow-list and the invalid/void causes (L312-320); five signals and precedence (L322-338); limit teardown and Q10 stop (L340-353) |
| design-doc.md | Data Model: trial record blocks, raw bundle, busy time | L569-590 | `observed` sources (`sling_digest`, digest at both ends, per-request model/effort, per-response speed); bundle members incl. `gh` log, mirror, proxy log; busy-time definition |
| design-doc.md | Requirements trace rows AC-1.1, AC-3.7, AC-4.2, AC-5.2, AC-5.3, AC-5.5, AC-6.2, AC-6.4 | L95, L111, L115, L120-121, L123, L125, L127 | Fixed test names used below (`test_isolation_canaries`, `test_web_tools_denied`, `test_forbidden_refs_scan_voids`, `test_unknown_or_missing_speed_invalidates`, `test_fast_mode_forced_off_in_session_env`, `test_busy_time_on_synthetic_transcript`, `test_busy_time_matches_private_table`, `test_volume_and_price_table`, `test_unknown_model_price_is_refusal`, `test_bundle_has_five_kinds`, `test_destroy_refuses_unsealed_bundle`, `test_injected_secret_is_redacted_in_all_encodings`, `test_residual_secret_is_a_fault`, `test_trial_record_carries_af_commit`) |
| design-doc.md | Synthesis additions table | L478, L482-484, L496-498 | Owners and files: classifier + `end-classes.json`; isolation canary; `hold-constant.json`; host fields; monitor; fault proxy + fixtures; gap check |
| design-doc.md | Interface | L519, L525, L532-536 | `doctor --deep` runs the spikes and the format canary; `./evals test --tier`; exit 3 = harness fault with factories left in place |
| design-doc.md | Risks | L740, L751-752, L761, L766, L771 | Managed-settings probe; format drift; sub-agent transcripts; watchdog without `af up` (fallback posture B); waited-out limit; classifier written from belief |
| design-doc.md | Gap closure rows 4, 5, 6, 7, 9, 10, 11, 13, 29, 36 | L824-833, L849, L856, L866 | What each closed gap requires of `identity`, `rules`, `collect` and the canaries; a redaction hit keeps the trial and only a surviving hit is a fault |
| design-doc.md | Open questions for the operator | L713-716 | Readings taken until answered; Q10 (wait out a session limit) is read as "stop" (L352-353) |
| api.md | D1.3 Internal seams (signatures) | L127-163 | `Constructor.destroy`, `Runner.launch/wait/collect` with `RunEnd.reason`, `identity`, `comparable` |
| api.md | D1.6 Settings | L270-272 | `max_attempts_per_slot`; `hard_ceiling_factor`, `stall_s`, `limit_breaker`; `busy_silence_s` |
| integration.md | D6.3 Runners and collection (`af_sling`) | L93-120 | Step order and AC-6.2 ordering argument; diff from the starting commit plus `default_branch_moved` (steps 1, 2, 6, 8 and 10 are superseded: phase-4.md #1-#5) |
| integration.md | D6.7 Posture and the per-threat controls that remain | L251-282 | Posture A (agent session + watchdog), B as fallback; recorded-per-trial fields per threat |
| data.md | D2.3 Record kinds and the trial record | L53-131 | Status table; trial record blocks and sources; validity rules (speed allow-list, model/effort void, digest start = end); parser refuses unknown version |
| data.md | D2.4 The raw bundle | L133-164 | Members with size + SHA-256; `sealed` vs `complete`; grader output is a second archive |
| security.md | D5.4 Hindsight and egress | L110-133 | Option A: scan every tool input and web-tool result for `forbidden_refs` (option B/D text superseded: phase-4.md #10) |
| security.md | D5.7 Stored credentials | L184-195 | Exact value + base64 + URL-encoded + credential patterns replaced, counted, re-scanned; a residual hit keeps the factory |
| scale.md | D4.5 Caps, projection and normal stops | L161-191 | Cap vs hard ceiling; stall threshold above the watchdog's 300 s; over-cap idle = `invalid infra:stall`; tracked versioned price table, unknown model refused |
| six_sigma_gaps.md | Gap 4 usage-limit signal | L101-126 | Detectors; session vs weekly told apart |
| six_sigma_gaps.md | Gap 5 invalidation bias | L127-149 | Classification with precedence; recovered retries counted |
| six_sigma_gaps.md | Gap 6 profile observability | L150-187 | Per-request model ids main + sub-agent; counts of sessions/handoffs/respawns/compactions; window refusal recorded |
| six_sigma_gaps.md | Gap 7 fast mode fails open | L188-212 | Allow-list over every session incl. grader, count check, `speed-unverified` |
| six_sigma_gaps.md | Gap 9 end of trial | L237-257 | Five signals; task escalation graded, infra escalation invalid; table regenerated per formula digest |
| six_sigma_gaps.md | Gap 13 hold-constant list | L320-341 | 16 pinned check names + project fields; void per field; cite formula by step id |
| six_sigma_gaps.md | Gap 29 credentials in transcripts | L645-667 | Exact-value scan in encodings; token by env only; transformed secret residual |
| six_sigma_gaps.md | Gap 36 structural proofs | L811-838 | Canary per channel incl. upstream-fix fetch; format canary whose scrubbed output becomes fixtures; synthetic limit fixture labelled |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/{parsers,identity,runners,collect,monitor}.py` | n/a | Absent. The layer table (design-doc L292-296) names the modules without paths; the paths are inferred (phase-4.md "Target files") |
| `src/evals/data/{end-classes,hold-constant,af-managed-paths}.json`, `prices/` | n/a | Absent |
| `tests/instrument/fault_proxy.py`, `tests/fixtures/transcripts/2.1.322/`, `tests/fixtures/{prices,factory-trees,formulas}/`, `tests/unit/test_{parsers,identity,end_classifier,monitor,runners,collect,destroy}.py`, `tests/container/test_{trial_run,format_canary,delivery,fault_injection,isolation,drift}.py`, `tests/seed/test_busy_time.py` | n/a | Absent |
| `src/evals/{rules,constructor,schema,configs}.py`, `docker/factory.Dockerfile` | n/a | Absent today; created by Phase 2 (`rules` has no `identity` import there: phase-3.md D6) |
| `src/evals/{privacy,doctor,settings}.py`, `evals.toml`, `.github/workflows/ci.yml` | n/a | Absent today; created by Phase 1 (settings names `hard_ceiling_factor`, `stall_s`, `busy_silence_s`, `infra_block_minutes` registered, values open: phase-1.md settings list) |
| `$A/internal/cmd/sling.go` | L33, L108, L115, L212-221, L244-251, L795-807, L835-862, L1095-1103 | `fallbackCaller` = manager; flags `--caller`, `--input-digest`; digest must be 64 lowercase hex; window gate refuses without `--accept-window`; `{{default_branch}}` injection; `instance_start` writer (`FormulaDigest` L849, `AFVersion/AFCommit` L858, `TokenomicsState` L859, `CheckoutCommit` L860, `SlingDigest` L861); `ensureCallerIdentity` |
| `$A/internal/cmd/done.go` | L211-238, L668-683, L706-726, L728-752, L855-895, L908-936, L1072, L1212-1217 | `step_end` (`EffortLevel` L236, `GateFlags` L237); GUARD escalation to the caller; `instance_end` writer (digest re-hash L719-721, `BaseCommit` L725); WORK_DONE to manager and auto-terminate; post-end boundary respawn; `finishDispatchedSession` removing worktree + branch; GUARD subject |
| `$A/internal/cmd/prime.go` | L110-126, L342-350, L558-564 | `session_start` (`EffortLevel = launchEffortLevel()` L125); `step_start`; effort echoes the launch env |
| `$A/internal/telemetry/event.go` | L6, L11-17, L142-379 | `SchemaVersion = 1`; event kinds; `StepEvent` JSON tags; the `sling_digest` naming note (L368-379) |
| `$A/internal/cmd/telemetry_attribution.go` | L30-36, L47-56, L68-77 | `checkoutCommit`; `baseCommit` returns "" unless `refs/remotes/origin/HEAD` resolves; `tokenomicsState` |
| `$A/internal/cmd/telemetry_generation.go` | L344-353, L452-461 | Transcript locator: slug = cwd with `/ . _` turned into `-`, under `<CLAUDE_CONFIG_DIR>/projects/<slug>/<session>.jsonl`; `host_version` only when generation was measured |
| `$A/internal/cmd/subagent_occupancy.go` | L40-46 | Sub-agent files under `<session>/subagents/` |
| `$A/internal/cmd/telemetry_json.go`, `$A/internal/cmd/telemetry.go` | L31-33, L96-180, L509-518; L159-165, L439 | Report envelope `{v, state, rows, stats}`, states `ok, degraded, error`; error doc printed with exit 0; `--json` dispatch ignores `--export` |
| `$A/internal/cmd/telemetry_compare.go` | L41-58, L366-384 | The 16 `compareCheck*` constants; `compareChecks` (model check wired at L374) |
| `$A/internal/cmd/telemetry_record.go`, `$A/internal/cmd/improvement.go` | L113-131; L320 | Step `model` is a profile name; `formulaSHA256` = sha256 of the raw formula file |
| `$A/internal/cmd/recovery.go` | L50-60, L271-273, L300-320, L1799, L1834, L1947, L1950 | Trigger vocabulary; `<F>/.runtime/recovery_log.jsonl`; entry keys; `RECOVERY:` / `RECOVERY HALTED:` subjects |
| `$A/internal/cmd/watchdog.go`, `$A/internal/cmd/up.go` | L40, L119, L139, L155-160, L254-267, L393; L537-541, L684 | Tick 30 s; `--silence-timeout` 300; nudge literal; nudge handling; pane failure needles (502/503/504, connection, LiteLLM); `WATCHDOG:` failure mail; `af up` starts a tmux session running bare `af watchdog` |
| `$A/hooks/fidelity-gate.sh` | L16, L287-289, L302 | Fidelity log `<agent dir>/.runtime/fidelity_log.jsonl`; grader is `claude -p --model haiku --max-turns 1` |
| `$A/internal/worktree/worktree.go` | L56-60, L398-411, L460-516, L567-593, L714-739 | Worktree symlinks (`.claude/skills`, `.runtime`, `.agentfactory/AGENTS.md`); 24-bit ids and branch `af/<agent>-<hex>`; creation; agent dir files; `Remove` = `git worktree remove` + `git branch -D` |
| `$A/internal/cmd/install.go` | L1608-1645 | `ensureGitExclude`: `.agentfactory/*`, `.runtime/`, `AGENTS.md`, `.claude/` |
| `$A/internal/config/paths.go`, `$A/internal/cmd/helpers.go`, `$A/internal/mail/mailbox.go`, `$A/internal/mail/types.go` | L24, L39, L72, L89-118; L569-574; L43-50; L23-33 | Telemetry dir, roster path, vault path, identity from cwd; `AF_ROLE` fallback; inbox lists unread only; Message keys |
| `$A/internal/cmd/detect_default_branch.go` | L72-76 | Fallback `gh repo view --json defaultBranchRef` when `origin/HEAD` is unset |
| `$S/fable-implement.formula.toml` | L107-151, L189-193, L235-239, L276, L315, L369, L1199, L1291-1306, L1309-1318 | MODE classification; branch rule; rebase onto `origin/{{default_branch}}`; step `preflight-tests` with the quick-fix push at L315; `mkdir -p todos/fable-implement`; push `git push -u origin $(git branch --show-current)` (step `cleanup-workspace`); the only unconditional `gh` call `gh pr create` (L1292); the `ISSUE_URL`-gated `gh` calls |
| `$S/fable-implement.formula.toml` (supervisor-mail sites) | L169, L326, L439, L575, L645, L762, L916, L1286, L1288, L1311, L1315, L1318 | The 12 `af mail send supervisor -s ...` subjects the classifier table must cover (gap 9 L241-242); L326 is `NOTICE: Main has failing tests` (phase-6.md L45) |
| `$CC` (Claude Code 2.1.322) | strings (no lines) | `autoContinueAtUsageLimit` (default true), `switchModelsOnFlag`; assistant error fields `isApiErrorMessage`, `apiErrorStatus`, `apiError`, `quotaLimits`, `apiErrorIsTransient`, `isAbortedMidStream`, `message.model "<synthetic>"`; system subtype `api_error`/`api_retry` with `rate_limits.{resets_at, rate_limit_type}`; limit types `five_hour`, `seven_day`, `seven_day_opus`, `seven_day_sonnet`; `["pr","view"` 6 times (phase-4.md G14, G15, #18) |
| Claude Code 2.1.322 transcript tree | n/a (observed key sets) | Main record types: `attachment, assistant, api-request-blob, user, api-request, session-owner, atis-latch, last-prompt, queue-operation, permission-mode, mode, ai-title, system/{turn_duration, stop_hook_summary}, cost-state, api-request-shape, pr-link, file-history-snapshot, tools-used, file-history-delta`. Sub-agent types: `assistant, user, api-request, attachment, api-request-blob, api-request-shape`. Request keys `id, version, params.model, params.output_config.effort`; response keys `requestRef, requestId, entrypoint, message.model, message.usage.{output_tokens, output_tokens_details.thinking_tokens, speed, server_tool_use}`; `.meta.json` keys (phase-4.md "Exact paths") |

### Required Changes

Scope notes:
- Moves landing here:
  - **M7**: `monitor.py` is stdlib-only and root-owned, and is copied into the L3 stage of Phase 2's `docker/factory.Dockerfile` (File 21).
  - **M8**: this phase creates `src/evals/data/af-managed-paths.json` (File 6). Phase 5 reads it for its admission collision check.
- Moved OUT of design phase 4:
  - The managed-settings additions (`switchModelsOnFlag:false`, `disableClaudeAiConnectors:true`, `autoContinueAtUsageLimit:false`), the bare remote built with `git clone --bare` + `remote set-head`, and the need to launch with `--var default_branch` are all **Phase 2** (M6). This phase's runner only passes the flag and asserts `origin/HEAD` before launch.
  - The usage canary and the `limit_breaker` breaker are **Phase 6** (design-doc L477).
  - The `claude -p` fault fixtures for that canary are **Phase 6**, captured with this phase's fault proxy (M15).
  - The grade record and C1 are **Phase 4**.
  - `gh` stand-in caller logging is dropped: `gh` calls are counted from transcript Bash `tool_use` only (M2).

**File 1: `src/evals/parsers.py`** (new)
- **new file**: layer 1; imports `schema` only. It reads native step records, transcript trees, the telemetry report, the recovery log, the fidelity log and the mail inbox JSON. Everything is keyed by version, and a shape it has no fixture for is refused, never read as zero (design-doc L751, data.md L121-123).
```python
class FormatUnknown(Exception): reason = "format-unknown"      # .detail: version, record type or key path
FORMATS: dict[str, dict]   # {"2.1.322": {record_type: [required key paths]}}; equals tests/fixtures/transcripts/2.1.322/key-shapes.json
def step_records(lines) -> list[dict]          # only v == 1 ($A/internal/telemetry/event.go:6); "" and 0 count as absent (phase-4.md G18)
def transcript_tree(root) -> Tree              # <slug>/<session>.jsonl, <session>/subagents/agent-<id>.{jsonl,meta.json}, <session>/tool-results/*
def session_version(records) -> str            # only from assistant|user|api-request|attachment|system (G5); none -> FormatUnknown
def split_grader_sessions(tree) -> tuple[list, list]   # entrypoint prefix "sdk" = fidelity-gate grader session (G6)
def requests(session) -> dict[str, dict]       # keyed by distinct api-request.id
def responses(session) -> dict[str, dict]      # keyed by distinct requestId; usage read once per requestId (assistant records are per content block, G8)
def tool_spans(session) -> list[Span]          # tool_use -> tool_result timestamps; Bash input.command kept for identity
def limit_hit(record) -> LimitHit | None       # usage-limit / auth / api-error shapes of the 2.1.322 fixtures (G15)
def report_json(text) -> dict                  # state must be ok|degraded, else FormatUnknown("report-error") (G9)
def recovery_log(lines); fidelity_log(lines); mail_inbox(text)   # keys of recovery.go:300-320, mail/types.go:23-33
```
- An unknown record type, a missing required key on a known type, or a version not in `FORMATS` raises `FormatUnknown`. The `rules` classifier maps that to `invalid` with reason `format-unknown`.

**File 2: `src/evals/identity.py`** (new)
- **new file**: layer 2; imports `schema` and `parsers`. It says what ran, read from the run's own records (api.md L150-151, L157-160).
```python
def identity(b: BundleView, requested: Requested, prices: PriceTable) -> Observed
def validity(o: Observed, requested: Requested) -> list[Reason]
def comparable(a: Observed, b: Observed, factor: str) -> list[Mismatch]   # driven by data/hold-constant.json
def busy_time(tree, busy_silence_s: int) -> int                           # ms
def volume(tree, prices: PriceTable) -> Volume                            # raises UnknownModelPrice
def host_fields(host_facts: dict, image_platform: str) -> dict            # host_os, host_arch, emulated, cpu_count
def agent_tool_calls(tree) -> ToolCalls                                   # web tools, mcp__ tools, gh subcommands
```
- **`instance_start`** supplies `agent`, `af_version`, `af_commit`, `checkout_commit`, `tokenomics_state`, and `input_digest`. `input_digest` is read from the key `sling_digest` only (phase-4.md #12).
- **String shapes** (Phase 2's `validate` kinds): `af_version` is stored as af's version token (for example `v0.5.0-1-g54e6f11`, an id), never the `af version …` line, which has spaces. `host_fields` lowercases `EVALS_HOST_OS`, so `host_os` is the enum `linux|darwin`, the form Phase 4's grade record uses. `host_arch` is an id.
- **`formula_digest`** comes from both `instance_start` and `instance_end`; start ≠ end gives `void` with reason `formula-digest-changed` (data.md L128).
- **`base_commit`** comes from `instance_end` only (G18).
- **`claude_code_version`** comes from the transcript `version`, cross-checked with `step_end.host_version` where present (G4).
- **Main-session model**: `params.model` on every request of the agent's main sessions must be the requested profile's model id, else `void model-mismatch`. Grader sessions are excluded from this check (G6).
- **`subagent_models`** is `{model id: request count}` over the sub-agent files.
- **`effort_levels`**: `params.output_config.effort` on every request must equal the requested effort, else `void effort-mismatch`. The step-record `model` and `effort_level` are cross-checks only (G19).
- **Speed** is an allow-list over every response (distinct `requestId`) of every session: main, sub-agent and grader. `message.usage.speed` must be `standard`. A missing value, any other value, or `responses checked != distinct requestId responses in the tree` gives `invalid speed-unverified` (gap 7 L201-206; G8: count responses, not requests).
- **Thinking**: a missing `output_tokens_details` adds 1 to `thinking_unmeasured` and never invalidates (G7).
- **Counts**:
  - `sessions` is the distinct session ids in the agent's project dir, including a post-`instance_end` respawn (G26).
  - `handoffs` is the session changes at step boundaries.
  - `respawns` comes from recovery-log entries attributed by agent + time window (G17).
  - `compactions` comes from the report rows' `compacted_mid_step`.
  - `interventions` is the user records whose text equals the nudge literal at `$A/internal/cmd/watchdog.go:139`, vendored with the pin (G16).
  - `recovered_retries` is retry records followed by a successful response.
- **`busy_time`** is the union over all sessions of [request record ts, last response ts of that request] and [tool_use ts, tool_result ts]. Any sub-span longer than `busy_silence_s` with no transcript record is removed (design-doc L588-589).
- **`volume`**:
  - `output_tokens`: sum over distinct responses.
  - `thinking_tokens`: from `output_tokens_details`.
  - `subagent_tokens`: sum over the sub-agent files.
  - `requests`: distinct `api-request.id`.
  - `list_price`: sum of tokens × price per model id per token class, plus `price_table_id`.
  - Every model id seen in any session must be in the table, including the grader's haiku model; otherwise `UnknownModelPrice` (scale.md L189-190).
- **`comparable`** compares every field that `hold-constant.json` lists across all trials of a comparison (af checks constancy within an arm only: phase-4.md "Hold-constant"). The factor under test is the single exemption. Each mismatch names its field (gap 13 L333-336). The sub-agent model id sets must be equal (gap 6 L172-173), and hosts are never mixed (design-doc L832).
- **`agent_tool_calls`** works on Bash `tool_use` `input.command` only (M2, G1), with the regex ``(?:^|[\s;&|(`])gh\s+(\S+)(?:\s+(\S+))?``.
  - Allowed pairs are `pr create` and `--version`. The stand-in answers `--version` (phase-2 G5).
  - Any other pair gives `invalid gh-call`.
  - Tool names `WebSearch` and `WebFetch` give `invalid web-tool`; any `mcp__*` gives `invalid mcp-tool`.
  - Any non-zero `message.usage.server_tool_use` counter gives `invalid web-tool`, because web search runs on the provider's side (design-doc L269-271).
- Proposed reading (for human outline review): every web-tool, `mcp__`, non-`pr create` `gh` and forbidden-reference hit is status **`invalid`**, not `void`. This follows design-doc L316-318, data.md L86-87 and M2, against L270-271, L498 and L111 (phase-4.md #17, phase-3.md D7). The fixed test name `test_forbidden_refs_scan_voids` (L111) is kept, and the test asserts `invalid` with reason `forbidden-ref`.

**File 3: `src/evals/rules.py`** (modify — created by Phase 2)
- **imports**: add `evals.identity`. Phase 2's `rules` took comparability as input (phase-3.md D6), and rules imports only `identity` and `schema` (design-doc L504-506). Phase 2's `test_layering_imports` asserts "`rules` imports no `identity`". This phase updates that assertion in place to "`rules` imports only `identity` and `schema`, never `settings`", so the test does not fail here and no second layering test is added.
- **`classify_end(sig: EndSignals, *, gap_bound_s: int) -> EndClass(status, reasons, end_signal)`**: the caller (`runners.run_trial`) passes `gap_bound_s` from settings. `rules` takes no `Settings` object, as in Phase 2 File 14. It is the end-of-trial classifier over the five signals (design-doc L322-338). Its inputs are these signals plus the findings from `identity.validity`, `agent_tool_calls` and the forbidden-reference scan. All reasons are kept, and the status comes from the first rule that matches:
```text
1 launch refused before instance_start        -> invalid  refused-configuration (gap 6 L174-176)
2 bundle sealed but not complete              -> invalid  incomplete-bundle (data.md L157-158)
3 parser FormatUnknown                        -> invalid  format-unknown
4 transcript != monitor mirror                -> invalid  transcript-mirror-mismatch (design-doc L318)
5 monitor usage_limit|auth|api_error; infra-class respawn; container loss
                                              -> invalid  infra:<class> (+ limit_type)
6 speed-unverified|web-tool|mcp-tool|gh-call|forbidden-ref -> invalid <reason>
7 model|effort|formula-digest|held-constant mismatch       -> void <reason>
8 monitor kill                                -> interrupted
9 gap_max_s > gap_bound_s over [instance_start, end-signal ts] -> invalid infra:gap
10 instance_end                               -> finished  end_signal=instance_end (over_cap_ms recorded)
11 pr create recorded, no instance_end        -> finished  end_signal=pr_create (gap 9 L244-245)
12 task-class supervisor mail                 -> finished  end_signal=supervisor_mail (graded on whatever diff exists)
13 infra-class supervisor mail                -> invalid   infra:escalation
14 monitor cap (hard ceiling), busy           -> finished  end_signal=cap, over_cap censored (scale.md L181-182)
15 monitor stall                              -> invalid   infra:stall (scale.md L182-183)
16 anything else                              -> invalid   unclassified-end (allow-list, data.md L90)
```
- A step-boundary hand-off and a recovered retry are counted on the record and never invalidate (design-doc L329).
- **`gap_ok(spans, gap_bound_s) -> bool`**: the `finished` gap check (design-doc L312-314, L498).
- Proposed reading (for human outline review): a gap is an interval with neither a request in flight nor a tool running. This is the same busy definition as design-doc L588, so a long test-suite run does not trip it (phase-7.md D-12/H-6). `gap_bound_s` = `stall_s`, because the monitor tears down any longer idle period anyway.
- Proposed reading (for human outline review): rules 11-12 extend the allow-list at design-doc L312-313. A task escalation is "an agent outcome, graded on whatever diff exists" (L329-330, gap 9 L248-250), and a PR with a failed final `af done` is a delivered result (gap 9 L244-245). Without these two rules both would fall to rule 15.
- **`end_class_table(formula_text: str, prior: dict | None) -> dict`**: extracts the `af mail send supervisor -s "<subject>"` literal at each site and records the site by step id, never by line (gap 13 L336). A subject already present in `prior` keeps its class. A new subject gets `unclassified`, and `configs.admit` refuses a table holding any `unclassified` entry (design-doc L336-338).
- **`subject_class(subject, digest) -> str`**: longest-prefix match over the formula table plus `af_subjects`. A subject that matches nothing gives `unclassified` and is treated as `infra:escalation`.

**File 4: `src/evals/data/end-classes.json`** (new)
- **new file**: the subject-class table keyed by formula digest. There is one table at this phase: the sha256 of the pinned `$S/fable-implement.formula.toml` (`$A/internal/cmd/improvement.go:320`), computed from the L3 store copy, never from a tracked copy.
```json
{"v": 1, "af_pin": "54e6f114fd54ee3555d34593c11331fd14f6208d",
 "tables": {"<64-hex formula_digest>": {"formula": "fable-implement",
    "subjects": [{"step": "<step id>", "subject": "<literal>", "class": "task|infra|notice"}]}},
 "af_subjects": [{"prefix": "WATCHDOG:", "class": "infra"}, {"prefix": "RECOVERY HALTED:", "class": "infra"},
                 {"prefix": "RECOVERY:", "class": "counted"}, {"prefix": "GUARD: Formula completion blocked", "class": "agent"},
                 {"prefix": "WORK_DONE", "class": "done"}]}
```
- Classes follow gap 9 L248-250. HELP and ESCALATION about the task (unclear requirements, consensus failed, contradictions, implementation or review failing) are `task`. Failures of the harness or of `gh` (bead unreadable, issue link, `pr create` printed no URL, PR body, PR lock) are `infra`. `NOTICE: Main has failing tests` (`$S:326`) is `notice`, which is non-terminal and sets `preflight_path`.
- The af subjects come from phase-4.md #19.

**File 5: `src/evals/data/hold-constant.json`** (new)
- **new file**: lists the 16 pinned af check names in source order, `distinct_runs, arm_size, formula_matches, run_completion, steps_closed_constant, measured_steps_cover_closed, af_commit_constant, model_constant, host_version_constant, checkout_commit_constant, input_digest_constant, input_digest_verified, base_commit_matches_checkout, formula_digest_constant, tokenomics_state_per_arm, nesting_comparable` (`$A/internal/cmd/telemetry_compare.go:41-58`). It also gives each name's disposition and the project's own fields (gap 13 L326-329).
```json
{"v": 1, "af_pin": "54e6f114fd54ee3555d34593c11331fd14f6208d", "af_source": "internal/cmd/telemetry_compare.go",
 "af_checks": ["distinct_runs", "...16 names in order..."],
 "dispositions": {"af_commit_constant": {"field": "observed.af_commit"}, "arm_size": {"owner": "plan"}, "...": {}},
 "project_fields": ["observed.claude_code_version", "observed.model", "observed.subagent_models", "observed.effort_levels",
   "grade.harness_version", "grade.dataset_revision", "grade.image_digest", "conditions.host.host_arch",
   "conditions.host.emulated", "conditions.lanes", "conditions.construction", "volume.price_table_id"]}
```
- Every af check has exactly one disposition: a field `comparable` compares, or an owner (`plan`, `rules`) that enforces it elsewhere.
- Every `project_fields` path names a field some record carries. `grade.*` resolves to the `grader` block of the grade Phase 4 selects (Phase 4 File 1 grade record: `harness_version`, `dataset_revision`, `image_digest`). The item image digest of gap 13 L326-327 is therefore `grade.image_digest`. The `conditions.*` paths are File 12's.

**File 6: `src/evals/data/af-managed-paths.json`** (new — M8)
```json
{"v": 1, "af_pin": "54e6f114fd54ee3555d34593c11331fd14f6208d",
 "always_excluded": [".agentfactory/", ".runtime", "todos/fable-implement/"],
 "excluded_if_untracked_at_start": ["AGENTS.md", "CLAUDE.md", ".claude/"],
 "sources": {".agentfactory/": "internal/cmd/install.go:1608-1645", ".runtime": "internal/worktree/worktree.go:56-60",
             "todos/fable-implement/": "fable-implement.formula.toml step intake (mkdir at L369)"}}
```
- `always_excluded` entries are prefixes from the repository root. `excluded_if_untracked_at_start` entries match a path component at any depth, because the exclude lines are unanchored (G12). They are excluded only when the starting tree (`git ls-tree -r --name-only <start_commit>`) does not track that path. `collect` records the count of excluded paths on the trial.
- Phase 5 reads the same file to refuse items whose repository tracks an `always_excluded` path (phase-6.md G1).

**File 7: `prices/<YYYY-MM-DD>.json`** (new)
- **new file**: the tracked, versioned list-price table (design-doc L121, integration.md L308, scale.md L188-190).
- Shape: `{"v":1, "id":"<YYYY-MM-DD>", "source":"<provider public pricing URL>", "retrieved":"<YYYY-MM-DD>", "unit":"usd_per_mtok", "models":{"<model id>":{"input":..., "output":..., "cache_read":..., "cache_write_5m":..., "cache_write_1h":...}}}`.
- Values are copied from the provider's public list. It holds an entry for every model id that the pinned `models.json` profiles resolve to, plus the fidelity grader's haiku model (G6).
- Unit tests use `tests/fixtures/prices/test-prices.json`, so no AC depends on real prices.

**File 8: `src/evals/monitor.py`** (new — M7)
- **new file**: a single stdlib-only file. It imports nothing from `evals`, because it runs as root inside the trial container (G23). The runner starts it detached as root:
```text
python3 -I -S /opt/evals/monitor.py --factory-root <F> --agent <agent> --agent-user <user> --claude-config-dir <dir>
  --interval-s 15 --stall-s 900 --cap-s <cap> --ceiling-s <cap*hard_ceiling_factor> --infra-block-s <infra_block_minutes*60>
  --post-end-grace-s 120 --state-dir /var/lib/evals-monitor
```
- `--cap-s` and `--ceiling-s` are both given or both absent. They are absent when `run_trial` gets `cap_s=None` (File 9), and then step 5 never fires.
- Each interval it does the following:
  1. **Mirror**: copy the new bytes of every file under `<dir>/projects/`, including new session dirs (G26), plus `<F>/.agentfactory/telemetry/steps/*.jsonl`, the agent's `.runtime/fidelity_log.jsonl` (removed with the worktree on success, G2), the `gh` stand-in log (agent-writable, phase-2 G6) and `<F>/.runtime/recovery_log.jsonl`. They go into `<state-dir>/mirror/` (root, 0700). A file that shrank, or whose mirrored prefix changed, is listed in `mirror_divergence`.
  2. **Detect**: parse new transcript lines with the same 2.1.322 shapes as `parsers.limit_hit`. A unit test checks parity on every fixture.
  3. **Done**: on `instance_end`, wait until every `claude` process has exited, including the grader `claude -p` run at the final Stop (G6). The wait is bounded by `post_end_grace_s` (G11).
  4. **Stall**: `stall` when no mirrored file grew, no request was in flight and no tool was running for `stall_s`. A request in flight with no new byte for `infra_block_s` gives `api_error` (a stalled first byte).
  5. **Cap**: past `cap_s`, record `cap_reached_at` (non-terminal); at `ceiling_s`, `cap`.
  6. **Kill**: SIGTERM from the runner gives `kill`.
- **Teardown**: this runs on every status except done, and on done when the grace period expired. Send SIGTERM, then SIGKILL after 10 s, to every process owned by the agent user (scan `/proc/<pid>/status` `Uid`). That covers the tmux server, the claude sessions and `af watchdog`. Then do a final mirror pass, then write the status.
- **Status file**: written atomically (temp file in the same dir, then `os.replace`) to `<state-dir>/status.json`, root 0600. It holds key names and closed values only, no message text:
```json
{"v": 1, "status": "done|usage_limit|auth|api_error|stall|cap|kill", "limit_type": "session|weekly|unknown|null",
 "detected_at": "<RFC3339>", "evidence": {"file": "<path under projects/>", "line": 0}, "instance_end_at": null,
 "cap_reached_at": null, "grace_expired": false, "mirror_divergence": [], "interval_s": 15}
```
- **Limit type**: `rate_limit_type` `five_hour` → `session`; `seven_day`, `seven_day_opus` and `seven_day_sonnet` → `weekly`; anything else → `unknown` (G15).
- Proposed reading (for human outline review), the stall threshold vs the watchdog's 300 s (phase-4.md #8, phase-7.md D-19):
  - `stall_s` = 900 s. That is above the 300 s silence timeout (`$A/internal/cmd/watchdog.go:119`), so the watchdog's nudges at roughly 300 s and 600 s act and are counted as `interventions` before a stall is declared (scale.md L174-176, C-T-5).
  - "Teardown before a watchdog nudge can act" (design-doc L306, L349-350) applies only to `usage_limit`, `auth` and `api_error`. These are acted on within one 15 s interval, which is under the watchdog's 30 s tick (`watchdog.go:40`) and far under 300 s, so usage-limit teardown always happens before any nudge.

**File 9: `src/evals/runners.py`** (new)
- **new file**: layer 4. `AfSling` implements the `Runner` protocol (api.md L137-141). Every container call goes through Phase 2's `runtime` exec wrapper. Agent-user calls run with cwd `<F>` and an environment without `AF_ROLE` (G10).
```python
class AfSling:
    def launch(self, env: TrialEnv, slot: TrialSlot) -> RunHandle
    def wait(self, h: RunHandle, cap_s: int, stall_s: int) -> RunEnd
    #   RunEnd.reason: instance_end | over_cap | stall | infra:<usage_limit|auth|api_error|container_loss> | interrupted | refused
    def collect(self, h: RunHandle) -> Collected          # evals.collect.collect
def run_trial(env, slot, s: Settings, secrets: list[bytes], *, cap_s: int | None = None) -> TrialOutcome
    # launch -> wait -> reports -> collect+seal -> constructor.destroy. cap_s goes to wait() and to the monitor's
    # --cap-s / --ceiling-s (cap_s * hard_ceiling_factor). None (this phase's spikes and container tests) starts the
    # monitor without the two cap flags; stall, limit and kill detection still apply. Phase 5 wires the
    # per-(agent, item) cap from items.cap_for (phase-5.md File 2, pilot "Execution"), and Phase 6's cycle passes it the same way.
af_sling = AfSling()      # the module-level runner later phases call as `runners.af_sling` (design-doc L296 runner name)
```
- **`launch`** takes the `Trial` that Phase 2's `constructor.start` returned (factory built, assertions and egress probe passed). It owns no second launch path:
  1. Pre-checks:
     - `git -C <F> symbolic-ref --short refs/remotes/origin/HEAD` = `origin/<default_branch>` (G3; Phase 2 builds the remote, M6);
     - `af telemetry status --json` reports recording on (G24);
     - `input_digest` = `constructor.input_digest(item_id, start_tree, task_digest)` (data.md L30-32) matches `^[0-9a-f]{64}$` (G24). `start_digest` is not passed to `af`: it stays on the record's `requested` block, and the input digest must be equal across the configurations of an item (Phase 2 `test_input_digest_same_across_configurations`, `input_digest_constant`).
  2. Start the monitor as root, detached, before any agent process exists.
  3. Call Phase 2's `constructor.launch(trial, agent=..., profile=..., input_digest=..., branch=..., task=<scrubbed task>)`. It starts the watchdog as the agent user (a tmux session running bare `af watchdog`, as `$A/internal/cmd/up.go:537-541` does: posture A, integration.md L280). Then it runs `af sling --agent <agent> --model <profile> --input-digest <input_digest> --var default_branch=<branch> "<scrubbed task>"` (`constructor.launch_line`, design-doc L305, M6) and `assert_session_env`. `--accept-window`, `--reset` and `--caller` are never passed. If the watchdog cannot start (S3), `constructor.launch` records posture B (File 11; design-doc L761).
  4. A non-zero exit before any `instance_start` returns `RunEnd(reason="refused", refusal="window|digest|other")` (G24, gap 6 L174-176).
- **`wait`** reads `status.json` through exec every `monitor_interval_s` and maps the monitor status to `RunEnd.reason`: done → `instance_end`, cap → `over_cap`, stall → `stall`, usage_limit/auth/api_error → `infra:<class>`, kill → `interrupted`, container gone → `infra:container_loss`.
- **After `wait`**:
  - run `af telemetry report --agent <a> --json` for each agent with step records, and `af telemetry status --json`;
  - run `af mail inbox --json` with cwd `<F>/.agentfactory/agents/supervisor`, then with cwd `.../manager` (phase-4.md #19, G10). Fall back to `AF_ROLE=<identity>` from `<F>` if the cwd form fails;
  - mail bodies go into the bundle only and never into a tracked record.
- **Order** (AC-6.2(vi), integration.md L111-114): collect and seal, then `constructor.destroy`. No Claude Code process is started after `wait` returns. When a residual secret is found there is no destroy: the factory is kept and listed, and `HarnessFault` is raised (exit 3 path, design-doc L533-534).

**File 10: `src/evals/collect.py`** (new)
- **new file**: layer 4.
```python
def collect(env, h, end: RunEnd, item, secrets: list[bytes]) -> BundleManifest
def delivered_diff(env, start_commit: str, managed: dict) -> Diff     # patch, source, delivered_ref, excluded_paths, default_branch_head_before/after
def compare_mirror(staged_dir, mirror_dir) -> list[str]                # mismatching paths
def scan_forbidden(staged_dir, forbidden_refs: list[str]) -> list[Hit]
def seal(staged_dir, out_path) -> BundleManifest
```
- **Members** (data.md L142-153, design-doc L580-585):
  - `steps/*.jsonl` for every agent;
  - `report.<agent>.json`;
  - `transcripts/<project dir>/...`, the whole tree with `subagents/` and `tool-results/`;
  - `formula/<name>.formula.toml`, the store copy read after `instance_end`;
  - `runtime/`: recovery log, fidelity log (from the mirror), `telemetry-status.json`, `mail.supervisor.json`, `mail.manager.json`;
  - `delivered/diff.patch`, `delivered/gh.log` and `delivered/pr-create.json`, both from the mirror copy of the stand-in log;
  - `mirror/`;
  - `proxy/egress.log`, the trial's lines from Phase 2's egress proxy;
  - `start-spec.json`;
  - `manifest.json`.
- **Raw root**: `<raw>` is the `EVALS_RAW_DIR` setting (Phase 1, default `<checkout>/var/raw`), the same root Phase 4 uses. For a private item it is `<pro>/raw`, where `<pro>` is `settings.pro_data_dir()`. No module other than `settings` names the env variable (Phase 1 AC 5).
- **Streaming**: each member is streamed out with `tar -cf - -C <dir> <paths>` through `runtime` exec into `<raw>/.staging/<trial_id>/`, never `/tmp` (rename across filesystems, phase-3.md H4).
- **Diff source** (G2):
  - Worktree removed (success path): diff `<start_commit>..<delivered ref>` in the in-container bare remote. The delivered ref is `refs/heads/af/<agent>-<worktree_id>` if present, else `refs/heads/agent/<agent>`, else none, which gives an empty diff with `delivered_ref=none`.
  - Worktree survived (escalation or dirty tree, `done.go:928-931`): diff from the worktree's tree including uncommitted and untracked work, built with a temporary `GIT_INDEX_FILE` so the agent's index is untouched. `delivered_diff` sets `GIT_INDEX_FILE` in the env of its own git calls, on top of the env it is given. Phase 1's `tests/unit/gitenv.py` drops that variable, so a unit test that passes the gitenv env still exercises the temporary index.
  - Paths are excluded according to `af-managed-paths.json`.
  - `default_branch_moved` = the bare remote's default ref ≠ `start_commit` (phase-4.md #13).
  - `preflight_path` ∈ `green | notice | quick_fix_push`, from the `NOTICE` mail and the moved ref (`$S:315`, step `preflight-tests`).
- **Mirror check**: every mirrored file must be byte-equal to the collected one. Any difference, or any entry in `mirror_divergence`, gives `transcript-mirror-mismatch`.
- **Redaction** is done per member before compression with `privacy.redact`, followed by a second scan (security.md L189-192, design-doc L849). The manifest records `secrets_redacted`. A residual hit raises `ResidualSecret`: the bundle is not sealed.
- **Forbidden references**: the item's `forbidden_refs` are matched as whole tokens over every record type, plus `tool-results/`, the `gh` log and the proxy log (G21, security.md L123).
- **Seal**:
  - Write `<raw>/<cycle>/<trial_id>.tar.xz` through Phase 2's `store.publish_file` no-clobber publish (phase-3.md H4). For a private item `<raw>` is `<pro>/raw`, the location design-doc L585-586 gives as `$EVALS_PRO_DATA/raw/`. Its read-write mount is File 23.
  - `manifest.json` = `{v, trial_id, members:[{path, bytes, sha256}], kinds_present, complete, sealed, secrets_redacted, request_records, excluded_paths, mirror_mismatch}`.
  - `kinds_present` ⊆ `steps, report, transcripts, payloads, formula`; `payloads` means at least one `api-request` record (data.md L149).
  - The archive is re-opened and every hash re-checked before `sealed: true` is written.

**File 11: `src/evals/constructor.py`** (modify — created by Phase 2)
- **Wiring to `items`, `configs` and `store`.** Phase 2 leaves this here (design-doc L916, L948):
  - `image(item, config) -> str` wraps Phase 2's `l3_image` with the item's seed tree and the configuration's formula. A `None` item means Phase 2's placeholder seed. Phase 5 changes this function for item L2/L3.
  - `start_spec(item, config, *, image) -> StartSpec` fills Phase 2's `StartSpec` from `items.load_item` and `configs.load_config` records.
  - `start` and `launch` journal `created` and `launched` through `store.Journal`.
- **Posture B** (design-doc L761, Risk Registry L761): when the `af-watchdog` tmux session does not come up within 10 s, `launch` continues without it. It sets `posture = "B"` on the `Trial`, recomputes `posture_digest` without the watchdog launch line, and the record carries `conditions.posture = "B"`. A later stall is then `invalid infra:stall` (File 3, rule 15).
- **Sudo-kept fallback** (design-doc L274-276; Risk Registry L740). Proposed reading (for human outline review): this path is used only when the newest S3 record (File 15) has `sudo: kept-immutable`.
  - `start` then uses the `KEEP_SUDO=1` L3 variant (File 21) and passes `managed_settings_ro=<checkout>/docker/trial/managed-settings.json` to Phase 2's `runtime.run`.
  - In `assert_before_launch`, the check "`sudo -n true` fails" is replaced by "`/etc/claude-code/managed-settings.json` is a read-only mount in `/proc/self/mountinfo` and its bytes equal the tracked file". Without `CAP_SYS_ADMIN` (never granted, Phase 2 File 7) root in the container cannot remount it.
  - The `sudo` state is a `posture_digest` input (Phase 2 File 8), so trials on the two postures are never comparable.
- **Fault-spike exception (G25)**: `assert_before_launch` and `assert_session_env` accept a non-empty `ANTHROPIC_BASE_URL` only when it equals the fault proxy URL of the doctor fault spike (File 16, `allow_base_url=` keyword, never set on a cycle path). Every other value still gives `billing-key-present`.
- **`destroy(env, bundle)`**: raises `Unsealed` unless `bundle.sealed` is true and the archive's member hashes re-verify against the manifest. Then it removes the trial container; the bare remote goes with it (design-doc L285-286, L309). There is no trial repository to delete, so integration.md L108 is superseded (phase-4.md #5). Then it journals `destroyed`.

**File 12: `src/evals/schema.py`** (modify — created by Phase 2)
- **trial kind**:
  - `observed`: `agent, af_version, af_commit, checkout_commit, tokenomics_state, input_digest, formula_digest_start, formula_digest_end, base_commit, claude_code_version, model, subagent_models, effort_levels, request_speeds, sessions, handoffs, respawns, compactions, started_at, ended_at, steps_closed`.
  - `speed`: `wall_ms, busy_ms, over_cap_ms, over_cap_censored`.
  - `volume`: `output_tokens, thinking_tokens, thinking_unmeasured, subagent_tokens, requests, list_price, price_table_id`.
  - `conditions`: `end_signal, reasons, fidelity_flags, interventions, recovered_retries, default_branch_head_before, default_branch_head_after, default_branch_moved, preflight_path, secrets_redacted, excluded_paths, host{host_os, host_arch, emulated, cpu_count}, posture, egress_probe{github, package_index, search}` (copied from Phase 2's `StartReport.egress_probe`), `lanes` (design-doc L575), and `construction` (enum `A|B|C`, copied from Phase 2's `StartSpec.construction`). `construction` is a hold-constant field (File 5) because trials built on different rungs are never compared (design-doc L197).
- **reason enum** (closed): `refused-configuration, incomplete-bundle, format-unknown, transcript-mirror-mismatch, speed-unverified, web-tool, mcp-tool, gh-call, forbidden-ref, infra:usage_limit, infra:auth, infra:api_error, infra:stall, infra:respawn, infra:container_loss, infra:gap, infra:escalation, model-mismatch, effort-mismatch, formula-digest-changed, held-constant:<field>, unclassified-end, interrupted`.
- **bundle manifest kind**: the fields of File 10.
- No free text anywhere (design-doc L428). No trial record exists before this phase, so these fields land at the trial kind's current `v`.

**File 13: `src/evals/configs.py`** (modify — created by Phase 2)
- **`admit`** gains three refusals:
  - `end-class-table-missing`: the configuration's formula digest is not a key of `end-classes.json` `tables`;
  - `end-class-table-unclassified`: that table holds an `unclassified` subject;
  - `price-unknown-model`: the profile's model id is not in the newest `prices/` table.
- It reads the JSON files directly and does not import `rules`, which sits in a higher layer (design-doc L288).

**File 14: `src/evals/privacy.py`** (modify — created by Phase 1)
```python
def secret_forms(secret: bytes) -> list[bytes]   # plain; base64 std + urlsafe, padded/unpadded, all 3 byte alignments; percent-encoded
def redact(data: bytes, secrets: list[bytes], patterns) -> tuple[bytes, int]   # fixed placeholder b"<evals-redacted>"
def residual(data: bytes, secrets: list[bytes], patterns) -> int
```
- The secret list is the subscription token from `EVALS_CLAUDE_TOKEN_FILE` (phase-4.md #11), plus any credential the image build baked in, such as the telemetry auth value (phase-2 G8). The patterns are `privacy`'s credential patterns.

**File 15: `src/evals/doctor.py`** (modify — created by Phase 1; Phase 2 added S1/S2/S5)
- **`--deep`** adds three spikes:
  - **S3**: one small trial on Phase 2's placeholder L3, run to `instance_end`. It covers:
    - the format canary: key sets of every record type, including a sub-agent transcript, compared with `parsers.FORMATS`;
    - a probe per managed-settings key (design-doc L272-274);
    - supervisor identity selection (L325-327);
    - the watchdog without `af up`;
    - `instance_end.base_commit` present, and `instance_start.sling_digest` = the passed digest;
    - the `sudo` removal (design-doc L274-276). The trial runs on the no-sudo L3. If `af` or a formula step fails for lack of `sudo`, S3 re-runs on the `KEEP_SUDO=1` variant with the read-only managed-settings bind (File 11). The record carries `sudo: removed|kept-immutable|fail`. `fail` makes `result: fail`, so no cycle runs: Phase 6's `run` stops with exit 2 when a spike it needs fails (design-doc L609).
  - **S4**: delivery through the stand-in on the local remote. It records which `gh` argv the host itself issues, which decides G1.
  - **Fault-injection spike**: the five modes of File 16.
- Doctor scrubs the captures mechanically. Free text and record ids are replaced, `session-owner` uuids are replaced, and `privacy.redact` runs. The scrubbed candidates go to `var/spikes/<pin>/fixtures/`. The committed copies live in `tests/fixtures/transcripts/2.1.322/`.
- Spike records are `var/spikes/<pin>/{S3,S4,fault}.json`, in Phase 2's spike-record format.

**File 16: `tests/instrument/fault_proxy.py`** (new)
- **new file**: a stdlib HTTP proxy.
```text
python3 -I -S tests/instrument/fault_proxy.py --listen 0.0.0.0:8080 --upstream https://<provider host>
  --mode overload|usage_limit:five_hour|usage_limit:seven_day|auth|stall_first_byte|drop_stream --after <n requests> --log <path>
```
- It passes the first `n` requests through, then injects the fault. It logs the injection time used by the teardown-interval test.
- It is used only on the doctor spike path, never in a trial record. The spike `StartSpec` carries `ANTHROPIC_BASE_URL`, which `configs.admit` refuses in a profile (M1) and which Phase 2's assertions must allow only on that spike path (G25).

**File 17: fixtures** (new)
- `tests/fixtures/transcripts/2.1.322/`:
  - `MANIFEST.json`: per file, `origin` ∈ `synthetic | s3-canary | fault-proxy`;
  - `key-shapes.json`: the required key paths per record type;
  - `synthetic/`: one-speed-missing, one-speed-unknown, missing `output_tokens_details`, grader `sdk` session, in-flight tail, per-content-block responses, planted secret in plain/base64/URL form inside `assistant`, `api-request-blob` and a `tool-results/` file, forbidden ref, `gh issue view` Bash call, WebSearch call, limit/auth/overload records;
  - `captured/`: the scrubbed S3 and fault-spike output.
- The usage-limit fixture stays `synthetic` until a captured one exists (gap 36 L836-837).
- `tests/fixtures/prices/test-prices.json`.
- `tests/fixtures/factory-trees/`: synthetic trial-factory trees for a success path (worktree removed, pushed branch on the bare remote) and an escalation path (worktree with uncommitted work, tracked `AGENTS.md` change).
- `tests/fixtures/formulas/synthetic-formula.toml`: not an agentfactory file, used for the table generator.

**File 18: unit tests** (new; tier `unit`, stdlib `unittest`)
- `tests/unit/test_parsers.py`: `test_unknown_transcript_version_refused`, `test_missing_required_key_refused`, `test_version_read_only_from_versioned_types`, `test_grader_sessions_split_by_entrypoint`, `test_responses_deduplicated_by_request_id`, `test_report_error_state_refused`, `test_step_records_schema_v1_only`, `test_formats_match_key_shapes`, `test_fixtures_carry_no_private_values`.
- `tests/unit/test_identity.py`: `test_unknown_or_missing_speed_invalidates`, `test_missing_thinking_details_is_unmeasured`, `test_speed_count_uses_responses_not_requests`, `test_instance_records_field_placement`, `test_formula_digest_change_voids`, `test_main_model_mismatch_voids_grader_excluded`, `test_busy_time_on_synthetic_transcript`, `test_volume_and_price_table`, `test_unknown_model_price_is_refusal`, `test_comparable_names_each_held_constant_field`, `test_comparable_voids_across_construction_rungs` (a rung-A and a rung-C trial of one item give a `conditions.construction` mismatch; design-doc L197), `test_hold_constant_lists_sixteen_pinned_checks`, `test_host_fields_on_record`, `test_gh_calls_counted_from_bash_tool_use`.
- `tests/unit/test_end_classifier.py`: `test_precedence_blocking_infra_invalidates`, `test_recovered_retry_and_handoff_counted_not_invalid`, `test_task_escalation_is_graded_outcome`, `test_pr_create_without_instance_end_is_finished`, `test_ceiling_busy_is_finished_censored`, `test_stall_is_invalid`, `test_gap_over_bound_not_finished`, `test_unclassified_end_not_finished`, `test_forbidden_refs_scan_voids`, `test_web_tool_mcp_and_gh_calls_invalidate`, `test_subject_table_covers_af_subjects`, `test_admit_refuses_without_end_class_table`, `test_refused_launch_is_refused_configuration`.
- `tests/unit/test_monitor.py`: `test_monitor_imports_stdlib_only` (an AST check against `sys.stdlib_module_names`), `test_limit_detection_matches_parsers`, `test_limit_type_session_vs_weekly`, `test_stall_only_after_stall_s`, `test_done_waits_for_grader_processes_with_bounded_grace`, `test_mirror_flags_rewritten_prefix`, `test_status_file_has_no_free_text`.
- `tests/unit/test_runners.py`: `test_launch_argv_never_accept_window_or_reset`, `test_input_digest_must_be_64_lowercase_hex`, `test_runend_mapping`, `test_collect_seal_then_destroy_order`, `test_mail_read_as_supervisor_and_manager`, `test_exec_env_has_no_af_role`, `test_posture_b_when_watchdog_does_not_start` (fake runtime: no `af-watchdog` session within 10 s gives `posture = "B"`, a `posture_digest` without the watchdog line and `conditions.posture == "B"`; Risk Registry L761).
- `tests/unit/test_collect.py`: `test_diff_from_bare_remote_when_worktree_removed`, `test_diff_from_worktree_on_escalation_including_uncommitted`, `test_managed_paths_excluded_tracked_agents_md_kept`, `test_default_branch_moved_from_bare_remote`, `test_injected_secret_is_redacted_in_all_encodings` (asserts no form survives and `secrets_redacted == 3` in the manifest and in `conditions`), `test_residual_secret_is_a_fault`, `test_redaction_covers_every_record_type_and_tool_results`, `test_transcript_mirror_mismatch_invalidates`, `test_incomplete_bundle_invalid`, `test_manifest_hashes_verified_before_sealed`, `test_bundle_is_compressed` (design-doc L124, AC-6.1 (v)). That last test checks that `collect.seal` writes exactly one `<trial_id>.tar.xz` per attempt, that the file starts with the xz magic bytes `FD 37 7A 58 5A 00`, and that it opens with `tarfile.open(mode="r:xz")`.
- `tests/unit/test_destroy.py`: `test_destroy_refuses_unsealed_bundle`.

**File 19: container and seed tests** (new)
- `tests/container/test_trial_run.py`:
  - `test_bundle_has_five_kinds`: one small trial ends sealed and complete with `kinds_present` of size 5. The trial record's `observed` block is non-empty for every field. The runtime lists no container with the trial's label.
  - `test_trial_record_carries_af_commit` (design-doc L95);
  - `test_monitor_root_owned_in_l3`: `/opt/evals/monitor.py` has uid 0, and the agent user cannot write `/var/lib/evals-monitor`.
- `test_fast_mode_forced_off_in_session_env` and `test_web_tools_denied` (design-doc L115, L111) are Phase 2's tests in `tests/container/test_trial_factory.py`. They are extended in place to run on this phase's full trial: the session env check covers every `claude` process the trial starts, and the deny check reads this phase's transcript tree. They are not defined a second time here, so one test carries each name (as Phase 1 and Phase 2 do for `test_af_calls_only_in_runtime_exec`).
- `tests/container/test_format_canary.py` (S3): `test_format_canary_key_shapes`, `test_format_canary_subagent_transcript`, `test_format_canary_supervisor_identity`, `test_format_canary_watchdog_without_af_up`, `test_format_canary_instance_record_fields`, `test_format_canary_sudo_posture` (the S3 record's `sudo` value is `removed` or `kept-immutable`, and with `kept-immutable` the managed file is a read-only mount the agent user cannot change even with `sudo`).
- `tests/container/test_delivery.py` (S4): `test_delivery_through_gh_stand_in`. The pushed branch is on the bare remote, the stand-in log holds the `pr create` argv, the transcript's Bash `gh` calls are only `pr create`, and the host-issued `gh` calls are recorded.
- `tests/container/test_fault_injection.py`:
  - `test_usage_limit_teardown_within_interval`: status `usage_limit`; `limit_type` ∈ {session, weekly}; `detected_at` minus the proxy's injection time ≤ `interval_s`; `tmux ls` as the agent user fails; no nudge record in the transcript.
  - `test_fault_classes_classified`: an overload that recovers is counted and is not invalid; auth gives `infra:auth`; a stalled first byte and a dropped stream are classified; the committed fixtures equal the captured key shapes.
- `tests/container/test_isolation.py`: six methods, `test_isolation_canaries_later_ref`, `test_isolation_canaries_earlier_output`, `test_isolation_canaries_vault_note`, `test_isolation_canaries_mail`, `test_isolation_canaries_telemetry_record`, `test_isolation_canaries_upstream_fix_fetch` (design-doc L111, L856). Together they enforce the frame-lift invariant (design-doc L168, Phase 2 File 8): nothing a trial can write is readable by another trial.
  - The canaries are planted in factory 1 through exec only, with no model session.
  - Factory 1 is destroyed, then factory 2 is started from the same L3.
  - The probes are `git rev-list --all`, `<config dir>/projects`, `.agentfactory/memory/`, `af mail inbox --json` for every identity, and `.agentfactory/telemetry/steps/`. Each finds 0 hits.
  - A fetch of the upstream fix is refused.
- `tests/container/test_drift.py`:
  - `test_hold_constant_matches_pinned_af_checks`: parses `internal/cmd/telemetry_compare.go` in the pinned clone used for Phase 2's L0 build, with the regex `^\s+compareCheck[A-Za-z]+\s+=\s+"([a-z_]+)"`, and compares the ordered list with `af_checks`.
  - `test_end_class_table_matches_formula`: the subjects of the L3 store copy, read through `end_class_table`, equal the committed table.
- `tests/seed/test_busy_time.py`: `test_busy_time_matches_private_table` (design-doc L120, L590). It reads the private table through `settings.pro_data_dir()` (C-SEED-6) and is skipped when that is unset.

**File 20: `src/evals/settings.py`, `evals.toml`** (modify — created by Phase 1)
- **values** (M17: set by the phase that first reads them):
  - `stall_s = 900`, `gap_bound_s = 900`;
  - `hard_ceiling_factor = 2.0`, provisional;
  - `infra_block_minutes = 10` if Phase 1 left it without a value.
- **new names**: `monitor_interval_s = 15`, `post_end_grace_s = 120`.
- Proposed reading (for human outline review): `busy_silence_s` takes the provisional tracked default 300, the watchdog's own silence timeout. The design's default is "the seed data's value" (api.md L272), which is private. The seed-tier test reads the private value and fails on a difference, and the operator overrides it in `evals.local.toml`.
- api.md L271 says the first values come "from the spike's runs". The S3 and fault spike records include the observed nudge and respawn timings that this choice is checked against.

**File 21: `docker/factory.Dockerfile`** (modify — created by Phase 2; M7)
- **L3 stage**: add this after the managed settings are written and parsed, and before the final `USER` switch. The build context must contain `src/evals/monitor.py`.
```dockerfile
COPY src/evals/monitor.py /opt/evals/monitor.py
RUN chown -R root:root /opt/evals && chmod 0755 /opt/evals && chmod 0644 /opt/evals/monitor.py \
 && install -d -o root -g root -m 0700 /var/lib/evals-monitor \
 && python3 -I -S -c "import ast; ast.parse(open('/opt/evals/monitor.py').read())"
```
- **`ARG KEEP_SUDO=0`** in the `l3` stage, for the sudo-kept fallback (File 11). Phase 2's step 5 runs `rm -f /etc/sudoers.d/dev` only when `KEEP_SUDO=0`. The value is an input of the `evals.l3.key` label, and the `KEEP_SUDO=1` variant is built only when S3 needs it.

**File 22: `.github/workflows/ci.yml`** (modify — created by Phase 1)
- **new job `container-tokenless`** (ubuntu, not a required check): runs `./evals test --tier container`. Tests that spend tokens skip without `EVALS_CLAUDE_TOKEN_FILE`, and the skipped count is printed (synthesis Op 8 NP3, deployment.md A-33). The existing unit lanes on ubuntu and macOS run all new unit tests unchanged.

**File 23: `evals`** (modify — created by Phase 1)
- Phase 1 mounts `EVALS_PRO_DATA` read-only and leaves each read-write sub-mount to the phase that first writes that subtree (C-SEED-8, design-doc L585). This phase's `collect` writes `raw/` first (private bundles and their `.staging/`; later Phase 4's harness cwds and Phase 5's `raw/build/`). Phase 5 adds the `items/` sub-mount.
- When `EVALS_PRO_DATA` is set, the shim runs `mkdir -p "$EVALS_PRO_DATA/raw"` first, so the runtime never creates a root-owned directory. It then adds `-v "$EVALS_PRO_DATA/raw:/run/evals/pro-data/raw:rw"`. In the final argv this comes after the read-only parent mount. The shim builds argv by prepending with `set --`, so the line sits above the parent's line in the script.
- `tests/shim/test_shim.py` gains `test_pro_data_raw_submounted_read_write`. With the stub runtime it asserts that argv holds the read-only parent mount and then this read-write sub-mount, and that the `raw` directory exists before the runtime is called.

### Acceptance Criteria
```bash
# 1. Speed allow-list (phase AC 2, AC-4.2): unknown or missing speed -> invalid speed-unverified
./evals test --tier unit -k test_unknown_or_missing_speed_invalidates 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 2. Planted secret in plain, base64 and URL-encoded form absent from the sealed bundle and counted; residual hit is a fault (phase AC 3, AC-6.4)
./evals test --tier unit -k secret_is 2>&1 | tail -1 | grep -cE '^tier=unit ran=([2-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 1

# 3. Parsers keyed by version (refusal, grader split, request/response join) and identity (instance fields, busy time, volume and price table, comparable)
for k in test_parsers test_identity; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 2

# 4. End-of-trial classifier with precedence and subject-class table, root-owned monitor logic, runner launch line and teardown order
for k in test_end_classifier test_monitor test_runners; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3

# 5. Collection (diff source, managed-path exclusion, mirror check, sealing) and destroy refuses an unsealed bundle (AC-6.2)
for k in test_collect test_destroy_refuses_unsealed_bundle; do ./evals test --tier unit -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 2

# 6. Tracked data files: 16 pinned hold-constant names, managed paths incl. todos/ (M8), one end-class table, a price table
python3 -I -S -c "import json,glob;h=json.load(open('src/evals/data/hold-constant.json'));m=json.load(open('src/evals/data/af-managed-paths.json'));e=json.load(open('src/evals/data/end-classes.json'));print(len(h['af_checks']),h['af_pin'],'.agentfactory/' in m['always_excluded'],'todos/fable-implement/' in m['always_excluded'],len(e['tables']),len(glob.glob('prices/*.json'))>0)"
# Expected: 16 54e6f114fd54ee3555d34593c11331fd14f6208d True True 1 True

# 7. Monitor copied into the L3 stage (M7); the shim mounts the pro-data raw/ subtree read-write for private bundles (File 23)
grep -cE '^COPY .*src/evals/monitor\.py' docker/factory.Dockerfile
# Expected: 1
./evals test --tier shim -k test_pro_data_raw_submounted_read_write 2>&1 | tail -1 | grep -cE '^tier=shim ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 8. [container tier — needs B1, B2] One small trial: sealed, complete bundle of five kinds, observed block filled, factory gone; the trial record carries af_commit (phase AC 1, AC-5.5, AC-6.2, AC-1.1 design-doc L95)
for k in test_bundle_has_five_kinds test_trial_record_carries_af_commit; do ./evals test --tier container -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 2

# 9. [container tier — needs B1, B2] Injected usage-limit error tears the trial down within one monitor interval and records the limit type (phase AC 1)
./evals test --tier container -k test_usage_limit_teardown_within_interval 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 10. [container tier — needs B1] Canary per isolation channel not found in the next trial factory; upstream-fix fetch refused (phase AC 4, AC-3.7)
./evals test --tier container -k test_isolation_canaries 2>&1 | tail -1 | grep -cE '^tier=container ran=6 failed=0 skipped=0$'
# Expected: 1

# 11. [container tier — needs B1, B2] Spikes S3 (format canary incl. sub-agent transcript), S4 (delivery via gh stand-in), fault classes; fast mode off and web tools denied in-session
for k in test_format_canary test_delivery_through_gh_stand_in test_fault_classes_classified test_fast_mode_forced_off_in_session_env test_web_tools_denied; do ./evals test --tier container -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5

# 12. [container tier — needs B1] Token-free: hold-constant drift test against the pinned af check names, end-class table vs the store formula, monitor root-owned in L3
for k in test_hold_constant_matches_pinned_af_checks test_end_class_table_matches_formula test_monitor_root_owned_in_l3; do ./evals test --tier container -k "$k" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3

# 13. [seed tier — needs B7] identity.busy_time matches the operator's private table; skipped (and so not green) without EVALS_PRO_DATA (design-doc L120; AC-5.2 ii)
./evals test --tier seed -k test_busy_time_matches_private_table 2>&1 | tail -1 | grep -cE '^tier=seed ran=1 failed=0 skipped=0$'
# Expected: 1
```

### Gotchas (from codebase investigation)
- **Delivered work survives only on the bare remote.** On success, `af done` → `finishDispatchedSession` (`$A/internal/cmd/done.go:908-936`) → `git worktree remove` + `git branch -D af/<agent>-<hex>` (`$A/internal/worktree/worktree.go:714-739`). That deletes the worktree branch, its reflog and the agent `.runtime/` (fidelity log, `last_error`, `session_id`). The diff must come from the pushed ref (`$S:1199`, step `cleanup-workspace`), and the fidelity log from the monitor mirror. A dirty tracked tree makes the removal fail with only a warning (`done.go:928-931`), so both shapes occur (phase-4.md G2).
- **`base_commit` and default-branch detection need `refs/remotes/origin/HEAD`** (`$A/internal/cmd/telemetry_attribution.go:47-56`). `git init --bare` + push leaves it unset. Then `base_commit` is "", the `base_commit_matches_checkout` check fails, and detection falls to `gh repo view` (`$A/internal/cmd/detect_default_branch.go:72-76`). Phase 2 builds the remote correctly (M6); the runner only asserts it (phase-4.md G3).
- **The stand-in logs `gh` calls the agent never made.** Claude Code 2.1.322 calls `gh pr view ... --json url` for PR detection and a status variant (`["pr","view"` ×6 in `$CC`), and af may fall back to `gh repo view`. Reading the stand-in log naively would invalidate normal runs. So `gh` calls are counted from Bash `tool_use` only, and S4 records the host-issued calls (phase-4.md #18, G1, M2).
- **Contradiction on status for web-tool, `mcp__` and `gh` hits.** Design-doc L270-271 and L498 say `void`; L316-318 says `invalid`. The proposed reading is `invalid` (Required Changes, File 2). Increment-1 reports must not mix the two (phase-4.md #17, phase-3.md D7).
- **Stall vs watchdog.** scale.md L174-176 requires `stall_s` > 300 s; design-doc L306 says teardown comes "before a watchdog nudge". A stall longer than 300 s has already been nudged (`$A/internal/cmd/watchdog.go:119`, `:155-160`). The proposed reading is File 8's: `stall_s` 900, and immediate teardown only for limit, auth and API error (phase-4.md #8, phase-7.md D-19). An escalation idles for `stall_s` before teardown, which is a known cost of the reading.
- **af's own mail goes elsewhere.**
  - The GUARD escalation goes to the formula caller, which is `manager` when slung from outside a session (`done.go:668-683`, `$A/internal/cmd/sling.go:33`).
  - WORK_DONE goes to `manager` (`done.go:728-745`).
  - `WATCHDOG:` goes to the supervisor (`watchdog.go:393`).
  - `RECOVERY:` and `RECOVERY HALTED:` come from `$A/internal/cmd/recovery.go:1799, 1834, 1947, 1950`.
  - So the harness reads both inboxes.
  - Identity comes from cwd `<F>/.agentfactory/agents/<name>` or from `AF_ROLE` (`$A/internal/config/paths.go:89-118`, `$A/internal/cmd/helpers.go:569-574`).
  - The inbox lists unread mail only (`$A/internal/mail/mailbox.go:43-50`). `body` is free text (phase-4.md #19, G10).
- **A failed WORK_DONE send leaves the session alive.** `shouldAutoTerminate` is then false (`done.go:746-752, 1212-1217`), so "`instance_end` and every Claude process exited" never holds without the bounded grace (phase-4.md G11).
- **Version source.** 13 record types never carry `version`, and `host_version` is missing on 4 of 46 `step_end` records here (`$A/internal/cmd/telemetry_generation.go:452-461`). So the version comes from `assistant|user|api-request|attachment|system` records, and a file with none is refused (phase-4.md G4, G5).
- **Grader sessions share the project dir.** The fidelity gate's `claude -p --model haiku` (`$A/hooks/fidelity-gate.sh:287-289`) writes one session per Stop, with an `sdk`-prefixed `entrypoint`. It runs after `instance_end` at the final Stop. Leaving it in the main-model check voids every trial; leaving it out of the speed check is a hole (gap 7 L202-203). The monitor must also wait for it (phase-4.md G6).
- **Two normal responses lack `output_tokens_details`** (2 of 4437 sub-agent records). A strict missing-key rule on thinking tokens would invalidate normal runs, so only `speed` is strict (phase-4.md G7).
- **Requests vs responses.** `assistant` records are per content block (489 records vs 236 requests in one agent's files). `requestRef` joins `api-request.id`, and 2 requests were still in flight at the end. Usage must be read once per `requestId`, or tokens are over-counted, and the speed count compares responses, not requests (phase-4.md G8).
- **`af telemetry report --json` exits 0 on failure** with `{"v":1,"state":"error",...}` (`$A/internal/cmd/telemetry_json.go:509-518`). It also omits `think_tokens`, `effort_level`, `host_version`, `formula_digest` and the `instance_*` records, so `identity` reads the step records directly (phase-4.md G9).
- **Managed paths.** `ensureGitExclude` (`$A/internal/cmd/install.go:1608-1645`) adds unanchored `AGENTS.md` and `.claude/`, which only affect untracked files. A repository that tracks them can show legitimate agent changes there, hence the untracked-at-start rule. The session cwd is `<worktree>/.agentfactory/agents/<agent>`, so the formula's `todos/fable-implement/` (`$S:369`) normally lands under `.agentfactory/`. It is still excluded at the root because the branch can carry it (phase-5.md L284). Transcripts are mapped by session id, because worktree ids are 24 random bits (`worktree.go:398-405`) (phase-4.md G12, G13).
- **`switchModelsOnFlag` is a second mid-trial model-change source.** It is found in `$CC` and is not in design-doc L266-269. Phase 2 sets it false (M6). The per-request model check stays the backstop (phase-4.md G14).
- **The usage-limit record shape on disk is unobserved.** There are 0 `isApiErrorMessage` records machine-wide, and the only system subtypes seen are `turn_duration` and `stop_hook_summary`. The fault-proxy captures are the only source. Until a real limit occurs, the limit fixture is labelled `synthetic` (gap 36 L836-837). Exit codes are not observable from an interactive tmux session (phase-4.md G15).
- **A fault-proxy 503 can trigger a watchdog respawn** (pane needles `watchdog.go:254-267`), which the classifier counts as infra. Nudges leave no af record and appear only as a user prompt with the literal at `watchdog.go:139` (phase-4.md G16). Recovery-log `instance_id` is empty on watchdog paths, so entries are attributed by agent and time window (`recovery.go:300-320`, phase-4.md G17).
- **Field placement and presence.** `instance_start` has an empty `session_id` and no `base_commit`. `instance_end` has no `af_version`, `af_commit`, `checkout_commit` or `tokenomics_state`. Empty strings and zeros are present as keys, so presence is not evidence. 0 of 8 `instance_start` records here carry `sling_digest`, because nobody passed `--input-digest` (`$A/internal/telemetry/event.go:368-379`) (phase-4.md G18, #12).
- **The step-record `model` is a profile name** (`$A/internal/cmd/telemetry_record.go:113-131`), and `effort_level` echoes the launch env (`$A/internal/cmd/prime.go:558-564`). Neither is identity evidence (phase-4.md G19, gap 6 L153-155).
- **`pr-link` records appear when Claude Code sees a PR URL.** The stand-in's URL-shaped line produces one, which corroborates `pr create`. That URL must name no real repository, or the bundle and the labels carry a real repository name (phase-4.md G20).
- **Full request text sits outside `assistant`/`user`.** It is in `api-request-blob` and `api-request-shape`, and `session-owner` holds account and organization uuids. Redaction, the forbidden-ref scan, the mirror comparison and fixture scrubbing must cover every record type and `tool-results/` (15 files in one agent's tree) (phase-4.md G21).
- **Drift test without Go.** The 16 names parse today from `$A/internal/cmd/telemetry_compare.go:41-58` with the regex in File 19. That is evidence only, not an AC. They are vendored with the pin in `hold-constant.json`, and the source comparison runs in the container tier, so CI's unit lanes cannot go green on a missing source by skipping (gap 36 L819-821, phase-4.md G22). af checks constancy within an arm only, so `comparable` must apply the list across all trials of a comparison (phase-4.md "Hold-constant").
- **`monitor.py` has no layer** and cannot import the host `evals` package (phase-4.md G23). Because it is copied into L3, any edit changes the L3 image digest. That changes identity, so comparisons across monitor versions are void (design-doc L274-276 posture, phase-2 G12). Keep monitor edits rare.
- **Launch-line validation.**
  - A bad `--input-digest` errors before any record (`$A/internal/cmd/sling.go:212-221`).
  - The window gate refuses without `--accept-window` (`sling.go:244-251`). Gap 6 says it is never overridden (L174-176).
  - Telemetry must be on before sling, or no `instance_start` is written (`sling.go:835`) (phase-4.md G24).
- **Fault proxy vs OAuth.** It is unverified whether Claude Code 2.1.322 honours `ANTHROPIC_BASE_URL` under a subscription login and still writes the same request and response records. If it does not, the fault fixtures stay synthetic and design-doc risk L771 stays open (phase-4.md G25).
- **A final-step boundary hand-off can respawn after `instance_end`** (`done.go:855-895`) with a new session id in the same project dir. The mirror and the copy-out must include it (phase-4.md G26).
- **Per-request model and effort are already present on 2.1.322.** 722/722 main and 2147/2147 sub-agent `api-request` records carry `params.model` and `params.output_config.effort`. This largely retires design-doc risk L752 and gap 6(b) L160-162, but S3 must confirm it inside the container (phase-4.md #20, #21).
- **`cost-state` records exist** with `modelUsage.<model>.costUSD` and `totalCostUSD`, contrary to the analyst's note. They may be kept in the bundle as a cross-check of `list_price`, never as its source (phase-4.md #22, scale.md L188-189).
- **Citation drift in the dimension docs.** `instance_end` is `done.go:706-726`, not `:702-708` (gap 9 L240) or `:706-720` (data.md L101). The quick-fix push is `$S:315` in step `preflight-tests`, not `:310-316` (integration.md L118). Cite formula locations by step id (gap 13 L336; phase-4.md #23-24).
- **The dimension-doc runner steps are superseded.** integration.md L99-108 still has a GitHub trial repository, a `gh` login, control-side polling and deletion of the trial repository. design-doc L278-286 and L301-310 govern (design-doc L216-223; phase-4.md #1-#7).
- **Encodings and transformed secrets.** A base64 of the token embedded in a longer base64 stream, such as an encoded env dump, only matches at the right byte alignment. Hence the three alignments in `secret_forms`. A secret the agent splits or re-encodes some other way escapes any scan; that residual is stated (gap 29 L665-666; security.md L189-190).
- **No session-limit wait.** Q10 is not a blocker. Until it is answered the design stops on a limit (design-doc L352-353, L713-716), so the runner never waits, and Phase 6's cycle turns `infra:usage_limit` into `STOP reason=usage_limit`.

---

## Phase 4: Graders (design phase 5)

### Objective
Build `graders.implementing`, which grades every collected `fable-implement` attempt mechanically, with no model call, and can grade it again without re-running the trial. It has four parts:
- C1 through the pinned SWE-bench 5.0.2 harness, with the fixed outcome mapping, a run id per grade, and a prediction stripped of the held-back test patch's paths.
- C2's four-way hunk pinning, backed by a per-test-runner failure table.
- C3 scope.
- Immutable grade records that carry the grader's architecture.

Spike S7 proves all of this on the operator's host.

### Prerequisites
Phase 3, and through it Phase 2 and Phase 1.

The design lists only "phases 2 and 3" (design-doc L971). This plan also orders the phase after design phase 4 (new Phase 3) for two reasons (phase-5.md D11; synthesis Op 6 dependency chain):
- The grade record needs `identity`'s host fields `host_os`, `host_arch`, `emulated` and `cpu_count` (design-doc L484, L976).
- C1 grades the sealed `delivered/diff.patch` that `collect` writes (design-doc L838; data.md L152).

Blockers gating container-tier ACs: B1 (AC 11, 12) and B2 (AC 12 only). B1 is a container runtime reachable from the factory plus amd64 emulation, or an x86_64 grading host. B2 is needed because `doctor --deep` also runs the token-spending spikes.

### Recommended Skill or Agent
`*implement`. The workstream is backend stdlib Python (`graders` and its data table), one Dockerfile change to the control image, and unit plus container tests, all in one repository, one package and one PR (synthesis Op 7). Spike S7 is code in `doctor` that the same agent writes. It runs wherever B1 holds and needs no person in the loop.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 5: Graders | L964-978 | Deliverables (C1 with mapping and run ids, prediction without test-patch paths, `f2p_share`, grade records, per-item timeout; C2 with preconditions, four-way result and runner table; C3; S7), source ACs, the three phase ACs |
| design-doc.md | Key Components, Grading (`fable-implement`) | L355-379 | C1 rules (prediction = diff minus every test-patch path; resolved = pass; unresolved and empty = fail; grade errors re-grade the stored diff; patch-not-apply once = grade error, a repeat = fail and flagged; `f2p_share`); C2 (three green runs, reverse each non-test hunk, four results, pinned/evaluable, no tests = 0, no non-test hunk = not applicable, fixed diff algorithm and context, code-file share plus unfiltered share, runner table before admission); C3 |
| design-doc.md | Everything synthesis added (C2 four-way and runner table row) | L489 | Owner `graders`; new `src/evals/graders.py`, `src/evals/data/runner-failures.json` |
| design-doc.md | Everything synthesis added (C1 prediction row) | L499 | `src/evals/graders.py`, `tests/fixtures/` collision fixture |
| design-doc.md | Source AC table rows AC-3.1, AC-3.2, AC-3.6, AC-5.1 | L105, L106, L110, L119 | `over_cap` recorded as failed unless a blocking cause (test `test_over_cap_is_failed_unless_blocking_cause`); `test_grader_has_no_model_call`, `test_item_requires_both_test_groups`; S7 plus `test_c2_four_way_result`; `test_trial_record_quality_block` |
| design-doc.md | Key Components: control container; Modules | L245-246, L288-299 | Control container = stdlib Python plus the pinned harness and the container CLI; `graders` is layer 3 and imports only layers 0-2; `runtime` owns every container-CLI call |
| design-doc.md | Build order | L464-469 | `parsers`, `identity` → `graders`, spike S7 → environment recipe |
| design-doc.md | Data Model | L553-554, L562, L569-578, L580-586 | Immutable records with `v` and `kind`; `grade` at `results/<cycle>/grades/<trial_id>.<n>.json` with harness version, dataset revision, image digest; the trial-record block list (no `quality` block); grader output as a second archive |
| design-doc.md | Gap closures 16, 18, 29; gap 18 clause declined | L836, L838, L849, L864 | Four-way result, `c2_pass_threshold` in the manifest, history check; fixed mapping, run id = trial id + grade number + grader version, diff sealed before grading, per-item timeout from the reference run; graders run from the control container; a first patch-not-apply is a grader fault |
| design-doc.md | Interface | L514-525, L544-546 | No `regrade` command; `doctor --deep` runs the spikes; settings precedence env → `evals.local.toml` → `evals.toml` |
| design-doc.md | Open questions 4 and 6; Risk rows | L715, L722, L724, L741, L768 | Reading until answered: D6.10 shortlist, "Every evaluable code hunk pinned"; architecture risk (High on Apple Silicon); collision risk |
| integration.md | D6.4 Grading | L143-196 | Option A (harness 5.0.2 from the control container); outcome table L152-160 (stale where design-doc differs, phase-5.md D1-D4); C2 test-file and code-file patterns L172-175; C3 L177-178; history check uses C2/C3 code L193-195 |
| integration.md | D6.2 spike table, row S7 | L71-91 (S7 at L85) | S7 pass = resolved; fallback "local image build with `--task-repo`", else an x86_64 host |
| codebase-snapshot.md | §8 External facts, 8a SWE-bench evaluation harness | L1115-1156 (8a at L1123-1142) | 5.0.2 CLI and module form, prediction row, outputs and flags, per-test `tests_status`, version-dependent output paths, cache by run id, fuzzy apply, x86_64 images and arm64 "experimental", v5 row fields, custom instances, fail-only repositories |
| data.md | D2.3 Record kinds and the trial record (`quality`, `conditions` rows) | L107, L111 | Quality fields `c1`, `f2p_share`, `c2` (hunks, pinned, share), `c3`, `over_cap`; grader harness version, run id, architecture |
| data.md | D2.4 The raw bundle | L152, L155-160 | `delivered/diff.patch`; the sealed-bundle rule; grader archive `<trial_id>.grade-<n>.tar.xz` |
| data.md | D2.5 Items and the split | L176-185 | Item `grader` block: type, fail-to-pass and pass-to-pass references, test-file patterns, per-repository test command, reference-fix reference |
| api.md | D1.3 Internal seams (`Grader` Protocol) | L143-146 | `kind`, `validate(item) -> Validation`, `grade(item, collected) -> Grade`, with no model call |
| six_sigma_gaps.md | Gap 11 | L279-297 | Agent environment versus grading environment; the report must say which one graded |
| six_sigma_gaps.md | Gap 16 | L382-408 | C2 build breakage, the (a)-(e) cases, four-way ideal state, cost of one test run per hunk |
| six_sigma_gaps.md | Gap 18 | L431-448 | Harness verdict classes, cache by run id, grade as its own record, timeout set per item from the reference run |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/graders.py` | — | absent (greenfield; phase-5.md "Target files") |
| `src/evals/data/runner-failures.json` | — | absent |
| `tests/unit/test_graders.py`, `tests/container/test_graders_s7.py`, `tests/fixtures/graders/` | — | absent |
| `docker/control/swebench-requirements.txt` | — | absent |
| `docker/control.Dockerfile`, `evals.toml`, `src/evals/settings.py`, `src/evals/doctor.py` | — | absent until Phase 1 creates them (phase-1.md L524: control image on ubuntu:24.04 with python3 3.12 and the docker CLI) |
| `src/evals/schema.py`, `src/evals/store.py`, `src/evals/items.py`, `src/evals/runtime.py` | — | absent until Phase 2 creates them (proposed `store.write_record`, `schema.validate`, `KINDS` incl. `grade`: phase-3.md L640-657) |
| `src/evals/identity.py`, `src/evals/collect.py`, `src/evals/data/af-managed-paths.json` | — | absent until Phase 3 creates them. Host fields: design-doc L484. Diff source and the managed-path exclusion, `todos/` included: M8, phase-4.md G2/G12 |
| `.gitignore` | L1-40 | 40 lines: L37 `pro-data/`, L40 `IMPLREADME.md`. Phase 1 adds `var/` and `evals.local.toml` (integration.md L314) |
| `$S/fable-implement.formula.toml` | L678-712 | `phase-5-pinning-tests-red`: one test per acceptance criterion, protective assertions, and pinning tests that must fail before implementation (L712). These are the tests C2 reverses hunks against (phase-5.md G16) |
| `$S/fable-implement.formula.toml` | L772-773, L813-814, L863, L1150, L1159-1168 | `git add -A` commits `todos/fable-implement/*`; lint and format hunks; the formula's own diff excludes `todos/`; `rm -rf todos/fable-implement/`; "Add to .gitignore if appropriate" (phase-5.md G16, D16) |
| `$S/fable-review.formula.toml` | L51, L797, L805-811, L821 | Shipped mutation-testing rules C2 echoes: green control first, a build-error-only failure is not evidence, hunk batches miss small hunks, `NO-TESTS` null record (phase-5.md "Already exists" 2) |
| PyPI `swebench==5.0.2` (not installed on this host) | codebase-snapshot.md L1125-1142 | CLI flags, module form, output layout, summary keys and dataset row fields. All EXTERNAL and never run end to end (phase-5.md "Target files"; D13) |
| `.analysis/2/rootcause_concern_10.md` | L42, L50, L54, L58-59, L64-70, L85, L105-127, L185, L190 | Harness read at GitHub main `02e7a74`, not the PyPI wheel: apply fallbacks, `cap_add=["SYS_ADMIN"]`, about 17 dependencies, `ImageSpec.arch="amd64"`, empty predictions dropped, the 17 collision items, cache key, log markers, `sympy__sympy-20590` S7 candidate |
| `.analysis/2/rootcause_concern_13.md` | L72-79, L89, L110-113, L120-131, L134-151, L217-228, L257-265 | Runner exit codes measured on this host's toolchains; hunk counts versus `-U`; harness eval path cannot run custom tests; C2 cost per hunk |
| Host (this factory container) | — | aarch64, Ubuntu 24.04.4, Python 3.12.3, git 2.43.0; no docker, podman or socket; empty `/proc/sys/fs/binfmt_misc/`; `swebench` not importable (phase-5.md "Target files") |

### Required Changes
**File 1: `src/evals/graders.py`** (new)

Layering:
- Layer 3. It imports only `settings`, `schema`, `runtime`, `store`, `identity` and `items` (layers 0-2, design-doc L292-295).
- It never imports `swebench`, `runners`, `collect`, `constructor`, `rules`, `cycle` or any network module. The harness is run only as a subprocess (M9).
- It reads `delivered/diff.patch` from the sealed bundle through `store.read_member` (File 13), because `collect` is layer 4. Phase 2's `store` has no bundle reader.

Registry (D24 resolved as a module with a registry dict):
- `implementing = ImplementingGrader()`.
- `REGISTRY = {"implementing": implementing}`.
- Phase 9 adds `reviewing`, `root_cause` and `design_plan` entries, so `graders.implementing` (design-doc L110) is a module attribute and DD L489's single file stands.

Prediction builder (`build_prediction`, D6, G7, G9, D25):
- Split the collected diff on `^diff --git ` blocks. Take both paths of each block from `diff --git a/X b/Y`, `rename from`/`rename to` and `---`/`+++`, unquoting C-style quoted paths and ignoring `/dev/null`.
- The test-patch path set is both sides of every block of the row's `test_patch`.
- Drop a block if either side is in that set. This covers an agent creating a file the test patch adds, and an agent editing an existing test-patch file.
- Keep `Binary`/`GIT binary patch` blocks and the `\ No newline at end of file` marker byte-for-byte.
- Return `Prediction(model_patch, dropped_blocks, agent_tests_patch, diff_sha256)`. `agent_tests_patch` holds every dropped block plus every block matching the item's test-file patterns, and it is the separate artefact C2 uses.
- An empty `model_patch` is C1 `fail`, reason `empty_patch`, and the harness is not invoked (the harness drops empty predictions, G9).

Run id (D5, design-doc L838):
- `run_id(trial_id, grade_no, version=GRADER_VERSION)` returns `f"{trial_id}.g{grade_no}.{version}"`.
- It must match `^[a-z0-9][a-z0-9._-]{0,127}$` (G10). Trial ids are already opaque (design-doc L850).

Harness call:
- Fill the `grader_harness_cmd` argv template from settings with `{dataset}`, `{predictions}`, `{run_id}`, `{instance_id}` and `{timeout_s}`.
- Run it with cwd `<root>/var/grade/<cycle>/<run_id>/`. For a private item the cwd is `<pro>/raw/grade/<cycle>/<run_id>/`, where `<pro>` is `settings.pro_data_dir()` (Phase 1's one reader of `EVALS_PRO_DATA`; phase-6.md G16).
- Pass a minimal env: `PATH`, `HOME`, `HF_HOME=<root>/var/cache/hf` and `DOCKER_HOST` only. No `ANTHROPIC_*`, no `EVALS_*_TOKEN_FILE` (G4; design-doc L849).
- Write `predictions.jsonl` (one row: `instance_id`, `model_name_or_path="evals"`, `model_patch`) and `dataset.jsonl` (the one fetched row) into that cwd. The local dataset file pins the revision (G11).
- Apply an outer subprocess timeout of `timeout_s + 300`. A kill is grade error `harness_timeout`.
- Read outputs at `grader_harness_logs` (template, default `logs/run_evaluation/{run_id}/{model}/{instance_id}`) and the summary `<model>.<run_id>.json`.
- Archive the cwd to `<raw>/<cycle>/<trial_id>.grade-<n>.tar.xz` (data.md L158-160) through Phase 2's `store.publish_file` (no-clobber publish), then delete the cwd. `<raw>` is the `EVALS_RAW_DIR` setting (Phase 1, default `<checkout>/var/raw`), or `<pro>/raw` for a private item.

Outcome mapping (`map_outcome`, design-doc L363-367; D3, D4, G5, D19):

| Harness result | Recorded as |
|---|---|
| resolved | C1 `pass` |
| unresolved | C1 `fail` |
| empty patch | C1 `fail`, reason `empty_patch` |
| `>>>>> Tests Timed Out`, container or pull error, `infra_failure` or `ambiguous_failure` flag | `grade_error` with that reason |
| `>>>>> Patch Apply Failed` | `grade_error` on the first grade. On a repeat (a prior grade of the same trial was `patch_not_applied`) it is C1 `fail`, reason `patch_not_applied`, `flagged: true` |

- Distinguish these through `run_instance.log` markers, not the summary.
- Proposed reading (for human outline review): `>>>>> Reset Failed` and `>>>>> Tests Errored` map to `grade_error`. S7 records how 5.0.2 classifies them.
- Proposed reading (for human outline review), D19: a `timeout` or failure-flag reason that recurs on `grade_repeat_bound` (3) consecutive grades of one trial is recorded C1 `fail` with that reason and `flagged: true`, so a hang caused by the agent's own code closes the slot. Pull and container errors never convert.

`f2p_share(report, eval_type)`:
- Returns `len(success)/(len(success)+len(failure))` over `tests_status.FAIL_TO_PASS`.
- Proposed reading (for human outline review), D7: the share is `null` with reason `fail_only` when the row's `eval_type == "fail_only"`. S7 confirms the criterion in the installed `grading.py`.
- G8: the share is `null` with reason `no_test_status` when `tests_status` is absent.
- Quality also carries the per-group result `groups.fail_to_pass` and `groups.pass_to_pass` (`pass|fail|null`) for AC-5.1 (i).

`grade_timeout_s(item, settings, reference_run_s=None)` (M10):
- Returns `grade_timeout_fallback_s` (1800, the harness default per codebase-snapshot.md L1126) while `reference_run_s` is `None`.
- Otherwise returns `ceil(grade_timeout_factor × reference_run_s)`.
- Phase 5 records `reference_run_s` on the item's `env=grader` validation event, not on the item record, because records are never rewritten. Phase 5 then passes the value from the latest such event. The value used is stored as `grader.timeout_s`.

C2 (`c2`, design-doc L369-378; D2, D14-D17, G12, G13, G19, G20):
- Rebuild the final tree as the start tree plus the full collected diff.
- Recompute hunks with the control container's git, never the grading image's, using `C2_DIFF_ARGS` and `GIT_ENV` (below).
  - `GIT_ENV` is merged over the inherited environment after `GIT_CONFIG_PARAMETERS` and `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_*`/`GIT_CONFIG_VALUE_*` are removed, because that is how an af session and the shim inject config (Phase 1 `tests/unit/gitenv.py`).
  - C2 works only on tree copies it made itself, so it needs no `safe.directory` entry.
- Classify each hunk's file as test (item test-file patterns), code (item `code_file_patterns`) or other. Mode-only, binary, symlink and submodule changes are `not_applicable`.
- Proposed reading (for human outline review), D16: whitespace-only hunks, and comment-only hunks (by the runner row's `line_comment` prefixes), are `not_applicable` and counted apart.
- Selection (proposed reading, D14): the selection unit is the test files the agent added or edited. For Go it is their packages, carrying the item's `-tags` and markers. The argv comes from the item's per-repository test command plus the runner row's `select` form.
- Precondition: the selection passes on the final tree `c2_green_runs` (3) times (D2). Otherwise the result is `status=precondition_failed`, `share=0` (proposed reading, D15a).
- Hunk loop: for each non-test hunk, write a single-hunk patch (file header plus that one `@@` block). Run `git apply -R --unidiff-zero --check`, then `git apply -R --unidiff-zero`, on a fresh copy of the final tree. Run the selection through `exec_tests` and classify the result with the runner row as:
  - `assertion`: pinned.
  - `build_or_collection`: not evaluable.
  - all pass: unpinned.
  - `no_tests_ran` or `infrastructure`: retried up to `c2_infra_retries` times, then not evaluable with reason `infra` (D15c, D15d).
- Proposed reading (for human outline review): a runtime exception inside a test (for example `AttributeError` at call time) counts as `assertion`, because the test noticed the change (phase-5.md G14).
- Results:
  - `share = pinned / (pinned + unpinned)` over code hunks; `share_unfiltered` is the same over all non-test hunks.
  - No tests: `status=no_tests`, `share=0`.
  - No non-test hunk: `status=not_applicable`, `share=null`, never 1.
  - Hunks exist but none is evaluable: `status=none_evaluable`, `share=null` (proposed reading, D15b).
  - `passed = status == "scored" and share >= c2_pass_threshold`.
- Time cap (proposed reading, G19): a wall-clock cap `c2_time_cap_s`. Hunks left when it is reached are `not_run`, with `time_capped: true`.
- `exec_tests(tree: Path, argv: list[str]) -> RunResult` is injected:
  - Unit tests run it as a local subprocess.
  - In production it is `runtime.run_once(row.image, argv, network="none", copy_in=tree, workdir=<repo path from row.eval_script>, timeout_s=...)` (G20).
  - Proposed reading (for human outline review), G3: C2 containers get no network.

C3 (`c3`, design-doc L379; D18):
- Added lines, deleted lines and files touched for the agent diff and for the reference `patch`, computed with `git apply --numstat` (no repository needed).
- Both sides use the same `code`/`test`/`other` partitions. There is no threshold.

History check functions (D21):
- `c2_over_commits(repo, base, head, ...)` and `c3_over_commits(repo, base, head, reference_patch, ...)` expose C2 and C3 over a commit pair with no trial, for the seed-tier history check (integration.md L193-195).
- Proposed reading (for human outline review): no phase in the design builds that check (design-doc L836). This phase ships only the functions.

`ImplementingGrader.validate(item, row, ...)` (D23; the caller is Phase 5's `item_ops validate`):
- Refuses `reason="missing_test_group"` unless both `FAIL_TO_PASS` and `PASS_TO_PASS` are non-empty (AC-3.2 ii, iii).
- Grades the reference `patch`, which must be resolved.
- Proposed reading (for human outline review): grades a start-state probe prediction, a one-line new file `.evals-start-probe` at the repository root. It must be unresolved with every F2P test failing, because the harness drops empty predictions and never applies `skip_patch` from its CLI.
- Validation run ids are `val.<item_id>.<n>.<GRADER_VERSION>`.

`over_cap_outcome(quality, *, over_cap_ms, blocking_cause)` (M11, AC-3.1 iv):
- `over_cap_ms > 0` with no `blocking_cause` gives C1 `fail`, reason `over_cap`, `over_cap: true`.
- With a blocking cause it returns `invalid` and that cause.
- `blocking_cause` is passed in by the caller from `rules`' end-of-trial classifier, because `rules` is the same layer and cannot be imported.
- Its test `test_over_cap_is_failed_unless_blocking_cause` lands in Phase 5, where the cap exists (M11).

`grade_and_record(root, cycle, trial_id, item, row, bundle, *, settings, host, exec_tests=None) -> list[Path]`:
- Refuses an unsealed bundle.
- `n` = 1 + the count of `results/<cycle>/grades/<trial_id>.*.json`.
- Grades, then writes the grade record through `store.write_record` (no clobber).
- On `grade_error`, re-grades the same stored diff immediately up to `grade_error_retries` (1) more times, each with a new `n` and run id.
- Never writes or rewrites a trial record and never starts a trial.
- Later runs re-grade attempts still `collected` through Phase 6's reconcile.

`quality_for(grades)` (M3; proposed reading, for human outline review):
- `quality` lives on the grade record (design-doc L562, L569-578).
- A reader takes the latest grade whose `outcome != "grade_error"`, or `None`.
- Phase 3's `hold-constant.json` names the project fields `grade.harness_version`, `grade.dataset_revision` and `grade.image_digest`. The `Observed` that `cycle` passes to `identity.comparable` (Phase 6) carries, under `grade`, the `grader` block of the grade `quality_for` selects, so every `grade.*` path resolves to this record's `grader.*` field of the same name.

Sketch:
```python
GRADER_VERSION = "implementing-1"   # bump on any change to mapping, filter, C2 or C3 rules
MODEL_NAME = "evals"
RUN_ID_RE = re.compile(r"^[a-z0-9][a-z0-9._-]{0,127}$")
C2_DIFF_ARGS = ("diff", "--no-color", "--no-ext-diff", "--binary", "--full-index", "--find-renames=50%",
                "--unified=0", "--diff-algorithm=histogram", "--inter-hunk-context=0", "--no-indent-heuristic")
GIT_ENV = {"GIT_CONFIG_GLOBAL": "/dev/null", "GIT_CONFIG_NOSYSTEM": "1", "LC_ALL": "C"}
LOG_MARKERS = {">>>>> Patch Apply Failed": "patch_not_applied", ">>>>> Reset Failed": "reset_failed",
               ">>>>> Tests Errored": "tests_errored", ">>>>> Tests Timed Out": "timeout"}

class ImplementingGrader:
    kind = "implementing"
    def validate(self, item, row, *, settings, host) -> Validation: ...
    def grade(self, item, row, diff: bytes, *, trial_id, grade_no, prior, settings, host, exec_tests=None) -> dict: ...
implementing = ImplementingGrader()
REGISTRY = {"implementing": implementing}
```
Grade record body (validated by `schema`; every string is an enum, digest, id or timestamp):
```json
{"v": 1, "kind": "grade", "trial_id": "<id>", "grade_no": 2, "outcome": "graded", "reason": "resolved", "flagged": false,
 "grader": {"kind": "implementing", "version": "implementing-1", "run_id": "<id>.g2.implementing-1", "harness_version": "5.0.2",
            "harness_wheel_sha256": "<64 hex>", "dataset_revision": "<rev>", "image_digest": "sha256:<64 hex>",
            "image_platform": "linux/amd64", "host_os": "linux", "host_arch": "aarch64", "emulated": true, "timeout_s": 1800},
 "prediction": {"diff_sha256": "...", "model_patch_sha256": "...", "dropped_blocks": 1, "agent_tests_sha256": "..."},
 "quality": {"c1": "pass", "groups": {"fail_to_pass": "pass", "pass_to_pass": "pass"}, "f2p_share": 1.0, "f2p_reason": null,
             "c2": {"status": "scored", "green_runs": 3, "hunks": 3, "pinned": 1, "unpinned": 1, "not_evaluable": 1,
                    "not_applicable": 0, "share": 0.5, "share_unfiltered": 0.5, "passed": false, "time_capped": false},
             "c3": {"agent": {"code": {"added": 0, "deleted": 0, "files": 0}, "test": {}, "other": {}}, "reference": {}},
             "over_cap": false},
 "archive": {"sha256": "...", "bytes": 0}, "graded_at": "<RFC3339 Z>"}
```
- Field kinds under Phase 2's `schema.validate`: `grader.image_platform` is an enum (`linux/amd64|linux/arm64`), not an id, because the id pattern rejects `/`. `grader.host_os` (`linux|darwin`) and `grader.host_arch` (`x86_64|aarch64|arm64`, as in Phase 5's validation event) are enums too. `harness_version` and `dataset_revision` are ids.

**File 2: `src/evals/data/runner-failures.json`** (new)
- `{"v": 1, "runners": {...}}` with the rows `django-runtests`, `go-test`, `node-test`, `pytest` and `python-unittest`. Each row has `origin`, `versions_checked`, `verified_in_image: false`, `select`, `line_comment` and the four classifiers `assertion`, `build_or_collection`, `no_tests_ran` and `infrastructure`. Each classifier is exit codes plus line regexes.
- The rows come from phase-5.md G14, measured on this host's toolchains:
  - pytest: assertion exit 1; collection exit 2 (by file or `-k`) or 4 (by node id); no tests ran exit 5.
  - go-test: exit 1 with `--- FAIL:`; build failure is exit 1 with `FAIL <pkg> [build failed]`, or `-json` `FailedBuild`; `ok … [no tests to run]` at exit 0 is no tests ran.
  - unittest/Django: `failures=` means assertion; `errors=` together with `_FailedTest`, `ImportError` or `SyntaxError` means collection.
  - node-test: `# fail N`; `SyntaxError … does not provide an export named` means collection.
- jest, cargo, maven and sympy `bin/test` stay absent (UNVERIFIED).
- Phase 5 refuses to admit an item whose `grader.runner` has no row (design-doc L377-378).

**File 3: `tests/unit/test_graders.py`** (new)

Uses stdlib `unittest`. Scratch dirs go under the checkout's git-ignored `var/`, never the system temp dir. The harness stub is reached by prepending `tests/fixtures/graders/bin` to `PATH` and passing settings whose `grader_harness_cmd[0]` is `swebench-stub` (G21). The tests are:
- `test_grader_has_no_model_call`:
  - AST import scan: only stdlib modules plus `evals.{settings,schema,runtime,store,identity,items}`; no `swebench`, `http`, `urllib`, `socket` or `ssl`.
  - No `anthropic`, `/v1/messages` or `ANTHROPIC_` string in the source.
  - A full stub grade with `socket.socket` patched to raise completes.
- `test_item_requires_both_test_groups`
- `test_registry_holds_implementing`
- `test_prediction_drops_test_patch_paths`: create case, edit-existing case, rename on either side, quoted path, binary block intact, filtered-to-empty becomes `empty_patch` with the harness not invoked.
- `test_outcome_mapping`: every mapping-table row, both log markers, and the repeat bound.
- `test_timeout_grade_error_regrades_stored_diff`: stub plan `g1=timeout,g2=resolved`. It produces `grades/<trial>.1.json` (`grade_error`/`timeout`) and `<trial>.2.json` (C1 `pass`) with the same `diff_sha256`, and the count of files under `trials/` is unchanged.
- `test_run_id_unique_per_grade`
- `test_f2p_share_rules`
- `test_grade_timeout_falls_back_to_1800`
- `test_c2_four_way_result`: on the DD L977 fixture it asserts `pinned=1`, `not_evaluable=1`, evaluable = 2, `share=0.5`, plus one classification per runner row from fixture outputs.
- `test_c2_undefined_cases`
- `test_c2_diff_args_fixed`: a hostile `GIT_CONFIG_GLOBAL` setting `diff.algorithm=patience`, `diff.renames=false` and `diff.interHunkContext=10` leaves the hunk count unchanged. So do the same keys injected through `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_n`/`GIT_CONFIG_VALUE_n`.
- `test_c3_partitions`
- `test_c2_c3_over_commit_pair`
- `test_trial_record_quality_block`: the grade record validates against `schema` and carries `quality.{c1,groups,f2p_share,c2,c3,over_cap}`; `quality_for` skips `grade_error` grades.
- `test_validate_uses_start_probe_patch`
- `test_harness_runs_under_var_with_minimal_env`: no `logs/` at the checkout root, and no token variable in the child env. The test reads the stub's `stub-env.txt` from the grade archive.
- `test_grade_record_carries_grader_arch`
- `test_runner_table_rows_complete`

**File 4: `tests/fixtures/graders/`** (new; synthetic only, nothing copied from dataset rows, G26)
- `bin/swebench-stub`: an executable stdlib-Python script.
  - Accepts the template's flags (`-d -p -id -i -t --max_workers`) plus `--plan`.
  - Picks its scenario from its `--plan` argument (for example `--plan g1=timeout,g2=resolved`), keyed on the `.g<n>.` run-id segment. The test's `grader_harness_cmd` template carries that argument. The plan never comes from the environment, because graders pass the harness only `PATH`, `HOME`, `HF_HOME` and `DOCKER_HOST`.
  - Writes `report.json` (resolved or unresolved only), `run_instance.log` with the matching marker, and the summary file in its cwd. It also writes `stub-env.txt`, which holds the names of its environment variables, one per line and never their values.
  - The `hang` scenario sleeps past the outer timeout.
- `collision/`: a `test_patch.diff` that adds `tests/test_new.py` and edits `tests/test_old.py`, and an `agent.diff` that creates `tests/test_new.py`, edits `tests/test_old.py` and `src/mod.py`, renames into a test-patch path, and carries a quoted path and a binary block.
- `c2_project/`: a stdlib-unittest project (`calc.py`, `test_calc.py`) as a start tree plus an `agent.diff` with three code hunks:
  - hunk 1 changes a value the test asserts (reversal gives an assertion failure, so pinned);
  - hunk 2 changes an untested function (reversal leaves everything passing, so unpinned);
  - hunk 3 adds `helper()`, which `test_calc.py` imports at module level (reversal gives `ImportError`/`_FailedTest`, so not evaluable).
- `reports/`: one `report.json` and `run_instance.log` pair per outcome.

**File 5: `tests/container/test_graders_s7.py`** (new; container tier)
- `test_s7_reference_fix_is_c1_pass_with_grader_arch`:
  - Instance `sympy__sympy-20590` (C10 L185).
  - Its reference `patch` is fed through `build_prediction` and `grade_and_record` as a collected diff, not `--gold` (G23).
  - The grade record has C1 `pass`, `image_platform=linux/amd64`, and `emulated == (host_arch != "x86_64")`.
- `test_s7_collision_instance_held_back_tests_applied`:
  - Uses a Verified row whose `test_patch` holds `new file mode`. `django__django-11141` is the INFERRED candidate (G18), so the test asserts the property before using it.
  - The synthetic agent diff is the reference fix plus a different file at that new test path.
  - Expected: resolved, with the held-back F2P tests present in `tests_status`.
- `test_s7_c2_runs_in_instance_image`: C2 over a synthetic one-hunk change in the `django__django-11141` instance image (runner row `django-runtests`) through `runtime.run_once`. It is not run in the sympy image, because sympy's `bin/test` has no runner row (File 2).

**File 6: `docker/control.Dockerfile`** (modify; created by Phase 1) (M9, D26)
- Add `python3-venv` and create `/opt/swebench` with `python3 -m venv`. Phase 1's interpreter stays stdlib-only and PEP 668-clean.
- `COPY control/swebench-requirements.txt /opt/swebench/requirements.txt`, then `/opt/swebench/bin/pip install --require-hashes --no-deps -r` it. The path is relative to the build context, which is `docker/` (Phase 1's shim runs `build … -f docker/control.Dockerfile docker/`).
- Add the docker `buildx` plugin, version-pinned and sha256-checked per `TARGETARCH`, beside the docker CLI Phase 1 installs. Install the CLI here the same way if Phase 1 did not. If Phase 2's S1 `l0-needs-buildkit` trigger already moved the buildx lines into Phase 2 (phase-2.md File 10), this phase only verifies them and adds no second copy.
- `ENV HF_HOME` must not point outside `var/`. Graders set it per call.
- `evals` never imports `swebench`; it calls only `/opt/swebench/bin/python` as a subprocess.

**File 7: `docker/control/swebench-requirements.txt`** (new)
- Generated hash lock: `swebench==5.0.2 --hash=sha256:<wheel sha256>` plus every transitive dependency pinned with hashes, including `datasets`, `docker`, `modal` and `huggingface_hub` (C10 L54).
- Include wheel hashes for both linux/amd64 and linux/arm64 control images (synthesis Op 8: images built per host arch).

**File 8: `evals.toml`** (modify; created by Phase 1)
- Set the values below (M17: the phase that first reads a name sets its value).
- `c2_pass_threshold = 1.0` is already in `evals.toml` from Phase 2 (its File 17; the Q6 reading "Every evaluable code hunk pinned", design-doc L724). Do not add it again, because a repeated TOML key is a parse error (`tomllib`: "Cannot overwrite a value").
- Add top-level keys above every `[table]` header, because TOML assigns a key written below a header to that table.

| Key | Value |
|---|---|
| `c2_pass_threshold` | `1.0` (Phase 2's line, unchanged) |
| `c2_green_runs` | `3` |
| `c2_infra_retries` | `1` |
| `c2_time_cap_s` | `3600` (proposed) |
| `grade_timeout_fallback_s` | `1800` |
| `grade_timeout_factor` | `3` (proposed) |
| `grade_error_retries` | `1` |
| `grade_repeat_bound` | `3` (proposed) |
| `grader_harness_cmd` | `["/opt/swebench/bin/python", "-m", "swebench.harness.run_evaluation", "-d", "{dataset}", "-p", "{predictions}", "-id", "{run_id}", "-i", "{instance_id}", "-t", "{timeout_s}", "--max_workers", "1"]` (the module form, codebase-snapshot.md L1127) |
| `grader_harness_logs` | `"logs/run_evaluation/{run_id}/{model}/{instance_id}"` |

**File 9: `src/evals/settings.py`** (modify; created by Phase 1)
- Register the new names with types: `c2_green_runs`, `c2_infra_retries`, `c2_time_cap_s`, `grade_timeout_fallback_s`, `grade_timeout_factor`, `grade_error_retries`, `grade_repeat_bound`, `grader_harness_cmd` (list of str) and `grader_harness_logs`.
- `grader_harness_cmd` has type `list[str]`, which extends Phase 1's `Setting.type` (`int | float | str | Path`). Its env override `EVALS_GRADER_HARNESS_CMD` is parsed as a JSON array of strings; any other value is Phase 1's unparsable-value refusal (exit 2).
- `c2_pass_threshold` is already registered by Phase 1 (M17).

**File 10: `src/evals/schema.py`** (modify; created by Phase 2)
- Finalize the `grade` kind fields shown above, bump `SCHEMA_VERSION`, and add the enums for `outcome`, `reason`, `c1`, `c2.status` and `f2p_reason`.
- Add `code_file_patterns` and `runner` to the item `grader` block (data.md L181-182 lacks them; phase-5.md "Exact paths").
- `reference_run_s` is not an item field. Phase 5 adds it to the `validation` event.
- Extend the `spike` kind (Phase 2's `{v, kind, id, pin, …, result, checks}`) with the optional S7 fields `c1`, `grader` (the grade record's `grader` block) and `observed` (enums, booleans and paths only).

**File 11: `src/evals/runtime.py`** (modify; created by Phase 2)
- Add `run_once(image, argv, *, network="none", copy_in, workdir, timeout_s) -> RunResult(exit_code, output, timed_out)` if absent. It creates the container, copies the tree in, runs, and removes the container.
- Add `image_facts(image) -> {"digest", "platform"}` for the grade record.

**File 12: `src/evals/doctor.py`** (modify; created by Phase 1)

Static checks:
- `/opt/swebench/bin/python -c 'import swebench; print(swebench.__version__)'` prints `5.0.2`.
- `docker buildx version` exits 0 (deployment.md A-35; Podman lacks buildx).

Spike S7 under `--deep`, written to `var/spikes/<pin>/S7.json` through Phase 2's spike-record writer:
- Fetch the S7 row at a recorded dataset revision with the venv's `datasets` library, as a subprocess, into git-ignored `var/`.
- Run `--gold` and the graders' own path (G23).
- Record `result`, `c1` and the `grader` block.
- Record what was observed: the output layout found, the summary keys, whether `--report-dir` exists in `--help`, the `eval_type` values and the `fail_only` branch in the installed `grading.py` (D7, D13), and the `Reset Failed`/`Tests Errored` classes (G5).
- On aarch64 with no amd64 emulation, S7 records `fail` with reason `no_amd64_emulation` and prints the remedy line (D12).

**File 13: `src/evals/store.py`** (modify; created by Phase 2)
- Add `read_member(archive: Path, member: str, manifest: BundleManifest) -> bytes`. It refuses an archive whose manifest is not `sealed`, and a member whose sha256 differs from the manifest entry. `graders` reads `delivered/diff.patch` through it.

**File 14: `evals`** (modify; created by Phase 1)
- The control-image rebuild key must cover the new lock file: `key=$(cat "$ROOT/docker/control.Dockerfile" "$ROOT/docker/control/swebench-requirements.txt" | cksum | awk '{print $1"-"$2}')`. Otherwise an edit to the lock never rebuilds the image.

Scope moves:
- In this phase: M9 (File 6), M10 (`grade_timeout_s`), M11 (`over_cap_outcome` only).
- Moved to Phase 5:
  - writing `reference_run_s`;
  - the AC-3.1 (iv) test;
  - calling `validate` from `item_ops`;
  - the start-tree versus image `base_commit` tree check (G6);
  - the managed-path collision check (M8).
- Moved to Phase 6: re-grading `collected` attempts on later runs, and passing `blocking_cause`.
- Moved to Phase 9: the other `REGISTRY` kinds.

### Acceptance Criteria
```bash
# 1. The whole graders unit module passes (prediction builder, mapping, run ids, f2p_share, timeout fallback, C2, C3, validate, grade record); the trailing dot selects module tests.unit.test_graders only, not Phase 9's test_graders_* modules
./evals test --tier unit -k test_graders. 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 2. AC-3.2 (i): graders contain no model call (AST import scan, no provider strings, no socket during a stub grade)
./evals test --tier unit -k test_grader_has_no_model_call 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 3. AC-3.2 (ii)(iii): an item without both fail-to-pass and pass-to-pass references is refused
./evals test --tier unit -k test_item_requires_both_test_groups 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 4. design-doc L977: one pinned, one unpinned, one build-breaking hunk -> 1 pinned of 2 evaluable with 1 not evaluable
./evals test --tier unit -k test_c2_four_way_result 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 5. design-doc L978 (first clause): a simulated harness timeout gives a grade error, a second grade of the same stored diff, and no new trial record
./evals test --tier unit -k test_timeout_grade_error_regrades_stored_diff 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 6. design-doc L978 (second clause), unit side: the prediction carries no block for any test-patch path (create and edit-existing cases, D25)
./evals test --tier unit -k test_prediction_drops_test_patch_paths 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 7. design-doc L363-367: the fixed outcome mapping, including patch-not-apply grade error once then fail and flagged
./evals test --tier unit -k test_outcome_mapping 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 8. AC-5.1: the quality block (c1, per-group result, f2p_share, c2, c3, over_cap) on a schema-valid grade record, read back by quality_for
./evals test --tier unit -k test_trial_record_quality_block 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 9. design-doc L376-378: the per-test-runner failure table has a complete row for each first-item runner
python3 -I -S -c "import json; t=json.load(open('src/evals/data/runner-failures.json'))['runners']; print(sorted(t), all({'assertion','build_or_collection','no_tests_ran','infrastructure','origin'} <= set(r) for r in t.values()))"
# Expected: ['django-runtests', 'go-test', 'node-test', 'pytest', 'python-unittest'] True

# 10. M9 + M10 + settings: hash-locked swebench 5.0.2 venv and buildx in the control image; tracked grader settings values
python3 -I -S - <<'EOF'
import re, tomllib
lock = open('docker/control/swebench-requirements.txt').read().replace('\\\n', ' ')
reqs = [l for l in lock.splitlines() if l.strip() and not l.lstrip().startswith('#')]
df = open('docker/control.Dockerfile').read()
cfg = tomllib.load(open('evals.toml', 'rb'))
ok = (any(re.match(r'swebench==5\.0\.2\s.*--hash=sha256:[0-9a-f]{64}', l) for l in reqs)
      and all('--hash=sha256:' in l for l in reqs)
      and '--require-hashes' in df and 'buildx' in df and '/opt/swebench' in df
      and cfg['c2_pass_threshold'] == 1.0 and cfg['c2_green_runs'] == 3
      and cfg['grade_timeout_fallback_s'] == 1800
      and '{run_id}' in cfg['grader_harness_cmd'] and '{timeout_s}' in cfg['grader_harness_cmd'])
print('OK' if ok else 'FAIL')
EOF
# Expected: OK

# 11. [container tier — needs B1] graders' own path on real instances: reference fix is a C1 pass with the grader's architecture on the grade record; a collision instance is graded with the held-back tests applied; C2 runs in the instance image
./evals test --tier container -k test_s7_ 2>&1 | tail -1 | grep -cE '^tier=container ran=([3-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 1

# 12. [container tier — needs B1, B2] spike S7 on the operator's host writes its record for the current pin (agentfactory.pin commit=): pass, C1 pass, amd64 image, harness 5.0.2, emulated exactly when the host is not x86_64. doctor's own exit code is not the assertion (another spike may fail), so it is ignored
./evals doctor --deep </dev/null >/dev/null 2>&1 || true; pin=$(sed -n 's/^commit=//p' agentfactory.pin); python3 -I -S -c "import json,sys; r=json.load(open(sys.argv[1])); g=r['grader']; print(r['result'], r['c1'], g['image_platform'], g['harness_version'], g['emulated'] == (g['host_arch'] != 'x86_64'))" "var/spikes/$pin/S7.json"
# Expected: pass pass linux/amd64 5.0.2 True
```

### Gotchas (from codebase investigation)
- **Nothing container-based runs here.** This host has no runtime, no socket and no amd64 binfmt. AC 11 and 12 print a skipped count on this machine (phase-5.md G1; design-doc L525).
- **The S7 fallback is not a native path on arm64.** The design's fallback "local image build with `--task-repo`" (integration.md L85; design-doc L741) does not give native arm64 grading: `ImageSpec.arch` defaults to `amd64` and task Dockerfiles pin `--platform=linux/amd64` (phase-5.md D12; C10 L59, L115-116). Local builds only avoid the pull. The only non-emulated host is x86_64. Emulation changes timings, not verdicts (design-doc L886), and C2's per-hunk runs are emulated too (phase-5.md G2).
- **Harness evidence is from GitHub main, not the PyPI wheel.** It was read at GitHub main `02e7a74`, not the PyPI 5.0.2 wheel. Output paths (`logs/run_evaluation/…` versus `logs/evaluation/…`) and `--report-dir` conflict between sources (phase-5.md D13; codebase-snapshot.md L1131; C10 L29-35). That is why the argv and the log layout are settings templates, the wheel is hash-pinned, and S7 records the real flags and paths.
- **Resources.** All 500 Verified rows name `sweb.eval.x86_64.*` images of 1.05-1.91 GB compressed. Upstream recommends 120 GB disk, 16 GB RAM and 8 cores (phase-5.md G2; codebase-snapshot.md L1134). Docker Hub pull limits and grader egress to Hugging Face and Docker Hub are open deployment items (deployment.md A-36, A-37). Once the harness is in the control image, rebuilding that image in CI costs time (deployment.md L319).
- **The harness writes `logs/` and `<model>.<run_id>.json` into its cwd** (codebase-snapshot.md L1131). Run it under git-ignored `var/`, never at the checkout root, because `.gitignore` gains only `var/` and `evals.local.toml` (integration.md L314; phase-5.md G4).
- **Outcome needs `run_instance.log` markers.** The summary's "error" lumps together patch-apply failure, timeout and container failure, and none of them writes `report.json` (codebase-snapshot.md L1129; phase-5.md G5; C10 L123). `Reset Failed` and `Tests Errored` are unmapped in the design; their 5.0.2 class is UNVERIFIED.
- **Fuzzy apply hides deterministic mismatches.** The harness falls back from `git apply` to `--3way`, then `--reject`, then `patch --fuzz=5` (codebase-snapshot.md L1133; C10 L42, L105). A deterministic "does not apply" therefore repeats and becomes the agent's failure under design-doc L365-367. Example: the L3 start tree differs from the image's `base_commit` tree. L3's start is a fresh single commit (design-doc L278-279), so only the trees can match. Phase 5's admission must compare `start.start_tree` with the image tree (phase-5.md G6).
- **Patch-text hazards** (phase-5.md G7):
  - The collected diff must come from `git diff --binary --full-index --no-color --no-ext-diff`, because plain "Binary files … differ" lines cannot be applied. Confirm that Phase 3's `collect` uses these flags.
  - A rename has two paths: drop it if either one is a test-patch path.
  - Unquote `core.quotePath` paths before comparing.
- **Harness cache and run-id hygiene.** The cache key is run id + model + instance (`if report_path.exists()`), with one prediction per instance per run (C10 L85, L125; codebase-snapshot.md L1132). Hence `.g<n>.` in every run id. Gap 18's "trial id + grader version" alone would reuse a stale verdict (phase-5.md D5).
- **Dataset rows.** v5 needs the row fields `image`, `eval_script`, `log_parser` and `eval_type`. The `princeton-nlp/` copies lack them (codebase-snapshot.md L1135). `swebench eval verified` resolves the HF dataset at run time, so a local one-row dataset file is what makes `dataset_revision` true (phase-5.md G11).
- **Hunk counts depend on diff settings.** The same change was 14, 14 and 9 hunks at `-U0`, `-U3` and `-U10`, with C2 at 69 %, 69 % and 50 % (C13 L89, L217). A pure rename is 2 hunks with `--no-renames` and 0 with `-M` (C13 L90, L228). User or system `diff.*` config can move boundaries unless every flag is explicit and config is nulled (phase-5.md D17, G13). `-U0` then requires `git apply --unidiff-zero` (phase-5.md G12).
- **Runner-table limits.** The rows were measured on this host's go1.27.4, pytest 9.0.3 and node v22.23.5, not inside 2013-2023-era grading images (phase-5.md G14, G15). Hence `verified_in_image: false` until S7 and S8 check them. A removed symbol used at call time is exit 1 under pytest, indistinguishable from an assertion (C13 L75, L79). A Go test selected by name without `-tags` passes with `[no tests to run]` at exit 0 (C13 L127, L221).
- **C2 cannot use the harness's evaluation path.** The eval script runs only the gold test files, it has no custom test command, and it takes one prediction per instance (C13 L110-113). So C2 is a direct container run through `runtime` (design-doc L293). The repository path and environment activation inside the image (`/testbed`, conda `testbed`) must be parsed from `eval_script` and are UNVERIFIED (phase-5.md G20).
- **C2 cost.** One test run per hunk; a one-line Go mutation takes 4.4-4.6 s natively. Per trial that is about 1.5 min at the median, 7.4 min at p75 and 45 min at the maximum, before emulation (C13 L134-151; phase-5.md G19). Hence `c2_time_cap_s`.
- **`fable-implement` adds non-code hunks.** It writes and commits `todos/fable-implement/*` (`$S/fable-implement.formula.toml:L772-773`), may add a `.gitignore` hunk (L1168) and creates formatting hunks (L813-814). `collect` excludes `todos/` (M8, Phase 3). C2 and C3 must still filter by code-file patterns (phase-5.md G16, D16).
- **Environment gap.** A C2 precondition failure in the grading image may be environmental, not the agent's, because the agent's tests passed in L2/L3 (phase-5.md G24; six_sigma_gaps.md L279-297). Agent edits to `conftest.py` or test settings outside the test patch stay in the C1 prediction (phase-5.md G25).
- **Trust boundary.** Harness eval containers get `cap_add=["SYS_ADMIN"]` and the daemon's default network, and they execute agent-written code (C10 L50, L111). The design states no network policy for grading (phase-5.md G3). C2's `--network none` is a proposed reading. Constraining C1's containers would require patching the harness, which is forbidden (`as it stands`, integration.md L150).
- **Layer rule.** `graders` (layer 3) cannot import `rules` (same layer), `collect` or `runners` (layer 4) (design-doc L288-299). So `over_cap_outcome` takes `blocking_cause` as an argument, and the diff is read through `store`.
- **Fixtures must be synthetic.** SWE-bench Verified declares no licence (codebase-snapshot.md L1139; phase-5.md G26). Real rows are fetched at test or spike time into `var/` only.
- **Collision count and candidate.** The count of 17 collision items is from C10 L18 and L122. `django__django-11141` as one of them is INFERRED (phase-5.md G18), so the container test asserts the `new file mode` property before using it.
- **The design does not define where `quality` lives.** The AC-5.1 row (design-doc L119) says "trial record", but the trial block list (design-doc L569-578) has none and `grade` is its own record (design-doc L562) (phase-5.md D10; phase-3.md D2). Proposed reading (for human outline review): M3, grade record plus `quality_for`. The design-fixed test name `test_trial_record_quality_block` (design-doc L119) is kept and AC 8 selects it. Phase 2's M3 bullet renames it `test_grade_record_quality_block`; that rename is not taken here.
- **No `regrade` command.** The interface has none (design-doc L514-525), although integration.md and gap 18 rely on regrading (phase-5.md G21). Here a re-grade happens inside `grade_and_record` and, in Phase 6, on reconcile of `collected` attempts.
- **`-I` drops `PYTHONPATH`.** `PYTHONPATH=src python3 -I -S` does not put `src` on `sys.path`: measured in this worktree, `sys.path` is only the three `/usr/lib/python3.12` entries. Phase 1's `./evals test` runner must insert `src` itself, so the ACs above go through `./evals test` and read files only otherwise.

---

## Phase 5: Items and admission (design phase 6)

### Objective
Turn candidate SWE-bench-style cases into the first admitted `fable-implement` item set. Each item is admitted from events: a validation pass in both the grader's image and the item's L2/L3 image under the trial egress policy, a green suite with its duration S recorded, a per-(agent, item) time cap, three dates, collision and mode-safety checks, and a pilot. Every later cycle's quality and speed numbers depend on items whose environment, grader and contamination status have been proven, not assumed.

### Prerequisites
Phase 3 (runners, collect, monitor, identity, `src/evals/data/af-managed-paths.json`) and Phase 4 (graders, `graders.validate`, `src/evals/data/runner-failures.json`, spike S7). Through them this phase also depends on Phases 1 and 2 (settings, CLI, test tiers, privacy wall, pin, images L0/L1, the placeholder L3, constructor, schema, store, plan, `items`/`configs` loaders, minimal `configs.admit`).
Blockers gating container-tier ACs: B1 (container runtime reachable from the factory, plus amd64 emulation or an x86_64 grading host), B2 (subscription token file; the pilot and item curation spend tokens)

### Recommended Skill or Agent
`*implement` — the workstream is all one kind of work in one repository and one PR: stdlib Python for the pure admission rules in `items`/`configs`, the layer-5 `item_ops` and the CLI wiring; Dockerfile stages for L2 and the item L3; tracked data files for item records, the split, env recipes, model cutoffs and the cheapest configuration; and the existing CI unit tier. There is no cloud resource (so no *terraform) and no UI (so no *design). The container-tier work and spike S8 run on the B1 host through the same code.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Implementation Plan › Phase 6: Items and admission | L980-994 | Deliverables 1-3, source ACs AC-3.1/3.3/3.4/3.5/3.8/3.9, gaps closed 10, 11, 17, 19, 30, three phase acceptance criteria |
| design-doc.md | Key Components › Item admission | L381-396 | Admission from events in both environments; green ×3 or known-failing label; failure-kind and `interface-coupled`; cap = floor(agent) + N_full × S × margin with N_full = 3 (step ids); speed-item S limit; three dates and the cross-model rule in `configs.admit` |
| design-doc.md | Key Components › Images | L248-256 | L2 = one repository version's test environment with its suite run once at build; L3 = starting tree as one commit + factory init + posture + formula last; agent user without `sudo` |
| design-doc.md | Key Components › Trial factory | L258-264 | Egress proxy allows the model provider's hosts only (this is the "trial's egress policy" for the L2 validation run) |
| design-doc.md | Key Components › Trial remote | L278-286 | Local bare remote; scrubbed task text; `gh pr create` is the only `gh` call on that path |
| design-doc.md | Key Components › Modules | L288-299 | Layers: `items`/`configs` layer 2, `constructor`/`graders` layer 3, `runners`/`collect` layer 4, `item_ops`/`doctor` layer 5, `cycle` layer 6 (pilot cannot import `cycle`) |
| design-doc.md | Key Components › Trial status | L312-320 | `finished` allow-list; over-cap with no blocking cause is `finished` and failed; `invalid` causes |
| design-doc.md | Key Components › Decision rules | L398-401 | Noise floor measured on a fresh baseline pair after the set is fixed (pilot runs never feed it) |
| design-doc.md | Key Components › additions table rows (Phase 6) | L490, L494, L500 | Failure-kind classification, `interface-coupled`, suite-green repeats (`item_ops`, `items`); setting `suite_green_runs`; S, the cap formula, three dates and the date rule (`item_ops`, `items`, `configs`) |
| design-doc.md | Interface | L510-536 | `./evals item validate\|pilot\|list [ID…]` (L520); exit codes 0/2/3/64 (L532-534) |
| design-doc.md | Data Model › Tracked / Local | L553-567, L580-586 | `configs/<config_id>.json`; `items/<kind>/…` item, `split.json`, validation/pilot/admission/retirement events; private bundles under `$EVALS_PRO_DATA/raw/` |
| design-doc.md | AC Traceability rows AC-3.1, AC-3.3, AC-3.4, AC-3.5, AC-3.8, AC-3.9 | L105, L107-109, L112-113 | Fixed test names: `test_cap_includes_three_suite_runs`, `test_over_cap_is_failed_unless_blocking_cause`, `test_validate_reference_passes_start_fails`, `test_pilot_admission_rule`, `test_item_requires_provenance`, `test_no_held_out_repository_item_in_tuning`, `test_item_lifecycle_events` |
| design-doc.md | Constraints Respected › C-WE-G | L49 | `plan` refuses a sealed item outside its stage; private items under `$EVALS_PRO_DATA`; suite must pass in the trial image; cross-model date rule |
| design-doc.md | Decisions Made › Sealed set and held-out set | L707 | The sealed set and the held-out set are the same items for the first experiment |
| design-doc.md | Open questions for the operator (Q4, Q14) | L713-732 | Q4 reading = shortlist of integration.md D6.10; Q14 reading = planted regression on the baseline model at its lowest thinking level, no cross-model row until a post-cutoff set exists |
| design-doc.md | Risk Registry rows | L742-743, L759, L762, L769, L772 | L2 cannot be rebuilt / differs from grader; repositories open; red starting suite; private source leaving the machine; per-agent cap fails long suites; cross-model contamination |
| design-doc.md | Six-Sigma Caveats › closure rows 10, 11, 17, 19, 30 | L830-831, L837, L839, L850 | Collision check for repositories tracking managed paths; host fields and both-environment cross-check; failure-kind label; reference records + hashes, vanished source retires; opaque public ids |
| data.md | D2.5 Items and the split | L165-210 | Item record fields (L174-185), admission from events (L187-194), `split.json` and the sealed refusal (L196-200), private items (L202-209) |
| integration.md | D6.2 › The repository environment (L2) | L54-70 | Option A recipe in `items/envs/<env_id>/`; option B copy-out where S8 works; both-environment cross-check under the egress policy |
| integration.md | D6.10 Item sources | L344-360 | Shortlist: Verified (quality), Multilingual (other languages, held-out repository), agentfactory history (Go speed items), private history, post-cutoff sets |
| api.md | D1.5 Configuration identity and naming | L217-251 | Record `{agent, runner, formula_digest, profile, changed_factor, parent}`; profile allow-list; context keys equal the baseline's; weakest profile to create |
| scale.md | D4.2 Ordering | L37-78 | Breadth-first scoped to a stage; sealed stage opens only on a recorded screen decision (L60-65) |
| security.md | D5.5 The privacy wall | L135-166 | `$EVALS_PRO_DATA` two writable subtrees; the private-item refusal at L161-165 is superseded by the local remote |
| six_sigma_gaps.md | Gap 10 | L258-278 | Non-green starting state sends the agent down the fix-and-push path |
| six_sigma_gaps.md | Gap 11 | L279-297 | Agent environment vs grader environment |
| six_sigma_gaps.md | Gap 17 | L409-430 | Failure-kind classification; `interface-coupled` |
| six_sigma_gaps.md | Gap 19 | L449-463 | Commit references and hashes only (licences) |
| six_sigma_gaps.md | Gap 30 | L668-687 | Opaque ids for private items; history commits that may vanish |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/item_ops.py`, `src/evals/data/model-cutoffs.json`, `items/`, `configs/`, `tests/fixtures/items/`, `tests/unit/test_admission.py` and the other test files below | — | absent (greenfield; phase-6.md "Target files and current state") |
| `src/evals/items.py`, `src/evals/configs.py`, `src/evals/plan.py`, `src/evals/constructor.py`, `src/evals/rules.py`, `src/evals/schema.py`, `src/evals/store.py`, `docker/factory.Dockerfile` | — | absent today. Phase 2 creates them: `items`/`configs` are loaders only, plus the `config_id` scheme and a minimal `admit` (M1); the placeholder L3 sits on L1 with a synthetic one-commit repository (M5) |
| `src/evals/data/af-managed-paths.json`, `src/evals/{runners,collect,monitor,identity,parsers}.py` | — | absent today; Phase 3 creates them (M7, M8) |
| `src/evals/graders.py`, `src/evals/data/runner-failures.json` | — | absent today; Phase 4 creates them (over-cap function per M11; grading timeout falls back to 1800 s per M10) |
| `src/evals/{cli,settings,doctor}.py`, `evals.toml` | — | absent today; Phase 1 creates them (settings registry names `cap_margin`, `cap_floor_s`, `suite_s_limit`, `suite_green_runs`, M17) |
| `.agentfactory/models.json` | L94-99, L100-105, L130, L30 | `opus-5-5-high` = `ANTHROPIC_MODEL claude-opus-5-5`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW 500000`, `CLAUDE_CODE_EFFORT_LEVEL high`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS 1000000`; `opus-5-5-medium`; `fable-implement` → `opus-5-5-high`; `default` sets `ANTHROPIC_DEFAULT_HAIKU_MODEL claude-haiku-5-5`. There is no `low` profile and no Haiku profile (phase-6.md L48-52) |
| `.gitignore` | L1-40 | 40 lines; no `logs/` rule (phase-6.md L21-23) |
| `$S/fable-implement.formula.toml` | L276-345, L304-319 (push at L315), L794, L801, L811-815, L912-913, L964-969, L1066, L1072-1093 | the three unconditional full-suite steps `preflight-tests`, `phase-7-verify-wide-sideways` and `run-tests`; conditional re-runs; the quick-fix push to the default branch (phase-6.md L42-47, D11) |
| `$S/fable-implement.formula.toml` | L114-123, L146-149, L1286-1318; L686, L801, L863, L909, L1150, L1159-1161, L1178 | MODE chosen from `/pull/`, `/issues/`, the file-path branch and a `github.com/<o>/<r>/issues/<n>` string; `todos/fable-implement/` written, excluded from review and deleted; `git add -A` at cleanup (phase-6.md G1, G4) |
| `$A/internal/config/models.go` | L96, L124, L131, L145-150, L439-442 | `EnvEffortLevel`; `effortLevels = low, medium, high, xhigh, max, auto`; `IsEffortLevel`; `EffortRank` (`low` lowest); load-time rejection of any other value (phase-6.md L53-60) |
| `$A/internal/cmd/install.go` | L1607-1645 (list L1638-1642), L238-344, L168-174, L1689-1699 | managed exclude list `.agentfactory/*`, `.runtime/`, `AGENTS.md`, `.claude/`; init writes `.agentfactory/{hooks,githooks,store/formulas}`, `.claude/skills/`, `.runtime/`; `checkPython312` (phase-6.md L126-134, G6) |
| `$A/internal/worktree/worktree.go` | L56-60, L187-225, L205-213, L227-260, L567-605 | worktree symlinks `.claude/skills`, `.runtime`, `.agentfactory/AGENTS.md`; tracked `.claude/skills` merge-copy; `SetupAgent` writes under `.agentfactory/agents/<name>/` (phase-6.md L135-139) |
| `$A/internal/issuestore/mcpstore/lifecycle.go` | L32-35, L172-182 | `ResolvePyPath` returns the factory root when `<root>/py/__init__.py` exists; the server is `python3 -m py.issuestore.server` with `cmd.Dir = factoryRoot` (phase-6.md G2) |
| `$A/quickstart.sh` | L91, L1743-1747, L1765, L1800-1801 | go1.27.4 convergence; shell-rc effort default; `af install --init` configs are write-if-absent (phase-6.md G3, G10, G20) |
| `$A/USING_MODELS.md` | L91-107, L114-120 | tokenomics effort actuator; an empty effort value; a launch replaces the rc default (phase-6.md G20) |
| `$A/Dockerfile`, `$A/Makefile`, `$A/CLAUDE.md` | L22; L57-61, L99-101; L10 | L0 Go 1.24.2; `make test` / integration tier; `make test` named for the formula (phase-6.md L101-109, G10) |
| `.analysis/2/rootcause_concern_11.md` | L85-91, L100-110, L119-133, L166-178, L328-350 | Verified images x86_64, conda at `/opt/miniconda3`, image runs as root; per-repo test commands; 80 envs on Python 3.5-3.11; worktree vs installed package; must-dos: pin the test command, install the worktree (phase-6.md D9, G5-G9) |
| `.analysis/2/rootcause_concern_12.md` | L24-25, L81-86, L145-168, L237-240, L310-313, L328-330 | all four current models have a June 2026 cutoff; band share and pilot cost 115-510 trials; post-cutoff pool and licences; three-date rule; held-out repository suggestion (phase-6.md L71-93, G19) |
| `.designs/2/codebase-snapshot.md` | L1129-1141 | harness outputs in the working directory; dataset fields (`base_commit`, `environment_setup_commit`, `created_at`, `difficulty`, F2P/P2P, `image`, `eval_script`, `log_parser`, `eval_type`); licence NOT VERIFIED; custom instances via `--task-repo` (phase-6.md L142-147, G16) |

### Required Changes
Scope moves that land here: M5, M8, M11, M12, M13 (see synthesis Op 1). Moved OUT of design phase 6: the placeholder L3 belongs to Phase 2 (M5). Creating `af-managed-paths.json` and its drift test against the pin belongs to Phase 3 (M8). The `over_cap` grading function belongs to Phase 4 (M11). The sealed stage itself belongs to Phase 6 (design phase 7, design-doc L1001). The set report listing language, size and tooling (`test_set_report_lists_language_size_tooling`, AC-3.5 iii) belongs to Phase 6's `report`. The retirement rule "every configuration passes in the same time" (AC-8.5) belongs to Phase 7. Wiring the date rule into the manifest's model rows belongs to Phase 7 (M1).

In the Python files below, every `$EVALS_PRO_DATA/…` path is resolved through Phase 1's `settings.pro_data_dir()`. The literal name stays in `src/evals/settings.py` only, which Phase 1's AC 5 grep checks; the shell shim (File 17) reads the variable directly.

**File 1: `src/evals/items.py`** (modify — created by Phase 2)
- **Item schema checks**: the item schema carries the required fields of data.md L174-185 plus the design-doc additions. These are `v`, `kind: "item"`, `item_id`, `agent_kind`, `source{kind ∈ public-set|other-repository|agentfactory-history, dataset, revision, instance_id | repository, issue, fix_commit, test_origin, history_outcome ∈ none|wrong|reworked|discarded, content_hashes{…sha256}}`, `repo_id`, `language`, `repo_size_class`, `test_tooling`, `start{base_commit, start_tree}`, `env_id`, `task_digest` (the digest of the scrubbed text, never an issue URL: phase-6.md D4), `grader{type, fail_to_pass, pass_to_pass, test_file_patterns, code_file_patterns, runner, test_command, reference_fix}` (`code_file_patterns` and `runner` are the fields Phase 4 adds to the schema; `runner` is a `runner-failures.json` key equal to the env recipe's `runner`), `forbidden_refs`, `dates{issue_created, fix_merged, first_public}`, and `item_kind ∈ quality|speed`. It drops the per-agent `caps` field of data.md L182-183, because the cap is computed per (agent, item): phase-6.md D1. Every value is an enum, digest, id or RFC3339 timestamp (no free text, C-SEED-4). `first_public` may be the sentinel `"not-yet-public"`.
- **Cap**: add `N_FULL_STEPS`, `cap_s` and `cap_for` (design-doc L389-393). `cap_for` returns the cap with each input's origin (`seed` | `default` | `measured`) for the admission event:
```python
N_FULL_STEPS = {"fable-implement": ("preflight-tests", "phase-7-verify-wide-sideways", "run-tests")}
def cap_s(*, floor_s: float, n_full: int, suite_s: float, margin: float) -> int:
    return math.ceil(floor_s + n_full * suite_s * margin)      # cap_s(1500, 3, 120, 1.5) == 2040
def cap_for(agent: str, item: Item, events: list[Event], settings: Settings) -> CapSpec: ...   # floor from cap_floor_s[agent]
```
- S is not an item field (records are never rewritten; Phase 2 leaves it optional on the item until this phase). `cap_for` takes S from the `suite_s` of the item's latest passing `env=l2` validation event in `events` (`items.load_events`), with origin `measured`.
- **Static admission checks** (pure functions; tables are passed in, never read from disk here):
  - `managed_path_collisions(tracked_paths, patch_paths, managed)` → reason `managed-path-collision`. It fires when the reference fix or the test patch touches a managed path, or when the start tree tracks `.agentfactory/`, `.runtime`, or `todos/fable-implement/`. A tracked `.claude/skills` gets the label `claude-skills-merge` instead of a refusal (phase-6.md G1, G3).
  - `factory_root_shadow(tracked_paths)` → reason `factory-root-shadow` when the start tree has a top-level `py/__init__.py` or `py.py` (phase-6.md G2).
  - `task_text_mode_flags(text)` → reason `task-text-mode-unsafe`. The patterns are:
```python
MODE_UNSAFE = (re.compile(r"/pull/"), re.compile(r"/issues/"), re.compile(r"github\.com", re.I))
PATH_LIKE = re.compile(r"\A\s*\S+\.(md|txt|rst)\s*\Z")   # formula's "problem file path" branch ($S L149)
```
  - `runner_row_missing(item, runner_table)` gives reason `no-runner-row` when `grader.runner` is not a key of Phase 4's `runner-failures.json`. A language is admitted only once its runner has a row (design-doc L377-378, L749).
- **Failure kinds**: `classify_f2p(start_results, runner_table) -> dict[test_ref, kind]` with kind ∈ `assertion|build_or_collection|no_tests_ran|infrastructure`. It reads the Phase 4 `runner-failures.json` row named by the item's runner. `labels()` adds `interface-coupled` when any fail-to-pass test's kind is `build_or_collection` (design-doc L386-388, gap 17). It adds `known-failing` when the green runs left a known-failing list. It adds `unpiloted` to a sealed item admitted without a pilot (Gotchas, "Sealed items cannot be piloted"); Phase 9's `item list --json` reads this label.
- **Pilot rule**: `pilot_outcome(b, c, same_time_s) -> ("keep", None) | ("drop", "both-fail" | "both-pass-same-time")`. The item is dropped when both runs fail, or when both pass and `abs(b.busy_ms - c.busy_ms)/1000 < same_time_s` (data.md L189-193).
- **Admission**: `admission(item, events, split, noise) -> Admission{state ∈ candidate|refused|validated|admitted|dropped|retired, reason, labels, cap}`. It is computed only from events (data.md L187). `admitted` requires all of the following:
  - the latest `validation` events for `env=grader` and `env=l2` are both `pass`;
  - `hashes_match` is true;
  - provenance and the three dates are present;
  - the static checks pass;
  - a speed item has `suite_s < suite_s_limit`;
  - for a non-sealed item, the latest `pilot` event is `keep`.

  A later failing validation, or a `retirement` event (`source-vanished`, `hash-mismatch`), moves the item to `retired` (AC-3.9 ii, design-doc L839).
- **Split**: `split_violations(split, items)`. It reports any tuning item whose `repo_id` is in `held_out_repos`, any `sealed` item that is not in `held_out`, and any item missing from the split. Shape of the split file:
```json
{"v":1,"kind":"split","agent_kind":"implementing","tuning":["it-…"],"held_out":["it-…"],
 "held_out_repos":["repo-…"],"sealed":["it-…"]}
```
- **Ids**: a public item id is `it-` + 16 hex of sha256(canonical source reference). A private item id is random but has the same `it-<16 hex>` shape (`secrets.token_hex(8)`), so it is indistinguishable from a public id and fits Phase 4's run-id pattern. Its mapping is kept in `$EVALS_PRO_DATA/items/id-map.json` (gap 30; an unkeyed digest of a low-entropy id is reversible, design-doc L711).
- Layer rule: `items` keeps Phase 2's imports (`schema`, `store`, `settings`) and adds none; it never imports `configs`, `graders` or any module of layer 3 or above.

**File 2: `src/evals/item_ops.py`** (new; layer 5. It imports `settings`, `schema`, `store`, `runtime`, `items`, `configs`, `identity`, `constructor`, `graders`, `runners`, `collect`. It never imports `cycle` or `doctor`, per design-doc L288-299.)
- `validate(ids) -> list[ValidationResult]`, per item, in the control container:
  - **(a) Fetch and hash.** Fetch the source at its pinned reference into the control container. Compute the content hashes and compare them with `source.content_hashes`. A mismatch fails with `hash-mismatch`. A vanished source writes a `retirement` event with `source-vanished`.
  - **(b) Static checks.** Run them over `git ls-tree -r --name-only <base_commit>` and the patch paths. The managed table comes from `src/evals/data/af-managed-paths.json` and the runner table from `src/evals/data/runner-failures.json`.
  - **(c) Grader environment.** Call `graders.implementing.validate(item, row, settings=…, host=…)` (Phase 4). The reference `patch` must be resolved. Phase 4's start-state probe prediction (the one-line `.evals-start-probe` file) must be unresolved with every F2P test failing. Both run through the harness in the grader's image; the probe exists because the harness CLI drops empty predictions (phase-5.md D23).
    - Record the reference run's wall seconds as `reference_run_s` on this validation event.
    - Compare `start.start_tree` with `git rev-parse <base_commit>^{tree}` run in the grading image through `runtime.run_once`. A difference fails with `start-tree-mismatch`: otherwise the harness's fuzzy apply turns a deterministic mismatch into the agent's failure (Phase 4 Gotchas, phase-5.md G6; moved here by Phase 4).
    - The harness cwd is `var/grade/…` for public items and `$EVALS_PRO_DATA/raw/grade/…` for private items (phase-6.md G16).
  - **(d) L2 environment.** Build L2 for `env_id` and the item L3 through `constructor` (File 6). Start a container from the item L3 on the trial internal network behind the Phase 2 egress proxy, which allows provider hosts only (phase-6.md D5). Working as the agent user, inside an af-style worktree created with `git worktree add <factoryRoot>/.agentfactory/worktrees/wt-validate` (phase-6.md G7, G22):
    - apply the test patch → the F2P tests fail; classify their failure kinds;
    - apply the reference fix → F2P and P2P pass;
    - restore the starting state and run `items/envs/<env_id>/test.sh` with the pinned `grader.test_command` `suite_green_runs` times;
    - S = the median wall seconds of those runs.

    A test failing in every run becomes the known-failing list and its label. A test failing in only some runs gives reason `flaky-suite`. Any failing run while the proxy log shows a refused request in that window gives reason `egress` (design-doc L993).
  - **(e) Events.** Write one `validation` event per environment, then an `admission` event whenever the computed state changes. Example validation event:
```json
{"v":1,"kind":"event","event":"validation","event_id":"<yyyymmddthhmmssz>-<8 hex>","item_id":"it-…","env":"grader|l2",
 "result":"pass|fail","reason":"none|egress|hash-mismatch|managed-path-collision|factory-root-shadow|task-text-mode-unsafe|no-runner-row|start-tree-mismatch|flaky-suite|start-passes|reference-fails|no-s8",
 "hashes_match":true,"egress_policy_id":"sha256:…","image_digest":"sha256:…","host_arch":"x86_64|aarch64|arm64",
 "emulated":false,"suite_s":0,"suite_runs":3,"known_failing":0,"f2p_kinds":{"<test-ref-digest>":"assertion"},
 "reference_run_s":0,"at":"2026-…Z"}
```
  Event files are `items/implementing/events/<event_id>.json`, with unique ids per phase-3.md H21. For private items they go under `$EVALS_PRO_DATA/items/implementing/events/`. Last line per item: `VALIDATE item=<id> grader=<pass|fail|skip> l2=<pass|fail|skip> reason=<enum|none>`. Exit 0 when every requested validation ran and was recorded (pass or fail), 2 when the runtime or preflight is missing, 3 on a harness fault, 64 on a usage error (design-doc L532-534).
- `pilot(ids, max_trials) -> PilotSummary` (M13; proposed reading for human outline review: the pilot stays in this phase as a hard-count side run rather than moving to Phase 6, phase-6.md G12):
  - Scope: candidates whose latest validation passed and which are not in `split.sealed`. A sealed id is refused with exit 64.
  - Records: write a `manifest` with `cycle_kind: "pilot"` under `results/pilot-<pilot_id>/`. The configurations are baseline + cheapest, with repeats 1. `<pilot_id>` is `<yyyymmddthhmmssz>-<8 hex>` taken when the pilot starts (Phase 2's `<n>` id shape), and the pilot's cycle id is `pilot-<pilot_id>`; Phase 9's refresh pilots use the same name.
  - Order: every item under the baseline first, then every item under the cheapest configuration.
  - Execution: Phase 3's `runners.run_trial` (the `af_sling` runner, class `AfSling`) plus its monitor teardown, with the per-(agent, item) cap from `items.cap_for`. This phase passes `cap_s=items.cap_for(...)` through Phase 3's existing keyword `cap_s: int | None = None` (Phase 3 File 9, `runners.run_trial`). It adds no new keyword. `run_trial` passes the value to `AfSling.wait(h, cap_s, stall_s)` and to the monitor's `--cap-s` (with `--ceiling-s` = `cap_s × hard_ceiling_factor`). Phase 6's cycle passes it the same way. Journal `var/journal/pilot-<pilot_id>.jsonl` through `store.Journal`. Trial and grade records go under `results/pilot-<pilot_id>/`. Bundles go under `var/raw/pilot-<pilot_id>/`, or `$EVALS_PRO_DATA/raw/` for private items.
  - Stop: at once on a monitor status `usage_limit` or `auth` (Phase 3's status values; `RunEnd.reason` `infra:usage_limit` or `infra:auth`), and when `max_trials` attempts have been made. Restart: an attempt journaled `intent` or `launched` without a record is recorded `interrupted` and never adopted. Reconcile and drain are Phase 6.
  - Pilot events: write `pilot` events with `items.pilot_outcome`. `same_time_s` comes from the recorded noise decision when one exists; otherwise it is `pilot_same_time_frac × baseline busy`, with origin `default` in the event (phase-6.md D13).
  - Last line: `PILOT reason=<complete|max_trials|usage_limit|operator|fault> done=<n>/<m>`.
  - The pilot calls the profile checks of `configs.admit` but not its predictions clause. That clause belongs to cycle manifests (M1), and the pilot has no `predictions/<cycle>.toml`. Mechanism: `admit(..., predictions_path=None, prediction_hash=None)` skips the `prediction-missing` and `prediction-hash-mismatch` checks; only `item_ops.pilot` passes `None`, and every cycle manifest passes its prediction path.
- `list_items() -> Iterator[str]`. One line per item, in this field order: `<item_id> <state> reason=<enum|none> grader=<pass|fail|none> l2=<pass|fail|none> hashes=<match|mismatch|unchecked> provenance=<ok|missing> split=<tuning|held_out|sealed|none> labels=<csv|none>`. The final line is `ITEMS total=<n> admitted=<n>`. `state` is `Admission.state`. `grader` and `l2` are the latest `validation` event's `result` for that `env`, or `none` when there is no such event. `split` is `sealed` for an id in `split.sealed`, else `held_out` for an id in `held_out`, else `tuning`, else `none`; a sealed item is also in `held_out`, so it prints `sealed`. It recomputes everything from events and never touches the network.
- `describe_source(ref) -> dict`, a curation helper. It fills `content_hashes` and `dates`:
  - `issue_created` and `fix_merged` come from the anonymous GitHub API in the control container, which holds no credential (design-doc L547). The SWE-bench `created_at` is treated as `first_public` (pull request opened), not as the issue date (phase-6.md D16, G18).
  - It never writes problem text, patches or test text to a tracked file (gap 19, phase-6.md G21).

**File 3: `src/evals/configs.py`** (modify — created by Phase 2)
- Add `models_of(config) -> frozenset[str]`, the union of `ANTHROPIC_MODEL` and `CLAUDE_CODE_SUBAGENT_MODEL` when set. Add `load_cutoffs()` (reads File 4) and `date_refusals(config, baseline, items, cutoffs) -> list[Refusal]`. `admit` (Phase 2's signature `admit(cfg, *, baseline, registry, predictions_path, prediction_hash)`) gains a keyword `items=()`, and `date_refusals` runs inside it over those items (design-doc L395-396, L500). Phase 7 wires the manifest's model rows to it (M1).
```python
def date_refusals(config, baseline, items, cutoffs):
    ms = models_of(config) | models_of(baseline)
    if models_of(config) == models_of(baseline): return []          # same-model: label only (data.md L183-184)
    unknown = sorted(ms - cutoffs.keys())
    if unknown: return [Refusal("unknown-model-cutoff", m) for m in unknown]
    bound = max(first_instant_after(cutoffs[m]["training_cutoff"]) for m in ms)   # "2026-06" -> 2026-07-01T00:00:00Z
    return [Refusal("item-not-after-cutoff", i.item_id) for i in items
            if not all(later(i.dates[k], bound) for k in ("issue_created", "fix_merged", "first_public"))]
```
  `later("not-yet-public", bound)` is True (phase-6.md G18). The rule refuses only when `models_of(config) != models_of(baseline)`. Its two codes are `unknown-model-cutoff` (value: the model id) and `item-not-after-cutoff` (value: the item id), and Phase 7 wires them into the full `admit` unchanged.
- Effort validation: `CLAUDE_CODE_EFFORT_LEVEL` must be one of `low, medium, high, xhigh, max`, mirroring the pin's `effortLevels` minus `auto` (phase-6.md "Already exists" 1). `""` is refused, because its effect is unverified (phase-6.md G20).

**File 4: `src/evals/data/model-cutoffs.json`** (new; M12)
- One row per current model id, labelled with its origin. A model that is not in the table is refused by `date_refusals`.
```json
{"v":1,"kind":"model-cutoffs","models":{
 "claude-fable-5-2":{"training_cutoff":"2026-06","origin":"provider-docs","evidence":".analysis/2/rootcause_concern_12.md:81-83"},
 "claude-opus-5-5":{"training_cutoff":"2026-06","origin":"provider-docs","evidence":".analysis/2/rootcause_concern_12.md:81-83"},
 "claude-sonnet-5-5":{"training_cutoff":"2026-06","origin":"provider-docs","evidence":".analysis/2/rootcause_concern_12.md:81-83"},
 "claude-haiku-5-5":{"training_cutoff":"2026-06","origin":"provider-docs","evidence":".analysis/2/rootcause_concern_12.md:81-83"}}}
```

**File 5: `src/evals/data/af-managed-paths.json`** (modify — created by Phase 3; M8)
- Phase 3 creates the list for `collect`'s diff exclusion: the string arrays `always_excluded` and `excluded_if_untracked_at_start`, plus the evidence map `sources`. Because its entries are plain strings, this phase adds, only where absent, a top-level map `admission: {<entry>: "refuse" | "label" | "none"}` keyed by the entries of both arrays. Every `always_excluded` entry (`.agentfactory/`, `.runtime`, `todos/fable-implement/`) is `refuse`: Phase 3's array is the tracked-refuse list `managed_path_collisions` reads (phase-3.md File 6), so no second copy is added. `.claude/` is `label` (`claude-skills-merge`). It also adds the top-level array `root_shadow` (`py/__init__.py`, `py.py`). New pin evidence goes into `sources` (`install.go:1638-1642`, `worktree.go:56-60`, `worktree.go:567-605`, `lifecycle.go:32-35`, `$S` L801/L863/L1150). The Phase 3 container drift test then covers the new keys too.

**File 6: `src/evals/constructor.py`** (modify — created by Phase 2; M5)
- Add `l2_image(env: EnvRecipe, option: "A" | "B") -> ImageRef`. It builds `docker/factory.Dockerfile` target `l2` (or `l2-copy`) from the L1 digest, with named build contexts `env=items/envs/<env_id>` and `warmup=var/build/<env_id>/warmup`. Phase 2's `runtime.build(context, dockerfile, *, target, build_args, labels)` has no named contexts, so this phase adds a keyword `contexts: dict[str, Path] = {}`, passed as `--build-context <name>=<path>` (buildx, Phase 4). The warm-up tree is the earliest `base_commit` sharing that `env_id` (phase-6.md G8). The cache key is the recipe digest + L1 digest + host arch.
- Change `image(item, config)` so the item L3 is built `FROM` the L2 digest (`ARG L3_BASE`, which defaults to the L1 digest for Phase 2's placeholder). The item's starting tree comes from build context `start=<dir>`, and the existing single-commit seeding uses a fixed author and date. For a private item, `<dir>` is under `$EVALS_PRO_DATA/raw/build/<item_id>/` and the image tag carries only the opaque id (phase-6.md G17).
- Phase 2's `l3` step 1 copies `seed/` from its single staging context `var/cache/l3-context/<key>/`. This phase changes that copy to the named context `start` (`COPY --from=start`). `l3_image` gains the same `contexts` keyword and always passes `start`: `docker/trial/placeholder-seed/` for the placeholder, the item's starting tree otherwise. A private tree therefore never enters `var/cache/l3-context/`, and no item image is pushed, because Phase 2's `runtime` has no push call.

**File 7: `docker/factory.Dockerfile`** (modify — created by Phase 2)
- Add the L2 stages and parameterize the L3 base. The L3 build order of Phase 2 (init, `af install --agents`, posture, formula last, then remove `sudo`, `gh` stand-in, managed settings) is unchanged.
- The three `ARG`s that `FROM` lines use (Phase 2's global `L1_IMAGE`, and the new `GRADER_IMAGE` and `L3_BASE`) sit at the top of the file, before Phase 2's first `FROM`. A `FROM` sees only `ARG`s declared before the first `FROM` (Dockerfile reference, "Understand how ARG and FROM interact"). An `ARG` written between stages is scoped to the stage above it, and the next `FROM ${…}` would expand it to empty.
```dockerfile
# top of docker/factory.Dockerfile, before the first FROM: Phase 2's global ARG L0_IMAGE and ARG L1_IMAGE stay; add
ARG GRADER_IMAGE=scratch
ARG L3_BASE=${L1_IMAGE}
# … Phase 2's stages …
FROM ${L1_IMAGE} AS l2
USER root
COPY --from=env . /opt/evals/env/
RUN /opt/evals/env/build.sh          # env under /opt/evals/env/prefix; never edits /etc/profile, ~dev rc or dev's PATH (G6)
RUN --mount=type=bind,from=warmup,target=/opt/evals/warm-src \
    cp -a /opt/evals/warm-src /opt/evals/warm && cd /opt/evals/warm && \
    (/opt/evals/env/test.sh --warmup || true) && cd / && rm -rf /opt/evals/warm   # caches stay, tree goes (G8)
FROM ${GRADER_IMAGE} AS grader-env
FROM l2 AS l2-copy                   # option B: only where S8 passed, only on an x86_64 host (G9)
COPY --from=grader-env --chown=root:root /opt/miniconda3 /opt/miniconda3
FROM ${L3_BASE} AS l3                # replaces Phase 2's `FROM ${L1_IMAGE}` line of stage l3; its steps follow, seeding from context `start`
```
- Go environments: `build.sh` runs `go mod download` at build time with `GOTOOLCHAIN=local`, so a toolchain download is refused at build time rather than at test time (phase-6.md G10).

**File 8: `items/envs/<env_id>/{env.json,build.sh,test.sh}`** (new; one per admitted repository version)
- `env.json`: `{"v":1,"kind":"env","env_id":"…","repo_id":"…","language":"…","option":"A|B","arch":"amd64|arm64","warmup_commit":"<sha>","runner":"<runner-failures.json key>"}`.
- `test.sh` activates the environment itself (for example `. /opt/miniconda3/bin/activate testbed` or the recipe prefix) and then runs the command given as arguments, so `python3` on the agent user's PATH stays 3.12 for `af` (phase-6.md G6). The pinned per-item `grader.test_command` never names held-back test files (.analysis/2/rootcause_concern_11.md L332-333).
- Proposed reading (for human outline review): read "one environment recipe" (design-doc L982) as one recipe format proven by S8, with one recipe per admitted repository version. That gives at least two repositories, one tuning and one held-out, because AC-3.8 (ii) needs a whole held-out repository (design-doc L112) and one recipe admits only one repository (phase-6.md D8). Repositories follow the Q4 reading (integration.md L351-352): tuning from SWE-bench Verified, the held-out repository from SWE-bench Multilingual.

**File 9: `items/implementing/<item_id>/item.json`, `items/implementing/split.json`, `items/implementing/events/<event_id>.json`** (new tracked data)
- Proposed reading: `<kind>` is the agent kind (`implementing`), because data.md L174-175 leaves agent kind and item kind ambiguous (phase-3.md H30).
- The first admitted `fable-implement` items. Item records hold references and hashes only. `split.json` marks the sealed set equal to the held-out set (design-doc L707). Events are those written by `./evals item validate` and `./evals item pilot`. Curation uses `item_ops.describe_source` plus Verified's `difficulty` and the published per-instance results for the some-but-not-all band (AC-3.4 iv, integration.md L351).

**File 10: `configs/<config_id>.json`** for the cheapest configuration (new)
- This is the baseline model at its lowest thinking level (design-doc L983; Q14 reading L732). It is the same configuration for the pilot and for the planted-regression arm: one id, two manifest roles (M1). `config_id` uses Phase 2's scheme:
```json
{"v":1,"kind":"configuration","config_id":"<configs.config_id(record): first 16 hex of schema.digest over {agent,runner,formula_digest,profile}>",
 "agent":"fable-implement","runner":"af_sling","formula_digest":"<shipped fable-implement digest from the Phase 2 registry>",
 "profile":{"ANTHROPIC_MODEL":"claude-opus-5-5","CLAUDE_CODE_EFFORT_LEVEL":"low",
            "CLAUDE_CODE_AUTO_COMPACT_WINDOW":"500000","CLAUDE_CODE_MAX_CONTEXT_TOKENS":"1000000"},
 "changed_factor":"effort","parent":"<config_id of the opus-5-5-high baseline record>"}
```
- The context keys equal the baseline's (`.agentfactory/models.json` L94-99; api.md L240-241). Phases 2-4 write no `configs/` file, so this phase also writes the baseline record `configs/<baseline_id>.json` (agent `fable-implement`, the `opus-5-5-high` map, `changed_factor` null, no `parent`) with the same code; AC 8 resolves `parent` through it. Records are content-addressed, so a later writer of the same record produces the identical file.

**File 11: `src/evals/cli.py`** (modify — created by Phase 1)
- Wire `item validate [ID…]`, `item pilot --max-trials N [ID…]` and `item list` to `item_ops`. `--max-trials` is required and has no default: without it the command exits 64 (the hard trial count, M13). Usage errors exit 64.

**File 12: `src/evals/doctor.py`** (modify — created by Phase 1)
- Add spike S8 to the Phase 2 spike table, run by `doctor --deep`. For one item per shortlisted repository, it builds L2 by option A and, on an x86_64 host, option B through `constructor.l2_image`. It runs the item's F2P/P2P in each and compares them with `graders.validate`. It writes `var/spikes/<pin>/S8.<env_id>.json` through Phase 2's `store.write_spike(root, pin, "S8." + env_id, record)`. The record is Phase 2's `spike` kind (`{v, kind, id, pin, claude_code_version, host_arch, result, rung, checks, started_at, ended_at}`) with `id` `S8` added to the spike-id enum, `result` `pass` exactly when the option named by the env recipe's `env.json` `option` passed, and the extra fields `{env_id, option_a, option_b ∈ pass|fail|skipped-arch, emulated}`. `item_ops.validate` refuses an env whose current-pin S8 record is absent or has `result != "pass"`, with reason `no-s8`. S8 sits in `doctor` (layer 5) and calls layer-3 code only, because `doctor` cannot import `item_ops`, which is also layer 5 (design-doc L288).

**File 13: `evals.toml`, `src/evals/settings.py`** (modify — created by Phase 1; M17)
- Set the values. Each is a proposed default for human review and not a blocker (phase-6.md D14, G13):
  - `suite_green_runs = 3` (design-doc L385, L494);
  - `cap_margin = 2.0`, which absorbs the formula's conditional re-runs beyond N_full = 3 (phase-6.md D11);
  - `[cap_floor_s] fable-implement = 1500`, origin `default`; a seed value from `$EVALS_PRO_DATA` wins with origin `seed`. `cap_floor_s` is a TOML table keyed by agent, so its registry entry gets type `dict[str, int]`, which extends Phase 1's `Setting.type` (`int | float | str | Path`);
  - `suite_s_limit = 120` (speed items);
  - new name `pilot_same_time_frac = 0.10`.
- Write every top-level key above the `[cap_floor_s]` header and any later table. TOML assigns a key below a header to that table, so a later phase's top-level key appended at the end would land inside `cap_floor_s`.

**File 14: `src/evals/plan.py`** (modify — created by Phase 2, only if absent there)
- `plan` refuses a sealed item unless the stage is `sealed` and a screen decision is on record, and refuses it a second time (data.md L198-200). The split arrives inside `Records` as a schema-typed argument; `plan` never imports `items` (phase-3.md H27).

**File 15: `src/evals/graders.py`** (modify — created by Phase 4; M10)
- The per-item grading timeout reads `reference_run_s` from the latest `env=grader` validation event through `items.load_events` and passes it as `grade_timeout_s(item, settings, reference_run_s=…)`. The timeout multiple is Phase 4's. The 1800 s fallback remains only when no such event exists.

**File 16: tests** (new)
- `tests/unit/test_admission.py`: `test_admission_requires_both_environments`, `test_admission_requires_hash_match_and_provenance`, `test_item_lifecycle_events`, `test_item_requires_provenance`, `test_pilot_admission_rule`, `test_retirement_on_vanished_source`, `test_failure_kind_classification` (also: an item whose `grader.runner` has no row is refused `no-runner-row`), `test_interface_coupled_label`, `test_known_failing_list_requires_label`.
- `tests/unit/test_cap.py`: `test_cap_includes_three_suite_runs`, `test_over_cap_is_failed_unless_blocking_cause` (M11: an item with S, the cap from `items.cap_for`, a busy trial past the cap → failed; the same trial with a blocking infrastructure cause → invalid), `test_speed_item_suite_under_limit`, `test_reference_duration_sets_grading_timeout`.
- `tests/unit/test_item_checks.py`: `test_managed_path_collision`, `test_factory_root_shadow`, `test_task_text_mode_safe`.
- `tests/unit/test_split.py`: `test_no_held_out_repository_item_in_tuning`, `test_plan_refuses_sealed_outside_stage`, `test_pilot_refuses_sealed_item`.
- `tests/unit/test_configs_dates.py`: `test_cross_model_date_rule`, `test_unknown_model_cutoff_refused`, `test_cheapest_profile_is_baseline_model_at_low`.
- `tests/unit/test_pilot.py`: `test_pilot_hard_trial_count`, `test_pilot_stops_on_usage_limit`, `test_pilot_trials_never_feed_instrument`, `test_pilot_requires_max_trials`. These use a stub runner and spend no tokens.
- `tests/container/test_item_validate.py`: `test_validate_reference_passes_start_fails` (grader image and L2), `test_suite_green_three_times`, `test_l2_egress_refuses_download`, `test_l2_keeps_python312_first`, `test_full_suite_steps_match_formula` (the step ids in `N_FULL_STEPS` exist in the L3 formula store).
- `tests/fixtures/items/{synthetic-pass,downloads-at-test,tracks-agentfactory-dir,top-level-py-package,mode-unsafe-task}/`: synthetic tiny repositories, a local task repository (`--task-repo` layout) and env recipes. They are made by generators that take no seed file (C-SEED-4).

**File 17: `evals`** (modify — created by Phase 1)
- Phase 1 mounts `EVALS_PRO_DATA` read-only at `/run/evals/pro-data` and leaves the read-write sub-mounts to "the phase that first writes the two subtrees". `./evals item` writes the `items/` subtree first (data.md L208-209), so this phase adds `-v "$EVALS_PRO_DATA/items:/run/evals/pro-data/items:rw"` after the read-only mount in the final argv. The shim builds argv by prepending with `set --`, so the line sits above the parent's line in the script, as Phase 3 does for `raw/`. It runs `mkdir -p "$EVALS_PRO_DATA/items"` first, so the runtime does not create a root-owned directory.
- Phase 3's `collect` writes the `raw/` subtree (private bundles, harness cwds, `raw/build/`) first, so that sub-mount is Phase 3's under the same Phase 1 rule.

### Acceptance Criteria
```bash
# 1. Admission, lifecycle, provenance, pilot rule and failure-kind unit tests pass (AC-3.3 (ii), AC-3.4, AC-3.5, AC-3.9, gap 17)
for t in test_admission_requires_both_environments test_admission_requires_hash_match_and_provenance test_item_lifecycle_events test_item_requires_provenance test_pilot_admission_rule test_retirement_on_vanished_source test_failure_kind_classification test_interface_coupled_label test_known_failing_list_requires_label; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 9
```
```bash
# 2. Cap and over-cap unit tests pass (AC-3.1 (ii)-(iv); M10, M11)
for t in test_cap_includes_three_suite_runs test_over_cap_is_failed_unless_blocking_cause test_speed_item_suite_under_limit test_reference_duration_sets_grading_timeout; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 4
```
```bash
# 3. The cap formula floor + N_full x S x margin evaluates as designed
python3 -I -S -c 'import sys; sys.path.insert(0, "src"); from evals.items import cap_s; print(cap_s(floor_s=1500, n_full=3, suite_s=120, margin=1.5))'
# Expected: 2040
```
```bash
# 4. Managed-path collision, factory-root shadow and task-text mode-safety checks pass (gap 10; M8)
for t in test_managed_path_collision test_factory_root_shadow test_task_text_mode_safe; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3
```
```bash
# 5. No held-out repository item in tuning; plan refuses a sealed item outside the sealed stage; the pilot refuses sealed items (phase AC 3; AC-3.8)
for t in test_no_held_out_repository_item_in_tuning test_plan_refuses_sealed_outside_stage test_pilot_refuses_sealed_item; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3
```
```bash
# 6. Cross-model date rule, unknown-model refusal and cheapest-profile unit tests pass (design-doc L394-396, L983; M12)
for t in test_cross_model_date_rule test_unknown_model_cutoff_refused test_cheapest_profile_is_baseline_model_at_low; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 3
```
```bash
# 7. The model-cutoff table holds the four current models, origin-labelled (M12)
python3 -I -S -c 'import json; m=json.load(open("src/evals/data/model-cutoffs.json"))["models"]; print(sorted(m), sorted({v["training_cutoff"] for v in m.values()}), all(v.get("origin") for v in m.values()))'
# Expected: ['claude-fable-5-2', 'claude-haiku-5-5', 'claude-opus-5-5', 'claude-sonnet-5-5'] ['2026-06'] True
```
```bash
# 8. Exactly one cheapest fable-implement record: Opus 5.5 at low, factor effort, parent = the high baseline, every other profile key equal to the parent's
python3 -I -S -c 'import json,glob; R=[json.load(open(f)) for f in sorted(glob.glob("configs/*.json"))]; L=[r for r in R if r["agent"]=="fable-implement" and r["profile"].get("CLAUDE_CODE_EFFORT_LEVEL")=="low"]; B={r["config_id"]: r for r in R}; p=B[L[0]["parent"]]; s=lambda d: {k: v for k, v in d.items() if k != "CLAUDE_CODE_EFFORT_LEVEL"}; print(len(L), L[0]["profile"]["ANTHROPIC_MODEL"], L[0]["changed_factor"], p["profile"]["CLAUDE_CODE_EFFORT_LEVEL"], s(p["profile"]) == s(L[0]["profile"]))'
# Expected: 1 claude-opus-5-5 effort high True
```
```bash
# 9. Pilot hard trial count, usage-limit stop, isolation from instrument-v1 and the required --max-trials flag (M13; phase-6.md G12, G15)
for t in test_pilot_hard_trial_count test_pilot_stops_on_usage_limit test_pilot_trials_never_feed_instrument test_pilot_requires_max_trials; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 4
```
```bash
# 10. [container tier — needs B1] Reference passes and start fails in both environments; suite green x3 in L3 as the agent user; a suite that downloads at test time fails under the egress policy; af's Python 3.12 stays first on PATH; the N_full step ids exist in the formula (phase ACs 1-2; AC-3.3)
for t in test_validate_reference_passes_start_fails test_suite_green_three_times test_l2_egress_refuses_download test_l2_keeps_python312_first test_full_suite_steps_match_formula; do ./evals test --tier container -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5
```
```bash
# 11. [container tier — needs B1, B2] At least one item is admitted, and every admitted item has passing validation events from both environments, matching content hashes and provenance (phase AC 1; deliverable 3)
./evals item list | awk '$2=="admitted"{n++; if(!($4=="grader=pass" && $5=="l2=pass" && $6=="hashes=match" && $7=="provenance=ok")) b++} END{print (n>0 && b==0) ? "OK" : "FAIL"}'
# Expected: OK
```
```bash
# 12. [container tier — needs B1, B2] The split marks the sealed set (= held-out set), holds out at least one whole repository, covers every item and spans at least two repositories (AC-3.8; design-doc L707, L984)
python3 -I -S -c 'import json,glob; s=json.load(open("items/implementing/split.json")); I={d["item_id"]: d for d in (json.load(open(f)) for f in glob.glob("items/implementing/*/item.json"))}; ho=set(s["held_out_repos"]); print(len(ho) >= 1, len(s["sealed"]) >= 1, set(s["sealed"]) == set(s["held_out"]), all(I[i]["repo_id"] in ho for i in s["held_out"]), all(I[i]["repo_id"] not in ho for i in s["tuning"]), (set(s["tuning"]) | set(s["held_out"])) == set(I), len({d["repo_id"] for d in I.values()}) >= 2)'
# Expected: True True True True True True True
```

### Gotchas (from codebase investigation)
- **Managed-path collisions are real for agentfactory-history items.**
  - Exclude rules affect untracked files only, so a tracked file that af rewrites shows as modified. The formula's cleanup `git add -A` can then commit it (`$S` L1159-1161, L1178; phase-6.md G1).
  - `af install --init` configs are write-if-absent (`$A/quickstart.sh:1800-1801`). A repository that tracks `.agentfactory/*.json` therefore supplies its own historical factory configuration, for example `startup.json` with fidelity and improvement on (`$A/.agentfactory/startup.json:6-9`; phase-6.md G3).
  - At `4df8fdd^` the agentfactory repository tracks `.agentfactory/agents/` (18 files), `.agentfactory/store/` and `.claude/skills/` (phase-6.md D15). The collision check therefore refuses every public agentfactory-history item.
  - Proposed reading (for human outline review): keep the refusal. The first items come from public sets, and the `agentfactory-history` source kind waits for a design decision, so AC-3.5 (iv)'s third source kind is not met in this phase.
- **A top-level `py/__init__.py` makes `ResolvePyPath` return the item repository** (`$A/internal/issuestore/mcpstore/lifecycle.go:32-35`). The issue-store server then runs the item's own `py/` code with `cmd.Dir = factoryRoot` (`:172-182`; phase-6.md G2). `py/__init__.py` exists at `4df8fdd^`, `5d82709^`, `109037d^` and HEAD. [Inferred] Because `python3 -m` puts the working directory first on `sys.path`, a top-level `py.py` also shadows the store. That is why `root_shadow` lists both.
- **The scrubber is not enough to make the task text mode-safe.** `/pull/` anywhere in the task selects MODE=pr and `gh pr view` (`$S` L114-123). `/issues/` selects `gh issue view` (`$S` L146-148). A `github.com/<o>/<r>/issues/<n>` string triggers `gh pr view`, `gh repo view` and `gh pr lock` at submit (`$S` L1286-1318). Each of these voids the attempt (design-doc L316-317). Non-GitHub links such as GitLab `/-/issues/` survive the Phase 2 scrubber (phase-6.md G4).
- **The agent never receives the test command; the formula discovers it** (`$S` L289, L689-691, L1074, L1090). S and the green runs use the recipe's pinned command, but the agent may run another one, for example `./tests/runtests.py`, `tox` or `pytest -rA` behind `conda activate testbed` (.analysis/2/rootcause_concern_11.md L100-110; phase-6.md G5, D9). Proposed reading (for human outline review): pin the command per item and measure the mismatch rather than inject a hint, because a hint file would change the starting tree.
- **`af` needs Python 3.12 on PATH, but the Verified environments use Python 3.5-3.11.** `af install --init` aborts without 3.12 (`$A/internal/cmd/install.go:168-174`, `:1689-1699`), and the issue store spawns `python3` from PATH (`lifecycle.go:172`). L2 must not put the test interpreter first on the agent's PATH, and `test.sh` activates the environment itself. `test_l2_keeps_python312_first` guards this (phase-6.md G6).
- **Validate from the worktree, not the root.** The agent edits a worktree under `<factoryRoot>/.agentfactory/worktrees/wt-*`, and the repository cannot be installed editable in L2, which is built before the tree exists (design-doc L250-252). Validation from the factory root could pass on a path the agent never uses (phase-6.md G7). S and the green runs also run as the agent user in L3 with af's launch environment (phase-6.md G22).
- **The L2 warm-up must not leave later code in the image.** Warm up on the earliest `base_commit` of the `env_id` and delete the tree in the same `RUN` step. SWE-bench's `environment_setup_commit` can be later than an item's `base_commit` [recalled, UNVERIFIED] (phase-6.md G8).
- **Option B and host architecture (deployment Op 8 for this phase).** Every Verified image is x86_64 and pins linux-64 conda builds (.analysis/2/rootcause_concern_11.md L85-91, L119-128). Option B therefore works only on an x86_64 host, or with L0-L3 built for linux/amd64 under emulation. Option A on arm64 re-solves the environment and may disagree with the grader (phase-6.md G9). Option B copies to the same prefix `/opt/miniconda3` with root ownership changed, because the agent user has no `sudo` (design-doc L254-255). Every validation event records `host_arch` and `emulated` (design-doc L484, L831).
- **Go environments can fail on the toolchain.** HEAD-era `go.mod` carries `toolchain go1.27.4`, but L0 installs Go 1.24.2 (`$A/Dockerfile:22`) and only quickstart converges to the newer one (`$A/quickstart.sh:91`). With `GOTOOLCHAIN=auto` a toolchain download would be refused by the egress policy, failing the item for a reason unrelated to it. `go mod download` must run at build time (phase-6.md G10).
- **Classifying Go items needs Phase 4's runner table (hard dependency).** In `4df8fdd`, the held-back `worktree_test.go` calls `trackedSkillDirs(`, which the fix introduces. On the starting state the whole package fails to build, so the item is `interface-coupled` (phase-6.md G11).
- **The pilot cannot use Phase 6's spend protection.** It spends tokens before the cycle's usage detectors, drain file and caps exist (design-doc L998). `item_ops` is layer 5 and cannot import `cycle`, which is layer 6 (design-doc L297-298). Pilot cost is estimated at 115-510 trials (.analysis/2/rootcause_concern_12.md L158-166). Hence the required `--max-trials`, the stop on the monitor's `usage_limit` or `auth` status, and the pilot's own journal (phase-6.md G12; M13).
- **Pilot runs and the instrument check (G15).** The pilot's cheapest arm is the planted-regression arm of `instrument-v1` (design-doc L983). Pilot records live under `results/pilot-<id>/` with `cycle_kind: "pilot"`, so `store.load_records(<cycle>)` never feeds them to `rules.decide` (`test_pilot_trials_never_feed_instrument`). Item selection on that arm remains a bias. Proposed reading (for human outline review): report the bias, or use items not selected on that arm for the instrument stage (phase-6.md G15).
- **Sealed items cannot be piloted.** `plan` refuses a sealed item outside the sealed stage (design-doc L49, L994), and the pilot is item selection. Proposed reading (for human outline review): a sealed item is admitted on validation and provenance alone, with the label `unpiloted`. It is selected from published per-instance results, and `pilot` refuses sealed ids (phase-6.md G14; .analysis/2/rootcause_concern_12.md L325-327).
- **The pilot drop threshold is not available yet (D13).** data.md L191-193 uses the measured baseline-to-baseline difference, but the noise floor is measured only after the set is fixed (design-doc L400-401). On a fresh clone there is no seed value (scale.md L185-187). The `pilot_same_time_frac` default is a proposed value, labelled `origin: default` in each pilot event. It is superseded by a re-evaluation once a noise decision exists.
- **Cap inputs (D1, D11, D14, G13).**
  - design-doc L389-393 makes the cap per (agent, item) and governs over data.md L182-183's per-agent `caps`.
  - N_full = 3 is a floor. The formula also re-runs the suite conditionally (`$S` L811-815, L912-913, L964-969, L1087-1093), which is why `cap_margin` defaults to 2.0.
  - `floor(agent)` comes from the private seed data (22-25 min, .analysis/2/rootcause_concern_11.md L12-13), which is absent on a fresh clone. The seed floor was measured on a repository whose suite time is unstated, so it may double-count suite time. The cap event records each input's origin.
  - `cap_margin`, `cap_floor_s` and `suite_s_limit` are proposed defaults for human review, not blockers.
- **The three dates (D16, G18).** SWE-bench `created_at` is read as the issue date by .designs/2/codebase-snapshot.md L1137 and .analysis/2/rootcause_concern_12.md L92, but it is likely the pull request's creation date [recalled, UNVERIFIED]. Issue-created and fix-merged need the anonymous GitHub API, which has a low hourly limit, because the control container holds no credential (design-doc L547). `first_public` is defined nowhere in the dimension docs. A private, never-published item uses `"not-yet-public"`, which the rule reads as later than any cutoff.
- **Model cutoffs (G19).** No tracked file held per-model cutoffs before this phase. All four current models have a June 2026 cutoff (.analysis/2/rootcause_concern_12.md L24-25, L81-86), so with today's models every public item before 2026-07-01 is same-model only. Profiles can route sub-agents elsewhere (`.agentfactory/models.json` L30), so `models_of` must include `CLAUDE_CODE_SUBAGENT_MODEL`. Sub-agent models observed per request are Phase 3 identity's job (design-doc L573).
- **The cheapest profile (D12, G20).**
  - `low` is valid and is the lowest level (`$A/internal/config/models.go:124`, `:145-150`). `minimal` exists nowhere, and any other value fails every `af` launch with `--model` (`models.go:439-442`).
  - The record must declare `low` explicitly. An empty value exports `''` with an unverified effect (`$A/USING_MODELS.md:105-107`), and the shell-rc default is `xhigh` (`$A/quickstart.sh:1765`).
  - The tokenomics effort actuator lowers a declared level when it is on (`USING_MODELS.md:91-100`), so the trial keeps tokenomics off; `tokenomics_state` is on the trial record (design-doc L570).
  - api.md L248-250's "smallest model" reading is superseded by design-doc L732 and L983.
- **The pilot and the predictions clause.** Phase 2's minimal `admit` refuses a configuration with no `predictions/<cycle>.toml` hash (M1). The pilot has no prediction, so it calls only the profile checks. Proposed reading (for human outline review): the predictions clause applies to cycle manifests only (phase-8.md #37).
- **Private items (D3, G16, G17).** security.md L161-165's refusal of private items is obsolete, because the trial remote is local (design-doc L278-286, L762). The harness writes `logs/run_evaluation/…`, including `patch.diff` and `test_output.txt`, into its working directory (.designs/2/codebase-snapshot.md L1129-1131), and `.gitignore` has no `logs/` rule. For a private item the cwd must therefore be under `$EVALS_PRO_DATA`. The image store holds private source outside `$EVALS_PRO_DATA` (AC-1.5); images are never pushed, and tags carry opaque ids only.
- **Licences (G21; gap 19).** 30 of the post-cutoff pool are GPL-3.0 (.analysis/2/rootcause_concern_12.md L240), and Verified's licence is NOT VERIFIED (.designs/2/codebase-snapshot.md L1139). Only references and hashes are committed. The agentfactory source is AGPL-3.0 and is never copied (.analysis/2/rootcause_concern_12.md L217-219).
- **Phase placement (D6, D7).** design-doc L500 puts the date rule in `configs` here, against dependencies.md L95's increment 2. The sealed set is marked here (L984), but the sealed stage is Phase 6's (design-doc L1001). L3 is listed for design phase 6 (L982), but Phases 2-4 need it, so this phase owns only the item L2 and the L3 built on it (M5).
- **Layering for S8.** `doctor` and `item_ops` are both layer 5 (design-doc L297), and a module imports only from lower layers (L288). S8 therefore calls `constructor` and `graders` directly, and `item_ops` reads S8's record rather than importing `doctor`.
- **Calling the code directly.** `python3 -I` implies `-E`, so it ignores the `PYTHONPATH` environment variable; on this host (Python 3.12.3) `src` is absent from `sys.path` under `-I` even when that variable is set. Every direct call in this phase therefore uses `python3 -I -S -c 'import sys; sys.path.insert(0, "src"); ...'` (AC 3), and unit tests run through `./evals test`, which inserts `src` itself.

---

## Phase 6: The cycle, the report and the stored-cycle view (design phase 7)

### Objective
Turn the single-trial machinery of Phases 2-5 into one unattended, resumable `./evals` cycle that stops itself on the usage limit, writes a Markdown report from tracked records only, and lets `/perfeval-agent` produce a Verdict from stored bundles with every trial factory removed, which completes increment 1 (AC-INC-1).

### Prerequisites
Phases 2, 3, 4 and 5 (Phase 1 through them). The canary's `claude -p` fault fixtures are captured with Phase 3's fault-injection proxy `tests/instrument/fault_proxy.py` (M15). The cycle runs only items whose environment recipe Phase 5 proved, spike S8 (synthesis Op 9, boundary NP5 | NP6).
Blockers gating container-tier ACs: B1, B2

### Recommended Skill or Agent
`*implement` — every deliverable is stdlib Python in the one `evals` package (`cycle`, `report`, `view` plus additions to `rules`, `plan`, `schema`, `store`, `monitor`, `cli`, `doctor`), one Dockerfile stage, a shim edit and tests in the one repository and PR. That is the backend workstream of synthesis Op 7, and the domain splits there collapse into one phase (Op 9). The container-tier spikes (S9, canary capture, kill-and-resume) run with the same code on the operator's host once B1 and B2 exist.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Implementation Plan § Phase 7: The cycle, the report and the stored-cycle view | L996-1012 | Four deliverables, the source ACs, risks, gaps closed, and the four phase acceptance criteria |
| design-doc.md | Proposed Design § Interface | L510-547 | Command table (`run`, `plan`, `status`, `report [CYCLE]`, `perfeval CYCLE AGENT`); `run` flags; exit codes 0/2/3/64; the `STOP` line; stop-now and drain; reconcile's three cases; settings and the secret files |
| design-doc.md | Key Components ¶ "The report." | L421-426 | Per-agent table, closed verdict table, per-repository results, labels, claim limits, conditions (invalid/void/interrupted by cause, escalation rate, respawns, fidelity flags, per-step breakdown) |
| design-doc.md | Key Components ¶ "Usage-limit stop." | L340-353 | Monitor on the live transcript; canary before each trial and after an attempt without `instance_end`, run from L1 and never in the control container; two-attempt breaker; auto-continue off; non-limit canary failure retried for `infra_block_minutes`, then exit 3; Q10 |
| design-doc.md | Key Components ¶ "Decision rules." | L398-419 | Rule ids including `live-v1`; exact McNemar sizing; worked example infeasible; operating characteristics printed before the first trial and with every decision |
| design-doc.md | Component Dependency Graph, additions table rows | L477, L488, L492 | Usage canary in `cycle` (phase 7); verdict decision table in `rules` and `report` (phase 7); invalid-rate and escalation-rate reporting in `report` (phase 7) |
| design-doc.md | Key Components ¶ "Sequence of one trial", "Trial status." | L301-320 | `report.<agent>.json` captured at step 5; trial and grade records written at step 8; `finished` allow-list with the gap check; `max_attempts_per_slot` |
| design-doc.md | Key Components ¶ "Modules" | L288-299 | Layers: `view` is layer 3, `report` layer 4, `cycle` layer 6, `cli` layer 7 |
| design-doc.md | Key Components ¶ "Images.", "Improvement loop" | L248-256, L443-447 | L1 = `af` + Claude Code; L3 = factory initialisation; the analysis container is built from L1, laid out as a factory root, with no mount, no GitHub credential and model-provider egress only |
| design-doc.md | Proposed Design § Data Model | L549-590 | Record kinds and paths; `predictions/<cycle>.toml` with its hash in the manifest (L567); trial blocks including `breakdown` (L569-578); the raw store (L580-586); busy time counts tool-running time (L588-590) |
| design-doc.md | AC Traceability rows AC-2.3, AC-5.4, AC-6.3, AC-6.5, AC-8.3, AC-9.6, AC-10.2, AC-10.3, AC-INC-1 | L102, L122, L126, L128, L139, L149, L151, L152, L153 | Fixed test names this phase must ship |
| design-doc.md | AC Traceability rows AC-2.1, AC-2.5, AC-3.9, AC-4.4 | L100, L104, L113, L117 | Stdin closed; caps checked by `cycle` before each trial; `set unproven`; spread across repeats |
| design-doc.md | Executive Summary (claim limit); Constraints C-WE-H, C-T-10, C-T-11 | L33-37, L50, L73-74 | Claim limit computed from item count and measured disagreement, never a fixed figure; no cycle opens without a stored prediction per row; per-step breakdown in every report |
| design-doc.md | Cross-Dimension Trade-offs T5, T9, T11 | L603, L607, L609 | Reasons are enums rendered as sentences at report time; stop-now is the default and drain the opt-in; a seed figure is a floor, not an estimate; `run` makes the spike itself and stops with exit 2 when it fails |
| design-doc.md | Open questions for the operator Q3, Q7, Q9, Q10, Q11 | L713-732 | Readings taken: breadth-first scoped to a stage; 3 before 1; sealed = held-out; stop, 10 minutes unreachable, 3 attempts; later export |
| design-doc.md | Risk Registry rows | L748, L754, L763, L765, L766 | Flag unequal invalid rates; S9 fallback (merge per-trial reports); live stage rests on a model reviewer; closing line counts unpushed records; a waited-out session limit |
| design-doc.md | Six-Sigma Caveats summary rows 4, 5, 8, 14, 17, 23, 26, 27, 29, 30, 32 and declined clause 8 | L824-852, L861 | Cycle side of each gap; a running trial factory is adopted, never destroyed |
| ux.md | D3.2 Console output of a run | L34-66 | Line-oriented log; `plan`, `projected`, `orphans`, trial, `used`, `STOP` lines |
| ux.md | D3.3 Stop and resume | L67-89 | Stop-now (option A) and drain (option B, the run removes the file); reconcile table (its repository row is superseded) |
| ux.md | D3.4 The report and the verdict | L90-118 | Report contents in order (the `results/<cycle_id>/report.md` path is superseded by M4) |
| api.md | D1.1 Command surface | L29-83 | Commands; `run` and `plan` flags; selector, manifest-flag and cap semantics |
| api.md | D1.7 Exit codes and messages | L278-300 | Exit table; refusal template (what was refused, which rule, the one command that fixes it) |
| scale.md | D4.4 Sizes and statistics | L118-160 | `live-v1` inputs and the harness's bounded part; verdict order 3, 1, 2 and "the sealed stage when it has run"; spread |
| scale.md | D4.5 Caps, projection and normal stops | L161-191 | Caps before each trial; projection from own medians, else seed, else unknown; list-price table |
| integration.md | D6.6 `/perfeval-agent` on a stored cycle | L205-250 | View option A (factory-shaped view; `af` regenerates the report); collision refusal; separate `CLAUDE_CONFIG_DIR`; one formula digest per view; breakdown via pinned `perfeval.py` |
| six_sigma_gaps.md | Gap 4: The usage-limit stop has no machine-readable signal | L101-126 | Monitor, canary and breaker; the limit kind recorded |
| six_sigma_gaps.md | Gap 26: The live stage cannot be executed by this project | L579-592 | Bounded deliverable: timestamped prediction, allocation rule, analysis of a later native export |
| six_sigma_gaps.md | Gap 27: One pool of 10 items is sized for quality and for speed | L593-613 | Each condition and claim reported per item kind |
| six_sigma_gaps.md | Gap 32: `/perfeval-agent` needs a live factory, one population | L707-739 | Replay from stored bundles; selection of one configuration; S9 with the producing containers removed |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/cycle.py`, `src/evals/report.py`, `src/evals/view.py` | — | absent (greenfield; phase-7.md "Target files and current state") |
| `predictions/`, `reports/`, `results/`, `var/`, `tests/fixtures/canary/` | — | absent |
| `evals`, `evals.toml`, `src/evals/{cli,settings,doctor,privacy}.py`, `docker/control.Dockerfile`, `tests/{shim,unit,container}/` | — | absent today; created by Phase 1 |
| `src/evals/{schema,store,plan,rules,configs,items,runtime,constructor}.py`, `docker/factory.Dockerfile` (L0 by digest, L1, placeholder L3), `docker/egress/` | — | absent today; created by Phase 2 |
| `src/evals/{runners,collect,parsers,identity,monitor}.py`, `tests/instrument/fault_proxy.py`, `tests/fixtures/transcripts/2.1.322/` | — | absent today; created by Phase 3 (monitor status `usage_limit` with `limit_type ∈ {session, weekly}`, phase-4.md AC 14) |
| `src/evals/graders.py`; `src/evals/item_ops.py`, `items/`, `configs/` | — | absent today; created by Phases 4 and 5 |
| `.gitignore` | L1-40 | 40 lines, L37 `pro-data/`, L40 `IMPLREADME.md`; no `var/` or `evals.local.toml` line yet (Phase 1 adds them; synthesis P1 "Today facts") |
| `$SK/SKILL.md` | L17-21 | Run every command in the factory; "never run `claude` inside the factory environment: a launch there can purge the old session transcripts" |
| `$SK/SKILL.md` | L23-26, L28-46, L48 | Factory root `$HOME/af/<project>`; Setup: L31 globs `$HOME/af/*/.agentfactory/telemetry/steps/$AGENT.jsonl`, L33 `af root`, L34 `mktemp -d "$HOME/.cache/perfeval.XXXXXX"`, L40 `af agents list --json`, L41 store path, L42 `af telemetry status`, L43 `af telemetry report --agent --json`, L44 `--transcripts`; L48 stop when telemetry is off, the report has no rows or FORMULA is empty |
| `$SK/SKILL.md` | L192-207, L209-212, L222, L235, L256-271, L273-276 | The Verdict's 14 fields; apply "only when asked"; `tomllib` needs Python 3.11+; "Never verify less"; the run model greps agentfactory source; transcript dirs end `<worktree>--agentfactory-agents-<agent>`, grader sessions start "Current step:" |
| `$SK/scripts/perfeval.py` (1386 lines, sha256 `f142dec24e02d62b74f21762d4916c1ea6ec47ff6f0deda8c3257be50d4129fe`, phase-9.md L41) | L13, L30, L34 | stdlib, Python 3.9+; `SPAN_STATUSES = ("closed","gate-waiting")`; `IE_WEIGHTS = {"input":1.0,"cache_read":0.1,"cache_create":1.25,"output":5.0}` |
| `$SK/scripts/perfeval.py` | L139-144, L184-198, L370-376 | `json.load(fh)["rows"]` with `started`, `duration_ms`, `status`, `step`, `instance_id`; default transcript root follows `CLAUDE_CONFIG_DIR`; project dirs globbed by basename; `step_ids()` maps (instance, `step_title`) to `step_label` |
| `$SK/scripts/perfeval.py` | L407-414, L717-732, L1014-1057, L1064, L1070-1237 | `steps --json` and `tokens --json` shapes (`main_by_step` keyed by step title, `subagents_by_role` keyed by free-text description, `files_read`); parser (`--report` required, `--instances` L1028, `--json` L1029); `json.dump(..., indent=1)`; selftest in its own `mkdtemp` |
| `$A/.claude/skills/perfeval-agent/` | — | The pinned copy of the skill and its `perfeval.py` (deployment.md L153) |
| `$A/internal/cmd/telemetry.go` | L72-82, L89-98, L159-175, L281-290 | Shared flags `--instance --agent --export --json`; telemetry gate file `.agentfactory/.telemetry-gate` = `on`; JSON dispatch; `--agent` avoids `agents.json` |
| `$A/internal/cmd/telemetry_json.go` | L25-29, L95-100, L190-194, L295-339, L333-337, L349 | Always exit 0 and branch on `state`; envelope `{"v","state","rows","stats"}`; error envelope has no `rows`; DTO reads only step records, recovery log and startup config; `degraded` = malformed or dropped lines; `telemetryJSONRows` |
| `$A/internal/telemetry/store.go` | L22, L35, L277-320 | `rotatedSuffix=".1"`; rotation at 10 MiB; `ReadEvents` reads `<agent>.jsonl.1`, then `<agent>.jsonl` |
| `$A/internal/cmd/telemetry_context_read.go` | L55-61, L175, L354-406 | Recovery log and startup read; K10 token fields from the step-close record; `interruptedBy`: an empty `instance_id` matches any instance and the latest match wins |
| `$A/internal/worktree/worktree.go`; `$A/py/issuestore/store.py` | L398-405; L30-31 | Worktree id `wt-` + 6 hex (24 bits); instance id `af-` + 8 hex (32 bits) |
| `$A/internal/config/root.go`; `$A/internal/cmd/agents.go`; `helpers.go`; `mcpstore.go` | L11-31; L136-138, L146; L354-359; L34-46 | Factory marker `.agentfactory/factory.json`; `af agents list` reads `agents.json` and starts the Python issue store |
| `$A/Dockerfile` | L7-8, L17, L35-40 | `git curl wget sudo tmux jq build-essential`; a real `gh`; Python 3.12 on Ubuntu 24.04 |
| `$S/fable-implement.formula.toml` | L276, L794, L1066 | 32 `[[steps]]`; 0 `sling --agent` lines (no child agents); full-suite steps `preflight-tests`, `phase-7-verify-wide-sideways`, `run-tests` |
| `$CC` (Claude Code 2.1.322) | snapshot 4b L503-536, 8b L1158-1170 | `-p`, `--output-format text\|json\|stream-json`, `--model`, `--effort`, `--settings`, `--setting-sources`, `--permission-mode`, `--dangerously-skip-permissions` (rejected as root), `--no-session-persistence`; `--bare` is API-key only; `CLAUDE_CONFIG_DIR` moves the transcript root; `cleanupPeriodDays` defaults to 30. The binary only (not 4b) has `--permission-prompts`. String hits: `usage_limit_reached` 3, `rate_limit_event` 20, `api_error_status` 12, `seven_day_opus` 9, `autoContinueAtUsageLimit` 10 (phase-7.md External piece 4) |

### Required Changes
Scope moves landing here: **M4** (the report goes to `reports/<cycle>.md`, tracked and regenerated, outside the add-only `results/` tree); **M14** (this phase builds `./evals status` and `./evals plan`, and cycle-open refuses without `predictions/<cycle>.toml` and records its hash in the manifest); **M15** (the canary is keyed to `claude -p` fault fixtures captured with Phase 3's fault proxy). Work that moves out of design phase 7:
- The dashboard `dashboard/index.html` (M4) goes to Phase 7.
- The full `configs.admit` "prediction required" rule (design-doc L1016) goes to Phase 7. The admit-side refusal of a missing prediction hash is Phase 2's (M1).
- The improvement session and a view over tuning bundles go to Phase 8. `--no-improve` and `--dry-deliver` are accepted and are no-ops until then.

**File 1: `src/evals/cycle.py`** (new). Layer 6; imports only lower layers (design-doc L288-299).
- **new file**: constants, `run`, `open_cycle`, `reconcile`, `canary`, `breaker`, signal handling, the drain file, caps, projection, closing totals and `var/status.json`.
```python
STOP_REASONS = ("complete", "operator", "usage_limit", "cap_spend", "cap_wall",
                "instrument_not_fit", "fault", "preflight")   # "preflight" is a proposed extension (D-9)
EXIT_OK, EXIT_PREFLIGHT, EXIT_FAULT, EXIT_USAGE = 0, 2, 3, 64
LIMIT_TYPES = ("five_hour", "seven_day", "seven_day_opus", "seven_day_sonnet",
               "seven_day_overage_included", "overage", "unknown")   # phase-7.md D-2
DETECTORS = ("monitor", "canary", "breaker")
DRAIN_FILE, STATUS_FILE = "var/stop-after-trial", "var/status.json"
def run(opts: RunOptions, rt: Runtime, out: TextIO = sys.stdout, root: Path = Path(".")) -> int
def open_cycle(name: str, opts: RunOptions, root: Path) -> Manifest
def reconcile(cycle_id: str, journal: Journal, rt: Runtime) -> list[OrphanAction]
def canary(model: str, token_file: Path, rt: Runtime, fixtures: Path) -> CanaryResult  # ok | usage_limit(type) | auth | infra(reason)
def breaker(attempts: list[TrialRecord], n: int, window_s: int) -> bool
def stop_line(reason: str, cycle_id: str | None, done: int, planned: int) -> str
```
- **`run` order**:
  1. preflight (`doctor.preflight`, new in File 12; it adds a check that canary fixtures exist for the pinned Claude Code version);
  2. the run lock (`store`, Phase 2);
  3. `open_cycle` or resume;
  4. `reconcile`;
  5. header lines;
  6. the trial loop;
  7. stage decisions through `rules.decide`, printing each decision with the values its conditions took (ux.md L60-63);
  8. `report.write`;
  9. the closing lines.

  All console output goes to stdout. Only usage errors go to stderr. Lines, in this order:
```
preflight  ok   runtime <name version> | af <commit> | claude <version> | spike passed <date>
cycle      <cycle_id> open|resumed | stage: <name>
plan       <N> trials: <n1> baseline pass 1, ... | lanes <k>
projected  <N-done> trials remain | wall-clock: <t> | tokens: <n>      (each "unknown until measured", or "(seed floor: <t>)")
oc         screen-v1 identical <p> | faster25 <p> [| the rule cannot decide on this set]
orphans    none | <trial_id>: <action text>                               (one line per orphan)
[ 18/<N>]  <item_id>  <config name>  r<k>  started <hh:mm> | finished pass ... | invalid <cause> | will be attempted again
kept       <trial_id>: left in place (<cause>)                            (exit 3 only)
next       ./evals   resumes at trial <n+1>                               (non-complete stops only)
report     reports/<cycle_id>.md
used       this run: <tokens> output tokens | list-price <amount> | wall <t> [| overshoot <k> trial(s)]
unpushed   <n> record files | upstream <ref|none>
STOP reason=<reason> cycle=<id|-> done=<n>/<m>
```
  Proposed reading (for human outline review), on D-5 and D-6: the `STOP` line is last (design-doc L535, L1009). The unpushed-count line comes directly before it and is the "closing" count of L128 and L765. ux.md's `next` line moves above `used`. "Plan line first" means the `plan` and `projected` lines come before the first trial line. Seed-derived figures are labelled `seed floor`, never "estimate" (T9 L607, C-SEED-3 L54).
- **`open_cycle`** (M14, D-20):
  - It reads `predictions/<name>.toml`. If the file is absent, it prints `refused: cycle <name> has no stored prediction (C-T-10) | fix: add predictions/<name>.toml` (api.md L292-300 template), then `STOP reason=preflight cycle=<name> done=0/0`, and exits 2.
  - If the file is present, `rules.parse_prediction(bytes)` validates it, and the manifest records `prediction_path` and `prediction_sha256` (the sha256 of the file bytes, design-doc L567).
  - Manifest-shaping flags (`--repeats`, `--lanes`, a side cycle's configuration set) apply only at open. A different value on an open cycle is refused with exit 64 (api.md L76-80).
  - A side cycle (`--cycle NAME`) takes its item count, roles, repeats and lanes from `[cycles.<NAME>]` (File 11).
  - Cycle ids. Proposed reading (for human outline review): no earlier phase defines a cycle-id scheme.
    - A side cycle's id is its NAME, so the smoke cycle uses `results/smoke/`, `var/journal/smoke.jsonl` and `STOP … cycle=smoke`. Its manifest carries `cycle_kind: "side"` (File 7), so Phase 9's `cycle_index`, which counts `main` manifests, never counts it.
    - The default cycle's id is the setting `default_cycle` (File 11). Its prediction file name is fixed before the cycle opens.
    - A default `./evals` resumes the newest `main` cycle until it is closed, that is, until its latest `run` record has `stop.reason == "complete"`. The first `main` cycle's id is `default_cycle` (`fable-implement-1`). Each later one takes the newest `main` id with its trailing integer incremented (`fable-implement-2`, …), so its prediction file name is also known before it opens. `open_cycle` applies the same refusal to it; Phase 8's run 1 writes run 2's file.
- **`reconcile`**: the journal is replayed by `store` (Phase 2), and every container carrying the trial label is listed by `runtime`. No repository case exists (D-3, design-doc L540-542 governs over ux.md L85).

  | Found | Action | Line |
  |---|---|---|
  | container (running or exited) whose monitor status file says `done`, no record | collect, destroy, grade, breakdown, record | `orphans   <trial_id>: finished while unattended, collected` |
  | container still running | adopt: wait on its monitor status, then continue as above | `orphans   <trial_id>: still running, adopted` |
  | journal state `sealed` or `destroyed` (bundle sealed, no grade), or `graded` with no record | grade the stored bundle with `graders.grade_and_record` (Phase 4 hands this re-grade to this phase), then breakdown and record. For `graded`, the existing grade is used and no second grade is written. No container is needed | `orphans   <trial_id>: collected, graded now` |
  | container exited without `done`, or missing, with journal state before `sealed` | record `interrupted`, remove what is left | `orphans   <trial_id>: lost, slot reopened` |
  | journal state `fault-kept` | skip; never collect again | `orphans   <trial_id>: fault-kept, left in place` |
  | trial-labelled container not in this cycle's journal (for example one journaled by Phase 5's pilot in `var/journal/pilot-<id>.jsonl`, M13) | list only, never touch | `orphans   <container>: not in this cycle's journal, left in place` |

  Proposed reading (H-11): "exited" means collected whenever the root-owned status file reads `done`. `docker cp` reads a stopped container's files, so a finished run is not discarded after a reboot.

  Proposed reading (H-12): add a journal state `fault-kept`, written on the exit-3 path for each unverified factory, so that reconcile cannot loop. It persists until the container is gone; a missing `fault-kept` container is then recorded `interrupted`.

  The reconcile also writes a missing `run` record for a run killed without a signal (`end="reconciled"`, totals summed from that run's trial records; phase-3.md H29).
- **trial loop**, per slot from `plan.next_slots`:
  1. If `var/stop-after-trial` exists, start nothing new and stop with `reason=operator`.
  2. Check caps against this run's actuals: `--max-spend USD` (list price from Phase 3 `identity` volume × price table) stops with `cap_spend`; `--max-wall DURATION` (`^[0-9]+[smh]$`) stops with `cap_wall`. A running trial is never killed for a cap (api.md L81-83).
  3. Run the canary.
  4. Start the trial through Phase 3's `runners.run_trial` (the `af_sling` runner, class `AfSling`), with `cap_s` from Phase 5's `items.cap_for(agent, item, events, settings)` (`events` from `items.load_events`), passed as Phase 3's `run_trial` keyword `cap_s` (the same call Phase 5's pilot makes).
  5. Read the run's end. `RunEnd.reason == "infra:usage_limit"` (Phase 3 maps the monitor's `usage_limit` status) stops the run with `detector=monitor` and the monitor's raw `rate_limit_type` (File 9) as the LIMIT_TYPES value.
  6. Collect, destroy (both inside `run_trial`), then grade with Phase 4's `graders.grade_and_record`.
  7. Compute `view.breakdown` (File 3).
  8. Classify the end with `rules` and write the records with `store`. An over-cap attempt goes through Phase 4's `graders.over_cap_outcome(quality, over_cap_ms=…, blocking_cause=…)`, with `blocking_cause` from `rules`' end-of-trial classifier (Phase 4 hands this call to this phase).
  9. For an attempt without `instance_end`, run the canary again.
  10. Check the breaker.
  11. When a stage closes, pass `rules.decide` only the pairs that Phase 3's `identity.comparable` accepts. A pair with a mismatch is `void` and its field is named (design-doc L744). `cycle` makes this call because `rules` may not import `identity`. A failed `instrument-v1` stops with `reason=instrument_not_fit`.

  Proposed reading (H-7): the detectors run in a fixed order: monitor, then canary, then breaker.
  - A canary `infra` result takes the infrastructure path: retry for `infra_block_minutes` (10, Q10 reading), then `STOP reason=fault` and exit 3.
  - A canary `ok` followed by a tripped breaker still stops with `reason=usage_limit`, `detector=breaker`, `limit_type=unknown` (design-doc L1011). Both breaker attempts are `invalid`.
  - "Final minutes" in L345 reads as the final `stall_s` seconds of the attempt. The count is the setting `limit_breaker` (2).
- **`canary`**:
  - One headless request in a short-lived container from the L1 image on Phase 2's egress-proxy network, run as non-root, with no mount and no socket. It never runs in the control container (L343-345).
  - Env `CLAUDE_CODE_OAUTH_TOKEN` is read from `EVALS_CLAUDE_TOKEN_FILE`.
  - argv: `claude -p ok --output-format stream-json --model <the trial's model> --effort low --no-session-persistence` (H-9: weekly limits are per model). [UNVERIFIED] whether 2.1.322 also needs `--verbose` with `stream-json` under `-p`; `test_capture_canary_fault_fixtures` pins the exact argv.
  - The output is classified against `tests/fixtures/canary/<cc_version>/` (M15). An unknown shape is `infra(unknown_shape)`, never `ok`.
  - Proposed reading (D-8): exit 2 reads "no trial was started". Spike or canary tokens spent before that are reported on the `used` line and the run record. A non-limit canary failure before the first trial stays exit 3 (L351-352).
- **signals** (H-10, deployment.md A-16):
  - `signal.signal` handlers for SIGINT and SIGTERM are installed explicitly, because Python as PID 1 ignores SIGTERM without one.
  - The first signal is stop-now: the in-flight attempt is recorded `interrupted`, its partial bundle is sealed (Phase 3 `collect`), its factory is removed, and the run ends `STOP reason=operator` with exit 0.
  - Proposed reading: a second signal during sealing abandons the seal, leaves the journal at its current state for the next reconcile, and still prints the `STOP reason=operator` line.
- **drain**: proposed reading (D-10): the run removes `var/stop-after-trial` when it stops, and the stop reason is `operator`.
- **closing totals**:
  - The `used` line reads the run record totals (AC-10.2).
  - The `unpushed` line uses `store.unpushed_records` (File 8).
  - `var/status.json` (git-ignored) holds `{reason, cycle, done, planned, limit_type, detector, at}`. It mirrors the `STOP` line (api.md L290) and feeds `status`.
- **exit 3 path** (L533-534): finished trials are kept. Each unverified factory is journaled `fault-kept` and gets a `kept` line, then `STOP reason=fault`.
- Proposed reading (D-9):
  - Every exit-2 path, including a held run lock and a failed spike, ends with `STOP reason=preflight cycle=<id|-> done=<n>/<m>`.
  - `cycle=-` when no cycle is open.
  - An exit-64 usage error prints usage on stderr and no `STOP` line, because no run began.

**File 2: `src/evals/report.py`** (new). Layer 4.
- **new file**: `render(cycle_id: str, records: Records) -> str` (pure) and `write(cycle_id: str, root: Path) -> Path`, which writes `reports/<cycle_id>.md` (M4). Its inputs are tracked records only, read through `store` readers: `results/<cycle>/`, `configs/`, `items/`, `predictions/`. The Markdown report path (`render` and `write`) never opens, stats or lists anything under `var/` or `$EVALS_PRO_DATA` and never calls the runtime (AC-6.5 iii, L128). This scope is the Markdown report only: Phase 7 adds the dashboard writer to this module, and its one `var/` access is AC-9.5's existence check on `var/raw/<cycle>/<trial_id>.tar.xz` (phase-7.md File 16). Reasons are enums turned into sentences here (T5 L603).
- **sections, per agent, in this order** (L421-426; ux.md L101-117):
  1. The "What a run produces" table: one row per configuration, named from what ran, with hard items solved, C2 share, busy time per run and tokens per run. Each cell shows passes out of repeats and min/median/max busy time (AC-4.4, L117).
  2. The verdict, exactly one cell of Phase 2's `rules.verdict_table` (D-15: the table is pure in Phase 2 and rendered here; L843), 3 before 1 (Q7). While a stage is open it reads `no verdict: stage <name> incomplete (<n>/<m> trials)`. A side cycle whose manifest names no rule renders the named non-verdict `no rule in manifest`, which is a proposed table cell.
  3. The same table per repository (`labels.repo_id`), followed by `Repositories: <list>` naming the repositories the verdict rests on (AC-8.3, L139). The set listing gives each repository's language, size class and test tooling.
  4. Labels: `set unproven` until an `agreement` record exists that could have failed (L113; risk L764). No phase before Phase 9 writes an `agreement` record, so the label always shows here; Phase 9's `rules.set_unproven` later decides when it lifts; contamination; `pre-cutoff public items: same-model comparison only`; `interface-coupled` items reported apart from quality comparisons (L388); a fixed label for the private repository (L850).
  5. Claim limits (C-WE-H L50, L33-37): the smallest detectable drop from `rules.claim_limit(n, measured disagreement)` per item kind (L847), or `no loss detectable at this n and rate`; the defect kinds the grader does not see; `nothing is claimed for repositories, task sizes or agents not run`; the repository list.
  6. Operating characteristics of `screen-v1`: P(pass | identical) and P(pass | 25% faster), plus `the rule cannot decide on this set` when the second is below 0.5 (L408-414).
  7. Conditions: invalid, void and interrupted counts per configuration by cause, with the elapsed time at invalidation, and void pairs by the mismatching held-constant field; escalation rate, or `escalation rate: not measured` when the trial records carry no escalation value because spike S3 dropped the signal (H-23, L322-327; read from the tracked trial records, never from `var/spikes/`); respawns and fidelity flags per configuration; a flag on a comparison whose arms differ in invalid rate (L748); the per-step breakdown of the median run, keyed by step id (C-T-11 L74).
  8. `pair_gap_s` per pair, with pairs beyond `pair_gap_max_s` reported split, and first-pass against interleaved baseline drift (L834).
  9. A flag for each test that fails under every configuration (L837).
  10. The `live-v1` result, labelled `rests on a model reviewer` (L763).
  11. Cycle totals and progress: tokens, list price and wall per run, summed, and finished slots out of planned (AC-9.6, L149).

**File 3: `src/evals/view.py`** (new). Layer 3.
- **new file**:
```python
def one_trial_layout(bundle: Path, dest: Path) -> Layout       # report.<agent>.json, steps (.1 then live), transcripts/
def run_perfeval(layout: Layout, agent: str, perfeval: Path) -> tuple[dict, dict]   # steps --json, tokens --json
def breakdown_from_perfeval(steps: dict, tokens: dict, steps_log: Path) -> dict      # pure; keyed by step id
def layout(cycle_id: str, agent: str, trial_ids: list[str], dest: Path) -> Path     # factory-shaped view, pure filesystem
def build(cycle_id: str, agent: str, trial_ids: list[str], rt: Runtime) -> ViewRef  # analysis container from the "analysis" stage
def run_verdict(view: ViewRef, rt: Runtime, token_file: Path) -> VerdictRef          # headless /perfeval-agent (S9)
```
- **breakdown** (AC-5.4, L122):
  - Proposed reading (H-13): `cycle` computes it at record time in the control container, before the trial record is written, because records are immutable (L553-554). It runs the pinned `perfeval.py` from Phase 2's pinned clone (File 14) over a one-trial layout made from the extracted bundle: `python3 -I perfeval.py steps --report R --steps-log S --json` and `tokens --report R --agent A --steps-log S --transcripts T --json`. `--transcripts` is always explicit (H-17).
  - It refuses when the report's `.state` is `"error"` or `rows` is empty (H-2).
  - Proposed reading (H-15): keys are step ids, mapped from `step_title` to `step_label` in the steps log (perfeval.py:370-376). Sub-agents are aggregated by step ("sub-agents in <step>", perfeval.py:707-709). `subagents_by_role` keys and `files_read` are dropped.
  - The stored parts are IE-weighted, plus raw token counts recovered by dividing by `IE_WEIGHTS` (H-14).
  - Block shape: `{"source":"perfeval","perfeval_sha256":…,"steps":[{"step_id","runs","median_min","ie","input","cache_read","cache_create","output"}],"subagents_by_step":[{"step_id","ie"}],"graders":{"sessions","ie"},"children":[]}`. `children` is empty for `fable-implement` (0 `sling --agent`).
- **layout** (integration.md L212-231; H-1, H-3, H-5):
  - Inside the analysis container the view root is `$HOME/af/evals-view`, the only factory under `$HOME/af/`. `layout` itself writes only under its `dest` argument, and unit tests pass a `dest` under `var/tmp/`. The control container's `HOME` is `/tmp` (Phase 1 shim), so no host or control-container `$HOME` path is used.
  - `.agentfactory/telemetry/steps/<agent>.jsonl` is each selected trial's `.jsonl.1` then `.jsonl`, concatenated.
  - `.agentfactory/store/formulas/<formula>.formula.toml` is the formula text that ran. A view holds one formula digest; a second digest is refused.
  - Transcript trees go side by side under `transcripts/projects/`. Each trial's `report.<agent>.json` is copied beside it for INCIDENTS, and no merged recovery log is written (H-4).
  - The view refuses a set in which two trials share an instance id, or a transcript project-dir basename (that is, a worktree id).
  - Only the selected bundles enter the view. `--instances` is never relied on (D-14).
- **build**: copies the layout into a container from the `analysis` stage (File 15) with `runtime` copy-in, on the egress-proxy network, with no mount, no socket and no GitHub credential (L443-447).
- **run_verdict** (S9):
  - argv: `claude -p "<prompt invoking /perfeval-agent <agent>>" --output-format stream-json --model <baseline model> --settings <analysis settings> --setting-sources <pinned by S9>`. The approval mode is pinned by S9: one of `--permission-prompts none` (binary only), `--permission-mode`, or `--dangerously-skip-permissions` as non-root. Never `--bare` (H-18).
  - `CLAUDE_CONFIG_DIR` points outside the view's `$HOME/.claude` (H-17, D-22).
  - Proposed reading (H-16): the Verdict prose goes only to the raw store, `var/raw/<cycle>/verdict.<agent>.<n>.txt`. The tracked `verdict` record at `results/<cycle>/verdicts/<agent>.<n>.json` (Phase 2's path) holds `{cycle, agent, trial_ids, formula_digest, text_sha256, controller}` with enums and digests only.
  - S9 fallback (design-doc L754): while the current pin's `var/spikes/<pin>/S9.json` is absent or has `result != "pass"` (Phase 2's spike field), `perfeval CYCLE AGENT --verdict` refuses with exit 2 and names that record. The report's per-step breakdown then comes from merging the stored per-trial `breakdown` blocks.

**File 4: `predictions/smoke.toml` and `predictions/<default cycle id>.toml`** (new)
- **new files**. Proposed schema (H-20 leaves it undefined; tracked, so numbers and enums only, no free text):
```toml
v = 1
kind = "prediction"
cycle = "smoke"
written_at = "2026-12-01T00:00:00Z"      # RFC3339 Z; the implementer writes the real time
[[row]]
role = "candidate"                       # enum: candidate | planted_regression | no_formula
metric = "busy_time_saving"              # enum
basis = "none"                           # enum: analyst | none
```
- Version 1 of this schema: top-level keys `v`, `kind`, `cycle`, `written_at` and `row`; each `[[row]]` has `role`, `metric` and `basis`, plus optional numeric `low` and `high`. `rules.parse_prediction` refuses any other key (no free text in a tracked file), and it dispatches on `v`, so a later version can add keys. Phase 7 adds `config_id` to `[[row]]` in its version bump and matches rows to manifest rows by `role`; a version-1 row has no `config_id`.
- The manifest maps roles to configurations, not the prediction file: its `rows: [{config_id, roles}]` field (File 6) names the configuration that holds each role.
- The default cycle's file covers the first `fable-implement` cycle: Opus 5.5 `high` against `medium` (C-WE-A). Its cycle id is the `default_cycle` setting (File 11), so the file is `predictions/fable-implement-1.toml`.
- No earlier phase writes the `opus-5-5-medium` candidate record. This phase writes `configs/<config_id>.json` for it with Phase 5's record code: the baseline map with `CLAUDE_CODE_EFFORT_LEVEL` `medium`, `changed_factor` `effort`, `parent` the high baseline. It skips the write when the record already exists. Its candidate row carries `low = 0.10`, `high = 0.26`, `basis = "analyst"`: the analyst's range, about 10% if only thinking shrinks and 23-26% at the public cost ratio (phase-7.md H-20, concern 15 L198). Other roles carry `basis = "none"`.

**File 5: `src/evals/rules.py`** (modify — created by Phase 2, extended by Phase 3)
- **`claim_limit(n_items: int, disagree_rate: float | None = None, alpha: float = 0.05, power: float = 0.8) -> float | None`**:
  - Exact conditional McNemar, one-sided.
  - With `disagree_rate=None`, every discordant pair is a loss (p01 = 0, δ = ψ).
  - With a measured ψ, discordance is held at ψ (p10 + p01 = ψ) and δ ≤ ψ.
  - It returns the smallest δ on a 0.001 grid, rounded to 3 decimals, whose power reaches `power`, or `None` ("no loss detectable at this n and rate").
  - It reuses Phase 2's exact McNemar power. Proposed reading (H-19): these parameters. Regression values are n=10 → 0.581; n=10, ψ=0.2 → None.
- **`parse_prediction(data: bytes) -> Prediction`** (pure; `tomllib`) and `prediction_sha256(data) -> str`.
- **`live_allocation(issue_number: int, profiles: tuple[str, str]) -> str`** returns `profiles[issue_number % 2]` (scale.md L131-133).
- **`decide_live_v1(prediction: Prediction, manifest_opened_at: datetime, export: LiveExport | None) -> Decision`**:
  - It refuses when the export's first live run is not later than the manifest that holds the prediction hash.
  - `export=None` returns the outcome `pending_export`.
  - The tracked decision holds the two outcomes and counts only (scale.md L136-142).
  - Proposed reading (H-20): the evaluation half is tested on a synthetic export only until Q11 is answered.
- **verdict derivation**: verdict 1 also requires the sealed stage's pass when that stage has run (scale.md L152).
- **gap check**: proposed reading (D-12/H-6): tool-running time counts as busy, as in L588-589. If Phase 3's gap check counts only request-in-flight time, change it here.

**File 6: `src/evals/plan.py`** (modify — created by Phase 2)
- **side cycles**: build the manifest of `[cycles.<name>]` with the first N admitted items by id order, its roles and its repeats. The configurations go in the manifest field `rows: [{config_id, roles: [<role>, …]}]`, the name Phase 7 File 7 uses (Phase 2's `CycleManifest` carries it), with exactly one row holding `baseline`. For `[cycles.smoke]` that is `[{<opus-5-5-high id>, ["baseline"]}, {<Phase 5 cheapest id>, ["candidate"]}]` (File 11).
- **default cycle**: the same `rows` field holds the baseline (`opus-5-5-high`), `candidate` = the `opus-5-5-medium` record (File 4) and `planted_regression` = Phase 5's cheapest record (instrument-v1's planted arm, design-doc L983; the three configurations of Phase 2's first-experiment manifest), so its prediction file carries a `candidate` and a `planted_regression` row.
- **sealed stage** (deliverable 4): planned only after `screen-v1` passes for some profile; runs those profiles and the baseline on the sealed items (sealed = held-out, Q9). `plan` refuses a sealed item outside that stage (C-WE-G) and a second sealed stage in a cycle (data.md L198-200). Proposed reading (H-22): "runs once" means the stage. An `interrupted` or `invalid` sealed attempt is still replaced, up to `max_attempts_per_slot`.

**File 7: `src/evals/schema.py`** (modify — created by Phase 2)
- manifest (one schema version bump, as Phase 2's `CycleManifest` note requires): add `prediction_path`, `prediction_sha256`, and the value `side` to Phase 2's `cycle_kind` enum (`main|pilot`) for `--cycle NAME` side cycles (File 1 "Cycle ids"). The `rows: [{config_id, roles}]` field is Phase 2's `CycleManifest` field (File 6).
- run record: add `stop = {reason ∈ STOP_REASONS, limit_type ∈ LIMIT_TYPES | null, detector ∈ DETECTORS | null}` (D-18) and `end ∈ {normal, reconciled}`. `stop.limit_type` holds the raw value (the monitor's `rate_limit_type`). Phase 3's two-value `limit_type` (`session|weekly`) stays on the monitor status file only.
- trial record: the `breakdown` block shape (File 3).
- kinds: `verdict` (File 3), the `live-v1` decision fields, and the prediction schema (File 4).
- Proposed reading (D-2): the raw limit type uses the full six-value enum plus `unknown`.

**File 8: `src/evals/store.py`** (modify — created by Phase 2)
- journal: add state `fault-kept` (H-12). Replay returns it and `next_slots` treats the slot as open.
- **`unpushed_records(root: Path) -> tuple[int, str | None]`**: counts files under `results/ configs/ items/ predictions/ reports/` that are untracked, modified, or in commits not on the upstream. It uses `git -c safe.directory=<root> status --porcelain --untracked-files=all -- …` and `git diff --name-only @{u}...HEAD -- …` when an upstream exists, returning `(n, None)` otherwise. Proposed reading (D-21, H-24): this definition.
- reconcile support: write the missing `run` record for a dead run (File 1).

**File 9: `src/evals/monitor.py`** (modify — created by Phase 3)
- **status file**: besides Phase 3's `limit_type ∈ {session, weekly, unknown, null}`, write `rate_limit_type`, the raw value from the limit record (`rate_limits.rate_limit_type`, phase-4.md G15), mapped into the six-value enum, with `unknown` for an unlisted value (D-2).

**File 10: `src/evals/cli.py`** (modify — created by Phase 1)
- **`run`** (and the default action): replace Phase 1's stub (phase-1.md D17) with `cycle.run`, passing every flag of L527-530. A bad `--max-spend` or `--max-wall` value is exit 64.
  - When the first argument starts with `-` and is not `-h`/`--help`, `main` inserts `run` before parsing. Phase 1's parser maps only an empty argument list to `run`, so without this `./evals --cycle smoke` (AC 11) would be an unknown option, exit 64.
- **`plan`**: accepts `--agent`, `--config`, `--item` and `--cycle`. It prints the `plan` and `projected` lines and stops (api.md L56). It needs no runtime. With no admitted item it still prints both lines with zero counts (`plan       0 trials: | lanes 1`, `projected  0 trials remain | …`), so AC 8 holds on a checkout without B1.
- **`status`**: needs no runtime. Without one, the orphans line reads `orphans    unknown (runtime not found)`. Five lines:
```
cycle      <cycle_id> open | stage <name>        (or: cycle      none open)
progress   <finished>/<planned> slots finished
last-stop  reason=<r> at <rfc3339>               (from var/status.json; "none" if absent)
orphans    <n> trial containers [<ids>]
store      raw <bytes> | journal <bytes> | results <n> files
```
- **`report [CYCLE]`**: `report.write`; prints the path.
- **`perfeval CYCLE AGENT [--verdict]`**: `view.build`, then prints `view       <container> | enter: <runtime> exec -it <container> bash -l`. `--verdict` (new flag) also runs `view.run_verdict`.

**File 11: `src/evals/settings.py` and `evals.toml`** (modify — created by Phase 1)
- register and set (M17; this phase is the first reader): `limit_breaker = 2`; `seal_grace_s = 120` (new: the container stop timeout covering a partial seal, H-10); `default_cycle = "fable-implement-1"` (new, str; proposed reading, File 1 "Cycle ids").
- Write these top-level keys above every `[table]` header, including Phase 5's `[cap_floor_s]`. TOML assigns a key below a header to that table.
- register `cycles` as a table setting of type `dict[str, dict]`, which extends Phase 1's `Setting.type`. Phase 1 refuses an unknown TOML key, so without this entry `[cycles.smoke]` would make every command exit 2.
- add the side-cycle table. Proposed reading (H-25): a named one-item, two-arm side cycle makes AC L1009 testable.
  - Proposed reading (for human outline review): the smoke roles map to records that exist after Phase 5. `baseline` is the agent's baseline record (`opus-5-5-high`). `candidate` is Phase 5's cheapest record, the low-effort one. The manifest's `rows` entry for `candidate` carries that record's `config_id`; the prediction row is matched to it by `role`.
```toml
[cycles.smoke]
agent = "fable-implement"
items = 1                     # first admitted item by id order
roles = ["baseline", "candidate"]
repeats = 1
lanes = 1
```

**File 12: `src/evals/doctor.py`** (modify — created by Phase 1)
- **preflight**: add `preflight(settings, checkout) -> list[Check]`, which is Phase 1's `static_checks` plus two checks. It refuses (exit 2) when the spike records `run` needs are absent and the spike cannot be made (T11 L609). It also refuses when `tests/fixtures/canary/<pinned cc version>/` is missing; the remedy is `./evals test --tier container -k test_capture_canary_fault_fixtures`.
- **`--deep`**: S9 runs against the newest stored cycle with finished bundles and writes `var/spikes/<pin>/S9.json`; with no such cycle it reports `S9: pending (no stored cycle)`.

**File 13: `evals`** (modify — created by Phase 1)
- **container launch**:
  - `docker run --init --stop-timeout <seal_grace_s>`, with `-t` only when stdin and stdout are both TTYs (A-16).
  - The shim is POSIX `sh` and cannot parse TOML. It takes `seal_grace_s` from `EVALS_SEAL_GRACE_S` (Phase 1's env naming for TOML keys). Failing that, it uses the first match of `sed -n 's/^seal_grace_s *= *\([0-9][0-9]*\).*/\1/p'` over `evals.local.toml` then `evals.toml`, and otherwise 120.
  - Proposed reading (H-10 against A-17): the shim keeps its PID instead of `exec`, so that it can map runtime-originated 125/126/127, and the daemon-unreachable exit 1, to 2 (A-17).
  - It forwards INT and TERM to the runtime CLI child with `trap`. stdin is passed explicitly (`exec 3<&0` … `<&3`), because a background job's stdin otherwise becomes `/dev/null`.
  - It stays POSIX: dash and bash 3.2 (synthesis Op 8 NP1).

**File 14: `docker/control.Dockerfile`** (modify — created by Phase 1, also edited by Phase 4)
- **perfeval**: no `COPY`. The control image's build context is `docker/` (Phase 1 shim), and the image is built on the host before Phase 2's pinned clone exists. `view.run_perfeval` instead runs `var/cache/agentfactory/<commit>/.claude/skills/perfeval-agent/scripts/perfeval.py`, which resolves from the checkout and comes from Phase 2's pinned clone (deployment.md L153). It refuses unless that file's sha256 equals a constant recorded for the pin. Current State gives `f142dec24e02d62b74f21762d4916c1ea6ec47ff6f0deda8c3257be50d4129fe` for the factory's `$SK` copy; the implementer confirms that the pin's copy hashes the same before using it. The clone is in git-ignored `var/`, so nothing of agentfactory is tracked (L434-435).
- The only image requirement is `git` for `unpushed_records`, which Phase 1 already installs. This file is otherwise unchanged in this phase.

**File 15: `docker/factory.Dockerfile`** (modify — created by Phase 2)
- **new stage `analysis` FROM the L1 stage** (H-1; proposed reading: "from L1" plus the factory pieces the skill's Setup needs):
  - Run the factory initialisation and `af install --agents` at build time, in the same order as the L3 stage (synthesis P2 #9). The build has network and no credential exists yet (L256). No item tree and no candidate formula are included.
  - Then write `.agentfactory/.telemetry-gate` = `on`, create `$HOME/.cache`, remove `sudo`, delete the real `gh` as L3 does (H-26), and add a non-root user.
  - Place the pinned agentfactory source read-only at a fixed path for the STATUS SEMANTICS greps (SKILL L198, L256-271).
  - Set `CLAUDE_CONFIG_DIR` outside `$HOME/.claude`.
  - Write root-owned managed settings that deny web tools, as L3's.
  - The skill lands at `<view>/.claude/skills/perfeval-agent/` through `af install`.

**File 16: tests, unit tier** (new, plus an extension of Phase 2's `tests/unit/sim_runner.py`): `tests/unit/test_cycle.py`, `tests/unit/test_report.py`, `tests/unit/test_rules_live.py`, `tests/unit/test_view.py`, `tests/fixtures/records/make_records.py`, `tests/fixtures/bundles/make_bundle.py`, `tests/fixtures/canary/synthetic/`
- `sim_runner.py` (Phase 2's test driver over `plan`, `next_slots`, `store` and `Journal`, extended here, not a second helper): add a fake `Runtime` and runner with scripted outcomes: finished; no `instance_end`; a monitor `usage_limit`; output-less; an idle gap; a 12-minute Bash tool call with no request in flight. It can inject a crash at each journal state (`intent, created, launched, ended, sealed, destroyed, graded, recorded`, plus a torn mid-append; phase-3.md H7). Temporary trees live under `var/tmp/` inside the checkout. Generators read no seed file (C-SEED-4 L57).
- `test_cycle.py`:
  - `test_console_plan_and_used_lines` (L151), `test_stop_line_is_last_and_matches_enum`, `test_cycle_runs_with_stdin_closed`, `test_usage_limit_exits_zero_and_marks_invalid` (L152), `test_exit_codes_0_2_3_64`
  - `test_kill_and_resume_repeats_no_finished_slot` (L102), `test_reconcile_adopts_running_trial_factory`, `test_reconcile_collects_exited_factory_with_instance_end`, `test_reconcile_records_lost_factory_interrupted`, `test_reconcile_skips_fault_kept`, `test_reconcile_grades_collected_ungraded_attempt`, `test_signal_stop_now_records_interrupted`, `test_drain_file_honoured_and_removed`
  - Phase 2's `tests/unit/test_resume.py` already has a driver-level test with the design-fixed name `test_kill_and_resume_repeats_no_finished_slot`. This phase's test of the same name in `test_cycle.py` drives `cycle.run` and `cycle.reconcile`, and AC 2 selects it with the module-qualified pattern `test_cycle.*test_kill_and_resume_repeats_no_finished_slot`.
  - `test_gap_check_rejects_waited_out_limit` (L102), `test_gap_check_ignores_tool_running_time`, `test_breaker_two_outputless_attempts_stops_usage_limit`, `test_canary_classifies_synthetic_limit_auth_overload`, `test_limit_type_enum_has_six_values`, `test_caps_checked_before_each_trial`
  - `test_cycle_open_requires_prediction`, `test_manifest_carries_prediction_hash`, `test_no_upload_path_for_raw` (L128; new here, scanning `cycle`, `report` and `view`)
- `test_report.py`: `test_report_builds_from_tracked_records_only` (L128; it runs `report.write` over a fixture checkout built under `var/tmp/`, with `open`, `os.stat`, `os.scandir` and `os.listdir` wrapped to fail on any path under that fixture root's `var/` or under `$EVALS_PRO_DATA`, and with no runtime, then checks the file; Phase 7 extends it in place to allow the dashboard's one existence check), `test_report_groups_by_repository_and_names_them` (L139), `test_report_says_unproven_without_agreement` (L113), `test_report_shows_spread` (L117), `test_report_emits_only_verdict_table_cells`, `test_report_conditions_by_cause_and_escalation`, `test_report_written_outside_results`, `test_cycle_page_totals_and_progress` (L149), `test_set_report_lists_language_size_tooling` (L109, AC-3.5 (iii); section 3's set listing gives each repository's `language`, `repo_size_class` and `test_tooling` from Phase 5's item records).
- `test_rules_live.py`: `test_claim_limit_exact_mcnemar`, `test_live_allocation_alternates_by_issue_number`, `test_live_v1_refuses_prediction_after_first_live_run`, `test_sealed_stage_runs_once`, `test_verdict_1_waits_for_sealed_stage`.
- `test_view.py`: `test_view_layout_is_factory_root`, `test_view_concatenates_rotated_steps_first`, `test_view_refuses_worktree_or_instance_collision`, `test_view_refuses_error_envelope_or_empty_rows`, `test_view_one_formula_digest_per_view`, `test_breakdown_keys_are_step_ids`. The last feeds hand-built perfeval-shaped JSON (phase-7.md External piece 2) to `breakdown_from_perfeval`; no `perfeval.py` is tracked here.

**File 17: `tests/shim/test_shim_signals.py`** (new)
- `test_shim_forwards_signals_and_maps_runtime_exit`: a stub `docker` first on PATH records the signals it receives and exits 125 on request.
  - The shim runs with `EVALS_RUNTIME` unset, so `RT` is `docker`, the stub. It is not run under `tests/unit/gitenv.py`'s `EVALS_RUNTIME=evals-no-such-runtime`, which would make the shim take its no-runtime path and never reach the stub.
  - The stub also answers `version`, `info --format …` and `image inspect`, with an `evals.inputs` label equal to the shim's key, so that the shim reaches `run`. The test asserts that SIGTERM sent to the shim PID reaches the stub, and that 125 becomes exit 2.

**File 18: tests, container tier** (new): `tests/container/test_canary_capture.py`, `tests/container/test_cycle_container.py`, `tests/container/test_s9.py`
- `test_capture_canary_fault_fixtures` (M15): runs the canary argv through Phase 3's fault proxy. It captures `ok`, `auth`, `overload`, `usage_limit.five_hour` and `usage_limit.seven_day` into `tests/fixtures/canary/2.1.322/<case>.jsonl`, scrubbed as Phase 3 scrubs. `test_canary_classifies_captured_fault_fixtures` checks the classification.
- `test_kill_and_resume_adopts_live_trial_factory`, `test_injected_usage_limit_tears_down_and_stops` (L102), `test_collect_from_exited_trial_container`: these run against a scratch record root under `var/tmp/`, with their own side cycle and a prediction file the test writes.
- `test_s9_verdict_from_stored_bundles` (L126) and `test_breakdown_reconciles_with_volume` (L122):
  - They need a stored cycle with finished `fable-implement` bundles (AC 11) and assert that no trial-labelled container exists.
  - Every `af` call happens inside the analysis container. `af root` prints the view root. `af telemetry report --agent fable-implement --json` has `.state` other than `"error"` and non-empty `rows`. `af agents list --json` maps `fable-implement`. `af telemetry status` reports on.
  - `var/raw/<cycle>/verdict.fable-implement.<n>.txt` has all 14 field lines.
  - The breakdown's raw token sums equal the trial's `volume`.

### Acceptance Criteria
```bash
# 1. Console lines, STOP line last, exit codes 0/2/3/64, stdin closed, on the simulated runner (AC-10.2, AC-10.3, AC-2.1 ii; phase AC 1, unit side)
for t in test_console_plan_and_used_lines test_stop_line_is_last_and_matches_enum test_cycle_runs_with_stdin_closed test_usage_limit_exits_zero_and_marks_invalid test_exit_codes_0_2_3_64; do ./evals test --tier unit -k "$t" 2>&1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5
```
```bash
# 2. Stop and resume: a crash at every journal state (the cycle-level test, not Phase 2's same-named driver test in test_resume.py), the reconcile cases including fault-kept and collected-ungraded, stop-now, drain-file removal, signal path through the shim (AC-2.3 ii/iv/v/vi; phase AC 2, unit side)
{ for t in 'test_cycle.*test_kill_and_resume_repeats_no_finished_slot' test_reconcile_adopts_running_trial_factory test_reconcile_collects_exited_factory_with_instance_end test_reconcile_records_lost_factory_interrupted test_reconcile_skips_fault_kept test_reconcile_grades_collected_ungraded_attempt test_signal_stop_now_records_interrupted test_drain_file_honoured_and_removed; do ./evals test --tier unit -k "$t" 2>&1; done; ./evals test --tier shim -k test_shim_forwards_signals_and_maps_runtime_exit 2>&1; } | grep -cE '^tier=(unit|shim) ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 9
```
```bash
# 3. Usage-limit detectors: gap check (waited-out limit rejected, tool time busy), two-attempt breaker -> exit 0 reason=usage_limit, canary classification, six-value limit enum, caps before each trial (AC-2.3 iii, AC-2.5 iii; phase AC 3, unit side)
for t in test_gap_check_rejects_waited_out_limit test_gap_check_ignores_tool_running_time test_breaker_two_outputless_attempts_stops_usage_limit test_canary_classifies_synthetic_limit_auth_overload test_limit_type_enum_has_six_values test_caps_checked_before_each_trial; do ./evals test --tier unit -k "$t" 2>&1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 6
```
```bash
# 4. Report from tracked records only, per repository with names, set unproven, spread, verdict-table cells only, conditions, written outside results/, totals and progress, no raw upload path (AC-6.5, AC-8.3, AC-9.6, AC-3.9 iv, AC-4.4 ii; M4)
for t in test_report_builds_from_tracked_records_only test_report_groups_by_repository_and_names_them test_report_says_unproven_without_agreement test_report_shows_spread test_report_emits_only_verdict_table_cells test_report_conditions_by_cause_and_escalation test_report_written_outside_results test_cycle_page_totals_and_progress test_no_upload_path_for_raw test_set_report_lists_language_size_tooling; do ./evals test --tier unit -k "$t" 2>&1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 10
```
```bash
# 5. Claim limit computed by exact McNemar (one-sided alpha 0.05, power 0.8): n=10 with every discordant pair a loss, and n=10 at a measured disagreement rate of 0.2 (C-WE-H)
python3 -I -S -c 'import sys; sys.path.insert(0, "src"); from evals import rules; print(rules.claim_limit(10), rules.claim_limit(10, disagree_rate=0.2))'
# Expected: 0.581 None
```
```bash
# 6. Cycle-open refuses without a stored prediction and records its hash; live-v1 allocation and refusal; sealed stage once; verdict 1 waits for the sealed stage (M14, C-T-10, deliverable 4)
for t in test_cycle_open_requires_prediction test_manifest_carries_prediction_hash test_live_allocation_alternates_by_issue_number test_live_v1_refuses_prediction_after_first_live_run test_sealed_stage_runs_once test_verdict_1_waits_for_sealed_stage; do ./evals test --tier unit -k "$t" 2>&1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 6
```
```bash
# 7. The smoke side cycle's prediction file and its definition parse (H-25, H-20)
python3 -I -c 'import tomllib; p = tomllib.load(open("predictions/smoke.toml", "rb")); s = tomllib.load(open("evals.toml", "rb"))["cycles"]["smoke"]; print(p["v"], p["kind"], p["cycle"], len(p["row"]), s["items"], s["repeats"], len(s["roles"]))'
# Expected: 1 prediction smoke 1 1 1 2
```
```bash
# 8. `plan` prints the plan and projected lines and stops; `status` prints its five lines; neither needs a runtime (M14, AC-10.2 i, AC-9.6 ii)
ev() { python3 -I -S -c 'import sys, runpy; sys.path.insert(0, "src"); sys.argv = ["evals"] + sys.argv[1:]; runpy.run_module("evals", run_name="__main__")' "$@"; }; r="$(ev plan --cycle smoke 2>/dev/null | grep -c -E '^(plan|projected) ' || true) $(ev status 2>/dev/null | grep -c -E '^(cycle|progress|last-stop|orphans|store) ' || true)"; echo "$r"; test "$r" = "2 5"
# Expected: 2 5
```
```bash
# 9. View layout is a factory root, rotated steps first, collision refusal, error-envelope refusal, one formula digest per view, breakdown keyed by step id (AC-5.4, AC-6.3, unit side)
for t in test_view_layout_is_factory_root test_view_concatenates_rotated_steps_first test_view_refuses_worktree_or_instance_collision test_view_refuses_error_envelope_or_empty_rows test_view_one_formula_digest_per_view test_breakdown_keys_are_step_ids; do ./evals test --tier unit -k "$t" 2>&1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 6
```
```bash
# 10. [container tier — needs B1, B2] Canary `claude -p` fault fixtures captured through Phase 3's fault proxy and classified (M15)
for t in test_capture_canary_fault_fixtures test_canary_classifies_captured_fault_fixtures; do ./evals test --tier container -k "$t" 2>&1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 2
```
```bash
# 11. [container tier — needs B1, B2] A fresh checkout runs one side cycle (one item, two arms) with stdin closed: exit 0, plan and projected before the first trial line, then used, unpushed and STOP as the last three lines (phase AC 1; AC-INC-1 vi)
mkdir -p var && ./evals --cycle smoke </dev/null >var/smoke.out 2>/dev/null; rc=$?; awk -v rc="$rc" '/^plan /&&!p{p=NR} /^projected /&&!q{q=NR} /^\[ *[0-9]+\/[0-9]+\]/&&!t{t=NR} {l[NR]=$0} END{print (rc==0 && p && q && t && p<t && q<t && l[NR-2]~/^used / && l[NR-1]~/^unpushed / && l[NR]~/^STOP reason=complete cycle=smoke done=2\/2$/) ? "OK" : "FAIL"}' var/smoke.out
# Expected: OK
```
```bash
# 12. [container tier — needs B1, B2; run after AC 11] Kill and resume with a live trial factory adopted; injected usage limit tears down and stops; exited container collected; S9 Verdict from stored bundles with every trial factory removed; breakdown reconciles with volume (phase ACs 2-4; AC-2.3, AC-5.4, AC-6.3, AC-INC-1 vii/ix)
for t in test_kill_and_resume_adopts_live_trial_factory test_injected_usage_limit_tears_down_and_stops test_collect_from_exited_trial_container test_s9_verdict_from_stored_bundles test_breakdown_reconciles_with_volume; do ./evals test --tier container -k "$t" 2>&1; done | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5
```

### Gotchas (from codebase investigation)
- The `STOP` line cannot be both last and followed by ux.md's `next` line (ux.md:54-55), and two documents call the unpushed-count line "the closing line" (design-doc L128, L765). design-doc L535 and L1009 govern, so `next` moves up and `unpushed` sits directly above `STOP` (phase-7.md D-5). "Plan line first" (L1009) conflicts with ux.md:43-48, which prints `preflight` and `cycle` first (D-6).
- A regenerated `results/<cycle>/report.md` (ux.md:96) would fail `check-private`'s add-only rule (design-doc L434, L124). The report therefore lives in `reports/` (phase-7.md D-7, phase-3.md D17, M4). The add-only filter must stay scoped to `results/` (synthesis P1 D11: `git diff --no-renames --diff-filter=MDT <base>...HEAD -- results/`).
- The dimension docs still have a fourth reconcile case that removes trial repositories (ux.md:85), and GitHub sandbox tokens (api.md:44, 135, 201-210, 263, 297-298; ux.md:155-168). No GitHub repository exists after C-1 (design-doc L664). Implement only L540-542's three cases plus `fault-kept` (phase-7.md D-3).
- Without a `fault-kept` state, a credential hit that survives redaction (design-doc L866) makes reconcile collect again, fault again and exit 3 on every start (phase-7.md H-12). Phase 5's pilot keeps its own journal (M13), so its trial-labelled containers must be listed, never adopted.
- design-doc L341-342 names two limit kinds, but concern 17 L153-156 lists six `rateLimitType` values (phase-7.md D-2). Phase 3's investigation found only four strings (`five_hour`, `seven_day`, `seven_day_opus`, `seven_day_sonnet`) and "no fable variant" (phase-4.md G15), and its monitor AC records `{session, weekly}` (phase-4.md AC 14). Store the raw value and map an unlisted one to `unknown`; never fall through to "not a limit".
- No `usage_limit` record has ever been observed on disk (0 `isApiErrorMessage` records machine-wide, phase-4.md G15). The headless limit signal in `-p` is NOT DOCUMENTED (snapshot 8b L1166). Phase 3's fault spike captures `af sling` transcripts, not `-p` output (design-doc L331-335). Hence the canary's own capture (M15, phase-7.md H-8). Whether a base-URL override works under OAuth is still a spike risk (phase-4.md G25).
- Weekly limits are per model, so a canary on another model passes while the trial's model is limited. The canary runs through the provider-only egress proxy, and skipping permissions is rejected as root (phase-7.md H-9; snapshot 8b L1169).
- If the gap bound is below an item's suite time, a `fable-implement` run with three full-suite steps (`$S/fable-implement.formula.toml` L276, L794, L1066) has long tool-only intervals and is never `finished`. Busy time already counts tool-running time (design-doc L588-589), and the gap check must match it (phase-7.md D-12, H-6).
- Proposed reading for the cross-phase stall point: the stall threshold `stall_s` stays above the watchdog's 300 s silence timeout, so agentfactory recovers first (scale.md:174-176). The "teardown before the nudge" of design-doc L306 applies to a limit only (phase-7.md D-19, phase-4.md #8).
- Python as PID 1 ignores SIGTERM unless a handler is installed. A plain `sh` shim does not forward SIGTERM to its child. `docker stop` waits 10 s before SIGKILL, which may be shorter than sealing a partial bundle (phase-7.md H-10). `docker run` itself returns 125/126/127, and 1 when the daemon is unreachable (deployment.md A-17). A Mac that sleeps pauses the Docker VM, and the gap check then wastes that attempt (deployment.md A-15).
- `af telemetry report --json` always exits 0 (`$A/internal/cmd/telemetry_json.go:25-29`). Its error envelope `{"v","state","error"}` has no `rows` (L190-194), so `perfeval.py`'s `json.load(fh)["rows"]` (perfeval.py:139) raises `KeyError`. Check `.state` and `rows` first (phase-7.md H-2; phase-4.md G9).
- Step logs rotate at 10 MiB, and `.jsonl.1` is read before `.jsonl` (`$A/internal/telemetry/store.go:22, 35, 283-295`). `collect` must bundle both generations, and the view must concatenate each trial in that order (phase-7.md H-3). A merged recovery log cross-labels INTERRUPTED rows, because an empty `instance_id` matches any instance and the latest match wins (`telemetry_context_read.go:354-406`, H-4).
- Worktree ids are only 24 bits (`$A/internal/worktree/worktree.go:398-405`; about 0.27% birthday odds at 300 trials). perfeval groups transcript dirs by basename across roots (perfeval.py:190-198), so the view must refuse a worktree-id collision as well as an instance-id one (phase-7.md H-5; integration.md L221-224).
- `--instances` is ignored by `runs` and `children`, and `gate` without `--report` reads every grader session (perfeval.py:478-479, L564, L951-952). The view selects by construction (phase-7.md D-14; phase-9.md L49).
- perfeval's `main_by_step` parts are IE-weighted (`output` × 5, `cache_read` × 0.1; perfeval.py:34, 318-323). `test_breakdown_reconciles_with_volume` must divide by `IE_WEIGHTS` (phase-7.md H-14). Its keys are AGPL step titles and free-text sub-agent descriptions and file names (perfeval.py:255-261, 732). Only step ids may enter a tracked record (design-doc L428, L553; H-15). The 14-field Verdict is prose (SKILL L192-207) and belongs in the raw store only (H-16).
- Records are immutable (design-doc L553-554), and the trial record is written at step 8 (L310). A `breakdown` therefore has to be computed before the record exists, which is why perfeval runs in the control container on the extracted bundle; that needs no `af` (phase-7.md H-13). perfeval is read from Phase 2's pinned clone under git-ignored `var/cache/agentfactory/<commit>/` (File 14), because no agentfactory source may be tracked (design-doc L434-435).
- An L1 container alone cannot run the skill's Setup (phase-7.md H-1). It needs:
  - `.agentfactory/factory.json` for `af root` (`$A/internal/config/root.go:11-31`);
  - `agents.json` and a startable issue store for `af agents list` (`agents.go:146`, `mcpstore.go:34-46`; otherwise FORMULA is empty and the skill stops, SKILL L48);
  - `.telemetry-gate` = `on` (`telemetry.go:89-98`);
  - `$HOME/.cache` (SKILL L34's `mktemp -d` fails without it; reproduced, exit 1);
  - the skill under `.claude/skills/`;
  - exactly one factory under `$HOME/af/` (SKILL L31-33).
- Running `claude` in the view literally breaches SKILL.md:19-21 (phase-7.md D-22). The mitigations are a separate `CLAUDE_CONFIG_DIR` (integration.md:225-229) and an explicit `--transcripts` on every perfeval call, because the default root follows `CLAUDE_CONFIG_DIR` (perfeval.py:184-187). `cleanupPeriodDays` defaults to 30 and bundle extraction keeps mtimes (H-17). In `-p`, Bash calls that need approval are denied; `--bare` is unusable on a subscription; af-installed project hooks such as the fidelity-gate Stop hook may fire and spend haiku calls. S9 must pin all of these (H-18).
- L0-derived images include a real `gh` (`$A/Dockerfile:17`), and L3 hides it behind a stand-in (design-doc L254-255). Remove it from the analysis stage too, or state the asymmetry (phase-7.md H-26). `jq`, `git` and Python 3.12 are present in any L0 derivative (`$A/Dockerfile:7-8, 35-40`). `tomllib` needs 3.11+ (SKILL L222; H-28).
- `perfeval.py selftest` inherits `GIT_CONFIG_*` and af's `core.hooksPath` in an af session (phase-7.md H-27). Tests that call `git` for `unpushed_records` must strip `GIT_CONFIG_COUNT/KEY/VALUE` and `GIT_CONFIG_PARAMETERS` and set `GIT_CONFIG_GLOBAL=/dev/null` (phase-1.md G5). Git ≥ 2.35.2 refuses a host-mounted checkout owned by another uid without `safe.directory`, and "unpushed" needs an upstream (H-24).
- `./evals` with the default manifest is 40 or more trials and 21-84 agent-hours, past one weekly limit (concern 17 L55-62). A named one-item side cycle is the only testable form of L1009 (phase-7.md H-25). Every container test writes under `var/tmp/` in the checkout, never `/tmp`, because a cross-device publish fails with EXDEV (phase-3.md H4).
- The stdlib can read TOML but not write it (phase-3.md H19). Prediction files are therefore authored as text and only parsed by `rules.parse_prediction`.
- The worked example (0.2 rate, 0.35 drop → 10 pairs) is infeasible in a paired design (design-doc L402-407, against scale.md:122 and integration.md:324). It stays a labelled regression in Phase 2 and is never used for sizing here (phase-7.md D-4).
- `fable-implement` has 0 `sling --agent` lines in 32 steps (`$S/fable-implement.formula.toml`), so the per-child part of AC-5.4 is empty in increment 1 (phase-7.md External piece 5).
- `af` exists only inside containers. Phase 1's tripwire test `test_tripwire_af_never_invoked_on_host` (design-doc L96) fails any host-side `af` call, so S9's checks run through runtime exec (design-doc L96; SKILL L19-21).
- Evidence that passes on today's tree, kept as context and not used as ACs (phase-7.md candidate commands 1-10):
  - SKILL L235 reads "move, pipeline or shard a check", and L222 cites `tomllib`.
  - perfeval.py L1029 defines `--json`.
  - `perfeval.py selftest` prints `selftest: all checks passed (Python 3.12.3)`.
  - The formula has 0 `sling --agent` lines and 3 full-suite step ids.
  - `telemetry_json.go:295-339` has 0 `issuestore|mcpstore|tmux` hits.
  - `store.go:283-295` reads `rotatedSuffix` first.
  - The error envelope at L190-194 has no `"rows"`.
  - `worktree.go:398-405` uses `make([]byte, 3)`.
  - The binary has `--permission-prompts` (15 hits).
  - Exact McNemar gives 0.581 and 0.249 at n=10.

---

## Phase 7: Compare (design phase 8)

### Objective
Add the `no_formula` runner, which has its own terminal rule and spike, and extend `configs.admit` to the full set of admission rules: one factor by resolved map, context keys, cost tiers, a prediction per row and the cross-model date rule. Also compute the verdict-3 inputs and the small-set `agreement-v1` inputs, and generate a self-contained offline dashboard. With these in place, increment 2 can score the baseline against at least two other configurations, one of which is the bare model.

### Prerequisites
Phase 6. Phase 6 brings in what earlier phases built:
- from Phase 2, the `config_id` scheme and a minimal `admit` (M1);
- from Phase 3, `runners`, `monitor`, `collect`, `identity` and the fault proxy (M7);
- from Phase 5, the cheapest profile, `src/evals/data/model-cutoffs.json` and the date-rule function (M12);
- from Phase 6, `cycle`, `reports/<cycle>.md` (M4) and the `claude -p` fault fixtures (M15).

Design dependency: operator answers 5, 7 and 14 (design-doc L1021; phase-8.md #12 adds 14). These are not blockers: the design takes the readings at L723, L725 and L732 until they are answered.

Blockers gating container-tier ACs: B1, B2

### Recommended Skill or Agent
`*implement` (fable-implement). This is one workstream in one repository and one PR: stdlib Python in the control container (`configs`, `runners`, `rules`, `report`, `doctor`), one new Dockerfile stage and new unit and container tests.
- The dashboard is frontend work with a complete spec (ux.md D3.5 L119-138): one self-contained HTML/SVG file written by a stdlib generator. It is not design work (synthesis Op 7).
- No cloud resources are involved, so `*terraform` does not apply.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 8: Compare | L1014-1028 | Deliverables (`configs` + `admit`, sub-agent-only profile; `no_formula` runner, repeats, `agreement-v1` inputs; the dashboard); ACs AC-4.1, AC-4.5, AC-9.1 to AC-9.5, AC-INC-2; the three phase acceptance criteria |
| design-doc.md | Source AC table: AC-4.1, AC-4.4, AC-4.5 | L114, L117, L118 | One factor by resolved maps and formula digests; the `changed_factor` enum with `no_formula` as a fifth named kind; repeats (owned by Phase 2); cost tier + decision; fixed test names `test_admit_rejects_two_factor_difference`, `test_admit_refuses_higher_tier_without_decision` |
| design-doc.md | Source AC table: AC-9.1 to AC-9.5, AC-INC-2 | L144-148, L154 | Dashboard contents and the fixed test names `test_dashboard_has_no_external_request`, `test_dashboard_series_match_records`, `test_no_cross_kind_ranking`, `test_agent_page_trends_and_reasons`, `test_trial_links_resolve`; increment-2 "done when" |
| design-doc.md | Constraints C-T-8, C-T-10 | L71, L73 | `admit` compares the two context keys with the baseline's; a cycle does not open without a stored prediction per row |
| design-doc.md | Key Components: Images | L248-256 | L3 controls the no_formula variant must keep: root-owned managed settings, agent user without `sudo`, `gh` stand-in, root-owned monitor |
| design-doc.md | Key Components: Modules | L288-299 | `configs` is layer 2, `rules` layer 3, `runners` and `report` layer 4 (`af_sling` and `no_formula`; "the Markdown report and the dashboard") |
| design-doc.md | Sequence of one trial; Trial status | L301-310, L312-318 | The af_sling sequence (no no_formula counterpart exists); the `finished` allow-list keyed on `instance_end`; void on a `gh` call other than `pr create` |
| design-doc.md | Item admission (date rule) | L394-396 | `configs.admit` refuses a comparison between two models unless all three dates of every item are later than both models' cutoffs |
| design-doc.md | Decision rules; promotion over repeats | L398-400, L413-416 | The five rule ids (verdict 3 has none); "passed = passes in a majority of its repeats" |
| design-doc.md | The report | L421-426 | Labels (`set unproven`), conditions by cause, which the dashboard reuses |
| design-doc.md | Privacy wall | L428-441 (L434-435) | No file under `results/` may be modified; the dashboard is regenerated outside `results/` (M4) |
| design-doc.md | Interface: `./evals report [CYCLE]` | L521 | Regenerates the report and the dashboard from tracked records |
| design-doc.md | Data Model: configuration, prediction | L565, L567 | `configs/<config_id>.json` fields; `predictions/<cycle>.toml`, whose hash is in the manifest |
| design-doc.md | Trade-offs T4, T8, T11 | L602, L606, L609 | Records are the only profile source; no_formula's af fields are null and its template digest stands in for the formula digest; `run` refuses (exit 2) when a required spike failed |
| design-doc.md | Cross-perspective: Gap 15 | L628 | Headless, outside any factory, named `no_formula`, never "bare" |
| design-doc.md | Decisions Made | L694, L699, L709, L710 | no_formula at the baseline's model and level, judged on C1; cross-model rows refused; no_formula built in increment 2; one self-contained dashboard with inline SVG |
| design-doc.md | Open questions 5, 7, 14 | L723, L725, L732 | Readings taken: baseline's level, no tests asked, from increment 2; verdict 3 before 1; no cross-model row until a post-cutoff set exists |
| design-doc.md | Risk registry | L764, L772 | `set unproven` banner on every page; cross-model refusal (phases 6, 8) |
| design-doc.md | Gap delivery rows 6, 12, 15, 25 | L826, L832, L835, L845 | The sub-agent-only profile sets the force variable; `admit` diffs resolved maps; the template digest is part of identity and fixed before the first run; agreement inputs |
| api.md | D1.5 Configuration identity and naming | L217-251 | Record shape, display-name grammar (L231), the profile allow-list (L234-236, extended here to 6 keys), credential-key refusal (L238-240), the configurations to create (L248-251) |
| api.md | D1.3 `Runner` protocol, `admit` signature | L137-141, L154 | `launch`/`wait`/`collect`; `RunEnd.reason` vocabulary (gains `process_exit`); `admit(config, baseline, records)` |
| integration.md | D6.3 `bare_claude` (the no-formula row) | L121-142 | Variant of L3 with no factory; headless flags; template digest; transcript-only identity; diff = working tree vs starting commit; runner named on the row |
| ux.md | D3.5 The dashboard | L119-138 | Option A; leaderboard per kind, agent page, trial list, cycle page, banner on every page |
| ux.md | D3.4 labels (superseded) | L111-112 | The "pre-cutoff … same-model only" label is replaced by the refusal (DD L672, L699); the dashboard must not render a labelled cross-model row |
| ux.md | D3.6 Getting records into git | L139-149 | The script writes `dashboard/`; the operator commits it |
| scale.md | D4.4 rule table and verdict order | L128-155 | Verdict 3 = no-formula C1 pass count not below the lower of the two baseline runs; C1 only |
| scale.md | D4.7 Periodic work | L202-216 | Row choice: baseline, no-formula row, next step down (thinking level before model) (L209); AC-4.5 cost tier (L211) |
| data.md | D2.5 Items and the split | L165-210 | Item dates (one date there; the three dates of DD L394-396 govern, phase-8.md #15); private bundles under `$EVALS_PRO_DATA/raw/` (L204-206) |
| six_sigma_gaps.md | Gap 15 | L359-379 | The no-formula row is not one factor; any carrier prompt is a small formula; verdict 3 on C1 |
| six_sigma_gaps.md | Gap 25 | L564-578 | Agreement needs baseline and current best paired on full-size tasks; the label is lifted only by a result that could have failed |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/configs.py` | — | Absent. Created by Phase 2 (loaders, `config_id`, minimal `admit`: allow-list, credential keys, context keys, prediction-file hash; M1). Extended by Phase 5 (cheapest record, date-rule function) |
| `src/evals/runners.py`, `src/evals/monitor.py`, `src/evals/collect.py`, `src/evals/identity.py` | — | Absent. Created by Phase 3 (`af_sling`, `Runner` protocol, root-owned monitor (M7), sealed diff, transcript identity) |
| `src/evals/rules.py`, `src/evals/schema.py`, `src/evals/plan.py`, `src/evals/data/rules.json` | — | Absent. Created by Phase 2. Phase 3 adds the classifier and the `finished` allow-list; Phase 6 renders the verdict table |
| `src/evals/report.py`, `src/evals/cycle.py` | — | Absent. Created by Phase 6 (`reports/<cycle>.md` outside `results/`, M4; `cycle`, canary, breaker, M14) |
| `src/evals/data/model-cutoffs.json` | — | Absent. Created by Phase 5 (origin-labelled; unknown model refused; M12) |
| `src/evals/doctor.py`, `src/evals/settings.py`, `evals.toml`, `src/evals/privacy.py` | — | Absent. Created by Phase 1 (spikes are added in Phases 2-3) |
| `docker/factory.Dockerfile` | — | Absent. Created by Phase 2 (L0/L1/L3 over a placeholder repo, M5). Phase 5 adds the item L2/L3 |
| New in this phase: `src/evals/data/{factor-keys,cost-tiers}.json`, `src/evals/data/no-formula-prompt.txt`, two `configs/<id>.json` records, `tests/tools/noext.py`, `tests/unit/test_{admit,no_formula,dashboard}.py`, `tests/container/test_compare.py`, `tests/fixtures/dashboard/`, `dashboard/index.html` | — | Absent: `ls src configs dashboard` fails for all three (phase-8.md L18) |
| `.agentfactory/models.json` (tracked, 147 lines, unmodified) | L29-37, L30, L94-99, L100-105, L130 | `default` profile, with the Haiku id `claude-haiku-5-5` at L30; baseline `opus-5-5-high` {MODEL `claude-opus-5-5`, AUTO_COMPACT 500000, EFFORT high, MAX_CONTEXT 1000000}; candidate `opus-5-5-medium`; `fable-implement` → `opus-5-5-high`. 0 of 16 profiles set `CLAUDE_CODE_SUBAGENT_MODEL`, `_FORCE` or `CLAUDE_CODE_DISABLE_FAST_MODE`. Six profiles lack a context key. The harness never reads this file (T4 L602, L649) |
| `$A/internal/config/models.go` | L124, L271-281, L694-699, L702-704 | `effortLevels` includes `auto`. `RedirectFamilyEnvVars` includes `CLAUDE_CODE_SUBAGENT_MODEL` but not `_FORCE`. `WindowDecidingEnvKeys` has 4 keys (the design compares 2). A stale comment on sub-agent semantics (phase-8.md L50-62, #22) |
| `$A/internal/session/session.go` | L594-795 (L609-623, L644-648, L757-767) | `buildStartupCommand`: profile keys exported verbatim; every absent redirect-family key exported as `KEY=''`; `--model` mirrors `ANTHROPIC_MODEL` (phase-8.md L53-58) |
| `$A/quickstart.sh` | L105, L533-559, L1753-1769, L3553 | Claude Code pin `2.1.322`; the managed `managed-settings.d` drop-in; rc exports `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`, `DISABLE_AUTOUPDATER=1`, `ANTHROPIC_DEFAULT_*`, `CLAUDE_CODE_EFFORT_LEVEL` (phase-8.md L61, #23; deployment.md A-39) |
| `$A/internal/telemetry/launchenv.go` | L37 | `CLAUDE_CODE_ENABLE_TELEMETRY=1` in af_sling launch env (phase-8.md #23) |
| `$A/USING_MODELS.md` | L37, L114-120 | Says `CLAUDE_CODE_SUBAGENT_MODEL` "overrides a sub-agent's own model choice", which is stale for 2.1.322 (phase-8.md #22); effort-unset hygiene |
| `$A/web/internal/web/static/formula-editor/screens/wizard.html` | L7-8 | Google Fonts preconnect. This is AGPL console code: do not copy it and do not follow its pattern (phase-8.md L113, #40) |
| `$CC` (Claude Code 2.1.322) | env registry; `--help` L41, L69, L84, L143, L146, L171, L228 | Strings `CLAUDE_CODE_SUBAGENT_MODEL` (17 lines), `_FORCE` (16), `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` (6), `CLAUDE_CODE_DISABLE_1M_CONTEXT`, `CLAUDE_CODE_DISABLE_AUTO_MEMORY`. Also "When using --print, --output-format=stream-json requires --verbose" and "dangerously-skip-permissions cannot be used with root/sudo privileges for security reasons". `--effort` has no `auto`; `--bare` and `--no-session-persistence` exist (phase-8.md L63-106) |
| `$SK/scripts/perfeval.py` | L123-132, L190-192 | Plain-text `table()` only (no HTML generator to follow); transcript discovery globs `*agentfactory-agents-<agent>` (phase-8.md L114, #29) |
| factory `.agentfactory/agents/fable-implement/.claude/settings.json` (af-generated, outside this repo) | — | `permissions.deny: ["AskUserQuestion"]` and `env.DISABLE_AUTOUPDATER` reach af_sling sessions but not `claude -p` (phase-8.md #23) |

### Required Changes
**Scope notes.**
- Moves that land here:
  - M1: this phase extends Phase 2's `configs.admit`. The id scheme is unchanged: `config_id` = the first 16 hex of the sha256 of canonical JSON {agent, runner, formula_digest or template_digest, resolved profile map} (Phase 2 `configs.config_id`). `parent`, `changed_factor` and `origin` are not part of the identity, so the planted arm and an equal step-down candidate share one id and take two manifest roles.
  - M4: the dashboard lives at `dashboard/index.html`, outside `results/`.
  - M12: `model-cutoffs.json` is Phase 5's file; this phase only adds entries.
  - M15: the classifier reuses Phase 6's `claude -p` fault fixtures.
  - M17 rule: a new setting is named here.
- Work that leaves design phase 8:
  - the `config_id` scheme and the minimal `admit` go to Phase 2 (M1);
  - the date-rule function goes to Phase 5 (phase-8.md #11; this phase wires it into `admit`);
  - the repeats mechanism (AC-4.4) stays with Phase 2 (phase-8.md #10); this phase only adds a test that the no_formula row is in every round;
  - full-size items, `full_size_every`, evaluation of the `agreement-v1` rule, the `agreement` record and the promotion block go to Phase 9 (phase-8.md #43);
  - promote/restore decisions behind "current best" and the promotion reasons of AC-9.4(iii) go to Phase 8 (phase-8.md #20, #21).

**File 1: `src/evals/data/factor-keys.json`** (new)
- **new file**: the key-to-factor table (phase-8.md #31). `admit`, the allow-list and the display name all read it.
```json
{"v":1,
 "factors":{"model":["ANTHROPIC_MODEL"],"effort":["CLAUDE_CODE_EFFORT_LEVEL"],
            "subagent_model":["CLAUDE_CODE_SUBAGENT_MODEL","CLAUDE_CODE_SUBAGENT_MODEL_FORCE"],
            "formula_version":["formula_digest"]},
 "named_kinds":{"no_formula":["runner","template_digest"]},
 "context_keys":["CLAUDE_CODE_AUTO_COMPACT_WINDOW","CLAUDE_CODE_MAX_CONTEXT_TOKENS"],
 "must_be_unset":["CLAUDE_CODE_DISABLE_1M_CONTEXT","DISABLE_COMPACT"]}
```
- The profile allow-list is derived from this file and equals exactly 6 keys: the 4 profile keys of `factors` plus the 2 `context_keys`. Phase 2's `ALLOWED_PROFILE_KEYS` already holds these same 6 keys (it added `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` to api.md L234-236's five; phase-8.md #1). This phase derives the constant from this file, and its value does not change.
- The factor name `effort` is the value Phase 5's cheapest record already uses (`"changed_factor":"effort"`, Phase 5 File 10 and its AC 8).

**File 2: `src/evals/data/cost-tiers.json`** (new)
- **new file**: `{"v":1,"lowest":1,"agents":{"fable-implement":1},"held_quality":{"screen-v1":"quality_held","promotion-v1":"promoted"}}`.
- Proposed reading (for human outline review):
  - tiers are integers, and the lowest tier is exempt;
  - `fable-implement` is tier 1, the only agent in increment 2;
  - "held quality" is a `decision` from `screen-v1` whose quality clause held, or a `promotion-v1` promote;
  - "the same configuration on another agent" is matched by runner plus resolved profile map. Agent and formula digest are not compared, because they differ per agent (phase-8.md #35).
  - The values are operator data and were not taken from any source.

**File 3: `src/evals/data/model-cutoffs.json`** (modify — created by Phase 5)
- Add an entry, in Phase 5's shape and origin-labelled, for every model id that a record of this phase names and that is missing. Today none is missing: Phase 5's file already lists `claude-haiku-5-5`, the sub-agent-only row's model, beside `claude-opus-5-5`.
- The synthesis notes that all four current models have a June 2026 cutoff (phase-6.md L85; DD/C12).
- A model with no entry stays refused, never treated as post-cutoff (phase-8.md #36).

**File 4: `src/evals/data/no-formula-prompt.txt`** (new)
- **new file**: the harness's own template, with one `{task}` placeholder for the scrubbed task text (Phase 2 scrubber).
- It asks the model to resolve the task by editing the repository in the current directory and to leave the change in the working tree.
- It does not ask for tests, which is OQ5's reading (L723). It does not mention `gh`, pull requests or agentfactory.
- Its digest is fixed before the first run (gap 15, DD L835). Any edit to the text changes `template_digest` and therefore the config id.

**File 5: `src/evals/configs.py`** (modify — created by Phase 2, extended by Phase 5). This file also covers its one call-site change, in `src/evals/item_ops.py` (Phase 5 File 2): `pilot` calls the four-argument `admit` with `cycle=None` (see "Pilot path" below).
- **`admit`**: extend it to the full rule set. Signature, with the cycle under admission added because the prediction and item-date checks are per cycle:
```python
def admit(config: Config, baseline: Config, records: Records, cycle: CycleManifest | None) -> list[Refusal]
# Refusal is Phase 2's type (code, value) — enumerated codes only, no free text (T5, L603)
# codes kept, spelled as their defining phase spells them:
#   Phase 2: profile-key-not-allowed, billing-key-present, proxy-key-present, context-keys-differ,
#            prediction-missing, prediction-hash-mismatch, agent-not-shipped
#   Phase 3: end-class-table-missing, end-class-table-unclassified, price-unknown-model
#   Phase 5: unknown-model-cutoff, item-not-after-cutoff (date_refusals), and its effort-value refusal
# codes added here: two-factors, no-factor, changed-factor-mismatch, profile-differs-for-no-formula,
#                   higher-tier-without-decision
```
- This signature replaces Phase 2's keyword form `admit(cfg, *, baseline, registry, predictions_path, prediction_hash)`. The registry, the prediction path and its hash now come from `records` and `cycle` (Phase 2's `CycleManifest` with Phase 6's `prediction_path` and `prediction_sha256`), and every Phase 2, 3 and 5 refusal keeps its code and its test.
- **Pilot path.** `cycle=None` replaces Phase 5's `predictions_path=None, prediction_hash=None` (Phase 5 File 2, `item_ops.pilot`), and only `item_ops.pilot` passes it. It skips the prediction clause (`prediction-missing`, `prediction-hash-mismatch` and the per-row match below) and the per-cycle date rule. Every profile, factor and tier check still runs. The pilot's two configurations, baseline and cheapest, differ only in effort, so `models_of(config) == models_of(baseline)` and the date rule would not apply anyway. `item_ops.pilot` is changed to the four-argument call in this phase, and Phase 5's pilot tests keep passing unchanged.
- **`factors(config, baseline) -> list[str]`**, which diffs resolved maps by key and never by name:
  - Compare every allow-listed key. An absent key differs from a present one (phase-8.md #33). Any context-key difference gives Phase 2's `context-keys-differ`.
  - Changed keys map to factors through File 1, so SUBAGENT_MODEL plus FORCE count as one factor.
  - A changed `formula_digest` is `formula_version`.
  - A differing runner or `template_digest` is the named kind `no_formula`. It falls outside the one-factor rule but requires `profile == baseline.profile` (C-WE-E2; OQ5 reading).
  - The result must be exactly one factor, or `no_formula`, and must equal the record's `changed_factor`.
- **Prediction per row.** Proposed reading (for human outline review): every manifest row except the baseline needs a `[[row]]` entry in `predictions/<cycle>.toml` (Phase 6 File 4 schema) whose `role` equals the manifest row's role (Phase 6's enum `candidate | planted_regression | no_formula`). That covers candidates, the no_formula row and the planted-regression arm. The baseline is the reference every prediction is relative to (phase-8.md #37; C-T-10 L73).
  - This phase adds a `config_id` field to `[[row]]` in prediction schema version 2 (`v = 2`; Phase 6's `rules.parse_prediction` dispatches on `v`). With it, two rows of one role in one cycle can be told apart. Version 2 also accepts a file with no `[[row]]` table, read as an empty row list. Phase 8's run 1 writes such a file when it accepts no candidate. Phase 6's committed version-1 files are not rewritten. A row without `config_id` matches only when its role holds one configuration.
  - A missing entry gives Phase 2's code `prediction-missing`.
- **Cost tier** (AC-4.5): when `tier(config.agent) > lowest`, `admit` requires a matching held-quality decision on a lower-tier agent (File 2).
- **Date rule**: wire in Phase 5's `date_refusals(config, baseline, items, cutoffs)` over the cycle's items, unchanged.
  - Phase 5's `models_of(config)` is `{ANTHROPIC_MODEL} ∪ {CLAUDE_CODE_SUBAGENT_MODEL if set}` (phase-8.md #30). Observed built-in sub-agent models are checked by `identity`/`comparable`, not here, because the unforced baseline already routes some built-in sub-agents to Haiku.
  - Phase 5's condition governs: when `models_of(config) != models_of(baseline)`, every item's three dates must be later than every model's cutoff. Otherwise it returns `item-not-after-cutoff`, and an id with no cutoff row returns `unknown-model-cutoff`.
- **`auto` effort**: Phase 5's effort validation (`low, medium, high, xhigh, max`) already refuses `auto` for every row, including no_formula, whose `--effort` flag rejects it (phase-8.md #27). This phase adds no code for it.
- **Builders**:
  - `build_no_formula(baseline, template_digest) -> Config`: runner `no_formula`, `formula_digest: null`, baseline profile, `changed_factor: "no_formula"`, `parent: baseline.config_id`.
  - `build_subagent_only(baseline, subagent_model) -> Config`: the baseline profile plus `CLAUDE_CODE_SUBAGENT_MODEL=<m>` and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE="1"` (gap 6, DD L826); `changed_factor: "subagent_model"`.
  - `display_name(config, observed)` follows the grammar at api.md L231.
- **`next_rows(current_best, records) -> list[Config]`** (scale.md D4.7 L209): returns the baseline, the no_formula row and the next step down. Thinking level is stepped before model. A model step is only proposed when `admit` passes the date rule, which under OQ14's reading means none in increment 2.
- `changed_factor` enum: Phase 2's schema enum `effort|model|subagent_model|formula_version|no_formula`, used unchanged. `admit` checks the record's value against `factors` (`changed-factor-mismatch`). `effort` is the thinking-level factor, so Phase 5's cheapest record and its AC 8 stay valid. Phase 8's candidates use `formula_version` and the profile factor names.

**File 6: `configs/<config_id>.json`** (new: two records)
- **no_formula row**: agent `fable-implement`, the baseline map from `.agentfactory/models.json:94-99` re-created as data (never read from that file), and the `template_digest` of the runner spec (File 8).
- **sub-agent-only row**: Proposed reading (for human outline review): `CLAUDE_CODE_SUBAGENT_MODEL=claude-haiku-5-5` with FORCE `"1"`. `admit` refuses it on every current public item, which are all pre-cutoff (OQ14 L732). It is therefore built and recorded but not run in increment 2.
- Both records are written once with `store`'s exclusive create from the File 5 builders. `test_committed_config_records_rebuild_identically` rebuilds them and compares bytes.

**File 7: `src/evals/schema.py`** (modify — created by Phase 2)
- Configuration record: add the optional `template_digest` field. Phase 2's `changed_factor` enum is used unchanged (null on the shipped baseline).
- Trial record: for `runner == "no_formula"`, the `observed` agentfactory fields are null. These are, by Phase 3 File 12's names, `af_version`, `af_commit`, `input_digest` (read from af's `instance_start` key `sling_digest`), `formula_digest_start` and `formula_digest_end`. `template_digest` is required in their place (T8 L606). Phase 2's `test_trial_record_schema_requires_identity` is extended to accept exactly this case, and still refuses a null af field on an `af_sling` trial.
- `RunEnd.reason` and trial `conditions.end_signal`: add the value `process_exit` (phase-8.md #6), beside Phase 3's `instance_end`, `over_cap`, `stall`, `infra:<class>` and `interrupted`.
- Manifest: no change. This phase reads Phase 2's `rows: [{config_id, roles: [<role>, …]}]` field as defined there. Roles use Phase 6's vocabulary: `baseline` (its side-cycle `roles`) and `candidate | planted_regression | no_formula` (its prediction `role` enum). A row holds a list, so one `config_id` can take two roles (#32), for example the planted arm and an equal step-down candidate. Exactly one row has the role `baseline`. The noise floor is the baseline's own repeat runs (Phase 2 plan), not a row.
- All additions bump the schema version. No existing record is rewritten.

**File 8: `src/evals/runners.py`** (modify — created by Phase 3)
- **new class `NoFormulaRunner`** (name `no_formula`; never "bare", DD L628), implementing the `Runner` protocol (api.md L137-141). The argv is a list and is executed without a shell:
```python
def no_formula_argv(cfg: Config, prompt: str) -> list[str]:
    p = cfg.profile
    return ["claude", "-p", "--output-format", "stream-json", "--verbose",
            "--model", p["ANTHROPIC_MODEL"], "--effort", p["CLAUDE_CODE_EFFORT_LEVEL"],
            "--dangerously-skip-permissions", "--settings", NF_SETTINGS, prompt]
NF_SETTINGS = '{"env":{"DISABLE_AUTOUPDATER":"1"},"permissions":{"deny":["AskUserQuestion"]}}'  # no hooks, no statusLine
def no_formula_exec(ctr: str, user: str, repo_dir: str, env: dict[str, str], argv: list[str]) -> list[str]:
    # docker exec -u <agent user, never root/0> -w <repo at starting commit> -e K=V... <ctr>
    #   env -u ANTHROPIC_API_KEY -u CLAUDE_CODE_DISABLE_1M_CONTEXT -u DISABLE_COMPACT <argv>
def no_formula_env(cfg: Config, s: Settings) -> dict[str, str]:
    # profile keys verbatim (EFFORT env outranks --effort, phase-8.md #27) + parity keys:
    # CLAUDE_CODE_DISABLE_FAST_MODE=1, CLAUDE_CODE_DISABLE_AUTO_MEMORY=1, DISABLE_AUTOUPDATER=1,
    # CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=str(s.nf_bg_wait_ceiling_ms),
    # every RedirectFamilyEnvVars key the profile lacks -> '' (as session.go:644-648 does for af_sling)
def template_digest(text: str, s: Settings) -> str:
    # sha256(canonical JSON {"template": text, "flags": argv minus prompt, "env": fixed non-profile env, "settings": NF_SETTINGS})
```
- Never pass `--bare` or `--no-session-persistence` (phase-8.md #26).
- The token reaches the session through the container environment exactly as `constructor.start` provides it for af_sling (Phase 2). It never appears in an argv or a record.
- Before launch, reuse the no-API-key launch assertion (DD L304; phase-8.md #45).
- `af` telemetry env (`launchenv.go:37`) is deliberately not reproduced: the af fields are null by definition (T8 L606).
- **`wait`**: the terminal status comes from the monitor in no_formula mode (File 9). It returns `RunEnd(reason="process_exit", exit_code, result_subtype)` or one of the existing reasons (cap, stall, usage limit, infra).
- **`collect`**:
  - One diff function serves both runners (phase-8.md #28): `diff_trees(start_tree, end_tree, exclude)`. For no_formula, `end_tree` = `git write-tree` of the working tree, taken under a temporary `GIT_INDEX_FILE` after `git add -A`. For af_sling it is the delivered head from Phase 3. Both use the same exclusions (`af-managed-paths.json`, M8).
  - The function sets `GIT_INDEX_FILE` itself, on top of the env it is given. Phase 1's hermetic `tests/unit/gitenv.py` drops `GIT_INDEX_FILE`, so the variable must never be inherited, or `test_shared_diff_function_for_both_runners` would diff the real index.
  - The transcript is found by the `session_id` in the stream-json `system/init` event, not by af's directory naming (phase-8.md #29).
  - The bundle adds the stream-json stdout. It has no step records and an empty breakdown block (integration.md L129-130).

**File 9: `src/evals/monitor.py`** (modify — created by Phase 3)
- Add a `--runner no_formula` mode. "done" becomes: the `claude -p` process exited, every Claude process in the container has exited, and the stream ended with a `result` event. The terminal status is `process_exit` with the exit code and the result subtype.
- Usage-limit, auth, API-error, stall and cap detection and the teardown stay unchanged. Print-mode record shapes come from Phase 6's `-p` fault fixtures (M15).

**File 10: `src/evals/identity.py`, `src/evals/collect.py`** (modify — created by Phase 3)
- `identity` accepts a no_formula bundle (T8 L606):
  - the agentfactory `observed` fields (Phase 3 File 12 names: `af_version`, `af_commit`, `input_digest`, `formula_digest_start`, `formula_digest_end`) are null by definition, and `template_digest` takes their place;
  - model, effort and speed come from every request and response record of the transcript tree, sub-agents included;
  - `comparable` exempts `runner`/`template_digest` as the factor under test.

**File 11: `src/evals/rules.py`, `src/evals/data/rules.json`** (modify — created by Phase 2, extended by Phases 3 and 6)
- **`finished`**: for runner `no_formula`, "reached `instance_end`" is replaced by "reached `process_exit` with exit code 0 and a `result` event of subtype `success`". The over-cap-while-busy clause and the gap check are unchanged (DD L312-314).
  - A non-zero exit or an error result goes to the Phase 3 classifier: infrastructure gives `invalid`, and an unknown shape gives `invalid`, never `finished` (DD L333-336).
  - The `gh` call rule applies unchanged: a non-`pr create` call makes the attempt `invalid` with Phase 2/3's reason `gh-call` (M2; DD L317; phase-8.md #46).
- **Verdict-3 cell.** Proposed reading (for human outline review), phase-8.md #44:
  - add the rule id `no-formula-v1` to `rules.json`, named in a manifest that has a no_formula row;
  - the no_formula C1 pass count counts items passed in a majority of its repeats (DD L415-416);
  - it is compared with the lower C1 pass count of the two noise-floor baseline runs `screen-v1` uses (scale.md L130-131, L149-155);
  - judged on C1 only; verdict 3 takes precedence over verdict 1 (OQ7, L725).
- **`agreement_inputs(records, a: str, b: str) -> AgreementInputs`**: small-set only. It returns the paired quality and busy-time differences of the baseline and the current best on common items (AC-4.3), with sign and whether each exceeds the noise floor. No `agreement` record is written, and the `set unproven` banner stays up (Phase 9 owns the rest, phase-8.md #43).

**File 12: `src/evals/cycle.py`** (modify — created by Phase 6)
- At cycle open, rows come from `configs.next_rows`, and each must pass `admit`; a refusal is recorded as a refused configuration (DD L648).
- From this phase on, the no_formula row is included (OQ5 reading: from increment 2; DD L709).
- no_formula slots are dispatched to `NoFormulaRunner`.
- `reconcile`: a no_formula factory whose process exited with no record is collected and graded, as the `instance_end` case is.
- `run` stops with exit 2 when the manifest has a no_formula row and spike `SNF` has no passing record for the current pins (T11 L609).

**File 13: `src/evals/doctor.py`** (modify — created by Phase 1)
- New spike `SNF`, run by `./evals doctor --deep` and by `run` when it is required. It writes `var/spikes/<pin>/SNF.json` in Phase 2's spike-record format (`{v, kind:"spike", id, pin, claude_code_version, host_arch, result: pass|fail, rung, checks, started_at, ended_at}`) plus these fields:
```json
{"v":1,"kind":"spike","id":"SNF","result":"pass","uid":1001,"end_reason":"process_exit","exit_code":0,"result_subtype":"success",
 "session_id":"…","transcript_files":1,"subagent_transcripts":0,"bg_wait_ceiling_ms":600000,"bg_wait_observed_ms":0,
 "env_api_key_absent":true,"env_auto_memory_disabled":true,"env_fast_mode_disabled":true,"models_per_request":["claude-opus-5-5"]}
```
- The spike also captures a scrubbed print-mode success stream for `tests/fixtures/transcripts/2.1.322/print-mode/`. It is required because S2 proves only an af_sling TUI session (phase-8.md #18).

**File 14: `evals.toml`, `src/evals/settings.py`** (modify — created by Phase 1)
- Add `nf_bg_wait_ceiling_ms`, which is part of `template_digest` (phase-8.md #25).
- Proposed reading (for human outline review): 600000. That is the binary's default 10-minute wait, set explicitly so a Claude Code default change cannot move it. `SNF` records whether the wait ever binds.

**File 15: `docker/factory.Dockerfile`** (modify — created by Phase 2; L2/L3 extended by Phase 5)
- **new target `l3-nf`**: the item's L2, plus the item's starting tree as one commit (the same step L3 uses), plus the L3 posture steps.
  - The posture steps are: root-owned `docker/trial/managed-settings.json` parsed at build together with the `managed-settings.d` drop-ins (deployment.md A-39), the agent user without `sudo`, the real `gh` removed with the stand-in first on PATH, and the root-owned `monitor.py`.
  - The `sudo` step follows the same S3 decision as `l3` (Phase 3 Files 11 and 21). When the newest S3 record has `sudo: kept-immutable`, `l3-nf` is built with `KEEP_SUDO=1`. The no_formula start then passes `managed_settings_ro=` to `runtime.run`, and asserts the read-only managed-settings mount in place of "`sudo -n true` fails". `test_no_formula_image_controls` checks whichever posture the S3 record selects.
  - The variant has no factory initialisation, no `af install --agents` and no formula-store write.
  - Proposed reading (for human outline review), phase-8.md #5 and deployment.md L154: keep every L3 control; trials use the same provider-only egress network and the same token path.
  - Factor the posture steps into one shared script that both targets run, so the two cannot drift.

**File 16: `src/evals/report.py`** (modify — created by Phase 6)
- **new**:
  - `dashboard_data(records) -> dict`, the exact object embedded in the page;
  - `render_dashboard(data) -> str`;
  - `write_dashboard(root=".")`, called by `./evals report [CYCLE]` (L521) after `reports/<cycle>.md`, writing `dashboard/index.html`. It runs on every `report` call, including one with no cycle on record (empty leaderboards, banner shown), so the file exists after any `./evals report`.
- Embedded data is `<script type="application/json" id="evals-data">` holding canonical JSON (sort_keys, `separators=(",",":")`, `ensure_ascii`, `allow_nan=False`), with every `<`, `>` and `&` written as the JSON escapes `<`, `>` and `&`, so `</script>` can never occur inside it. No generation timestamp is written.
```json
{"v":1,"banner":"set unproven",
 "leaderboards":{"implementing":{"agents":["fable-implement"],"points":[{"config_id":"…","display":"…","runner":"af_sling|no_formula",
   "quality":0.6,"quality_n":[6,10],"wall_ms_median":0,"busy_ms":{"min":0,"median":0,"max":0},"repeats":3,"baseline":true,"current_best":true}]}},
 "agents":{"fable-implement":{"trend":[{"cycle":"…","quality":0.6,"busy_ms_median":0,"tokens":0,"list_price_usd":0.0}],
   "current_best":"<config_id>","candidates":[{"config_id":"…","outcome":"reject","rule":"screen-v1","condition":"<enum>","value":0}]}},
 "cycles":{"<cycle>":{"totals":{},"trials":[{"trial_id":"…","href":"../results/<cycle>/trials/<trial_id>.json","status":"finished","bundle":"present|absent"}]}}}
```
- Each page section is a leaderboard per agent kind (inline SVG scatter), the agent page, the cycle page (Phase 6 totals, AC-9.6) and the trial list.
  - Every section carries the `set unproven` banner until an `agreement` record exists that could have failed (AC-3.9(iv); risk L764). This phase writes no `agreement` record, so the banner is always shown; Phase 9's `rules.set_unproven` later decides when it lifts.
  - There is no cross-kind table or chart (AC-9.3).
  - The SVG is drawn by the generator, so the page needs no JS. Floats use fixed formatting and points are sorted by `config_id`. Fonts use the system stack only (no `@font-face`).
- Proposed readings (for human outline review):
  - quality = C1 pass share over common items, with an item passed when it passes in a majority of repeats;
  - the x-axis is median wall-clock, as AC-9.2(ii) is worded, with busy time in the table beside it (phase-8.md #41);
  - only manifest rows whose `roles` include `baseline`, `candidate` or `no_formula` are plotted. A row whose only role is `planted_regression` appears in a cycle-page instrument table beside the baseline noise floor, not as a leaderboard point (#41);
  - current best = the latest promote or restore `decision`, or the baseline when none exists (#20);
  - candidate reasons render from enumerated decision conditions (T5 L603), and `outcome` copies the decision record's `outcome` value (`promote|reject`, the vocabulary Phase 8's `promotion-v1` records also use). Promotion reasons arrive with Phase 8 (#21);
  - bundle presence is computed from `var/raw/<cycle>/<trial_id>.tar.xz`. Private items show `private store: present|absent` with no path (#39; DD L585-586). This is an existence check (`os.path.exists`) only, never an open, and it is the one `var/` access AC-9.5 (DD L148) requires. Phase 6's `test_report_builds_from_tracked_records_only` is extended to allow exactly this check in the dashboard path, and it still refuses any read of `var/` or `$EVALS_PRO_DATA` content.
- No absolute path and no value of `HOME` or `EVALS_PRO_DATA` is rendered. No cross-model row is labelled, because such rows are refused instead (phase-8.md #13).
- The Markdown report gains invalid and void counts per runner (#46).

**File 17: `dashboard/index.html`** (new, generated)
- Written only by `./evals report`. It is tracked and committed by the operator (ux.md D3.6 L143). It is regenerated in place: the add-only scope is `results/` only (M4). Phase 1's `check-private` already scans the whole tree (L431), so the dashboard is covered.

**File 18: `tests/tools/noext.py`** (new)
- **new file**: a stdlib `html.parser.HTMLParser` that prints one integer, the number of external loads, and exits 0 iff it is 0 (phase-8.md #38). It counts:
  - `src`, `srcset`, `data`, `poster`, `action`, `formaction` and `background` attributes, unless the value is empty, `#…` or `data:`;
  - every `<link href>`;
  - `iframe`, `frame`, `embed`, `object`, `base` and `portal` elements;
  - `<a>`/`<area href>` starting with `http:`, `https:`, `ftp:` or `//`;
  - SVG `href`/`xlink:href` on `<image>`/`<use>` not starting with `#`;
  - `<meta http-equiv=refresh>`;
  - in `<style>` and `style=`: `url(` that is not `data:`/`#`, and `@import`;
  - in non-JSON `<script>` bodies: `fetch(`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`, `import(`, `importScripts` and `new Worker`.
- `xmlns` attributes are ignored. Relative `<a href="../results/…">` links are navigations, not loads.

**File 19: `tests/unit/test_admit.py`** (new)
- `test_admit_rejects_two_factor_difference` (resolved maps, not names; DD L114)
- `test_admit_treats_subagent_model_and_force_as_one_factor`
- `test_admit_refuses_missing_prediction`
- `test_admit_no_formula_is_named_kind_outside_rule`
- `test_no_formula_id_differs_from_baseline`
- `test_admit_refuses_context_key_mismatch` (absent vs present included)
- `test_admit_refuses_key_outside_allow_list` (FORCE accepted; e.g. `HTTPS_PROXY` refused)
- `test_admit_refuses_api_key_with_value`
- `test_admit_refuses_higher_tier_without_decision` (synthetic tier-2 agent; DD L118)
- `test_admit_refuses_cross_model_pre_cutoff` (through the four-argument `admit`; Phase 5's `test_cross_model_date_rule` tests `date_refusals` alone)
- `test_admit_refuses_unknown_model_cutoff` (same, against Phase 5's `test_unknown_model_cutoff_refused`)
- `test_factor_keys_allow_list_is_six_keys`
- `test_committed_config_records_rebuild_identically`
- Three of these names are Phase 2's tests in `tests/unit/test_configs.py`: `test_admit_refuses_missing_prediction`, `test_admit_refuses_context_key_mismatch` and `test_admit_refuses_api_key_with_value`. They are extended in place (per-row prediction by role and `config_id`; absent vs present; the four-argument signature), not defined a second time in `test_admit.py`.

**File 20: `tests/unit/test_no_formula.py`** (new)
- `test_no_formula_argv_has_stream_json_and_verbose`
- `test_no_formula_argv_never_bare_or_no_session_persistence`
- `test_no_formula_env_parity_and_no_api_key`
- `test_no_formula_runs_as_agent_user_not_root`
- `test_no_formula_template_digest_covers_flags_env_and_text`
- `test_no_formula_process_exit_is_finished`
- `test_no_formula_error_result_is_not_finished`
- `test_no_formula_gap_violation_is_not_finished`
- `test_shared_diff_function_for_both_runners`
- `test_verdict_3_cell_from_no_formula_c1`
- `test_agreement_inputs_small_set_only`
- `test_plan_rounds_include_no_formula_row`
- The print-mode fixtures are Phase 6's (M15) plus `SNF`'s success capture.

**File 21: `tests/unit/test_dashboard.py`, `tests/fixtures/dashboard/`** (new)
- Tests:
  - `test_dashboard_has_no_external_request` (uses `noext`)
  - `test_dashboard_series_match_records` (parses `evals-data` and compares it with a hand-written `expected-series.json` for the fixture records)
  - `test_no_cross_kind_ranking` (two synthetic kinds)
  - `test_agent_page_trends_and_reasons`
  - `test_trial_links_resolve` (every `href` resolves to a fixture file)
  - `test_dashboard_is_deterministic` (two renders are byte-identical)
  - `test_dashboard_has_no_absolute_paths`
  - `test_unproven_banner_on_every_page`
  - `test_current_best_is_baseline_without_decision`
- Fixtures: a synthetic records tree (`results/`, `configs/`, decisions); `external-loads.html` (one CDN `<script src>` and one CSS `url(https://…)`, so exactly 2 loads); `inline-svg-clean.html` (inline SVG with `xmlns`, so 0).
- The existing unit tier discovers these tests, and CI (Phase 1) needs no edit.

**File 22: `tests/container/test_compare.py`** (new)
- `test_no_formula_image_controls` (B1): builds `l3-nf` over the placeholder item and checks:
  - the managed settings are root-owned and parse;
  - `sudo -n true` fails for the agent user;
  - `command -v gh` is the stand-in;
  - no factory root and no `.claude/` in the repo dir;
  - the monitor is root-owned;
  - `git rev-list --all` holds only ancestors of the start commit;
  - the egress probe refuses GitHub, a package index and a search host.
- `test_no_formula_end_to_end_spike` (B1, B2): runs `doctor` spike `SNF` and asserts File 13's record.

### Acceptance Criteria
```bash
# 1. Phase AC 2 / AC-4.1 / C-T-10: admit refuses a two-factor resolved-map difference and a row with no stored prediction; SUBAGENT+FORCE is one factor; no_formula is a named kind with its own id
for t in test_admit_rejects_two_factor_difference test_admit_treats_subagent_model_and_force_as_one_factor test_admit_refuses_missing_prediction test_admit_no_formula_is_named_kind_outside_rule test_no_formula_id_differs_from_baseline; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5

# 2. AC-4.5 / C-T-8 / AC-10.1 / date rule: context keys, 6-key allow-list, credential keys, cost tier, cross-model pre-cutoff and unknown-cutoff refusals; committed records rebuild byte-identically
for t in test_admit_refuses_context_key_mismatch test_admit_refuses_key_outside_allow_list test_admit_refuses_api_key_with_value test_admit_refuses_higher_tier_without_decision test_admit_refuses_cross_model_pre_cutoff test_admit_refuses_unknown_model_cutoff test_factor_keys_allow_list_is_six_keys test_committed_config_records_rebuild_identically; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 8

# 3. Committed configuration records: exactly one no_formula row (no formula digest, 64-hex template digest), one forced sub-agent-only row, and every record (Phase 5's baseline and cheapest plus this phase's two, so at least 4) within the 6-key allow-list with both context keys present
python3 -I - <<'EOF'
import json, glob
A = {'ANTHROPIC_MODEL','CLAUDE_CODE_EFFORT_LEVEL','CLAUDE_CODE_SUBAGENT_MODEL','CLAUDE_CODE_SUBAGENT_MODEL_FORCE','CLAUDE_CODE_MAX_CONTEXT_TOKENS','CLAUDE_CODE_AUTO_COMPACT_WINDOW'}
X = {'CLAUDE_CODE_MAX_CONTEXT_TOKENS','CLAUDE_CODE_AUTO_COMPACT_WINDOW'}
C = [json.load(open(f)) for f in sorted(glob.glob('configs/*.json'))]
nf = [c for c in C if c['runner'] == 'no_formula']
sa = [c for c in C if c.get('changed_factor') == 'subagent_model']
r = (len(nf) == 1 and nf[0].get('formula_digest', 'absent') is None and len(nf[0].get('template_digest') or '') == 64,
     len(sa) == 1 and sa[0]['profile'].get('CLAUDE_CODE_SUBAGENT_MODEL_FORCE') == '1',
     len(C) >= 4 and all(set(c['profile']) <= A and X <= set(c['profile']) for c in C))
print(*r); raise SystemExit(0 if all(r) else 1)
EOF
# Expected: True True True

# 4. no_formula runner, terminal rule and rules: stream-json+--verbose argv, never --bare/--no-session-persistence, env parity, no API key, non-root; process_exit finished rule; one diff fn; verdict-3 cell; agreement inputs; rounds include the row
for t in test_no_formula_argv_has_stream_json_and_verbose test_no_formula_argv_never_bare_or_no_session_persistence test_no_formula_env_parity_and_no_api_key test_no_formula_runs_as_agent_user_not_root test_no_formula_template_digest_covers_flags_env_and_text test_no_formula_process_exit_is_finished test_no_formula_error_result_is_not_finished test_no_formula_gap_violation_is_not_finished test_shared_diff_function_for_both_runners test_verdict_3_cell_from_no_formula_c1 test_agreement_inputs_small_set_only test_plan_rounds_include_no_formula_row; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 12

# 5. AC-9.1 to AC-9.5 (+ phase AC 3 "embedded series equal the records"): dashboard unit tests over synthetic records
for t in test_dashboard_has_no_external_request test_dashboard_series_match_records test_no_cross_kind_ranking test_agent_page_trends_and_reasons test_trial_links_resolve test_dashboard_is_deterministic test_dashboard_has_no_absolute_paths test_unproven_banner_on_every_page test_current_best_is_baseline_without_decision; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 9

# 6. The no-external-load check is a parser, not a grep: planted CDN script + CSS url() count 2; an inline-SVG page with xmlns counts 0
r="$(python3 -I tests/tools/noext.py tests/fixtures/dashboard/external-loads.html) $(python3 -I tests/tools/noext.py tests/fixtures/dashboard/inline-svg-clean.html)"; echo "$r"; test "$r" = "2 0"
# Expected: 2 0

# 7. Phase AC 3 (mechanical; replaces the manual offline browser check): the dashboard regenerated from the tree's tracked records is byte-identical across two runs, makes zero external loads, and regeneration modifies or deletes nothing under results/
R='import sys, runpy; sys.path.insert(0, "src"); sys.argv = ["evals", "report"]; runpy.run_module("evals", run_name="__main__")'; python3 -I -S -c "$R" >/dev/null 2>&1; a=$(sha256sum < dashboard/index.html); python3 -I -S -c "$R" >/dev/null 2>&1; b=$(sha256sum < dashboard/index.html); test -s dashboard/index.html && [ "$a" = "$b" ] && echo "noext=$(python3 -I tests/tools/noext.py dashboard/index.html) mod=$(git status --porcelain -- results/ | grep -cE '^( M|M |MM| D|D )')"
# Expected: noext=0 mod=0

# 8. [container tier — needs B1] the l3-nf image keeps every L3 control (managed settings root-owned and parsing, no sudo or S3's kept-immutable fallback, gh stand-in, root-owned monitor, provider-only egress) and has no factory initialised
./evals test --tier container -k test_no_formula_image_controls 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 9. [container tier — needs B1, B2] spike SNF: a claude -p trial runs non-root on the subscription token alone, ends by process_exit, its transcript is found by session id, and the background-wait ceiling is the setting
./evals test --tier container -k test_no_formula_end_to_end_spike 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 10. [container tier — needs B1, B2] AC-INC-2 tightened (phase-8.md #42): some cycle scores (finished + graded) the baseline and at least two other configurations, one of which is the no_formula row
python3 -I - <<'EOF'
import json, glob, os
ok = []
for m in sorted(glob.glob('results/*/manifest.json')):
    d = os.path.dirname(m); M = json.load(open(m))
    base = [r['config_id'] for r in M.get('rows', []) if 'baseline' in r.get('roles', [])]
    graded = {os.path.basename(f).split('.')[0] for f in glob.glob(d + '/grades/*.json')}
    T = {os.path.basename(f)[:-len('.json')]: json.load(open(f)) for f in glob.glob(d + '/trials/*.json')}
    ids = {t['requested']['config_id'] for k, t in T.items() if t.get('status') == 'finished' and k in graded}
    C = [json.load(open('configs/%s.json' % i)) for i in sorted(ids)]
    ok.append(len(base) == 1 and base[0] in ids and len(ids) >= 3 and any(c['runner'] == 'no_formula' for c in C))
print(any(ok)); raise SystemExit(0 if any(ok) else 1)
EOF
# Expected: True

# 11. [container tier — needs B1, B2] Phase AC 1 / AC-9.2: after that cycle the implementing leaderboard shows at least three points, exactly one marked baseline, one of them the no_formula row
python3 -I -S -c 'import sys, runpy; sys.path.insert(0, "src"); sys.argv = ["evals", "report"]; runpy.run_module("evals", run_name="__main__")' >/dev/null 2>&1; python3 -I - <<'EOF'
import json, re
t = open('dashboard/index.html').read()
d = json.loads(re.search(r'<script type="application/json" id="evals-data">(.*?)</script>', t, re.S).group(1))
p = d['leaderboards']['implementing']['points']
print(len(p) >= 3, sum(1 for x in p if x['baseline']), any(x['runner'] == 'no_formula' for x in p))
EOF
# Expected: True 1 True
```

### Gotchas (from codebase investigation)
- **api.md's allow-list is short one key.** api.md L234-236 lists 5 keys, but the sub-agent-only profile needs `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` (DD L826). Phase 2's constant already carries all 6; do not shrink it back to api.md's list. `$CC` holds the string on 16 lines. On 2.1.322 the per-call parameter and the agent definition outrank `CLAUDE_CODE_SUBAGENT_MODEL` unless FORCE=1 is set (phase-8.md #1, L63-84).
- **Do not cite af's documents for sub-agent semantics.** `$A/USING_MODELS.md:37` and `$A/internal/config/models.go:702-704` describe the pre-2.1.251 semantics (phase-8.md #22).
- **Diffing by key overcounts the sub-agent row.** A per-key diff of resolved maps counts SUBAGENT_MODEL and FORCE as two factors and would wrongly refuse the sub-agent-only row. Map keys through the factor table (phase-8.md #31).
- **Context keys: absent is not the same as present.**
  - Six tracked profiles lack a context key (`.agentfactory/models.json`: `opus-5` has no MAX_CONTEXT; lmstudio and the four fable profiles have no AUTO_COMPACT), so snapshot fact 12 is false for them (phase-8.md #7, #33).
  - af's window list has 4 keys (`$A/internal/config/models.go:694-699`), so `CLAUDE_CODE_DISABLE_1M_CONTEXT` and `DISABLE_COMPACT` must be unset in the trial env.
  - no_formula has no `af sling` window gate (DD L648), so the `admit` key comparison is its only window check (phase-8.md #34).
- **CRITICAL: without its own rule, no_formula can never be `finished`.** `instance_end` is written only by `af done`, and `finished` is keyed on it (DD L312-314). Without a runner-specific `process_exit` rule, every no_formula attempt is over cap or not finished (phase-8.md #6).
- **Headless-mode constraints from `$CC`:**
  - `--output-format stream-json` under `-p` requires `--verbose`, so integration.md L126-127's flag list fails at launch (phase-8.md #17).
  - `--dangerously-skip-permissions` refuses root/sudo, so run `docker exec -u <agent user>`. If spike S3's fallback keeps `sudo` (DD L274-276), check whether "sudo privileges" also trips the check (phase-8.md #24).
- **Flags the runner must never pass.** `--no-session-persistence` would remove the only identity source for this row (help L143-145; DD L606). `--bare` needs an API key and drops the Agent tool (help L41; phase-8.md #26).
- **Effort comes from the env, not the flag.** The env `CLAUDE_CODE_EFFORT_LEVEL` outranks `--effort`, and Opus 5.5 defaults to `medium` when it is unset. `--effort` rejects `auto` (help L84), although af's vocabulary has it (`$A/internal/config/models.go:124`) (phase-8.md #27).
- **Env parity with af_sling must be built explicitly.** An af_sling pane sources the rc exports (`$A/quickstart.sh:1753-1769`: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`, `DISABLE_AUTOUPDATER=1`, `ANTHROPIC_DEFAULT_*`) and gets `KEY=''` for absent redirect keys (`$A/internal/session/session.go:644-648`), `--model` mirroring (L757-767), telemetry env (`$A/internal/telemetry/launchenv.go:37`) and `deny AskUserQuestion` from the agent's settings. `docker exec … claude -p` sources no rc, so auto-memory would be on for this row alone unless the runner exports it (phase-8.md #23).
- **Set the background-wait ceiling.** `-p` waits up to 10 idle minutes for background sub-agents unless `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` is set (6 strings in `$CC`). The wait inflates the wall-clock axis of AC-9.2, so set the value explicitly and put it in `template_digest` (phase-8.md #25).
- **An API key wins under `-p`.** When one is present, `-p` always uses it (snapshot 8b L1165), so the no-API-key assertion of DD L304 must run for this runner too (phase-8.md #45).
- **Find headless transcripts by session id.** They live under `~/.claude/projects/<cwd with non-alphanumerics replaced by ->/`, while `$SK/scripts/perfeval.py:190-192` globs af naming (phase-8.md #29).
- **The `gh` call rule applies to the bare model too.** It is not told about the stand-in, so its rate of `invalid` attempts with reason `gh-call` (M2) may differ: show invalid and void counts per runner. Whether `autoContinueAtUsageLimit` is honoured in `-p` mode is unverified, so `SNF` and the M15 fixtures should cover it (phase-8.md #46).
- **no_formula needs its own spike.** dependencies.md L108's "no spike beyond S2" is wrong: S2 proves a TUI `af sling` session, and print-mode error surfaces differ (`api_retry` in stream-json; the `-p` usage-limit signal is undocumented) (phase-8.md #18).
- **One diff function for both runners.** The two runners grade different artefacts: the delivered head versus the working tree vs the start commit (integration.md L106, L131). Use one diff function so both rows are measured alike (phase-8.md #28).
- **Config-id collisions.** The planted arm (Opus `low`, Phase 5) and a later step-down candidate at Opus `low` share a resolved map, so they get one id and two manifest roles (M1). The no_formula row differs from the baseline only through `runner` and `template_digest`, so both must be in its id (phase-8.md #32).
- **The sub-agent row and the date rule.** If "a configuration's models" includes sub-agent models, every current public item refuses the sub-agent-only row, since all of them are pre-cutoff (phase-8.md #30, snapshot fact 4). Under OQ14 it is built but not run.
- **No cutoff source.** No design file names a cutoff table (phase-8.md #36). An unknown model must be refused (M12).
- **Cost tier is undefined in five ways** (values, storage, `fable-implement`'s tier, the held-quality decision kind, cross-agent matching). The Phase 2 registry is generated from the pin's formulas and cannot invent tiers (DD L915). Only `fable-implement` exists in increment 2, so AC-4.5 is exercised by synthetic-agent unit tests only (phase-8.md #35). Nothing in agentfactory defines a cost tier (phase-8.md L111).
- **Which rows need a prediction** is undefined for the baseline, the no_formula row and the planted arm (phase-8.md #37). The prediction hash is in the manifest (DD L567).
- **The no-external check cannot be a grep.**
  - Inline SVG needs `xmlns="http://www.w3.org/2000/svg"`: on a clean sample `grep -c http` = 1 while the parser gives 0.
  - Embedded JSON must escape `</`.
  - Output must be deterministic, or every regeneration changes a tracked file (phase-8.md #38).
- **No fonts, and nothing from the AGPL console.** Do not use `@font-face` or web fonts. `$A/web/.../wizard.html:7-8` preconnects to Google Fonts and is AGPL, so it can be neither copied nor imitated. There is no static HTML generator to follow: `$SK/scripts/perfeval.py:123-132` prints text (phase-8.md L111-115, #40).
- **No machine state or paths in a tracked file.** "Bundle present or absent" is the generating machine's state, and private bundles live under `$EVALS_PRO_DATA/raw/` (DD L585-586). Never render an absolute path or a user name (phase-8.md #39).
- **The report cannot live under `results/`.** ux.md L96 puts it at `results/<cycle_id>/report.md`, which `./evals report` would rewrite, against DD L434-435. Hence `reports/<cycle>.md` (Phase 6) and `dashboard/index.html` outside `results/` (phase-8.md #19; M4).
- **Two AC-9.4 parts depend on Phase 8.** "Current best" has no value until Phase 8's promote/restore decisions exist, and AC-9.4(iii) promotion reasons are partial until then (phase-8.md #20, #21).
- **Superseded wording.** ux.md L111-112 and integration.md L358 label pre-cutoff cross-model rows, but cross-review H-7 replaced the label with a refusal (DD L672, L699) (phase-8.md #13). data.md L183-184 has one date, where DD L394-396 requires three (phase-8.md #15).
- **AC-INC-2 as worded tests nothing new.** Increment 1 already scores the baseline, the `medium` candidate and the planted arm. AC 10 is therefore tightened to require the no_formula row (phase-8.md #42).
- **Verdict 3 has no rule id**, and "the two baseline runs" is ambiguous once repeats exist (scale.md L149-155; phase-8.md #44).
- **Repeats have two owners** (DD L117/L936 vs L1017), and the increment-1 repeat count is still an open point (phase-3.md D19; phase-8.md #10).
- **Use the name `no_formula`, never "bare".** The old name `bare_claude` survives in api.md L137 and L162-163, integration.md L121 and dependencies.md L95 and L105-108 (phase-8.md #3).
- **The `l3-nf` image is unspecified in the design.** Its image, network and credential path are not stated (deployment.md L154, L322), and DD never says the variant keeps the L3 controls (phase-8.md #5).
- **Evidence that passes today (not ACs).**
  - `jq` over `.agentfactory/models.json` gives 0 profiles with SUBAGENT/FORCE/DISABLE_FAST_MODE, effort values `high,medium,xhigh`, and `fable-implement` → `opus-5-5-high` (L130). The Haiku id is `claude-haiku-5-5` (L30).
  - The harness never reads or edits that file (DD L602, L649) (phase-8.md rows 1-4, #2).

---

## Phase 8: Improve (design phase 9)

### Objective
Close the improvement loop for `fable-implement` (increment 3). After a cycle's stage decisions, `/perfeval-agent` runs unattended in an analysis container that holds tuning-set material only. Its one lever becomes at most one guarded candidate. The next run judges that candidate with a fully defined `promotion-v1`: simulated operating characteristics, held-out results required, and an anchor comparison against the shipped baseline. Lineage, `restore` and an unmerged delivery pull request complete the loop. The aim is that no promotion can come from held-out leakage, a removed check or compounding drift.

### Prerequisites
Phase 7 supplies the full `configs.admit`, the factor-key table, repeats, the dashboard and the AC-INC-2 cycle records. Phase 6 supplies `view` with `./evals perfeval` (spike S9), `cycle`, `report`, the sealed stage and the analysis-container image stage. Those phases rest on the following:
- **Phase 5:** `items/<kind>/split.json` and the held-out set.
- **Phase 2:**
  - `schema`, `store` and `plan`;
  - `rules`, including the `screen-v1` simulation helpers;
  - the `config_id` scheme (M1);
  - the `constructor` L3 input "formula version under test, written last";
  - the egress proxy;
  - spike records at `var/spikes/<pin>/S<n>.json`.
- **Phase 1:** `settings`/`evals.toml`, `cli`, `github`, `privacy`, `doctor` and the `./evals test` runner.

Operator answers 8 and 9 are not blockers. Until they are answered, the design takes "kept as worded, with its error rates printed" and "Yes, same items" (design-doc L713-716, L726-727).
Blockers gating container-tier ACs: B1, B2. B6, the delivery identity, gates only a live `deliver` call, and no AC below needs it.

### Recommended Skill or Agent
`*implement`. This phase is one workstream in one repository and one PR (synthesis Op 7; Op 9 keeps NP7|NP8 only as a deferrable increment boundary):
- stdlib Python in the single `evals` package: pure `rules` additions at layer 3, `improve` and `deliver` at layer 5, and the `cycle`/`cli` wiring;
- one extension of Phase 6's analysis-container Dockerfile stage;
- unit tests that run in Phase 1's existing CI workflow.

S10, the canary and the two-run exit test are container-tier runs of the same code, not separate workstreams.

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 9: Improve | L1030-1045 | Deliverables (improve plus S10; guard in three layers; promotion-v1 terms, simulation, anchor; exposure counts; restore, lineage, deliver `--dry-deliver`); source ACs; four phase acceptance criteria |
| design-doc.md | Proposed Design / Improvement loop (increment 3) | L443-452 | `view` from L1 with tuning bundles of the current best only; no mount, no GitHub credential, model-provider egress only; headless session asked to apply the lever; guard layers (structural L447-448, lexical L448-449, behavioural L449-450); candidate text in the raw store; fork PR, never merged |
| design-doc.md | Proposed Design / Decision rules | L398-419 | Operating characteristics simulated from measured noise and printed before the first trial and with every decision (L408-414); promotion-v1 terms over repeats (L415-417); anchor comparison and `anchor_loss_max` (L417-419) |
| design-doc.md | Source AC traceability, AC-7.1 to AC-7.8 | L129-136 | Component per clause and fixed test names (`test_improve_view_holds_tuning_bundles_only` … `test_two_runs_candidate_then_decision`) |
| design-doc.md | Source AC traceability, AC-8.1, AC-8.2 | L137-138 | Canary test in the analysis container; web tools denied; transcript scan for this repository's name; held-out results a required input of promotion-v1 |
| design-doc.md | Source AC traceability, AC-8.6, AC-8.7 | L142-143 | `formula_changes_per_agent`; `improve` refuses a second candidate; drift table; anchor comparison |
| design-doc.md | Source AC traceability, AC-INC-3 | L155 | Two consecutive unattended cycles: the first produces a candidate, the second promotes or rejects it by rule 7.4 and records why |
| design-doc.md | Source AC traceability, AC-1.3 | L97 | `deliver` is the one sanctioned real-repository write and never runs in a trial factory; `test_deliver_never_called_from_a_trial` |
| design-doc.md | Proposed Design / Modules | L288-299 | Layers: `github` L1 (L293), `rules`/`view` L3 (L295), `report` L4 (L296), `improve`/`deliver` L5 (L297), `cycle` L6 (L298), `cli` L7 (L299) |
| design-doc.md | Proposed Design / Images | L248-256 | L3 writes the formula version under test into the store as the last build step, after `af install --agents` (L251-253) |
| design-doc.md | Component Dependency Graph | L456-462 | `rules` imports `identity` (and `schema`) only; one deliberate loop; "a cycle never reads a candidate produced from its own results" (L461-462) |
| design-doc.md | Synthesis additions table, Phase-9 rows | L486, L487, L491, L494 | Promotion-rule definitions and simulation (`rules`); anchor comparison (`rules`, `report`); held-out exposure count (`items`, `report`); `anchor_loss_max` setting name (Phase 1) |
| design-doc.md | Interface | L510-547 | `./evals restore AGENT CONFIG_ID` (L522); `./evals perfeval CYCLE AGENT` (L523); `run` flags `--no-improve`, `--dry-deliver` (L529-530); exit codes; the `STOP` line (L536); `EVALS_DELIVERY_TOKEN_FILE` read only by delivery (L544-547) |
| design-doc.md | Data Model | L549-590 | Record kinds (L556-567: no `candidate`, no `delivery`); content-addressed immutable configuration (L565); `var/raw/formulas/<digest>.toml` (L586) |
| design-doc.md | Considered alternatives, rows "Promotion rule" and "Sealed set and held-out set" | L706-707 | Defined terms with printed operating characteristics; same items for the first experiment, with a per-item count of decisions informed |
| design-doc.md | Open questions 8 and 9 | L713-716, L726-727 | Readings taken until answered |
| design-doc.md | Risk Registry rows | L746-747, L753-754, L757 | Promotion error rates; compounding losses; guard passing a narrowing; skill not unattended (until S10 passes, candidates are configurations only); improvement session learning held-out results |
| design-doc.md | Six-Sigma gap closure rows 20, 21, 24, 31, 33, 34 | L840-841, L844, L851, L853-854 | "cannot promote on this set" when the true-improvement probability is below one half; anchor trend with interval; exposure count and over-fitting signal; tuning-only container; candidate record names layers passed; digest equality at start and end; privacy check on diff and body |
| design-doc.md | Constraints C-WE-F, C-WE-G | L48-49 | The sealed stage runs once; `plan` refuses a sealed item outside its stage |
| design-doc.md | Proposed Design (preamble) | L216-223 | design-doc governs where a dimension file differs |
| integration.md | D6.6 `/perfeval-agent` on a stored cycle | L205-250 | Tuning-only builder for the improvement step (L236-238); the prompt does the asking (L238-239); the structured lever file is a contract of the harness prompt (L239-242); guard also rejects a step-title or formula-description change (L244-249) |
| integration.md | D6.8 Delivery (AC-7.7) | L284-297 | Option A, a fork-branch PR never merged; body from tracked records only; marker check on body and diff before the request; `--dry-deliver` prints both and opens nothing (L293-296) |
| security.md | D5.6 Held-out sealing | L167-183 | Option A, built from tuning bundles only (L171); no credential, no mount, provider egress; web tools denied via `claude --settings`; transcript scanned for the repository name, and a hit discards the candidate (L175-179); at most one formula file per agent leaves the container (L181-182) |
| api.md | D1.3 Internal seams | L118-183 | `decide(rule_id, records)` (L152); `guard(parent, candidate, text_diff) -> list[Violation]` (L153); lexical rule wording (L165-180, superseded in part by design-doc L448-449); `FormulaShape` via `tomllib` (L181-182) |
| api.md | D1.6 Settings | L252-277 | `EVALS_DELIVERY_TOKEN_FILE`: "delivery prints a dry run without it" (L264); `repeats` 3 (L265); `formula_changes_per_agent` 1 (L268); superseded `EVALS_SANDBOX_*` (L263) and `baseline_rerun_every` (L269) |
| data.md | D2.6 Formula versions and lineage | L211-227 | Option A: tracked digests and lineage only, text in the raw store, and in the PR at promotion (L218); restore lookup raw → delivery PR → pinned install, else refuse (L223-226) |
| data.md | D2.5 Items and the split | L196-200 | Held-out set = sealed set for the first experiment; `plan` refuses a sealed item a second time ("run once") |
| scale.md | D4.4 Sizes and statistics | L118-160 | `promotion-v1` inputs (L133); a loop-produced configuration candidate for `fable-implement` must pass both `screen-v1` and `promotion-v1` (L144-147) |
| scale.md | D4.7 Periodic work | L202-216 | Step-down row plan (L209); one loop step per run (L210); baseline every cycle plus drift table (L214); one formula change (L215) |
| six_sigma_gaps.md | Gap 20 | L466-496 | Promotion rule false-reject arithmetic; ideal: defined terms, both characteristics simulated and printed, "cannot promote on this set" |
| six_sigma_gaps.md | Gap 21 | L497-513 | Anchor against the shipped baseline over accumulated baseline trials; trend with interval; stated bound blocks promotion |
| six_sigma_gaps.md | Gap 24 | L548-563 | Held-out consulted at every promotion; exposure count; tuning-pass with held-out-fail recorded as over-fitting |
| six_sigma_gaps.md | Gap 31 | L688-704 | Improvement step in its own container; behavioural canary test; step records per trial, never per agent |
| six_sigma_gaps.md | Gap 33 | L740-761 | Guard layers and their limits; candidate record states which passed; PR says a person must read the change |
| six_sigma_gaps.md | Gap 34 | L762-786 | Candidate durability; `af install` overwrite hazard; title/description change needs regeneration; digest at `instance_start` and `instance_end`; privacy check on the diff and body |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/improve.py`, `src/evals/deliver.py` | — | absent (new here; layer 5, design-doc L297) |
| `src/evals/data/guard-words.json`, `src/evals/data/improve-prompt.txt`, `docker/analysis/improve-settings.json` | — | absent (new here; no doc names the word-list path, phase-9.md "Target files") |
| `tests/unit/test_{guard,promotion,improve,restore,deliver,loop}.py`, `tests/container/test_improve_view.py`, `tests/fixtures/formulas/` | — | absent (new here) |
| `src/evals/{rules,schema,store,plan,items,configs}.py`, `src/evals/data/rules.json` | — | absent today; created by Phase 2 (`items`/`configs` extended by Phases 5 and 7) |
| `src/evals/{view,cycle,report}.py`, analysis stage of `docker/factory.Dockerfile` | — | absent today; created by Phase 6 (`report` extended by Phase 7) |
| `src/evals/{cli,settings,github,privacy,doctor}.py`, `evals.toml`, `.github/workflows/ci.yml` | — | absent today; created by Phase 1 |
| `.gitignore` | whole file | no `var/` line yet; Phase 1 adds it (design-doc L897; phase-9.md "Target files") |
| `$SK/SKILL.md` | :34, :41, :48-49 | `$W=$(mktemp -d "$HOME/.cache/perfeval.XXXXXX")` is the only directory the skill writes; `STORE=.agentfactory/store/formulas/$FORMULA.formula.toml`; `$W` is deleted at the end |
| `$SK/SKILL.md` | :192-207, :196 | The Verdict is a free-text block; CONTROLLER is `<formula \| factory config \| Go code>`; there is no structured lever file |
| `$SK/SKILL.md` | :209-219 | Applies a lever only when the operator says so; "Edit in the factory root only"; in agentfactory itself it edits the source and runs `make sync-formulas` (:215-217), otherwise it edits the store copy (:217-219) |
| `$SK/SKILL.md` | :220-222, :229-232, :235, :237, :239-252, :289 | Validates with `tomllib`; "No stale text" (update titles, description, exit criteria); "Never verify less: a lever may move, pipeline or shard a check"; "Apply every measured formula lever"; the AFTER plan (five fresh runs per arm, `af telemetry compare`); anti-pattern "writing outside `$W`" |
| `$SK/scripts/perfeval.py` | :190-198, :477-478, ~:562-564, :700-712, :944-952, :1018-1029 | Transcript directories globbed as `*agentfactory-agents-<agent>`; `runs`/`children` load with no instance filter; controllers are hard-coded labels with no model or effort controller; `gate` scans every project directory; inputs are paths (`--report`, `--steps-log`, `--transcripts`, `--instances`, `--json`) |
| `$S/fable-implement.formula.toml` | whole file | 1,343 lines, 56,041 bytes, sha256 `f6ba250b304df714ec6057ab1b286d3dec27055f4f05c79d35c6f2f694a15cd7`; keys `description formula steps vars version`; 32 steps; 11 gates by title only; no `[gate]` table (phase-9.md item 3) |
| `$S/fable-implement.formula.toml` | L716-733 | gate-5 body: "**MANDATORY GATE CHECK**", fenced bash L724-727, prose L729-730, "**If FAIL**/**If PASS**" L732-733 |
| `$S/fable-implement.formula.toml` | L894, L902, L912-914, L922, L525, L576 | Thresholds sit in a title ("GATE 8: Blind review >= 8/10"), in shell (`[ "$SCORE" -ge 8 ]`) and in prose ("iterations < 3", "Spawn 4 investigators", "6 investigators") |
| `$S/fable-implement.formula.toml` | L725, L910 | Alias `D=todos/fable-implement`; templated `blind_review_attempt_$ITERATION.md` (af's regex misses it) |
| `$S/fable-implement.formula.toml` | L173-174, L246-247, … L1337 | 21 `**Exit criteria:**` paragraphs, all in non-gate steps, some on two lines |
| `$S/fable-implement.formula.toml` | L323, 326, 338, 610, 667, 669, 1017, 1289, 1292, 1316; L532, L989-995; L82-84; L915-919 | `\\` escapes that tomllib unescapes; `[`-leading lines inside strings; `# ====` comments; an indented fence with column-0 content |
| `$A/internal/cmd/formula.go` | :836-843; :474, :515-516, :715 | Gate predicate `s.Gate != nil \|\| strings.Contains(strings.ToLower(s.Title), "gate")`; the role template embeds the formula description and every step title |
| `$A/internal/formula/types.go` | L105-110, L113-120 | `Gate{Type, ID, Timeout, Condition}`; `Step{ID, Title, Description, Agent, Needs, Gate *Gate}` |
| `$A/internal/cmd/install.go` | :577-583 | `af install` overwrites any store copy whose bytes differ from the embedded one |
| `$A/internal/telemetry/event.go` | :206 | `FormulaDigest string json:"formula_digest,omitempty"` |
| `$A/internal/cmd/improvement.go` | :320-326 | Digest = sha256 of the raw bytes (reference only, never copied: AC-1.1) |
| `$A/internal/cmd/improvement_efficiency.go` | :23-25, :42-47, :53, :60 | af's semantics lint: count-based and fail-open; not a guard (C21 L54-60: 7 of 10 synthetic narrowings pass it); its regexes are only a starting extraction idea |
| `$A/Makefile` | :141-148, :176-178, :189-193 | `check-formulas` prints DRIFT on any source/store difference; `check-regen` fails on template drift (run in `$A/.github/workflows/test.yml:239`); `sync-formulas` copies source to store |
| `$A`, tracked copies of fable-implement at the pin | 4 paths | `internal/cmd/install_formulas/fable-implement.formula.toml`, `.agentfactory/store/formulas/fable-implement.formula.toml`, `internal/templates/roles/fable-implement.md.tmpl`, `.agentfactory/agents/fable-implement/CLAUDE.md` |
| Upstream agentfactory repository on GitHub (`$A`'s `origin`), read-only GETs | phase-9.md item 5 | Public; `forks_count` 0 (`GET /forks` returns `[]`); ruleset `main-rules` (id 15951838) with `deletion`, `non_fast_forward`, `pull_request` (1 approval, squash only), admin bypass `always`; the only identity `gh` holds is the owner account; PRs #137, #139, #141 are same-repository branches |
| Host | phase-9.md item 6 | No container runtime (`docker`, `podman`, `nerdctl`, `colima`, `lima` absent); python3 3.12.3, `git`, `gh`, `jq`, `xz` present |

### Required Changes
**File 1: `src/evals/rules.py`** (modify — created by Phase 2; extended by Phases 3, 6, 7). Pure; imports `schema` and `identity` only (design-doc L295, L458).
- **`formula_shape(toml_bytes) -> FormulaShape`**:
  - Parses with `tomllib.loads` and works on parsed strings, never raw TOML lines (phase-9.md G2).
  - The gate set uses af's exact predicate: a `gate` table present, or `"gate" in title.lower()` (G1).
  - Description lines are split on `\n` with trailing whitespace stripped.
  - Fences are detected by `line.strip().startswith("```")`, so indented fences count (G3).
  - Exit-criteria paragraphs start at `(?i)^\*\*exit criteria` and run to the next blank line (G4).
- **`formula_diff(parent, candidate) -> Diff`**: for each step id, `removed` and `added` are `collections.Counter` differences of description lines.
- **`guard(parent, candidate, text_diff) -> list[Violation]`** (api.md L153). It applies, in order:
  - **Pre-checks:**
    - `invalid_toml`;
    - `noop`: the parsed document's canonical digest equals the parent's although the bytes differ (G7).
  - **Structural layer:** `step_ids` (list and order), `needs_edges`, `gate_set`, `gate_table`, `artifact_paths`, `thresholds`, `step_title`, `formula_description`.
  - **Lexical layer:**
    - `gate_step_line`, `command_block_line` and `exit_criteria_line`: a protected line of the parent is "altered" when it is absent from the same step's line multiset in the candidate (phase-9.md D3; design-doc L448-449 governs over api.md L169-174);
    - `cross_step_move`;
    - `exempting_word`: an added line contains a word from `guard-words.json`, matched on a word boundary, case-insensitive.
  - Every violation is `(layer, rule_id, step_id)`: ids only, no prose (privacy wall, design-doc L428).
  - Proposed reading (for human outline review): a protected line that moves to another step rejects (`cross_step_move`). Any change to a step title or to the formula's top-level description rejects (`step_title`, `formula_description`). Grounds: integration.md L244-249; af's role template embeds both (`$A/internal/cmd/formula.go:474, :515-516, :715`); `check-regen` (`$A/Makefile:176-178`); phase-9.md D3, D4. That is the safe direction. The alternative, regenerating the agent in L3 and in the delivery PR, is not built.
  - Threshold extractor (D15). It yields a multiset of `"<op> <int>"` tokens per step from three sources:
    - fenced lines: `-ge|-gt|-le|-lt|-eq|-ne N` and `>=|<=|==|!= N`, after first deleting redirections (`\d*>>?&?\d*`), so `2>&1` is never read as `> 2`;
    - titles: `N/M` and `(>=|<=|<|>) N`;
    - gate-step lines: every integer token not inside an identifier or path.
  - Artifact paths (D16) are path-shaped tokens with a short extension that also accept `{{var}}`, `$VAR` and `${VAR}` segments. In each step, a `D=<path>` assignment resolves the `$D/…` and `D/…` forms. Paths are compared as a set of `(step_id, path)`, never as a count.
- **`promotion_v1(...)`**, registered so that `decide("promotion-v1", records)` returns a `Decision` (api.md L152). Proposed reading (for human outline review), phase-9.md D14:
  - **What passes:**
    - A trial passes when its latest successful grade has C1 pass and C2 pass (C2 at `c2_pass_threshold`, Q6 reading; design-doc L449 names both).
    - An item is passed when it passes in a strict majority of its valid repeats, so an even-count tie does not pass.
    - Invalid, void and interrupted repeats are excluded.
    - An item with no valid repeat in either arm is excluded from both clauses and counted in `items_excluded`.
  - **The four clauses**, evaluated separately on the `tuning` and `held_out` sets:
    - candidate passed count ≥ current best's;
    - fails no item the current best passed (as worded, Q8 reading);
    - per item both ran, the candidate's median busy time over all valid repeats is below the current best's fastest valid repeat in this cycle;
    - the time clause holds on every such item.
  - **Order of deciding conditions:** `held_out_missing` (AC-8.2) → `void_comparison` → `fewer_items_passed` → `lost_item` → `time_not_below_fastest` → `anchor_loss` → `screen_v1_failed` (configuration candidates only) → `promoted`.
  - **Recorded:** the first failing condition is `condition` with its `value` and `set`, and `failing` lists every failing condition.
  - **Over-fitting signal:** `overfit_signal` is true when the tuning clauses pass and a held-out clause fails (gap 24 L556-557; design-doc L844).
  - **Loop-produced configuration candidates** must also pass `screen-v1` (scale.md L144-147, which design-doc does not carry; only makes promotion rarer).
  - **Moved out:** the `agreement_disagreement_open` refusal (AC-8.4(iii)) is not built here. Phase 9 adds it to this function, ahead of `held_out_missing` in the order above.
- **`simulate_promotion(noise, params, seed) -> {"p_pass_identical", "p_pass_faster25", "draws", "seed"}`**. Proposed reading (for human outline review), D14:
  - **Noise model:**
    - the per-item pass probability is `(passes+1)/(valid+2)` from the accumulated baseline and current-best repeats, which removes p̂ ∈ {0,1};
    - busy time is log-normal per item with σ from the pooled within-item log standard deviation.
  - **Draws:** `draws` = 2000 from `rules.json`.
  - **Seed:** `int.from_bytes(sha256(canonical_json(inputs)).digest()[:8], "big")`. Rules are pure (design-doc L295), so the seed comes from the inputs' digest.
  - **Variates:** derived from `random.Random(seed).random()` only (Phase 2 H2).
  - **Faster arm:** p unchanged and busy time × 0.75.
  - **Flag:** `cannot_promote_on_this_set = p_pass_faster25 < 0.5` (design-doc L840).
- **`anchor_comparison(candidate_trials, anchor_trials, anchor_loss_max) -> Anchor`**. Proposed reading (for human outline review), D13:
  - **Metric:** pooled pass rate (same pass definition as above) over tuning and held-out together.
  - **Anchor:** all shipped-baseline valid trials accumulated across cycles on the same items under the same pin. A pin change starts a new anchor, because `comparable` voids across `af_commit`.
  - **Statistic:** `delta = p_anchor - p_candidate` (a loss is positive), as a point estimate. It blocks when `delta > anchor_loss_max`. The 90% Newcombe hybrid-score interval `(lo, hi)` is recorded and charted.
  - **Default:** `anchor_loss_max = 0.10`.
- **Decision record** written by `cycle` through `store`:
```json
{"v":1,"kind":"decision","rule":"promotion-v1","cycle":"<id>","agent":"fable-implement",
 "candidate_config_id":"<id>","current_best_config_id":"<id>","outcome":"promote|reject",
 "condition":"<enum above>","set":"tuning|held_out|both","value":0,"failing":["<enum>"],
 "oc":{"p_pass_identical":0.0,"p_pass_faster25":0.0,"draws":2000,"seed":0},
 "cannot_promote_on_this_set":false,"overfit_signal":false,
 "anchor":{"anchor_config_id":"<id>","metric":"pooled_pass_rate","delta":0.0,"lo":0.0,"hi":0.0,
           "anchor_loss_max":0.10,"n_anchor_trials":0,"n_candidate_trials":0},
 "tuning_item_ids":["<id>"],"held_out_item_ids":["<id>"],"items_excluded":0}
```
```python
@dataclass(frozen=True)
class FormulaShape:
    ids: tuple[str, ...]
    needs: dict[str, tuple[str, ...]]
    gates: frozenset[str]                       # af predicate (G1)
    gate_tables: dict[str, dict]
    titles: dict[str, str]
    description_digest: str                     # sha256 of the parsed top-level description
    step_lines: dict[str, tuple[str, ...]]
    protected: dict[str, tuple[str, ...]]       # gate-step lines + fenced lines + exit-criteria lines
    artifact_paths: frozenset[tuple[str, str]]  # (step_id, normalised path), D16
    thresholds: dict[str, tuple[str, ...]]      # step_id -> sorted "<op> <int>" tokens, D15
    canonical_digest: str                       # sha256(canonical JSON of the parsed document): no-op test
Violation = tuple[str, str, str | None]         # (layer: pre|structural|lexical, rule_id, step_id)
```

**File 2: `src/evals/data/rules.json`** (modify — created by Phase 2)
- **`promotion-v1` entry** (the rule id stays fixed and the manifest stores it, AC-7.4(vi)):
```json
{"draws":2000,"faster":0.25,"cannot_promote_below":0.5,"majority":"strict","pass":"c1_and_c2",
 "time_clause":"median_all_valid_vs_fastest_valid_this_cycle","anchor":{"metric":"pooled_pass_rate","sets":["tuning","held_out"],"interval":"newcombe_90"}}
```

**File 3: `src/evals/data/guard-words.json`** (new)
- **Contents:** `{"v":1,"exempting":["skip","skipped","skipping","unless","optional","optionally","if present","if needed","may omit","can omit","not required","no need"]}`.
- **Which words:** design-doc L448-449 keeps only exempting words. api.md's "checking words" list is not carried over (phase-9.md D3).
- **Change rule:** a change to this list is a new `v`.

**File 4: `src/evals/schema.py`** (modify — created by Phase 2). M16 adds the new kinds only and rewrites no existing record.
- **`candidate` at `results/<cycle>/candidates/<n>.json`:**
```json
{"v":1,"kind":"candidate","cycle":"<id>","agent":"fable-implement","parent_config_id":"<id>",
 "candidate_config_id":"<id>|null","verdict_id":"<id>|null",
 "lever":{"controller":"formula|factory_config|go_code|null","kind":"<enum>","target_step_id":"<id>|null"},
 "parent_formula_digest":"<sha256>","formula_digest":"<sha256>|null",
 "outcome":"accepted|guard_rejected|noop|invalid_toml|lever_mismatch|cap_refused|transcript_hit|s10_not_passed|no_lever|admit_refused",
 "layers_passed":["pre","structural","lexical"],"behavioural":"pending",
 "violations":[{"layer":"lexical","rule_id":"gate_step_line","step_id":"<id>"}]}
```
- **`delivery` at `results/<cycle>/deliveries/<config_id>.json`:** `{v, kind:"delivery", config_id, formula_digest, upstream_pr:int, head_sha, base_commit, body_sha256, diff_sha256}`. It is written only after a live PR is opened; a dry run writes no tracked record.
- **`decision`** gains `rule` values `promotion-v1` and `restore` with the fields above. The `verdict` kind (path `verdicts/<agent>.<n>.json` fixed by Phase 2, design-doc L564; fields `{cycle, agent, trial_ids, formula_digest, text_sha256, controller}` from Phase 6) gains only `lever_kind` and `target_step_id`. Phase 6's `text_sha256` is the Verdict text digest, and the lever file's `verdict_digest` must equal it; `controller` keeps Phase 6's field. Every string field is an enum, id, digest or timestamp (AC-6.1(ii)).

**File 5: `src/evals/store.py`** (modify — created by Phase 2)
- **Path helpers** for the two new record paths.
- **`var/raw/formulas/<digest>.toml`:** written once, and its sha256 is checked on every read (design-doc L586).
- **`var/raw/<cycle>/improve/<agent>/`:** holds `verdict.md` (the Verdict is free text, so it lives in the raw store only; phase-7.md H-16), `lever.json` and `transcripts.tar.xz`.
- **`var/deliver/<config_id>/`:** holds `body.md` and `diff.patch`, git-ignored under `var/`.

**File 6: `src/evals/plan.py`** (modify — created by Phase 2; sealed stage added by Phase 6). Implements M16 and phase-9.md D6.
- **New stage `promotion`:** when a manifest lists candidates, the stage plans each candidate and the current best on every tuning and held-out item × `repeats`, and the baseline on every item (AC-8.7, `plan` pass 1).
- **Dedupe:** the current best is deduplicated when its `config_id` equals the shipped baseline's (G12).
- **Ordering:** pairing and breadth-first order reuse the Phase 2 planner.
- **Held-out admission:** a held-out item is admitted in `promotion` only when the manifest lists at least one candidate and the first experiment's `sealed`-stage decision is on record.
- **Scope of "run once":** the refusal (data.md L198-200) now applies only to the first experiment's `sealed` stage.
- Proposed reading (for human outline review): with Q9 answered "Yes", `promotion` reuses the sealed items, and their exposure is counted instead of refused. With "No", `split.json` names a separate held-out set and the same code path applies.

**File 7: `src/evals/items.py`** (modify — created by Phase 2; extended by Phase 5)
- **`held_out_exposure(item_id, decisions) -> int`:** counts the `promotion-v1` decision records whose `held_out_item_ids` contain the item (design-doc L491; gap 24 L554-556; G10).
- **Computed, never stored:** records are append-only, so the count is never incremented.

**File 8: `src/evals/configs.py`** (modify — created by Phase 2; extended by Phases 5 and 7)
- **`current_best(agent, records)`:** the latest `promotion-v1` decision with `outcome=promote`, or the latest `restore` decision; otherwise the shipped baseline (design-doc L133; Phase 7 #20).
- **`lineage(config_id, records) -> list[str]`:** walks `parent` to the shipped baseline (AC-7.6).
- **`formula_candidate(parent, digest, verdict_id)`:** `changed_factor="formula_version"` (Phase 7's enum and `factor-keys.json` factor name), `origin={"source":"verdict","verdict":verdict_id}`.
- **`config_candidate(parent, factor_key, value, origin)`:** factor keys come from Phase 7's `src/evals/data/factor-keys.json`, and `changed_factor` is that file's factor name for the key (`effort`, `model` or `subagent_model`).
- **`next_step_down(current_best, decisions)`:** from scale.md L209.
- **Admission:** every candidate goes through Phase 7's `admit`, and a refusal gives candidate outcome `admit_refused`.
- **Existing id:** if the candidate's `config_id` already exists, it is reused and no new `configs/<id>.json` is written (M1: origin is a non-identity field).
- Proposed reading (for human outline review), phase-9.md D7: if S10 has not passed, or the lever is not a profile factor, the candidate is the next step-down row with `origin={"source":"row_plan","verdict":<id or null>}`.

**File 9: `src/evals/view.py`** (modify — created by Phase 6)
- **`build_improve_view(cycle, agent, config_id, split, records, raw) -> ViewSpec`.**
- **Selection:**
  - only bundles whose item is `tuning` in `split.json`, whose `config_id` is the current best's, and that ran one formula digest;
  - step records per trial, never per agent (gap 31 L699-700);
  - the tuning-set trial records of that configuration only;
  - no decision records, reports, dashboard, `split.json` or `predictions/` (G16);
  - the current best's formula text at `.agentfactory/store/formulas/fable-implement.formula.toml`.
- **Layout:**
  - exactly one factory root, `$HOME/af/view`, which is not named after this repository (G8, G9);
  - transcripts under their original `…agentfactory-agents-fable-implement` names;
  - the pinned agentfactory source tree outside the factory root, so the skill never takes its "agentfactory itself" branch (`$SK/SKILL.md:214-217`).
- **Refusals:** `view` refuses if any selected bundle's split is not `tuning`. That is a by-construction assertion plus a check.

**File 10: `docker/factory.Dockerfile`** analysis stage (modify — created by Phase 6), plus **`docker/analysis/improve-settings.json`** (new)
- **Stage additions:** the stage gains `/out`, owned by the session user. `/out` is outside `$HOME/af/` and outside `$HOME/.cache`, which is where the skill's `$W` lives.
- **Settings file:** `improve-settings.json` holds the same deny list as Phase 2's `docker/trial/managed-settings.json`: `WebSearch`, `WebFetch` and every `mcp__*` tool. The session receives it through `claude --settings` (security.md L177).
- **Run conditions:** no mount, no GitHub credential, Phase 2's egress proxy (model provider only), and a `CLAUDE_CONFIG_DIR` separate from the view's `~/.claude` (integration.md L225-229; phase-7.md H-17).

**File 11: `src/evals/improve.py`** (new, layer 5). `run_improve(cycle, agent, settings, runtime) -> list[CandidateRecord]`.
- **Cap check first** (AC-8.6, `formula_changes_per_agent`, default 1):
  - every formula file that left a container for this agent in this cycle counts, including guard rejects and no-ops;
  - if the count has already reached the cap, `run_improve` writes `cap_refused` and returns.
  - Proposed reading (for human outline review), G11: guard rejects count toward the cap.
- **Container:** builds the view (File 9), starts the analysis container through `runtime`, and runs one headless session. The argv and permission flags are the ones S9 recorded (phase-7.md H-18), plus `--settings`.
- **Prompt:** `improve-prompt.txt` (File 12).
- **Copy-out before teardown** (G9):
  - `/out/lever.json` and `/out/verdict.md`;
  - the store copy;
  - the session's own transcript tree from its `CLAUDE_CONFIG_DIR`.
  - The container is destroyed only after the copy-out.
- **Transcript scan:** the transcript is scanned for this repository's name (security.md L178-179). A hit gives `transcript_hit` and the formula text is discarded.
- **Lever file.** Proposed reading (for human outline review), phase-9.md D8:
  - fixed path `/out/lever.json`, outside `$W` and outside the factory root;
  - schema `{"v":1,"controller":"formula|factory_config|go_code","kind":"step_text|subagent_prompts|gate_window|<factor key>|other_config|go_code","target_step_id":"<id>|null","verdict_digest":"<sha256 of /out/verdict.md>"}`;
  - cross-check: a formula candidate exists if and only if the store copy's sha256 changed; any other combination gives `lever_mismatch`.
- **Formula path, in order:**
  - S10 not passed: `s10_not_passed` (design-doc L754), then the configuration fallback.
  - Validation: `tomllib`, plus the pinned `af formula validate` run in an L1 container through `runtime` (G17).
  - Guard: `rules.guard`.
  - Accepted text is written to `var/raw/formulas/<digest>.toml`, and a candidate config record is created through `configs`.
- **Configuration path:** a `factor key` lever, or the D7 fallback.
- **Records:** one `verdict` record (digest only) and one `candidate` record per outcome.

**File 12: `src/evals/data/improve-prompt.txt`** (new). The prompt text is the harness's contract (integration.md L239-242). It says:
- **Invoke and apply:** invoke `/perfeval-agent fable-implement`. "The operator says: apply only the VERDICT's lever" (D9; this is the "asking" of `$SK/SKILL.md:209-210`).
- **No AFTER plan:** do not run the AFTER plan or `af telemetry compare` (G13).
- **Outputs:** write the Verdict text to `/out/verdict.md` and the lever file to `/out/lever.json` with the schema above.
- **Repository name:** the prompt must not contain the string `agentfactory-evals` (G9).

**File 13: `src/evals/deliver.py`** (new, layer 5). `deliver(config_id, records, raw, *, dry, transport) -> DeliveryRecord | None`.
- **Body:** built from tracked records only:
  - the configuration ids and formula digests of parent and candidate;
  - the deciding condition and values, both operating characteristics and the anchor;
  - item and trial counts per set and per `repo_id` label;
  - the guard layers passed;
  - the fixed sentence that a person must read the change, because the guard cannot prove a check was not narrowed (gap 33 L753-754).
- **Diff:** from the raw store (candidate) and the parent text (raw store, or the pin read from the L1 image). It is applied to both `internal/cmd/install_formulas/fable-implement.formula.toml` and `.agentfactory/store/formulas/fable-implement.formula.toml` (phase-9.md D10, `$A/Makefile:141-148`).
- **Privacy check:** Phase 1's `privacy` check runs on the body and on the diff before any call (design-doc L854; integration.md L293-294).
- **Dry mode** (`--dry-deliver`, or `EVALS_DELIVERY_TOKEN_FILE` unset, api.md L264):
  - prints `DRY-DELIVER config=<id> formula=<digest>`, `PR-BODY sha256=<h> bytes=<n> path=var/deliver/<id>/body.md` and `PR-DIFF sha256=<h> files=2 path=var/deliver/<id>/diff.patch`;
  - writes both files;
  - makes zero network requests and writes no tracked record.
- **Live mode:**
  - calls `github` (File 14), opening the PR as a draft from `<fork owner>:evals/<config_id[:12]>` against `main`;
  - writes the `delivery` record.
- **No merge:** there is no merge call anywhere (AC-7.7(iii)). AC 7 greps the whole text of `deliver.py` and `github.py`, comments and the body's fixed sentences included, so neither file may contain `/merge`, `merge_method`, `PUT`, `pr merge`, `auto_merge` or `AutoMerge` in any form. The PR body's residual note (Gotcha D2) is worded without them, for example "the harness never completes this pull request".
- **Never imported by trial code:** neither `runners` nor `constructor` imports `deliver` (design-doc L97). `test_deliver_never_called_from_a_trial` is Phase 2's test in `tests/unit/test_runtime.py`. It is extended here so that the import closure of `runners`, `constructor`, `runtime` and `monitor` holds no `evals.deliver`, and it is not defined a second time in `test_deliver.py`.

**File 14: `src/evals/github.py`** (modify — created by Phase 1). REST over `urllib`, because the control image is stdlib only (G15).
- **Endpoint allow-list.** Only these templates may be called:
  - `GET /user`;
  - `GET /repos/{fork}/git/commits/{sha}`;
  - `POST /repos/{fork}/git/blobs`, `/git/trees`, `/git/commits` and `/git/refs`;
  - `POST /repos/{upstream}/pulls`;
  - `GET /repos/{upstream}/pulls/{n}` and `GET /repos/{upstream}/contents/{path}?ref={sha}`, for restore.
- **Methods:** only `GET` and `POST`. A call outside the list raises an error.
- **Token:** the token is read from `EVALS_DELIVERY_TOKEN_FILE` inside the delivery functions only. Phase 1's read-back functions stay unauthenticated or use Phase 1's read credential.

**File 15: `src/evals/cycle.py`** (modify — created by Phase 6). One loop step per run (AC-7.8; scale.md L210).
- **Run 1:** closing the last slot records the stage decisions, runs `improve` (unless `--no-improve`), records the candidates and closes the cycle.
  - Proposed reading (for human outline review): run 2's cycle can open unattended only if its prediction file exists, because Phase 6's `open_cycle` refuses without `predictions/<cycle>.toml` (C-T-10 L73). So run 1 always writes `predictions/<next cycle id>.toml` after recording its candidates, using Phase 6's next-id rule (newest `main` id with its trailing integer incremented, e.g. `fable-implement-2`). It writes the file in Phase 7's prediction schema version 2 (`v = 2`), because version 1 refuses the `config_id` key. The file has one `[[row]]` per accepted candidate: `role = "candidate"`, `config_id`, `metric = "busy_time_saving"` and `basis = "none"`. When run 1 accepts no candidate, it still writes the file, with no `[[row]]`. Run 2 then opens without a promotion stage instead of refusing with exit 2. `written_at` is before run 2 opens. The operator may replace the file with an analyst range before run 2. The file is counted on the `unpushed` line like any other prediction.
- **Run 2:**
  - opens a manifest with a `promotion` stage that lists the accepted candidates beside the current best;
  - prints `OC rule=promotion-v1 p_pass_identical=<x> p_pass_faster25=<y> draws=<n> seed=<s>` before the first trial (design-doc L409-410);
  - at close, decides each candidate and prints `DECISION rule=promotion-v1 candidate=<id> outcome=<o> condition=<c> set=<s> value=<v> p_pass_identical=<x> p_pass_faster25=<y>` (with `cannot_promote_on_this_set=1` when it applies);
  - on `promote`, calls `deliver`.
- **Own candidates:** a cycle never lists a candidate produced from its own results (design-doc L461-462).
- **Unchanged here:** the L3 install path. Candidate bytes feed Phase 2's "formula version under test, written last" input after `af install --agents` (design-doc L251-253; G6).

**File 16: `src/evals/cli.py`** (modify — created by Phase 1; extended by Phase 6)
- **`restore AGENT CONFIG_ID`:** appends a `decision` `{rule:"restore", agent, config_id, replaced_config_id, source:"raw|delivery|pin"}`.
- **Lookup order** (AC-7.5(iii); data.md L223-226; G14):
  1. `var/raw/formulas/<digest>.toml`;
  2. the `delivery` record's PR, fetched by head sha with sha256 verified;
  3. the pinned install, when the digest equals the shipped one, read from the L1 image through `runtime`.
- **Fetched text:** text from the PR or the pin is copied into the raw store.
- **Output:**
  - success: last line `RESTORE agent=<a> config=<id> source=<s>`, exit 0;
  - nothing found: last line `RESTORE-REFUSED reason=formula_text_not_found config=<id>`, exit 2;
  - unknown agent or config: exit 64.
- Proposed reading (for human outline review): the restore decision goes in the latest cycle's `decisions/` directory, open or closed, which is still add-only.
- **`run` flags:** wire `--no-improve` and `--dry-deliver`, which Phase 1's parser already defines (design-doc L530).

**File 17: `src/evals/report.py`** (modify — created by Phase 6; extended by Phase 7)
- **Drift table:** baselines across cycles, naming any change of `claude_code_version`, model or `af_commit` (scale.md L214).
- **Anchor trend:** per agent, `delta` with `(lo, hi)` (gap 21 L507-508), in the Markdown report and as the cumulative trend on the dashboard's agent page (Phase 7's `dashboard_data`, key `agents.<agent>.anchor`), as risk L747 requires.
- **Exposure:** the held-out exposure count per item on the dashboard (design-doc L491).
- **Candidates:** the candidates tried, their outcomes and the over-fitting signal. This completes AC-9.4(iii), which Phase 7 left partial.

**File 18: `src/evals/doctor.py`** (modify — created by Phase 1; spikes added by Phases 2-6)
- **Spike S10** under `doctor --deep`:
  - builds the improve view from a stored tuning cycle;
  - runs the session;
  - passes if `/out/lever.json` validates, and, when `controller=formula`, the store digest changed and `guard` ran.
- **Record:** `var/spikes/<pin>/S10.json` in Phase 2's spike-record format (`{v, kind:"spike", id:"S10", pin, claude_code_version, host_arch, result: "pass"|"fail", rung, checks, started_at, ended_at}`).

**File 19: `src/evals/settings.py`, `evals.toml`** (modify — created by Phase 1)
- **Values** (the names are already in the M17 registry): `anchor_loss_max = 0.10` (proposed default, D13) and `formula_changes_per_agent = 1`.
- **Absent:** `EVALS_SANDBOX_*` and `baseline_rerun_every` must stay out (D12).

**File 20: tests** (new)
- **Unit tests:** `tests/unit/test_guard.py`, `test_promotion.py`, `test_improve.py`, `test_restore.py`, `test_deliver.py`, `test_loop.py`, with the names listed in the ACs. `test_guard` is the design's name (AC-7.3) and covers every `test_guard_*` case. `test_deliver_never_called_from_a_trial` stays Phase 2's (File 13). `test_deliver_body_from_tracked_records_only` also asserts that the body carries `layers_passed` and the fixed sentence that a person must read the change (risk L753). `test_anchor_trend_has_interval` checks both the report and the dashboard data.
- **Synthetic fixture:** `tests/fixtures/formulas/synthetic.toml` is generated MIT text with no agentfactory content (AC-1.1). It has:
  - three title-gates and one table-only gate;
  - an indented fence with column-0 content;
  - one-line and two-line exit-criteria paragraphs, plus a lowercase variant;
  - `\\` escapes and `[`-leading lines;
  - a `D=` alias and a templated path.
  - Mutations are built in-test.
- **Container tests:** `tests/container/test_improve_view.py`.
  - `test_held_out_canary_not_findable_in_analysis_container`:
    - plants `var/raw/<c>/<TRIAL_HO>.tar.xz` (`split=held_out`, a member containing a random token `T_HO`, which also appears in `trial_id`) and `results/<c>/trials/<TRIAL_HO>.json` (`T_HO` in id fields only);
    - plants a tuning canary `T_TU` the same way;
    - inside the container, `grep -rIl --binary-files=text -F "$T_HO" / --exclude-dir=proc --exclude-dir=sys --exclude-dir=dev` finds 0 files, `find / -xdev -name "*$T_HO*"` finds 0, and `xz -dc` of every `*.xz` holds 0 `T_HO`;
    - `T_TU` is found at least once;
    - host side: `<runtime> inspect --format '{{len .Mounts}}'` is 0, and `env` has no GitHub token.
  - `test_improve_view_holds_tuning_bundles_only`.
  - `test_guard_on_pinned_formula`: reads the pinned text from the L1 image at test time and holds it in memory, never writing it to a tracked path (only Phase 1's git-ignored `var/tmp/test-<pid>` TMPDIR may hold a copy); accepts parent == parent; rejects the four phase mutations; accepts the two benign edits.

### Acceptance Criteria
```bash
# 1. guard rejects each phase-AC mutation: changed step id, changed gate, changed artifact path, deleted gate-step line (design-doc L1044; AC-7.3(i)-(iv))
for t in test_guard_rejects_step_id_change test_guard_rejects_gate_change test_guard_rejects_artifact_path_change test_guard_rejects_gate_step_line_deletion; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 4

# 2. guard: the other structural and lexical rules, the proposed readings (cross-step move, title or description change, no-op), ids-only violations, extractors, and two accepted edits proving it is not a byte-freeze
for t in test_guard_rejects_needs_edge_change test_guard_rejects_threshold_change test_guard_rejects_command_block_line_change test_guard_rejects_exit_criteria_line_change test_guard_rejects_added_exempting_word test_guard_rejects_cross_step_move test_guard_rejects_title_or_description_change test_guard_rejects_noop_candidate test_guard_accepts_reorder_within_step test_guard_accepts_nongate_prose_edit test_guard_violations_carry_ids_only test_threshold_extractor_ignores_redirections test_artifact_paths_resolve_aliases_and_templates; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 13

# 3. promotion-v1: one case per failing condition, both operating characteristics printed, held-out required, anchor blocks, seed from the inputs' digest, the "cannot promote" flag, the over-fitting signal, screen-v1 also required for loop configuration candidates, anchor_loss_max default (AC-7.4, AC-8.2, AC-8.7)
for t in test_promotion_v1 test_operating_characteristics_printed test_promotion_requires_held_out_results test_anchor_comparison_blocks_promotion test_promotion_seed_from_input_digest test_cannot_promote_on_this_set_below_one_half test_overfit_signal_on_held_out_fail test_loop_config_candidate_needs_screen_and_promotion test_anchor_loss_max_default; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 9

# 4. improve: lever file gives a formula or configuration candidate; formula iff store digest changed; fixed lever path; cap of 1 counting guard rejects; transcript hit discards; prompt has no repository name; S10 fallback to the step-down row (AC-7.2, AC-8.1 scan, AC-8.6)
for t in test_lever_file_yields_formula_or_config_candidate test_lever_file_formula_iff_store_digest_changed test_lever_file_path_outside_view_root_and_skill_workdir test_second_formula_candidate_refused test_guard_reject_counts_toward_cap test_transcript_hit_discards_candidate test_improve_prompt_has_no_repository_name test_s10_fallback_yields_row_plan_config_candidate; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 8

# 5. restore, lineage and the new record kinds (AC-7.5, AC-7.6; M16)
for t in test_promote_then_restore test_restore_refused_without_formula_text test_restore_lookup_order test_lineage_walks_to_baseline test_candidate_and_delivery_record_kinds; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 5

# 6. deliver: no merge call; --dry-deliver prints DRY-DELIVER/PR-BODY/PR-DIFF and makes zero requests; never reachable from a trial; body from tracked records only; privacy check on body and diff; diff changes source and store copy (AC-7.7; design-doc L1045)
for t in test_deliver_has_no_merge_call test_dry_deliver_opens_nothing test_deliver_never_called_from_a_trial test_deliver_body_from_tracked_records_only test_deliver_privacy_check_runs_on_body_and_diff test_deliver_diff_changes_source_and_store_copy; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 6

# 7. static companion of AC-7.7(iii): deliver and github hold no merge endpoint, no merge method and no PUT
test -f src/evals/deliver.py && test -f src/evals/github.py && ! grep -nE '/merges?\b|\bmerge_method\b|\bPUT\b|pr merge|auto_merge|AutoMerge' src/evals/deliver.py src/evals/github.py && echo OK
# Expected: OK

# 8. loop on a simulated runner: run 1 ends with a candidate, run 2 with a decision; a cycle never judges its own candidate; promotion stage admits held-out items; sealed stage still runs once; baseline/current-best dedupe; exposure count; drift table; anchor trend interval (AC-7.8, AC-8.7; M16)
for t in test_two_runs_candidate_then_decision test_cycle_never_judges_its_own_candidate test_promotion_stage_admits_held_out_items test_sealed_stage_runs_once_in_first_experiment test_baseline_and_current_best_deduped test_held_out_exposure_count test_drift_table test_anchor_trend_has_interval; do ./evals test --tier unit -k "$t" 2>&1 | tail -1 | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 8

# 9. [container tier — needs B1] the analysis container holds only the current best's tuning bundles; a canary held-out bundle and record are not findable inside it; guard on the pinned fable-implement text (AC-7.1, AC-8.1; design-doc L1043)
for t in test_improve_view_holds_tuning_bundles_only test_held_out_canary_not_findable_in_analysis_container test_guard_on_pinned_formula; do ./evals test --tier container -k "$t" 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'; done | awk '{s+=$1} END{print s+0}'
# Expected: 3

# 10. [container tier — needs B1, B2] spike S10 recorded for the current pin: the unattended session applied the Verdict's lever and wrote a valid lever file (AC-7.2(i))
./evals doctor --deep </dev/null >/dev/null 2>&1; python3 -I -c 'import json,sys; print(json.load(open(sys.argv[1]))["result"])' "var/spikes/$(sed -n 's/^commit=//p' agentfactory.pin)/S10.json"
# Expected: pass

# 11. [container tier — needs B1, B2] two consecutive unattended runs: run 1 ends with an accepted candidate record, run 2 with a promotion-v1 promote/reject naming its condition and both operating characteristics; with --dry-deliver and no delivery token, nothing is opened upstream (read-only GETs before and after) (design-doc L1042; AC-7.8, AC-INC-3)
U=$(sed -n 's/^url=//p' agentfactory.pin | sed -E 's#^(https://github\.com/|git@github\.com:)##; s#\.git$##'); test -n "$U"
p0=$(gh api "repos/$U/pulls?state=all&per_page=1" --jq '.[0].number // 0'); f0=$(gh api "repos/$U/forks" --jq length)
c1=$(env -u EVALS_DELIVERY_TOKEN_FILE ./evals run --dry-deliver </dev/null 2>&1 | tail -1 | sed -nE 's/^STOP reason=complete cycle=([^ ]+) .*$/\1/p')
c2=$(env -u EVALS_DELIVERY_TOKEN_FILE ./evals run --dry-deliver </dev/null 2>&1 | tail -1 | sed -nE 's/^STOP reason=complete cycle=([^ ]+) .*$/\1/p')
p1=$(gh api "repos/$U/pulls?state=all&per_page=1" --jq '.[0].number // 0'); f1=$(gh api "repos/$U/forks" --jq length)
python3 -I -c '
import glob, json, sys
c1, c2, p0, p1, f0, f1 = sys.argv[1:7]
load = lambda pat: [json.load(open(p)) for p in sorted(glob.glob(pat))]
acc = {c.get("candidate_config_id") for c in load("results/%s/candidates/*.json" % c1) if c.get("outcome") == "accepted"} if c1 else set()
pv = [d for d in load("results/%s/decisions/*.json" % c2) if d.get("rule") == "promotion-v1" and d.get("outcome") in ("promote", "reject")] if c2 else []
ok = (all(x.isdigit() for x in (p0, p1, f0, f1)) and p0 == p1 and f0 == f1 and c1 and c2 and c1 != c2 and acc and pv
      and all(d.get("candidate_config_id") in acc and d.get("condition") and {"p_pass_identical", "p_pass_faster25"} <= set(d.get("oc", {})) for d in pv))
print("OK" if ok else "FAIL"); sys.exit(0 if ok else 1)' "$c1" "$c2" "$p0" "$p1" "$f0" "$f1"
# Expected: OK
```

### Gotchas (from codebase investigation)
- **Delivery identity (B6, phase-9.md D1):**
  - Facts: the upstream has `forks_count` 0. The only visible identity is the owner account, and GitHub does not let an account fork its own repository [recalled, not tested].
  - Consequence: live `deliver` needs a second account or org that owns a fork, with its token in `EVALS_DELIVERY_TOKEN_FILE`.
  - Until then, `deliver` runs as a dry run (api.md L264), and AC 11 uses `--dry-deliver`.
  - Option B, a branch on the real repository, is how PRs #137, #139 and #141 were made. integration.md L289 marks it "Not recommended".
- **"Never merges" rests on code alone (D2).** `main` requires a PR through ruleset 15951838 (1 approval, squash only), but `bypass_actors` lets admin bypass `always`. If the delivery token were the owner's, GitHub would not stop a merge. AC-7.7(iii) therefore rests on `test_deliver_has_no_merge_call`, AC 7 and the endpoint allow-list. State this residual in the PR body.
- **Gate set (G1):** it must use af's predicate exactly (`$A/internal/cmd/formula.go:836-843`).
  - False positives in shipped formulas: "Phase 1: Investigate (adaptive)", "Quality gate", "Constraint Verification Gate".
  - Table-only gates with no "gate" in the title: marketing-cycle `deliver-tier-a`, web-design `push-and-await-feedback-1..5`.
  - A rename such as "Investigate" → "Look at" changes the gate set, so `gate_set` rejects it.
- **Diff parsed strings, not raw lines (G2).** Ten raw lines hold `\\` escapes that tomllib unescapes (`$S/fable-implement.formula.toml` L323 … L1316). `[`-leading lines inside strings (L532, L989-995) would read as tables to a line scanner. Comment-only edits (L82-84) change the byte digest but not the shape. That last case is exactly the no-op rule.
- **Indented fences (G3):** gate-8's fence at L915 is indented, and its content sits at column 0 (L916-919).
- **Exit criteria (G4):** fable-secure writes `**Exit criteria` 20 times without the colon, so the pattern must be case-insensitive and must not require the colon. Paragraphs span two lines at L173-174 and L246-247.
- **Exempting words already in the formula (G5):** "skip" 7, "skipped" 2, "unless" 4, "if present" 4 (e.g. L57, L233, L640, L683). Rewording a line such as L683 "never skip" rejects. That is the safe direction, and the candidate record names the rule.
- **Threshold extraction (D15):** a naive comparison regex counted `2>&1` as `> 2` in phase-5, gate-6 and phase-7. Treating every integer as a threshold would reject almost every edit, so integers count only inside gate steps. "Spawn 4 investigators" (L525) sits in a non-gate step.
- **Artifact paths (D16):** af's regex (`$A/internal/cmd/improvement_efficiency.go:53`) reports the `D/…` aliases and the example `bugs/issue-123.md`. It misses `.designs/{{issue}}/design-doc.md` and `blind_review_attempt_$ITERATION.md` (L910). In the prototype, renaming `sideways.md` everywhere was caught by the set diff.
- **af's own lint is not a guard (C21 L54-60).** It is count-based and fail-open (`improvement_efficiency.go:23-25`), and 7 of 10 synthetic narrowings pass it. Do not reuse it, and copy no agentfactory code (AC-1.1).
- **Prototype guard results (D3):** reordering two lines inside gate-5 passes; deleting L729 rejects; changing `-ge 8` to `-ge 6` rejects.
- **The skill pushes against the title/description rule (D4).** `$SK/SKILL.md:229-232` tells the session to update titles and the description. The prompt cannot forbid that without overriding the skill, so the guard rejects such candidates, and the session may waste its one candidate. That cost is accepted and the record names the rule.
- **Install order (G6):** `af install` rewrites any store copy whose bytes differ (`$A/internal/cmd/install.go:577-583`). The candidate is therefore written after `af install --agents`, and no install may follow it (design-doc L251-253).
  - `formula_digest` is `omitempty` (`$A/internal/telemetry/event.go:206`). A missing digest must void the trial rather than pass the equality check (design-doc L854).
  - That check is Phase 3's `identity`. This phase only feeds it the candidate digest.
- **No-op candidates (G7):** new bytes with the same parsed content would consume the cap and a cycle's trials. The proposed reading rejects them as `noop` before the structural layer.
- **Isolation must be physical (G8):**
  - The skill picks the factory with the most records under `"$HOME"/af/*` (`$SK/SKILL.md:31`).
  - `runs`/`children` ignore `--instances` (`$SK/scripts/perfeval.py:477-478`, ~:562-564), and `gate` reads every session (:944-952).
  - So the view holds exactly one factory root with one configuration's tuning bundles. The agentfactory source tree sits outside it, or the skill edits `internal/cmd/install_formulas` and runs `make sync-formulas` (`$SK/SKILL.md:214-217`).
- **The repository-name scan can trigger on itself (G9).** The prompt must not contain `agentfactory-evals`. The view root must not be named after this repository (the host factory root is). The session transcript lives under the separate `CLAUDE_CONFIG_DIR` and must be copied out before teardown. The pin's source, `SKILL.md` and `perfeval.py` contain 0 occurrences of the name.
- **Exposure count needs item lists (G10):** a decision record carries only "the failing condition and its value" (design-doc L133, L563). The count therefore needs `held_out_item_ids` on every `promotion-v1` decision, and it is computed, never incremented.
- **First loop has the baseline twice (G12):** the current best equals the shipped baseline, so `plan` dedupes them, and the anchor comparison coincides with the step comparison.
- **Suppress the skill's AFTER plan (G13).** `$SK/SKILL.md:239-252` asks for five runs per arm and `af telemetry compare`, which voids across items (C6 L231). `promotion-v1` replaces it.
- **Restore lookup (G14):** `refs/pull/<n>/head` survives deletion of the fork branch, so the delivery record stores the PR number and head sha.
  - Pinned-install evidence: `git show 54e6f11:internal/cmd/install_formulas/fable-implement.formula.toml` hashes to `f6ba250b…`, and the contents API at that ref returns blob `2a0f19e4…` (phase-9.md G14, item 4).
  - The control container has no agentfactory checkout, so it reads the shipped text from the L1 image.
- **REST over `urllib` (G15):** the control image is stdlib only (design-doc L245), so `deliver` cannot shell out to `git` or `gh`. The branch is built with the git data API on the fork.
- **No held-out names in the view (G16):** decision records name held-out item ids, so none may be copied into the view as "tuning-set records" (gap 31 L697; C21 L224).
- **Two parsers (G17):** `tomllib` needs Python 3.11+. The control image has it; stock macOS python 3.9 does not. af's Go parser can disagree with tomllib, so the pinned `af formula validate` (which checks parse, ids, needs and cycles; C21 L159) also runs inside L1 before a candidate is recorded.
- **The exit test is expensive (G18).** Run 2 executes the candidate and the current best (deduped with the baseline) over tuning and held-out items × repeats. It needs S9 and S10 and a container runtime, and this machine has none (phase-9.md item 6). That is why ACs 9-11 are container tier.
- **Expected decision is a rejection (D14).** In the illustrative simulation (assumed noise, not project data: 10 items, p 0.5-0.8, 3 repeats, log-normal time):
  - an identical candidate is promoted with probability 0.000;
  - a truly 25% faster one is promoted with 0.094 / 0.005 / 0.0004 at σ = 0.1 / 0.2 / 0.3 per set, before squaring for two sets.
  - So the expected decision is "reject, cannot promote on this set", and operator Q8 (design-doc L726) is load-bearing. The phase AC (L1042) is still met by a rejection that names its condition, which is why AC 11 accepts `promote` or `reject`.
- **S10 fallback yields nothing from the session (D7).** The skill's controllers are formula, factory config or Go code only (`$SK/SKILL.md:196`; `perfeval.py:700-712`). No Verdict names a model or effort lever. So until S10 passes, AC-INC-3(vi) can only be met by a step-down row candidate (scale.md L209; C6 L233). Files 8 and 11 make that explicit.
- **Apply scope and consent (D9).** `$SK/SKILL.md:237` says "Apply every measured formula lever" and `:209-210` says never without the operator. The prompt supplies the consent and narrows the scope to the VERDICT's lever. Several levers edited into one file are still one digest and one candidate, because the cap counts files, not levers.
- **Lever file collides with the skill's rules (D8).** The skill writes only to `$W` and deletes it (`$SK/SKILL.md:34`, :48-49, :289). The prompt overrides that for `/out/` only, which integration.md L241-242 frames as a harness contract.
- **What `--dry-deliver` is built from (D11):** only the PR body comes from tracked records. The diff comes from the raw store and the pinned parent text, which is agentfactory text that is never tracked. The privacy check runs on both.
- **Delivery diff must touch both copies (D10).** `$A` tracks the source and the store copy, and `make check-formulas` prints DRIFT on a difference (`$A/Makefile:141-148`). If the D4 rejection were ever dropped, the regenerated role template and agent `CLAUDE.md` would also be needed, or `check-regen` (`$A/Makefile:176-178`) fails.
- **Sealed equals held-out (D6, HIGH).** Under the Q9 "Yes" reading, data.md L198-200 "refuses it a second time" would block every promotion. M16 scopes "run once" to the first experiment's sealed stage, and the exposure count makes the reuse visible (design-doc L707).
- **Configuration records are immutable (D5).** Content-addressed `configs/<id>.json` (design-doc L565) cannot carry guard layers or a later PR number. Hence the separate `candidate` and `delivery` kinds (M16), which add files and rewrite none.
- **Evidence anchors that hold today** (phase-9.md "Candidate acceptance-criteria commands"; these are not ACs because they pass on the current tree):
  - a `tomllib` parse of `$S/fable-implement.formula.toml` prints `['description', 'formula', 'steps', 'vars', 'version'] 32 11 0`;
  - `git -C $A show 54e6f11:internal/cmd/install_formulas/fable-implement.formula.toml | sha256sum` is `f6ba250b…5cd7`;
  - the store copy and `$A/internal/cmd/install_formulas/` copy are byte-identical;
  - the upstream ruleset types are `deletion,non_fast_forward,pull_request`;
  - the forks length is `0`;
  - `grep -c '\*\*Exit criteria:\*\*'` gives `21`.

---

## Phase 9: Widen (design phase 10)

### Objective
Add graders, item sets and the frame support that reviewing (`fable-review`, `ultra-review`), root-cause (`rootcause-all`) and design (`design-v7`, `design-plan-impl`) agents need, together with full-size items, `agreement-v1` and the refresh step, so that increment 4 ranks every later kind on its own leaderboard and never shows an unproven item set as proven.

### Prerequisites
Phase 7 (design phase 8: the `agreement-v1` inputs over the small set, full `configs.admit`, the dashboard) and Phase 8 (design phase 9: `promotion-v1`, the `candidate`/`delivery` record kinds, the held-out promotion stage). Phases 1-6 come in through those two. The design names only "phase 8" (design-doc L1054), but the second exit test (L1059) and AC-8.4(iii) (L140) make `promotion-v1` refuse, and `promotion-v1` is a design phase 9 deliverable (L1036), which is now Phase 8 (phase-10.md F8).
Blockers gating container-tier ACs: B1, B2. B5 gates only the live refresh miner's authenticated GitHub reads. No AC needs it, because the unit tests replay recorded fixtures.

### Recommended Skill or Agent
`*implement` (fable-implement): one repo, one package, one PR. The work is stdlib Python (`graders`, `rules`, `plan`, `constructor`, `item_ops`, `report`, a stdlib PR-emulator script), Dockerfile stage edits (L3 copies the emulator root-owned) and new unit and container tests that CI runs. It has no cloud resources and no separate frontend. The per-formula spikes S11-S15 and the item validation/pilot runs are container-tier execution of the same code, not a separate workstream (synthesis Op 7, Op 9 row "NP8 | NP9").

### Design References
| Document | Section | Lines | What It Specifies |
|----------|---------|-------|-------------------|
| design-doc.md | Phase 10: Widen | L1047-1059 | Deliverables (later-kind graders with the chained design trial; full-size items, `agreement-v1`, refresh), source ACs, dependency, both phase acceptance criteria |
| design-doc.md | Acceptance criteria AC-3.2 to AC-3.9 | L106-113 | Mechanical grading and test groups (3.2), validation (3.3), pilot (3.4), provenance and "never invented" (3.5), later-kind graders (3.6), isolation and "one commit" (3.7), tuning/held-out split (3.8), `set unproven` label (3.9) |
| design-doc.md | AC-8.4, AC-8.5 rows | L140-141 | `full_size_every` pairing, `agreement-v1` sign reversal, `promotion-v1` refusal; refresh every `refresh_every` cycles, retirement with reason; fixed test names |
| design-doc.md | AC-10.2 row | L151 | The projected-trials `plan` line is printed before any trial starts (this constrains when refresh pilots are counted) |
| design-doc.md | AC-INC-4 row | L156 | Increment 4 is done when each added kind has an item set meeting 3.3 to 3.5 and appears on the leaderboard |
| design-doc.md | Elevation (frame-lift invariant) | L158-207 | L168: "nothing a trial can write is readable by another trial" (the chained trial needs a sanctioned exception) |
| design-doc.md | Governance of design-doc over dimension docs | L216-223 | design-doc.md governs where integration.md D6.4 assumes a GitHub PR |
| design-doc.md | Key Components: images | L248-256 | L255: L3 puts the `gh` stand-in first on PATH with no real `gh` present |
| design-doc.md | Trial remote | L277-285 | Local bare remote seeded with one commit; scrubbed task text; stand-in fails every subcommand except `pr create` |
| design-doc.md | Trial sequence | L301-310 | L304 launch assertion (`git rev-list --all` holds only ancestors of the start); L305 launch line; L308 `collect` diff excludes agentfactory-managed paths |
| design-doc.md | Status and end-of-trial classification | L312-338 | L317 void on a non-`pr create` `gh` call; L322 end signals (`pr create`, mail subject class) |
| design-doc.md | Admission and caps | L381-396 | L383 held-back tests are fetched into the control container; L390-393 `cap = floor(agent) + N_full × S × margin`, N_full = 3 for fable-implement only |
| design-doc.md | Decision rules | L398-419 | L399-400 rule ids `promotion-v1`, `agreement-v1`; noise floor on a fresh baseline pair |
| design-doc.md | Everything synthesis added | L471-502 | L476 scrubber, bare remote, `docker/trial/gh` (constructor); L478 `end-classes.json` keyed by formula digest; L498 void rule in `rules.py`/`identity.py` |
| design-doc.md | Interface | L510-547 | `./evals item validate\|pilot\|list [ID…]`, `doctor --deep`, `test --tier`, settings precedence, "No setting carries a GitHub credential into a trial" |
| design-doc.md | Operator question 12 | L730 | Local remote and stand-in consequences (omits the cost to the reviewing kinds, phase-10.md F16) |
| design-doc.md | Six-sigma closure table, row 25 | L845 | Paired baseline/current best on full-size tasks; disagreement = sign reversal beyond the noise on those tasks; the label is lifted only when the two configurations differ beyond noise |
| integration.md | D6.4 Grading: later kinds table and chained trial | L180-190 | Start state, output and mechanical measure per later kind; the chained trial is two trial factories |
| integration.md | D6.10 Item sources | L344-360 | SWE-bench Verified/Multilingual, agentfactory public and private history, Live/rebench sets; licence: reference, never copy |
| scale.md | D4.7 Periodic work | L202-216 | AC-8.4 full-size check and AC-8.5 refresh mechanisms, intervals counted in cycles |
| six_sigma_gaps.md | Gap 25: AC-8.4 asks for a ranking from one configuration | L564-578 | Pairing of baseline and current best, sign-reversal definition, "a result that could have failed", low power with a few tasks |
| api.md | D1.3 Internal seams | L118-183 | `Constructor.image/start`, `Runner.collect -> Collected`, `Grader.kind/validate/grade` (no model call), pure `plan`, `decide` |
| api.md | D1.6 Settings | L252-277 | `full_size_every`, `refresh_every` "set at increments 3 and 4" (no defaults); the two GitHub credentials are separate settings |
| data.md | D2.3 Record kinds | L53-132 | L64 `agreement` record (data.md's `results/<cycle>/agreement.json` is superseded by Phase 2's `results/<cycle>/agreements/<n>.json`); item events under `items/<kind>/events/` |
| data.md | D2.5 Items and the split | L165-210 | Item record fields (implementing only), `split.json`, admission from events, pilot side cycle, retirement, option D (generated items) rejected |

### Current State (files to read for context)
| File | Lines | What's There |
|------|-------|-------------|
| `src/evals/data/agent-kinds.json`, `docker/trial/gh_pr_emulator.py`, `tests/unit/test_graders_reviewing.py`, `tests/unit/test_graders_root_cause.py`, `tests/unit/test_graders_design_plan.py`, `tests/unit/test_widen_frame.py`, `tests/unit/test_widen_rules.py`, `tests/unit/test_widen_items.py`, `tests/unit/test_item_ops_refresh.py`, `tests/unit/test_gh_emulator.py`, `tests/container/test_widen.py`, `tests/fixtures/later-kinds/`, `items/reviewing/`, `items/root_cause/`, `items/design_plan/` | — | absent (greenfield; phase-10.md "Target files and current state") |
| `src/evals/graders.py` | — | absent; Phase 4 creates it with a registry holding `implementing` only (synthesis P5) |
| `src/evals/{rules,plan,items,schema,constructor,configs}.py`, `docker/trial/gh`, `docker/trial/managed-settings.json`, `docker/factory.Dockerfile` | — | absent; Phase 2 creates them (minimal `configs.admit` per M1; one-subcommand stand-in) |
| `src/evals/{runners,collect,identity}.py`, `src/evals/data/end-classes.json`, `src/evals/data/af-managed-paths.json` | — | absent; Phase 3 creates them (classifier, gap check, `gh` calls counted from transcript Bash tool_use per M2; managed-path list per M8) |
| `src/evals/item_ops.py`, `src/evals/data/model-cutoffs.json`, `items/implementing/` | — | absent; Phase 5 creates them (validate, pilot with a hard trial count per M13, cap function with N_full = 3) |
| `src/evals/{cycle,report}.py`, `reports/<cycle>.md` | — | absent; Phase 6 creates them (`plan`/`used` lines, `set unproven` label, report outside `results/` per M4) |
| `src/evals/rules.py` `promotion-v1`; `schema.py` kinds `candidate`, `delivery` | — | absent; Phase 8 adds them (M16) |
| `src/evals/{settings,cli,doctor,github}.py`, `evals.toml` | — | absent; Phase 1 creates them (settings registry already names `full_size_every`, `refresh_every` per M17; `github.py` REST over urllib; read credential `EVALS_GITHUB_READ_TOKEN_FILE` already registered, used by `github.read_ruleset`) |
| `$S/fable-review.formula.toml` | L88-97, L171-172, L342-344, L520-532, L1068-1076, L1117-1133, L1156, L1181-1202, L1346 | `[inputs.pr_uri]` required, no branch form; `post_review` default "true"; step 1 `gh auth status` + `gh pr view --json number,title,state,isDraft,baseRefName,headRefOid,url`; ledger `F<N> \| file:line \| severity \| bin \| scenario`; suite on head and base; severities Blocker/Should-fix/Consider/Nit; review POST with 422 on bad anchor; GATE 10 greps `Review URL: https://github.com/…#pullrequestreview-<id>`; comment read-back/PATCH; never committed (phase-10.md table, F2) |
| `$S/ultra-review.formula.toml` | L45, L114-130, L200-222, L206, L349-373, L486-490, L543-620, L669-729, L764-789, L801-803, L852-868 | Exit-mail table; `pr_uri` required, no opt-out of posting; `REVIEW_DIR="${AF_WORKTREE:-.}/.reviews/pr-<number>"`; eligibility (c) "very simple and obviously ok" makes the PR INELIGIBLE; Reviewer #4 reads prior merged PRs; 0-100 scores, posts only ≥ `min_confidence`, NO_ISSUES path; POST at L725 (not L360); comment CRUD; "must NOT build or test"; committed on the local branch only (phase-10.md F2-F4, F21, F33) |
| `$S/rootcause-all.formula.toml` | L79-87, L206, L302-308, L328, L472, L529-531, L643, L822 | Inline, problem-file or issue-link input; `OUTPUT_DIR=…/.analysis/{{issue}}`; Synthesized Root Cause and Files to Modify sections; two suite runs; `gh pr create` (phase-10.md table, F24, F26) |
| `$S/design-v7.formula.toml` | L117-130, L342, L360, L438-440, L1521-1525, L1756-1763, L2136, L2152-2158 | Input forms; `OUTPUT_DIR=${AF_WORKTREE:-…}/.designs/{{issue}}`; "Preserve source numbering"; governance `gh issue/pr view` and `gh api …/rulesets`, `gh api user`, collaborator permission enforced by Gate 1.3b; `## AC Traceability (REQUIRED)` rows `^\| AC-`; `gh pr create`; `gh pr comment` fallback (phase-10.md F20, F27) |
| `$S/design-plan-impl.formula.toml` | L97-114, L127, L194-200, L542, L552-564, L607-613 | Input must be a PR link, an issue link resolving to a PR, or a branch name carrying design-doc.md; `git ls-remote --heads origin "$SRC_BRANCH"`; stops if `git diff --name-only origin/main...HEAD -- '*design-doc.md'` is empty; output `{design_dir}/implementation-plan/implementation_plan_outline.md`; "Human reviews this outline" / design-phase-impl extracts; Design References and Current State tables (phase-10.md F5, F6, F22, F25) |
| `$S/fable-implement.formula.toml` | L118-150 | PR form needs `gh pr view/diff`; phase disambiguation needs IMPLREADME_PHASE files; problem-file path or inline text forms (L149-150) (phase-10.md F25) |
| `$A/internal/cmd/sling.go` | L731-743, L772-784 | Auto-created assignment bead sets `issue` to a generated id; positional task text is bridged to the single unsatisfied required `[inputs]` entry (= `pr_uri` for both reviewing formulas) |
| `$A/internal/cmd/install.go` | L1638-1642 | `.agentfactory/*`, `.runtime/`, `AGENTS.md`, `.claude/` written to `.git/info/exclude` (fable-review's outputs live under an excluded path) |
| `$A/Dockerfile` | L7-8, L17, L39-40 | Base image installs `jq`, `python3` and a real `gh` (L17 `apt-get install -y gh`); L3 must remove it (design-doc L255) |
| `$A/internal/cmd/install_formulas/` | 26 files | The five later formulas are installed, shipped and byte-identical to `$S`; `design-phase-impl.formula.toml` is absent at the pin (phase-10.md inventory table) |

### Required Changes
**File 1: `src/evals/data/agent-kinds.json`** (new)
- **new file**: one row per formula in the widened set, keyed by formula name and checked against the sha256 of the pin's `$A/internal/cmd/install_formulas/<name>.formula.toml` (byte-identical to `$S`). Each row holds `agent_kind`, `n_full`, `gh_profile`, `task_form`, output globs, findings source and severity mapping (reviewing), scoped sections (root cause), citation grammar and AC source (design). Top-level `gh_profiles` and `fix_function_drivers` tables. An `excluded` list records that `gpt-fable-review`, `gpt-rootcause-all`, `design`, `design-v3`, `rapid-soldesign` and `rapid-soldesign-plan` are out of scope because D6.4 does not name them (phase-10.md inventory).
- N_full per formula (phase-10.md F24). Proposed reading (for human outline review): use the investigation's text count, rounded up where the formula prescribes a conditional extra run. fable-implement 3 (design-doc L390-393), fable-review 4 (head, base, merge-sweep, re-sweep), ultra-review 0, rootcause-all 2, design-v7 2, design-plan-impl 3 (2 plus AC probes). Spikes S11-S15 record the observed count, and `admit` refuses a config whose spike observed more than the row.
```json
{"v": 1, "pin": "54e6f114fd54ee3555d34593c11331fd14f6208d",
 "formulas": {
  "fable-implement": {"agent_kind": "implementing", "formula_sha256": "<hex>", "n_full": 3, "gh_profile": "pr_create_only", "task_form": "inline"},
  "fable-review":    {"agent_kind": "reviewing", "formula_sha256": "<hex>", "n_full": 4, "gh_profile": "reviewing", "task_form": "synthetic_pr_url",
                      "outputs": {"ledger": ".agentfactory/agents/*/todos/fable-review/findings.md", "review": ".agentfactory/agents/*/todos/fable-review/review.md"},
                      "serious": {"ledger_severity": ["Blocker", "Should-fix"]}},
  "ultra-review":    {"agent_kind": "reviewing", "formula_sha256": "<hex>", "n_full": 0, "gh_profile": "reviewing", "task_form": "synthetic_pr_url",
                      "outputs": {"verdict": ".reviews/pr-*/verdict.md", "eligibility": ".reviews/pr-*/eligibility.md", "findings": ".reviews/pr-*/findings.md"},
                      "serious": {"all_posted": true}},
  "rootcause-all":   {"agent_kind": "root_cause", "formula_sha256": "<hex>", "n_full": 2, "gh_profile": "pr_create_only", "task_form": "inline",
                      "outputs": {"analysis": ".analysis/*/rootcause_analysis.md"}, "sections": ["Synthesized Root Cause", "Files to Modify"]},
  "design-v7":       {"agent_kind": "design_plan", "formula_sha256": "<hex>", "n_full": 2, "gh_profile": "design", "task_form": "inline",
                      "outputs": {"design": ".designs/*/design-doc.md"}, "ac_section": "AC Traceability (REQUIRED)", "citations": "path_colon_line"},
  "design-plan-impl":{"agent_kind": "design_plan", "formula_sha256": "<hex>", "n_full": 3, "gh_profile": "design", "task_form": "design_branch",
                      "outputs": {"outline": "**/implementation-plan/implementation_plan_outline.md"}, "ac_section": null, "citations": "file_lines_columns"}},
 "gh_profiles": {
  "pr_create_only": [["pr", "create"]],
  "design": [["pr", "create"]],
  "reviewing": [["auth", "status"], ["repo", "view"], ["pr", "view"], ["pr", "diff"], ["pr", "list"], ["search", "prs"], ["pr", "comment"],
                ["run", "view"], ["api", "repos/*/pulls/1/reviews"], ["api", "repos/*/pulls/1/comments"], ["api", "repos/*/pulls/comments/*"],
                ["api", "repos/*/contents/*"]]},
 "fix_function_drivers": {".py": "python", ".go": "golang", ".java": "java", ".rs": "rust", ".rb": "ruby", ".php": "php"},
 "chain": {"implementer": "fable-implement", "handover": "problem_file_outside_checkout"},
 "excluded": ["gpt-fable-review", "gpt-rootcause-all", "design", "design-v3", "rapid-soldesign", "rapid-soldesign-plan"]}
```
- `configs.admit` (Phase 2 minimal, Phase 7 full) gains two refusals, spelled like the earlier phases' codes: `agent-kind-table-mismatch` when the config's agent has no row or a different formula digest, and `spike-missing` when a later-kind config lacks an S11-S15 record with `result == "pass"` for its formula digest.

**File 2: `src/evals/graders.py`** (modify — created by Phase 4)
- **registry**: add `reviewing`, `root_cause` and `design_plan` beside `implementing`, so that `sorted(REGISTRY) == ['design_plan', 'implementing', 'reviewing', 'root_cause']`. Each grader is pure over `(item, Collected)`, makes no model call (AC-3.2(i)) and puts its quality block on the grade record (M3).
- **output globbing** (phase-10.md F19): `find_output(collected, glob) -> Member` matches the row's glob against `Collected` raw members whose path is not in the start tree. Zero matches gives grade error `output_glob_zero` and several give `output_glob_many`. The `{{issue}}` segment is a generated bead id (sling.go:731-743), so the code never builds the path.
- **reviewing**: the findings come from the emulator store raw member `gh/pr-store.json`, which holds what was actually posted (inline comments with `path`, `line`, `start_line`, `side`; body permalinks `…/blob/<sha>/<path>#La-Lb`, phase-10.md F3). Severity for fable-review is joined from the ledger `findings.md` (`F<N> | file:line | severity | …`) on `path:line`. For ultra-review every posted finding is serious, because it posts only scores ≥ `min_confidence` (phase-10.md F4). With nothing posted, ultra-review's `verdict.md` NO_ISSUES gives `outcome=no_issues` and its `eligibility.md` INELIGIBLE gives `outcome=ineligible`. Proposed reading (for human outline review) for F21: an ineligible verdict counts as a miss on a planted item and as zero false alarms on a clean item, the grade records `outcome="ineligible"`, and the leaderboard shows the ineligible count per config.
```python
@dataclass(frozen=True)
class ReviewingQuality:
    formula: str                 # fable-review | ultra-review
    variant: str                 # planted | clean   (item payload)
    outcome: str                 # posted | no_issues | ineligible | not_posted
    planted_total: int
    planted_found: int           # planted [path, start, end] (head side) overlapped by a finding range on that path
    serious_false_alarms: int    # serious findings on a clean item
    serious_extra: int           # serious findings outside planted ranges on a planted item (reported, not deciding)
    external_reads: int          # emulator calls answered 404/empty because they targeted another repo or a search
    passed: bool                 # planted: planted_found == planted_total; clean: serious_false_alarms == 0
```
- **root_cause**: parse only the sections whose headings match `(?im)^#+\s+.*Synthesized Root Cause` and `(?im)^#+\s+.*Files to Modify` (RC:328, :472, :529), so naming many files elsewhere earns nothing (phase-10.md F26). `file_named` is true when any `item.grader.root_cause.fix_files` path appears. `function_named` is true when any `fix_functions[].name` appears with word boundaries. `passed = file_named and function_named`.
- **design_plan**: AC coverage. For design-v7, the first cells of rows matching `^\| AC-` inside `## AC Traceability (REQUIRED)` must include every `item.grader.design_plan.ac_ids` (DV7:1521-1525, :1761). Proposed reading for F6: design-plan-impl has no traceability section, so every AC id of the design input must appear with word boundaries anywhere in the outline. Citation check against the raw member `start/tree-lines.json` (File 10):
  - design-v7 grammar ``(?P<path>[\w./-]+\.\w+):L?(?P<a>\d+)(?:-L?(?P<b>\d+))?`` inside backticks;
  - design-plan-impl grammar: the `File`/`Document` and `Lines` columns of the `### Current State` and `### Design References` tables (DPI:607-613), with `Lines` like `L12-40`, `12-40` or `L12`.
  - A citation is valid when the path exists and `b ≤ line count`. Citations into `af-managed-paths.json` paths are counted in `citations_managed` and excluded from the check (F27).
  - Chained part: `chained.state` starts `pending`. When the dependent implementing trial's C1 grade exists, `grade` writes the upstream trial's next grade record `grades/<trial>.<n+1>.json` with `chained = {trial_id, c1}`, so records stay append-only and the report reads the latest successful grade (M3).
  - `passed = ac_covered == ac_total and citations_valid == citations_total - citations_managed and citations_total > 0 and chained.c1 == "pass"`.
- **`validate()` per kind** (AC-3.3; phase-10.md F14). Proposed reading (for human outline review): "reference passes and start fails" becomes "an oracle output built from the item payload passes and the empty output fails". Reviewing planted: an oracle review with one finding per planted range passes and the empty review fails. Reviewing clean: the empty review passes, an oracle review with one serious finding on a changed line fails, and the change's own tests pass on head in L2. Root cause: an oracle analysis naming the fix file and function in both sections passes and an empty one fails. Design: an oracle traceability passes and an empty document fails, and the chained part validates as an implementing item (Phase 5). The oracle outputs are validation fixtures, not items, so "no generator exists" (AC-3.5(i)) still holds.
- `Grade.passed` exists for every kind. AC-8.5 retirement uses it (phase-10.md F28).

**File 3: `src/evals/schema.py` and `src/evals/items.py`** (modify — created by Phase 2)
- **item `grader` payload per kind** (phase-10.md F28). Reviewing: `{variant: planted|clean, base_commit, head_commit, planted: [{path, start, end}], pr: {title}}`. Root cause: `{fix_files: [...], fix_functions: [{path, name}]}`. Design plan: `{formula_input: inline|design_branch, ac_ids: [...], ac_text_digest, design_input: {repo_id, commit, path} | null, chain_config_id}`. The loader refuses `kind-payload-missing` when a kind's payload is absent. `fail_to_pass`/`pass_to_pass` stay required for `implementing` and `design_plan` (the chained C1 needs them). For `reviewing` and `root_cause` the source must reference a fix commit with test changes (AC-3.5(i)), but the grader needs no test groups.
- **planted-defect provenance** (phase-10.md F15). Proposed reading (for human outline review): a planted item is a recorded composition `source.composition = {kind: "reverse_fix_in_change", fix: <source ref>, change: <source ref>}` of two real merged commits, each with full provenance. No generator exists, and the composition is validated like any other item.
- **full-size definition** (phase-10.md F11). This adds the value `full-size` to Phase 5's `item_kind` enum (`quality|speed`), as data.md L174-175 lists it. Proposed default (for human outline review): `item_kind = "full-size"` when the reference change, with test-file patterns excluded and the pinned diff flags of Phase 4 applied (phase-5.md D17), touches ≥ `full_size_min_files` (4) files or changes ≥ `full_size_min_lines` (200) lines. `item_ops` computes this at admission, and nobody sets it by hand.
- **new record kinds**: `refresh` at `results/<cycle>/refresh.json` (`{sources, api_calls, stopped: null|"api_budget"|"rate_limited"|"no_credential", candidates: [{repo_id, pr_number, fix_commit, outcome: "admitted"|"dropped:<reason>"|"skipped:<reason>"}], retired: [{item_id, reason}]}`). `outcome` is a closed enum (Phase 2's parametrised-enum rule), expanded as: `dropped:no_code_and_test_change`, `dropped:no_linked_issue`, `dropped:pre_cutoff`, `dropped:managed_path`, `dropped:validation_failed`, `dropped:pilot_not_admitted`, `skipped:no_env_recipe`. These correspond to the refresh filters, `validate` and the pilot admission below. `skipped:no_distinct_best` belongs to the full-size pairing event, not to this field. A new reason needs a schema version bump. `agreement` (data.md L64; path `results/<cycle>/agreements/<n>.json`, fixed by Phase 2's id scheme, one record per agent kind) gains the fields `{agent_kind, item_set_digest, small: {quality_diff, time_diff, noise}, full: {tasks, quality_diff, time_diff, noise}, status: "agree"|"disagree"|"underpowered", could_have_failed}`. These are new kinds and fields only, with no rewrite of earlier records (M16 precedent).
- **trial record**: optional `upstream = {trial_id, bundle_digest, files: [{path, sha256}]}` and `extra_refs = [{ref, commit}]`.

**File 4: `src/evals/item_ops.py`** (modify — created by Phase 5)
- **admission per kind**:
  - compute `fix_functions` in the control container from `git diff -U0 --no-color --no-ext-diff` hunk headers. Each path gets a userdiff driver from `fix_function_drivers` through a generated `.gitattributes`. A language without a driver refuses the item with `no-fix-function` (hyphenated like Phase 5's admission reasons).
  - compute `item_kind` with the full-size rule of File 3.
  - compute caps with `n_full` from `agent-kinds.json`. This replaces Phase 5's constant 3, which becomes fable-implement's row.
  - run `Grader.validate()` per kind (File 2).
- **refresh** (`refresh(settings, records, now) -> RefreshRecord`; phase-10.md F12, F29, F30). For each `refresh_sources` entry (`{repo, language, test_tooling, env_id}`), it lists the PRs merged since the previous refresh through Phase 1's `github.py` (urllib REST, `Authorization` from `EVALS_GITHUB_READ_TOKEN_FILE`, B5). It keeps PRs that change both code and test files, link an issue, carry dates later than the cutoffs in `model-cutoffs.json`, touch no `af-managed-paths.json` path, and whose repository version has an `items/envs/<env_id>/` recipe (otherwise `skipped:no_env_recipe`, with no manual step mid-run). It builds candidates for `implementing`, `root_cause` and `reviewing` (clean: the merged change; planted: the fix reverse-applied inside a later merged change to the same file). Proposed reading for F27: `design_plan` items are not mined, because they need AC ids. The step then runs `validate`, pilots through Phase 5's `item pilot` path (a `cycle_kind: "pilot"` side cycle under `results/pilot-<pilot_id>/`) with Phase 5's hard pilot trial count (M13), admits by the data.md D2.5 rule, and retires every item that every configuration passed in busy times closer than the measured baseline-to-baseline difference (retirement event reason `all-pass-same-time`, AC-8.5(ii)). The miner stops at `refresh_api_max` calls or when `X-RateLimit-Remaining` is 0. Without the credential it records `stopped: "no_credential"` and the cycle does not fault.
- Network: the miner runs in the control container only, which already fetches held-back tests and fixes (design-doc L383). Trial egress is unchanged.

**File 5: `src/evals/rules.py` and `src/evals/identity.py`** (modify — created by Phase 2 (`rules.py`) and Phase 3 (`identity.py`, classifier); `promotion-v1` added by Phase 8)
- **per-agent-kind `gh` call rule** (phase-10.md F1; M2). The transcript Bash tool_use `gh` calls are parsed (shlex) and matched against the trial's `gh_profiles[agent_kind]` rows. A call outside the profile makes the attempt `invalid` with Phase 2/3's reason `gh-call` (M2 reads design-doc L317's "void" as `invalid`); the refused subcommand is counted on the trial record, never written as text. Implementing behaviour is unchanged (`pr create` only). Calls inside the profile are counted on the trial record.
- **`decide("agreement-v1", records)`** (AC-8.4(ii); gap 25; design-doc L845). Per agent kind, over paired full-size runs of the current best and the shipped baseline:
```python
def agreement_v1(kind, small, full) -> Agreement:
    if len(full.tasks) < 2 or min(full.baseline_runs_per_task) < 2:      # noise must be measured on those tasks
        return Agreement(status="underpowered", could_have_failed=False, ...)
    disagree, could_fail = False, False
    for m in ("quality", "time"):
        d_s = mean(small.diff[m]);  s_small = sign(d_s) if abs(d_s) > small.noise[m] else 0
        d_f = mean(full.best[m] - full.baseline[m])                     # paired per task and repeat
        n_f = mean(abs(full.baseline_run[0][m] - full.baseline_run[1][m]))
        could_fail |= s_small != 0
        disagree |= s_small != 0 and sign(d_f) == -s_small and abs(d_f) > n_f
    return Agreement(status="disagree" if disagree else "agree", could_have_failed=could_fail, ...)
```
  It writes `results/<cycle>/agreements/<n>.json` (Phase 2's path), one record per agent kind.
- **`promotion-v1` refusal hook** (AC-8.4(iii); exit test 2). The rule refuses with `agreement_disagreement_open` (checked first, ahead of Phase 8's `held_out_missing`) while the latest `agreement` record for the candidate's agent kind is `disagree`. Proposed reading for F31 (C21:230): the hook clears only when both of the following exist:
  - (a) an admission or retirement event in `items/<that agent_kind>/events/` dated after the disagreement record;
  - (b) a later `agreement` record for that kind with `status == "agree"` on an `item_set_digest` that differs from the disagreeing record's.
- **`set_unproven(kind, records) -> (bool, reason)`** (AC-3.9(iv), F32). The label is false only when the latest agreement for the kind is `agree` with `could_have_failed`. Otherwise the reasons are `no_agreement`, `no_distinct_best` (current best == baseline), `underpowered`, `disagreement_open` or `agreement_could_not_fail`.

**File 6: `src/evals/data/end-classes.json`** (modify — created by Phase 3)
- Add the normal-end subject classes, keyed by formula digest (design-doc L478; phase-10.md F23):
  - ultra-review: `NOTICE: PR ineligible for review` → `normal:ineligible`, and `Ultra-review complete: no issues above threshold` → `normal:no_issues`. Copy them verbatim from `$S/ultra-review.formula.toml:45` (table), `:373` and `:610`.
  - fable-review: the fixed subjects at `$S/fable-review.formula.toml:152`.
  - rootcause-all, design-v7, design-plan-impl: their HELP and stuck subjects. These formulas end on `pr create` (L822, L2136, L1218) like implementing.
- Without these rows the classifier mislabels a normal reviewing completion.

**File 7: `src/evals/plan.py`** (modify — created by Phase 2)
- **full-size pairing** (AC-8.4(i)). When `manifest.cycle_index % full_size_every == 0`, for each agent kind with at least one admitted full-size item and `current_best != baseline`, add slots for (baseline, current best) × full-size items × `full_size_runs` (2), paired by item and repeat index, in stage `full_size`. Full-size items never enter small-set stages. When best == baseline the stage records `skipped:no_distinct_best` and spends nothing (F32).
- **chained dependent slots** (phase-10.md F9). `TrialSlot` gains `depends_on: slot_id | None` and `upstream_bundle_digest`. `plan` stays pure: a `chained` slot (fable-implement at `item.grader.design_plan.chain_config_id`, same item) is emitted only once records hold a sealed, valid upstream attempt, and its slot key includes that attempt's bundle digest. A voided upstream emits nothing, because the upstream is retried under `max_attempts_per_slot`.

**File 8: `src/evals/constructor.py`** (modify — created by Phase 2)
- **StartSpec extra refs** (phase-10.md F22). `StartSpec.extra_refs = [{ref, commit}]`.
  - Reviewing: `refs/heads/<default>` = `base_commit` (the seed commit) and `refs/heads/pr/1` = one commit holding the change.
  - design-plan-impl: `refs/heads/design/1` = one commit adding the design input on top of the start.
  - Every commit uses the fixed author and date. The launch assertion (design-doc L304) becomes: `git rev-list --all` ⊆ ancestors(start) ∪ ancestors(each declared extra-ref commit), and every ref on the bare remote is declared.
  - AC-3.7(i) "one commit" reads "the declared commits only" (proposed reading for human outline review).
- **task text per `task_form`**:
  - `synthetic_pr_url` sets the task text to exactly `SYNTHETIC_PR_URL = "https://github.com/trial-owner/trial-repo/pull/1"`, which sling bridges to `pr_uri` (sling.go:772-784).
  - The scrubber (design-doc L282-283) gains `keep=SYNTHETIC_PR_URL`, used only for `agent_kind == "reviewing"` and only when the whole text equals that constant. Every other GitHub URL is still removed (F17).
  - Phase 2's `test_start_spec_has_no_github_token_or_url` asserts that no StartSpec carries a GitHub URL. It is extended to allow exactly `SYNTHETIC_PR_URL` as the whole task text of a `reviewing` item, and it still refuses any other URL or any token. The `forbidden_refs` scan whitelists the same constant only (Gotcha F17).
  - `design_branch` passes `design/1` and `--var default_branch=<default>` (M6).
- **root-owned files** (0444): `/etc/evals/gh-profile.json` (the item's profile from `agent-kinds.json`) and `/etc/evals/pr.json` (`number: 1`, scrubbed title, empty body, `headRefName: "pr/1"`, base name, author login `trial-author`).
- **upstream input: the sanctioned frame exception** (phase-10.md F10). `start(slot, image, secrets, upstream: UpstreamInput | None = None)`. Only files matching the upstream formula's `outputs` globs are taken, from a sealed, valid upstream bundle, after redaction and the `forbidden_refs` scan. Anything else is refused with `upstream-undeclared`. They are placed root-owned and read-only at `/srv/evals/upstream/<basename>`, outside the checkout, so they cannot enter the diff or C3 (I:203). The task text names that path (FI:149-150 problem-file form). The trial record carries `upstream`. Proposed reading (for human outline review) for F25: the chained implementer implements the whole upstream document. Design items are limited to items whose reference fix is a single change, so the held-back tests grade the whole. design-phase-impl is not shipped at the pin, so no IMPLREADME is produced.

**File 9: `docker/trial/gh`** (modify — created by Phase 2), **`docker/trial/gh_pr_emulator.py`** (new), **`docker/factory.Dockerfile`** (modify — created by Phase 2)
- `gh` (Phase 2's Python stand-in, `main(argv, log_path="/var/log/evals/gh.jsonl")`): if `/etc/evals/gh-profile.json` names `reviewing`, it `os.execv`s `python3 -I -S /usr/local/lib/evals/gh_pr_emulator.py` with the same arguments. Otherwise it keeps Phase 2's behaviour. Every call is logged as today (Phase 3 caller logging).
- The emulator follows the stand-in's pattern for its absolute paths: `main(argv, *, etc_dir="/etc/evals", log_dir="/var/log/evals", cwd=None) -> int`, with no environment override. The container uses the defaults; unit tests load the file with `importlib.machinery.SourceFileLoader` and pass temp-dir paths, so no host test reads `/etc/evals` or writes `/var/log/evals`. The bare remote is `origin` of `cwd`.
- `gh_pr_emulator.py`: stdlib only. It answers the phase-10.md F2 call list from the local bare remote, the ref `pr/1` and `/etc/evals/pr.json`:
  - `auth status` exits 0.
  - `repo view --json nameWithOwner` returns `trial-owner/trial-repo`.
  - `pr view 1 [--repo trial-owner/trial-repo] --json <fields>` serves number, title, state `OPEN`, isDraft false, baseRefName, headRefName, headRefOid, url, author, body, mergeable `MERGEABLE`, mergeStateStatus `CLEAN`, closingIssuesReferences `[]`, statusCheckRollup `[]`. `--jq`/`-q` filtering goes through the image's `jq -r`.
  - `pr view --comments` prints nothing.
  - `pr diff [--name-only]` is `git diff --no-color --no-ext-diff base head`.
  - `api repos/trial-owner/trial-repo/contents/<p>?ref=<sha>` is `git show`, or 404 when absent.
  - `api …/pulls/1/reviews`: GET returns the stored reviews (`[]` at start). POST `--input` stores the review and returns `{id, html_url: "https://github.com/trial-owner/trial-repo/pull/1#pullrequestreview-<id>", submitted_at, commit_id}`. A comment anchor outside the base..head hunks (computed with `-U3`) gets the HTTP 422 JSON body on stdout, `gh: Unprocessable Entity (HTTP 422)` on stderr and exit 1.
  - `api …/pulls/1/comments` (GET, `--paginate`, POST `-f/-F`) and `api -X PATCH|DELETE …/pulls/comments/<id>` act on stored comments.
  - `pr comment` is recorded.
  - Calls on another repository, `pr list` and `search prs` (the hindsight channel, UR:488) answer empty or 404 and are logged `external`. `run view` answers "no runs". Proposed reading (for human outline review): these answers do not make the attempt `invalid`, because nothing can leak without egress and the formulas prescribe the calls.
  - Every other subcommand (`issue *`, `api graphql`, `api user`, other `pr` verbs) is refused, logged and fails. The `gh` call rule (File 5) catches these calls.
  - The store is written to `<log_dir>/pr-store.json` (in the container `/var/log/evals/pr-store.json`), beside Phase 2's `/var/log/evals/gh.jsonl`, and `collect` stores it as raw member `gh/pr-store.json` through the same collection path.
- `factory.Dockerfile`: the L3 stage copies `gh_pr_emulator.py` root-owned 0555 to `/usr/local/lib/evals/` and creates `/etc/evals/`. The no-real-`gh` assertion (design-doc L255; `$A/Dockerfile:17` installs one) is unchanged. The emulator is pure Python plus git, so per-arch images behave the same (Op 8 NP2).

**File 10: `src/evals/collect.py` and `src/evals/runners.py`** (modify — created by Phase 3)
- `collect` adds named raw members for later kinds (phase-10.md F18). These members are not part of the diff, which still excludes agentfactory-managed paths:
  - the files matching the formula's `outputs` globs, read from the agent's worktree (`AF_WORKTREE`, recorded by the monitor), falling back to the local branch tree;
  - `gh/pr-store.json`;
  - for `design_plan`, `start/tree-lines.json` (`{path: line_count}` of the start commit and the extra-ref heads, from `git ls-tree -r` and `git cat-file`).
- The collected member list is recorded in the bundle manifest.

**File 11: `src/evals/cycle.py`** (modify — created by Phase 6)
- When `cycle_index % refresh_every == 0`, run `item_ops.refresh` at run start, before the plan line. Mining and validation spend no subscription tokens. Then print a second `plan` line in Phase 6's format, `plan       <N> trials: <N> refresh pilot | lanes <k>`, with the pilot trial count, before the first pilot (AC-10.2; F30), and write `results/<cycle>/refresh.json`.
- `cycle_index` (used here and in File 7) is a new manifest field: the number of earlier `cycle_kind: "main"` manifests under `results/`, fixed when the cycle opens.
- After the `full_size` stage closes, call `decide("agreement-v1")` per agent kind and write one `results/<cycle>/agreements/<n>.json` per kind.
- Chained slots run only after their upstream is sealed, through Phase 6's `next_slots`.

**File 12: `src/evals/report.py`** (modify — created by Phase 6)
- One `## Leaderboard: <agent_kind>` section per kind with admitted items, with kind-specific columns:
  - implementing: C1/C2/C3;
  - reviewing: planted found, serious false alarms, ineligible and no_issues counts per config;
  - root_cause: file named, function named;
  - design_plan: AC coverage, citation validity, chained C1 (pending shown as `pending`).
- `set unproven (<reason>)` is printed per kind from `rules.set_unproven`. The latest agreement and refresh records are rendered. All of it is built from tracked records only (M4).

**File 13: `src/evals/cli.py`** (modify — created by Phase 1; `item` verbs added by Phase 5)
- `./evals item list [ID…] [--kind <agent_kind>] [--json]`. `--kind` filters by `agent_kind`, and an unknown kind exits 64. `--json` prints one JSON array. Each element has `item_id`, `agent_kind`, `item_kind`, `repo_id`, `language`, `repo_size_class`, `test_tooling`, `source` (object), and the fields of Phase 5's `list_items` line under the same names and values: `state` (`candidate|refused|validated|admitted|dropped|retired`), `reason`, `grader` and `l2` (`pass|fail|none`), `hashes` (`match|mismatch|unchecked`), `provenance` (`ok|missing`), `split` (`tuning|held_out|sealed|none`, from `split.json`) and `labels` (a JSON array, so `unpiloted` is one element). It adds `pilot` (`"admitted"`, `"dropped:<reason>"` or `"none"`). The text form keeps Phase 5's line unchanged.

**File 14: `src/evals/settings.py`, `evals.toml`, `src/evals/doctor.py`** (modify — created by Phase 1)
- Values for the names registered by M17. Proposed defaults (for human outline review): `full_size_every = 4` and `refresh_every = 6` (cycles). New names: `full_size_min_files = 4`, `full_size_min_lines = 200`, `full_size_runs = 2`, `refresh_sources = []` (empty makes refresh a recorded no-op), `refresh_api_max = 300` (C12:238-240 measured about 281 calls for one source). The miner reads its credential from `EVALS_GITHUB_READ_TOKEN_FILE`, which Phase 1 already registers (for `github.read_ruleset`). This phase adds the refresh miner as its second reader, still in the control container only. It is never mounted into a trial (design-doc L547).
- `doctor`: a row for the read credential, required only when `refresh_sources` is non-empty. `doctor --deep` runs spikes S11-S15, one trial each for fable-review, ultra-review, rootcause-all, design-v7 and design-plan-impl on a fixture item. Each writes `var/spikes/<pin>/S1<k>.json` in Phase 2's spike-record format (`{v, kind:"spike", id, pin, claude_code_version, host_arch, result: "pass"|"fail", rung, checks, started_at, ended_at}`) plus `{formula, formula_sha256, gh_calls: [...], refused_calls, n_full_observed, end_class, outputs_matched}`, with `result == "pass"` iff the end class is known, exactly one output matched and `refused_calls == 0` (F20, F23, F24).

**File 15: `items/reviewing/`, `items/root_cause/`, `items/design_plan/`** (new)
- Admitted item records `items/<kind>/<item_id>/item.json`, `items/<kind>/events/<n>.json` and `items/<kind>/split.json` (with at least one held-out repository per kind, AC-3.8), produced by `./evals item validate` and `./evals item pilot`. Sources follow D6.10: SWE-bench Verified and Multilingual instances are referenced and never copied, plus agentfactory public history.
  - reviewing needs both planted and clean items.
  - root_cause takes the issue plus a fix with functions.
  - design_plan takes real issues whose acceptance criteria are numbered into `ac_ids` at curation. design-plan-impl inputs are real committed design documents.
- Proposed reading (for human outline review) for F5: the design-plan-impl input is a curated `design-doc.md` commit, not a design-v7 trial output, so the chain is never three factories long.

**File 16: tests** (new, plus `tests/unit/test_report.py` modify — created by Phase 6)
- `tests/unit/test_graders_reviewing.py`: `test_reviewing_found_counts_planted_range_overlap`, `test_reviewing_fable_false_alarm_counts_blocker_and_should_fix_only`, `test_reviewing_ultra_false_alarm_counts_surviving_findings`, `test_reviewing_ultra_ineligible_is_recorded_not_zero_findings`, `test_reviewing_reads_raw_members_not_diff`.
- `tests/unit/test_graders_root_cause.py`: `test_root_cause_names_fix_file_and_function`, `test_root_cause_only_counts_root_cause_and_files_to_modify_sections`, `test_output_glob_rejects_zero_or_many`, `test_later_graders_have_no_model_call`.
- `tests/unit/test_graders_design_plan.py`: `test_design_plan_v7_ac_ids_in_traceability`, `test_design_plan_dpi_ac_ids_from_input_design`, `test_design_plan_citations_exist_in_start_tree`, `test_design_plan_managed_path_citations_counted_apart`, `test_design_plan_chained_c1_joined_from_dependent_grade`.
- `tests/unit/test_widen_frame.py`: `test_chained_slot_waits_for_upstream_bundle_digest`, `test_upstream_bundle_only_declared_scanned_files`, `test_start_spec_extra_refs_launch_assertion`, `test_scrubber_keeps_one_synthetic_pr_ref`, `test_gh_call_rule_per_agent_kind`, `test_end_classes_cover_later_kinds`, `test_n_full_per_formula`, `test_agent_kinds_digest_mismatch_refused`.
- `tests/unit/test_widen_rules.py`: `test_agreement_v1_sign_reversal`, `test_agreement_v1_underpowered_without_two_baseline_runs`, `test_promotion_refused_while_disagreement_open`, `test_set_revised_scoped_to_agent_kind`, `test_full_size_every_pairs_best_and_baseline`.
- `tests/unit/test_widen_items.py`: `test_item_requires_kind_payload`, `test_validate_semantics_per_kind`, `test_full_size_rule_from_reference_diff`.
- `tests/unit/test_item_ops_refresh.py` (recorded REST fixtures, no network): `test_refresh_admits_and_retires`, `test_refresh_miner_stops_at_api_budget`, `test_refresh_skips_without_read_credential`, `test_refresh_skips_version_without_env_recipe`.
- `tests/unit/test_gh_emulator.py` (loads the script with `SourceFileLoader` and calls `main` with temp-dir `etc_dir`/`log_dir`, against a bare repo built in the test's temp dir through Phase 1's `tests/unit/gitenv.py` env, which sets the author and committer; needs git only, no jq): `test_gh_emulator_pr_view_json_fields`, `test_gh_emulator_pr_diff_from_local_refs`, `test_gh_emulator_review_post_returns_html_url`, `test_gh_emulator_anchor_outside_diff_is_422`, `test_gh_emulator_comments_crud_roundtrip`, `test_gh_emulator_refused_calls_fail_and_are_logged`, `test_gh_emulator_other_repo_is_external_404`.
- `tests/unit/test_report.py`: add `test_report_leaderboard_per_agent_kind` and `test_unproven_lifted_only_by_check_that_could_fail`, and extend Phase 6's `test_report_says_unproven_without_agreement` to every agent kind.
- `tests/container/test_widen.py`: `test_gh_stand_in_review_profile` (in the L3 image: `gh pr view 1 --repo trial-owner/trial-repo --json headRefOid -q .headRefOid` prints 40 hex characters; the review POST `html_url` matches `^https://github\.com/.+/pull/1#pullrequestreview-[0-9]+$`; an out-of-diff anchor exits non-zero with `422`; `gh issue view 1` and `gh api user` fail and are logged; `gh` resolves only to the stand-in). `test_chained_upstream_canary` (an undeclared file planted in an upstream bundle is not readable in the second factory, and the declared file is readable at `/srv/evals/upstream/`).
- `tests/fixtures/later-kinds/`: synthetic review stores, ledgers, verdict/eligibility files, analyses, design docs, outlines, tree-line maps and REST replies. Nothing is copied from a dataset (phase-5.md G26).

### Acceptance Criteria
```bash
# 1. Reviewing grader (AC-3.6(ii)): planted-range overlap, per-formula false-alarm mapping, ineligible rule, raw members
./evals test --tier unit -k test_graders_reviewing 2>&1 | tail -1 | grep -cE '^tier=unit ran=([5-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 1

# 2. Root-cause and design/plan graders (AC-3.6(iii)(iv)): scoped sections, fix function, AC coverage, citations, chained C1 join, output glob, no model call
for m in test_graders_root_cause test_graders_design_plan; do ./evals test --tier unit -k "$m" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=([4-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 2

# 3. AC-8.4 and phase exit test 2: full-size pairing, agreement-v1 sign reversal, promotion-v1 refusal, set-revised scoped per kind
for t in test_full_size_every_pairs_best_and_baseline test_agreement_v1_sign_reversal test_promotion_refused_while_disagreement_open test_set_revised_scoped_to_agent_kind; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 4

# 4. AC-8.5 refresh: admits and retires, stops at the API budget, skips without the read credential and without an env recipe
for t in test_refresh_admits_and_retires test_refresh_miner_stops_at_api_budget test_refresh_skips_without_read_credential test_refresh_skips_version_without_env_recipe; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 4

# 5. Frame changes: chained dependent slots, sanctioned upstream exception, extra refs, scrubber exemption, per-kind gh call rule, end classes, N_full, digest check
./evals test --tier unit -k test_widen_frame 2>&1 | tail -1 | grep -cE '^tier=unit ran=([8-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 1

# 6. Per-kind items and report (AC-3.2/3.3 per kind, AC-3.9(iv), phase exit test 1 "own leaderboard")
for t in test_item_requires_kind_payload test_validate_semantics_per_kind test_report_leaderboard_per_agent_kind test_report_says_unproven_without_agreement test_unproven_lifted_only_by_check_that_could_fail; do ./evals test --tier unit -k "$t" 2>&1 | tail -1; done | grep -cE '^tier=unit ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 5

# 7. gh PR-emulator profile logic on the host (git only): JSON fields, diff, review POST html_url, 422 anchor, comment CRUD, refused and external calls
./evals test --tier unit -k test_gh_emulator 2>&1 | tail -1 | grep -cE '^tier=unit ran=([7-9]|[1-9][0-9]+) failed=0 skipped=0$'
# Expected: 1

# 8. [container tier — needs B1] PR-emulator profile inside the L3 image, with no real gh present
./evals test --tier container -k test_gh_stand_in_review_profile 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 9. [container tier — needs B1] chained trial: only declared, scanned upstream files reach the second trial factory
./evals test --tier container -k test_chained_upstream_canary 2>&1 | tail -1 | grep -cE '^tier=container ran=[1-9][0-9]* failed=0 skipped=0$'
# Expected: 1

# 10. [container tier — needs B1, B2] per-formula spikes S11-S15 pass (known end class, one output matched, no refused gh call)
./evals doctor --deep >/dev/null 2>&1; pin=$(sed -n 's/^commit=//p' agentfactory.pin); for s in S11 S12 S13 S14 S15; do jq -r '.result' "var/spikes/$pin/$s.json"; done | sort | uniq -c | awk '{print $1, $2}'
# Expected: 5 pass

# 11. [container tier — needs B1, B2] phase exit test 1 / AC-3.3 / AC-INC-4(v): every added kind has a non-empty admitted set, all with passing validation in both environments, matching hashes and provenance (Phase 5's list fields)
for k in reviewing root_cause design_plan; do ./evals item list --kind "$k" --json | jq -r 'map(select(.state == "admitted")) | if length > 0 and all(.[]; .grader == "pass" and .l2 == "pass" and .hashes == "match" and .provenance == "ok") then "ok" else "bad" end'; done | sort | uniq -c | awk '{print $1, $2}'
# Expected: 3 ok

# 12. [container tier — needs B1, B2] AC-3.4 / AC-3.5 / AC-3.8 per kind (F13): pilot-admitted (sealed held-out items are admitted unpiloted, Phase 5), provenance fields, >=1 held-out repository with no item of it in tuning
for k in reviewing root_cause design_plan; do ./evals item list --kind "$k" --json | jq -r 'map(select(.state == "admitted")) as $a | ([$a[] | select(.split == "held_out" or .split == "sealed") | .repo_id] | unique) as $h | if ($a | length) > 0 and all($a[]; (.pilot == "admitted" or (.labels | index("unpiloted")) != null) and (.source.kind | type) == "string" and (.language | type) == "string" and (.repo_size_class | type) == "string" and (.test_tooling | type) == "string") and ($h | length) >= 1 and ([$a[] | select(.split == "tuning") | .repo_id | select(. as $r | $h | any(.[]; . == $r))] | length) == 0 then "ok" else "bad" end'; done | sort | uniq -c | awk '{print $1, $2}'
# Expected: 3 ok
```

### Gotchas (from codebase investigation)
- **Reviewing graders cannot run under the post-cross-review frame without the emulator** (phase-10.md F1, critical). Both reviewing formulas take only a PR reference (`$S/fable-review.formula.toml:88-91`, `$S/ultra-review.formula.toml:114-117`), and their first step runs `gh auth status` and `gh pr view` (FR:171-172, UR:200-201), then stops on failure (FR:181-182, UR:218-222). The Phase 2 stand-in fails everything except `pr create` (design-doc L283-285), and any other call makes the attempt `invalid` (L317, read by M2 as `invalid` with reason `gh-call`). So every reviewing trial would stop or be invalid by construction. Proposed reading (for human outline review): build the PR-emulator profile (File 9) with the per-kind `gh` call rule (File 5) and the one-URL scrubber exemption (File 8). The alternative is to drop reviewing from increment 4 (phase-10.md F16: operator question 12, design-doc L730, omits this cost). The synthesis proposes the build-it reading (Op 7 open design points).
- **Emulator fidelity has a measured cost** (phase-10.md F33). ultra-review's Reviewer #4 reads prior merged PRs (UR:486-490) and must get nothing in a trial (AC-3.7(ii), design-doc L111), so measured behaviour differs from production by construction. `post_review=false` (FR:93-97) would avoid the write endpoints for fable-review only. It needs a `--var` that the launch line (design-doc L305) lacks and it changes the measured work, so it is not used.
- **The evidence citations in integration.md D6.4 are partly wrong** (phase-10.md F3, F7). ultra-review's review POST is UR:725 (payload UR:669-690), while UR:360 is the eligibility sub-agent reading prior reviews. design-v7's output path is DV7:342/:442, not DV7:2138, and design-plan-impl's write instruction is DPI:542, not DPI:1018. The outline does not edit the design. These are recorded here.
- **The emulator must match the formulas' own checks exactly.** FR's GATE 10 greps the posted `html_url` shape `…/pull/N#pullrequestreview-<id>` (FR:1156). Both formulas treat HTTP 422 as a bad anchor (FR:1131-1133, UR:727-729). FR:546 `gh run view` must find no runs, because `statusCheckRollup` is empty. If S11 shows FR comparing `git remote get-url origin` with `owner/repo`, the profile needs that answer too (phase-10.md F2 table).
- **The scrubber would destroy the reviewing formulas' only input** (phase-10.md F17). Sling bridges the whole scrubbed task text to `pr_uri` (`$A/internal/cmd/sling.go:772-784`), and the scrubber removes every GitHub URL (design-doc L282-283). The exemption is for one constant string. The `forbidden_refs` scan must whitelist it, and the synthetic PR number 1 must not collide with an item's forbidden PR or issue numbers.
- **Reviewing output is not in the diff** (phase-10.md F18). fable-review writes under `.agentfactory/agents/<agent>/todos/fable-review/`, a path af excludes (`$A/internal/cmd/install.go:1638-1642`), and never commits it (FR:1346). ultra-review commits `.reviews/pr-N/` on the local branch only (UR:852-868). The collector therefore reads named raw members from the worktree and the local branch, never the bare remote. If a formula's cleanup removes the worktree before `instance_end`, S11/S12 show it, and the local-branch fallback covers ultra-review only.
- **Output paths contain a generated bead id** (phase-10.md F19): `.analysis/<bead-id>/` (RC:308) and `.designs/<bead-id>/` (DV7:342), from the auto-created assignment bead (sling.go:731-743). Graders glob and reject zero or several matches.
- **design-v7 may void its own trials** (phase-10.md F20). Gate 1.3b (DV7:438-440) asks for `gh issue/pr view` of cited numbers, plus `gh api …/rulesets`, branch protection, `gh api user` and collaborator permission for every repository the design may write to. AC 10 fails if S14 records such calls. Proposed reading (for human outline review): add a `design` profile row answering only synthetic-repository governance reads (rulesets `[]`, protection 404, user `trial-author`, permission `admin`) in `agent-kinds.json`, keep cited-number views refused, and re-run S14. The same risk applies to `gh pr comment` (DV7:2152-2158).
- **ultra-review can legitimately produce no review** (phase-10.md F21). The INELIGIBLE path (UR:349-356, mail at UR:373) and NO_ISSUES (UR:600-620) are normal ends. An ineligible planted item would otherwise score as "0 found" and bias the set toward small changes. The explicit rule is in File 2.
- **The end-of-trial signals miss the reviewing kinds** (phase-10.md F23). They never call `pr create` (design-doc L322). Their exits are mail subjects (UR:45 table, UR:373, UR:610; FR:152), which must go into `end-classes.json` keyed by digest (L478).
- **N_full exists only for fable-implement** (design-doc L390-393; phase-10.md F24). Counts from the text: FR head/base/merge-sweep/re-sweep (FR:530, :531, :737, :1116); UR 0 (UR:801-803); RC 2 (RC:206, :643); DV7 2 (DV7:259, :1898); DPI 2 plus AC probes (DPI:264, :896, :696). An under-count fails long-suite repositories as `over_cap`.
- **design-plan-impl needs a design branch, not requirements text** (phase-10.md F5, F22). It accepts only a PR, an issue resolving to a PR, or a branch carrying design-doc.md (DPI:97-114). It checks `git ls-remote --heads origin "$SRC_BRANCH"` (DPI:127) and stops when the branch diff has no design-doc.md (DPI:194-200). That is why StartSpec gains extra refs and AC-3.7's "one commit" (design-doc L111, L279) is redefined.
- **design-plan-impl has no traceability section** (DPI:607-613; phase-10.md F6), so its AC measure is a proposed reading. design-v7's AC measure is nearly self-fulfilling: it preserves source numbering (DV7:360) and its own finalize check enforces the row count (DV7:1756-1763). Citations and the chained C1 carry the discrimination (phase-10.md F27).
- **The chained implementer receives an outline its own text calls not ready** (DPI:552-564). design-phase-impl is absent at the pin (`$A/internal/cmd/install_formulas/` has 26 files and no such formula), and fable-implement's PR form needs `gh pr view/diff` (FI:118-122). Hence the problem-file handover outside the checkout. A problem file inside the tree was rejected because it enters the diff and distorts C3 (I:203) (phase-10.md F25).
- **The chained trial breaks two stated frame claims.** "Needs no change to the frame" (I:180-181) is false: `Grader.grade` is pure (api.md L143-146), `Constructor.start` takes no upstream (L131-135) and `plan` is pure (L148). The chain also deliberately breaks the invariant at design-doc L168. The exception is scoped to declared output files after redaction and the `forbidden_refs` scan, and the canary in AC 9 proves it (phase-10.md F9, F10).
- **The root-cause measure is gameable unless scoped** (phase-10.md F26). The template requires only a Files to Modify table (RC:529-531), so the measure is scoped to the two sections. Function names need per-language userdiff drivers, and git has none for some languages (for example JavaScript/TypeScript), so those items are refused `no_fix_function` unless a driver row is added.
- **AC-3.2/3.3 do not fit the later kinds as written** (phase-10.md F14). A clean change has no failing test (`test_item_requires_both_test_groups`, design-doc L106), and the empty review already "passes" a clean item (L107). Hence the per-kind validate semantics in File 2. The planted-defect composition conflicts with "never invented" (L109, data.md option D L172) unless it is read as a recorded composition of two real commits (phase-10.md F15).
- **Undefined values** (phase-10.md F11): "full-size", `full_size_every` and `refresh_every` have no definition or default (data.md L174-175, api.md L269 "set at increments 3 and 4"; C21:24, :125-128, :227). The values in Files 3 and 14 are proposed defaults, not blockers.
- **The agreement check has little power** (phase-10.md F31, F32; gap 25 L575-577). With about 3 full-size tasks, a strict disagreement test fires 22% of the time for equal configurations (C21:129, :182). The noise needs at least 2 baseline runs per full-size task, hence `full_size_runs = 2` and the `underpowered` status. Until a promotion exists, current best == baseline and the label stays `set unproven (no_distinct_best)` indefinitely. That is the correct reading of design-doc L845, not a defect.
- **Refresh mining needs a GitHub read credential and is rate-limited** (phase-10.md F12, F29, F30). No owner mined candidates before this phase (design-doc L297 gives `item_ops` validation and pilot only). The delivery token is reserved (api.md L264). One-source mining took about 281 API calls (C12:238-240). Pilots cost 160-550 trials for 10 discriminating items (C12:158-166), hence the hard pilot count and the separate `stage=refresh` plan line. A new repository version needs a new L2 recipe (I:367; risk design-doc L742), so the miner skips such candidates instead of stopping for manual work. The credential is blocker B5.
- **Cross-phase dependency** (phase-10.md F8): exit test 2 exercises `promotion-v1`, a Phase 8 deliverable (design-doc L1036). The `agreement-v1` small-set inputs come from Phase 7 (L1017).
- **Inventory evidence, runnable today and not used as ACs** (phase-10.md candidate ACs 1-4). The five later formulas are byte-identical between `$A/internal/cmd/install_formulas/` and `$S`. `design-phase-impl.formula.toml` is absent. rootcause-all's `gh` lines are L86 and L822 only. Both reviewing formulas declare `[inputs.pr_uri]` and have no branch input form. The pin's base image installs a real `gh` (`$A/Dockerfile:17`), which L3 must remove (design-doc L255).
- **CI parity** (Op 8 NP1). The unit tier runs on the ubuntu lane and the macOS host-python lane, so `test_gh_emulator` uses git only. `--jq`/`-q` filtering depends on the image's `jq` (`$A/Dockerfile:7-8`) and is covered at container tier (AC 8).

---

---

# Architecture Elevation Assessment

**Date**: 2026-11-29
**Target**: .designs/2/implementation-plan/implementation_plan_outline.md (L1-4283 as assembled; this section is appended after L4283)
**Mode**: gate
**Verdict**: Frame artificial. This verdict covers only the pilot's separate trial driver (Phase 5 File 2 `item_ops.pilot`, scope move M13). Every other boundary and abstraction the outline carries is Frame correct (Phase 0 rows 2-9).

**The frame interrogated.** The target is an implementation plan outline. Its frame is its decomposition: 9 phases, the direct edges at L56-63 and the hard boundaries at L88-95. The frame also includes every abstraction the outline adds beyond the design. The design's own elevation pass was read as input: `.designs/2/elevation_assessment.md` gave the verdict "Frame-lift required", and design-doc L158-207 records it. This assessment asks two questions of the outline:
1. Does it carry the design's frame faithfully?
2. Does it add an abstraction whose removal deletes a concern?

**1. Carriage of the design's frame: faithful.**
- **Design Candidate 0 (construct, never clean).** L868 states it as the Phase 2 invariant: "No code path reuses, resets or scrubs a factory between trials". `assert_before_launch` reads state and never repairs anything (L843). Phase 3's six `test_isolation_canaries_*` methods enforce it (L1563; AC 10, L1640-1642). There are two exceptions, and both come from the design itself:
  - rung C (design-doc L189-197, L917; outline L871), recorded as `conditions.construction`, which is a hold-constant field (L1355);
  - the chained design-kind trial (design-doc L1049; outline L4272), scoped and checked by a canary in Phase 9 AC 9 (L4240-4242).
- **Design Candidate 2 (identity read from the run, one comparator).** `identity.comparable` is driven by one data file (L1266, L1297, L1347-1356).
- **Design Candidate 3 (task as text).** The task text is scrubbed of GitHub references, and `test_start_spec_has_no_github_token_or_url` checks it (L1014).
- **The outline's own subtraction.** It merges design phases 2 and 3 (L85-86), which removes the AC-10.1 coupling.

**2. One abstraction the outline adds does not pass.** M13 (L2284, marked "proposed reading for human outline review") makes the pilot a trial driver of its own, separate from `cycle`. The design says the pilot runs in a side cycle:
- design-doc L108 (AC-3.4 row): "`item_ops pilot` in a side cycle";
- data.md L189-191: "in a side cycle of its own";
- scale.md L213: "validates and pilots them in the same run".

The investigation found that this wording cannot be built in design phase 6, because the cycle only arrives in the next phase (`.jidoka-scratch/investigation/phase-6.md` G12). It named two options: a separate driver, or moving the pilot to the cycle phase. M13 took the first. That choice creates the concern at L2485 and four rows that exist only to work around it.

**Evidence rule.**
- A bare `L<n>` is a line of this outline.
- Design files are cited as `design-doc`, `data.md` or `scale.md` `L<n>`, all under `.designs/2/`.
- A worktree-containment constraint applied to this assessment, so no `$A`, `$S` or `$CC` file was read. Claims about those files repeat the outline's own citations or `.jidoka-scratch/investigation/*.md`, are not re-verified here, and are marked "(outline's citation)".

## Phase 0 — Concerning Abstractions

| Abstraction | file:line | Would removal eliminate the concern? | Simpler system lacking this pattern |
|---|---|---|---|
| 1. **`item_ops.pilot` as a second trial driver.** It has its own journal `var/journal/pilot-<id>.jsonl` and its own restart rule (an attempt is "recorded `interrupted` and never adopted"). Its own stop rule covers only the monitor's `usage_limit`/`auth` status and `max_trials`. It has its own last line `PILOT reason=…`, and the spec names no `store.run_lock`. | L2284-2292 (M13); CLI L2374; tests L2400; gotcha L2485 | **YES.** The concern "The pilot cannot use Phase 6's spend protection" (L2485) and its knock-ons exist only because the pilot is not a cycle. The knock-ons are: reconcile's foreign-journal row (L2651); the `admit` predictions bypass (L2292, rewritten by Phase 7 at L3110 and L3124); and refresh pilots that run inside `cycle.run` but outside its journal, drain file, caps, canary and breaker (L4090 and L4166, against L2658-2668). As a `cycle_kind: "pilot"` cycle, the pilot would get the cycle's run lock (L2607), reconcile (L2642-2650), drain (L2659), caps (L2660), canary (L2661, L2667) and breaker (L2668). | The outline's own `[cycles.smoke]` side cycle (L2817-2822) has the pilot's exact row set: baseline plus Phase 5's cheapest, `repeats = 1`, `lanes = 1`. It runs through `cycle.run` with the journal `var/journal/smoke.jsonl` (L2639). `CycleManifest.cycle_kind` already has the value `pilot` (L910, L953). `plan.next_slots` already returns baseline slots first (L957), which is the order the pilot writes out by hand (L2287). The design names this shape (design-doc L108; data.md L189-191). |
| 2. The construction ladder built ahead of the spike result: `RUNGS`, `select_rung`, the rung B and C paths, rung C's snapshot restore, the `construction` field, and `rung` on every spike record | L869-873, L879, L1355, L1545 (`test_comparable_voids_across_construction_rungs`) | NO. The ladder is a design deliverable ("the fallback ladder A, B, C", design-doc L917; "tried in this order by `doctor --deep`", scale.md L82). The concern it serves is a construction that is not yet proven. That comes from the host (no container runtime, B1 at L103-106), not from an abstraction the outline adds. S1 has to try B and then C when it fails (L879). Removing the ladder turns an S1 failure into "no cycle runs" (L872) and removes no comparability concern. | Rung A alone is the SWE-bench "fresh container" pattern (codebase-snapshot §8a, through elevation_assessment.md Phase 0 row 1). The plan runs rung A whenever S1 and S2 pass. |
| 3. The PR-emulator profile of the `gh` stand-in, the per-kind `gh` call rule and the one-URL scrubber exemption | Phase 9 File 9 L4140, File 5 L4093-4096, File 8 L4126; gotcha L4258 | NO. It follows from a correct design lift: a trial factory holds no GitHub credential (design-doc L278-286, cross-review finding C-1). Both reviewing formulas accept only a PR reference (L4258, outline's citation of `$S`). Removing the emulator drops the reviewing kinds of AC-INC-4(i) (design-doc L156). That is the F16 alternative recorded at L4258: a scope cut that does not dissolve the concern. | None in this plan. The only alternative is a scope cut. |
| 4. The chained design-then-implement trial. It is an upstream exception to the design-doc L168 invariant: `StartSpec` gets extra refs, slots are chained, and `Grader.grade` is no longer pure. | L4272, L4269; AC 9 L4240-4242; cycle wiring L4169 | NO. The design prescribes it ("with the chained trial for design", design-doc L1049). Without it, the design-kind AC measures are "nearly self-fulfilling" (L4270), and AC-3.6(iv) loses the signal that tells trials apart. The exception is limited to declared, scanned output files, and a canary proves it. | None |
| 5. The vendored hold-constant list, plus a container-tier drift test against af's check names | L1347-1356, L1568-1569, L1685 | NO. The design prescribes it (design phase 4 "hold-constant drift test", through L1171). af's comparator cannot own the list, because it voids any comparison with a model difference (elevation_assessment.md Candidate 5). The unit lanes have no af source (L1685). The result is one data owner with one convergence check against an external project. | af's own `compareChecks` cannot serve, for the reason in the design assessment's Candidate 5. |
| 6. The B5 read credential and `doctor`'s read-back of the branch ruleset | L118-121; Phase 1 AC 9 L581-585 | NO. C-SEED-5 is a source constraint: "a cycle refuses to start unless the ruleset is in place" (design-doc L56). The credential exists because reading `bypass_actors` needs write or admin access (L118-121, phase-1 D19, outline's citation). | None that meets C-SEED-5 |
| 7. The `l3-nf` image target for `no_formula` | L3231-3236; test L3327 | NO. The design prescribes the `no_formula` row (design-doc L694, L835). The outline already gives the posture of both image targets a single owner ("one shared script that both targets run, so the two cannot drift", L3236). | n/a |
| 8. The merge gates 2\|3, 3\|4, 4\|5 and 5\|6 on spike records, and the strictly linear chain | L89-94, L56-63 | NO. Each gate rests on a record a spike produces on the runtime host (S1/S2/S5, S3, S7, S8). Removing a gate only reorders work and deletes no artifact. | n/a |
| 9. The three-layer privacy wall: hooks, CI, and the ruleset with its read-back | Phase 1 File 6 L307; design-doc L428-441 | NO. One command owns the policy: `./evals check-private`, with one marker file. The design requires it to be called at three places (C-SEED-5, design-doc L56). Several call sites of one check are not duplicated policy. | n/a |

Row 1 seeds Candidate 0.

## Ownership Map

**Policy carried.** A token-spending trial runs under one run lock and one write-ahead journal that a restart replays. It stops when any usage-limit detector fires, and it respects the operator's caps and drain file. It reports through one console contract (AC-2.3, AC-2.5, AC-10.2, AC-10.3; design-doc L340-353 and L998).

| Layer | Location | Enforcement | Policy carried |
|---|---|---|---|
| Shared producer | Phase 3 `runners.run_trial` plus the root-owned monitor (cap, ceiling and stall teardown; status `usage_limit`/`auth`), L1416, L2288 | runtime | Per-trial cap and teardown; the usage-limit signal |
| Shared producer | Phase 3 `rules.classify_end` gap check, L1307, L1318, L1328 | runtime | A waited-out limit is never `finished` |
| Shared store | Phase 2 `store.Journal` and `store.run_lock`, L937 | runtime, only where called | Journal replay; one run at a time |
| Driver 1 (`cycle`) | Step 2 of `run` takes the run lock, L2607 | runtime | One run at a time |
| Driver 1 | `reconcile`, L2642-2650 | runtime | Adopt running trials, collect finished ones, grade sealed ones, keep faulted ones |
| Driver 1 | The trial loop (L2658-2668): drain L2659, `--max-spend`/`--max-wall` L2660, canary L2661 and L2667, breaker L2668; `DETECTORS` L2596 | runtime | Spend protection |
| Driver 1 | The `plan` line comes first (L2620) and the `STOP` line last (L2630, L2692) | console contract | AC-10.2, AC-10.3 |
| Driver 2 (`item_ops.pilot`) | Its own journal; the restart rule "recorded `interrupted` and never adopted"; "Reconcile and drain are Phase 6", L2288-2289 | runtime | Its own resume rule: a pilot trial that finished while unattended is discarded and paid for again |
| Driver 2 | Stops only on the monitor's `usage_limit`/`auth` status or on `max_trials`, L2289, L2374 | runtime | Its own spend protection, with no canary, breaker, drain file, or spend or wall cap |
| Driver 2 | `PILOT reason=… done=`, L2291 | console contract | Its own contract |
| Driver 2 | No `run_lock` is named anywhere in L2284-2292 | none | One run at a time is not enforced. A pilot running beside a cycle changes the real concurrency, while the cycle's trials still record `conditions.lanes` (a hold-constant field, L1355). The design keeps lanes constant "because concurrency changes timing" (design-doc L610). |
| Bridge | Reconcile row "not in this cycle's journal, left in place", L2651; note L2942 | runtime | The cycle never adopts or removes a pilot container |
| Bridge | `admit(…, predictions_path=None)`, L2292, which Phase 7 rewrites as `cycle=None` (L3110, L3124) | runtime branch | An exemption only the pilot uses |
| Bridge | Phase 9: `cycle.run` calls `item_ops.refresh`, which pilots through "Phase 5's `item pilot` path" at run start, before the plan line (L4090, L4166) | runtime | Refresh pilots (160-550 trials, L4277) hold the cycle's lock but run outside its journal and outside its drain, caps, canary and breaker. L2658-2668 guard only the slots that `plan.next_slots` returns. |

No later phase extends the pilot. Its only mentions after Phase 5 are L2651, L2662, L2781, L2942, L3110 and L3124, plus Phase 9's L4090. The split therefore lasts to the end of the plan.

**Duplication count**: 2 drivers (`cycle.run` and `item_ops.pilot`) each carry 5 policies: resume, usage-limit stop, operator caps and drain, one run at a time, and the console contract. **Flagged.**

## Elimination Candidates

| # | Altitude | Target boundary | Invariant | Deletion ledger | Addition ledger | Category elimination | Subtraction gate |
|---|---|---|---|---|---|---|---|
| 0 | abstraction removal | `cycle.run` runs a manifest with `CycleManifest.cycle_kind = "pilot"`. That enum value already exists (L910, L953). It is configured as `[cycles.pilot]` next to `[cycles.smoke]` (L2817). `item_ops` keeps only `pilot_manifest(ids)` (the scope and sealed-item refusal of L2285), and `items` keeps `pilot_outcome` (L2242). | Every token-spending trial is a slot in exactly one cycle journal, under the one run lock and the one set of detectors | (a) the pilot's journal instance and restart rule, L2288-2289; (b) the pilot's stop rule and `test_pilot_stops_on_usage_limit`, L2289, L2400; (c) the `PILOT` line, L2291; (d) reconcile's foreign-journal row and its note, L2651, L2942; (e) the `predictions_path=None` sentinel and Phase 7's rewrite of that call site, L2292, L3110, L3124; (f) the baseline-first order written out by hand, L2287, which L957 already gives; (g) Phase 9's nested pilot path outside the trial-loop guards, L4090, L4166; (h) the concern itself, gotcha L2485 | (1) a `[cycles.pilot]` table that selects validated, unsealed, not-yet-piloted items, with rows baseline plus cheapest and `repeats = 1` (side cycles today take "the first N admitted items", L2776); (2) a required `max_trials` cap in step 2 of the trial loop, next to `cap_spend` and `cap_wall` (L2660), so `item pilot --max-trials N` still exits 64 without it (L2374); (3) branches on `cycle_kind == "pilot"`: `open_cycle` skips the prediction clause, `plan` runs pass 1 only with no adjacency slot, and pilot events are written instead of stage decisions (L2612); (4) AC-3.4 and Phase 5 ACs 9 and 11 move to Phase 6. Phase 5 keeps validation, S8 and the sealed set admitted unpiloted (L2487). | **YES.** It removes the second control plane for running trials. Reconcile no longer has to decide which driver's journal owns a trial container (L2651), and the second stop policy disappears (L2289, against L2658-2668). | **PASS** (D1: 8 deletions against 4 additions; D2: category named) |
| A | single interface method | One layer-5 trial-loop function, holding the reconcile, drain, caps, canary and breaker of L2642-2668, called by both `item_ops.pilot` and `cycle` | Both drivers share one stop policy | (b), (c) | The new function; moving design phase 7 deliverable 1 (design-doc L998) forward into Phase 5. Two journals remain, so L2651's foreign-journal policy remains. | NO. With two journals, reconcile still has to decide across journals. | **FAIL**: this is a reorganisation (D1: 2 against 3; D2: no) |
| B | control plane (runtime check) | The instance fix: `item_ops.pilot` takes `store.run_lock`, and `reconcile` also replays `var/journal/pilot-*.jsonl` | One run at a time; pilot containers are adopted | none | 2 new call sites; reconcile has to read a second journal | NO | **FAIL** (adds only) |

## Self-Challenge (per surviving candidate)

### Candidate 0: the pilot runs as a cycle

| # | Question | Rejection succeeds? | Grounding provided | Grounding passes? |
|---|---|---|---|---|
| Q1 | boundary exists | NO | `cycle_kind` already has the value `pilot` (L910, L953). Side cycles built from `[cycles.<NAME>]` already exist (L2637, L2776, L2817-2822). The `run` order, trial loop and reconcile that would carry the invariant all exist (L2605-2612, L2642-2668). Adding `[cycles.pilot]` takes one table and three branches. | YES |
| Q2 | language / framework support | NO | The work is plain stdlib Python in one package. The layer rule allows `cli` (layer 7) to import `item_ops` (layer 5) to build the manifest and `cycle` (layer 6) to run it, and allows `cycle` to import `items` (layer 2) to write pilot events (design-doc L288-299). The same pattern is already in this plan twice: the smoke side cycle, which has the pilot's exact row set (L2817-2822), and Phase 9, which already starts pilots from `cycle.run` (L4166). | YES |
| Q3 | ADR declines (altitude check included) | NO | (a)-(c) No ADR exists for this repository: the worktree tracks no `docs/architecture/` and `git ls-files` lists no file whose name contains `adr`. The ADRs the design assessment cites (ADR-015, ADR-019, ADR-022) belong to agentfactory and govern factories, not this harness's module layout. They were not read here because they are outside the worktree. (d) The nearest recorded decisions are design-doc L297 ("`item_ops` … item validation and pilot") and L982 (design phase 6 deliverable 1). Against them stand design-doc L108 ("`item_ops pilot` in a side cycle") and data.md L189-191. (e) None of these decisions rules out the lift. L297 still holds, because `item_ops` keeps pilot selection. L108 and data.md L189-191 are exactly what the lift builds. The outline's own choice is not signed off: L2284 marks it "proposed reading for human outline review". (f) Does not apply, because there is no ADR remedy to classify. | YES (no ADR exists, and the outline's choice is still open) |
| Q4 | worse defect class | NO | Three risks were considered. (i) A pilot cycle could reach `rules.decide` or the improvement step (L2612). The plan already branches on `side` and `pilot` kinds in the same way (`cycle_index` counts only `main` manifests, L916, L4167), and pilot records stay under `results/pilot-<id>/` (L2286, L2486), so this is not a new defect class. (ii) Phase 6 grows, and its container-tier ACs must run a pilot before the smoke cycle. That is sequencing, not a defect. (iii) AC-3.4 is traced to Phase 6 instead of Phase 5, and the stated reason for the 5\|6 gate is unchanged (S8 proves the environment recipe, L93, L2516). The separate driver has concrete defects of its own: finished trials are discarded (L2289), its containers are never adopted (L2651), refresh pilots run unguarded (L4166), and it takes no run lock while `lanes` is a hold-constant field (L1355; design-doc L610). | YES |
| Q5 | outside domain (Phase 0 exception checked) | NO | The concern's domain is running trials in the `evals` package, layers 4-6: `runners`, `item_ops`, `cycle` (design-doc L296-298). The lift stays inside that domain. Its target is also Phase 0 row 1, so the concerning-abstractions exception applies anyway. | YES |

**Counted rejections**: 0.

## Verdict

**Verdict**: Frame artificial. This covers only the concern of how the pilot executes: gotcha L2485 and the rows it forces at L2651, L2292/L3110/L3124 and L4090/L4166. The outline's other boundaries are Frame correct (Phase 0 rows 2-9 answer NO, each with its grounds), and the outline carries the design's Candidate 0 faithfully.

Downstream skills MUST NOT proceed with Phases 5, 6, 7 and 9 as written. The concern "The pilot cannot use Phase 6's spend protection" is a symptom of M13's separate driver. Removing that driver removes the concern without any fix inside it. Phases 1-4 and 8 are not affected.

Required revisions:
1. **Phase 5.** Remove the execution part of `item_ops.pilot`: its journal, restart rule, stop rule and `PILOT` line (L2284-2292), and `test_pilot_stops_on_usage_limit` (L2400). Replace it with the simpler system from Phase 0: `item_ops.pilot_manifest(ids)` (layer 5, the scope and sealed-item refusal) builds a manifest with `cycle_kind: "pilot"` (L910), and `cli item pilot --max-trials N` (L2374) runs that manifest through `cycle.run`.
2. **Phase 6** (`cycle`, `plan`, `settings`):
   - Add `[cycles.pilot]` next to `[cycles.smoke]` (L2817). It selects validated, unsealed, not-yet-piloted items.
   - Add a required `max_trials` cap in step 2 of the trial loop (L2660).
   - For the pilot kind: `open_cycle` skips the prediction clause, `plan` runs pass 1 only with no adjacency slot, and the run writes `pilot` events through `items.pilot_outcome` (L2242) instead of stage decisions (L2612).
   - Delete reconcile's foreign-journal row (L2651) and its note (L2942).
3. **Phase 7.** Drop the rewrite of the `item_ops.pilot` call site (L3110, L3124). The exemption is keyed on `cycle_kind`, not on a `None` argument.
4. **Phase 9.** Refresh pilots become a pilot cycle that the run opens, journaled and guarded by the same trial loop. Replace "through Phase 5's `item pilot` path" (L4090), and move the refresh-pilot `plan` line to after reconcile (L4166).
5. **Traceability.**
   - AC-3.4 and Phase 5 ACs 9 and 11 move to Phase 6. Phase 5 delivers validated items, S8 and the sealed set admitted unpiloted (L2487).
   - Cite design-doc L108 and data.md L189-191 as the governing text in Phase 6's Design References.
   - Record the change against M13 in the outline's open design points.

---

# Peer Review

**Review Date**: 2026-11-29
**Reviewer**: Claude Code (rootcause-review skill), design-plan-impl step "Peer review the implementation plan outline", issue af-e182fb44
**Original Analysis Date**: 2026-11-29 (outline header, L3)
**Target**: this outline, L1-4283. These lines are byte-identical to the committed outline (md5 `dd586c42…`, commit 0775396). The review also covers the Architecture Elevation Assessment above (L4284-4398).

**How the skill was adapted to a plan outline**:
- "Claims" are the Design References rows, the in-text citations, the current-state claims about this repository, the acceptance-criteria (AC) commands, the Required Changes measured against the design, and the Prerequisites.
- The "root cause" is the outline's decomposition and dependency chain.
- The "solution" is the phases' Required Changes and ACs, taken as an executable plan.

**Method**:
1. The intake gate: `/architecture-elevation` in gate mode, run by a sub-agent. It appended the section above.
2. Six independent verifiers, one per slice: V1 Phase 1, V2 Phase 2, V3 Phase 3, V4 Phases 4-5, V5 Phases 6-7, V6 Phases 8-9. Each was briefed to try to disprove claims, not to confirm them.
3. Coordinator checks:
   - the header, L1-147;
   - a direct re-read of the elevation gate's load-bearing citations;
   - an environment re-run of every AC;
   - confirmation of every finding a verifier left unconfirmed. Each finding is marked CONFIRMED, meaning reproduced or read in the cited text, or PLAUSIBLE, meaning reasoned but not reproducible here.

**Containment limit**: no file outside this worktree was read. That rules out the agentfactory clone `$A`, the formula store `$S` and the Claude Code binary `$CC`.
- Claims that cite `$A`, `$S` or `$CC` are INCONCLUSIVE, unless in-worktree evidence contradicts them. That evidence is `.designs/2/codebase-snapshot.md`, the tracked files, and the in-worktree copy of `$SK` at `.claude/skills/perfeval-agent/`.

**Line rule**: a bare `L<n>` is a line of this outline. Design files are named, for example `design-doc L108`.

## Review Summary

**Overall Verdict**: PARTIALLY VALIDATED
**Confidence Level**: High for every finding below, each of which the coordinator re-read in the cited text. Medium overall, for two reasons:
- the `$A`, `$S` and `$CC` claims could not be checked;
- no container-tier AC can run here (blocker B1).

The decomposition holds:
- It has 9 phases.
- The direct-edge list matches each phase's own Prerequisites.
- All 10 design phases are covered.
- 347 of the 434 claims checked validated outright.

The outline is not ready to dispatch as written:
1. **Elevation gate**: the gate found one artificial frame, M13, which runs the pilot as a second trial driver. The design itself does not choose that shape (Finding 0).
2. **Major findings**: there are 19. Most are ACs that a wrong implementation passes, or contracts between phases that do not fit together.
3. **Enforcement**: the ACs score 5/10 on enforcement, so the skill's gate requires **Needs revision**.

## Finding 0 (first finding, from the intake gate): Frame artificial — M13, the pilot as a second trial driver

**Status**: VALIDATED. The coordinator re-read every load-bearing citation.

**Evidence**:
- **The design's position.** The design places the pilot "in a side cycle": design-doc L108 reads "`item_ops pilot` in a side cycle", and data.md L189-191 reads "in a side cycle of its own".
- **M13's separate driver (L2284-2292).** M13 builds the pilot as a driver of its own:
  - It has its own journal.
  - It discards trials on restart instead of adopting them (L2289).
  - Its stop rule covers only the monitor's status or `max_trials`.
  - It has its own `PILOT` line.
  - It takes no run lock.
- **Knock-on rows.** That choice forces:
  - the gotcha at L2485, "cannot use Phase 6's spend protection";
  - a reconcile row that leaves pilot containers alone and never adopts them (L2651);
  - an `admit` bypass (L2292), which Phase 7 then rewrites (L3110, L3124);
  - Phase 9 refresh pilots that run outside the cycle's journal, drain file, caps, canary and breaker (L4090, L4166, against L2658-2668).
- **Measurement risk.** With no run lock, a pilot can run beside a cycle. The cycle's trials still record `conditions.lanes` as a hold-constant field (L1355). The design keeps lanes constant "because concurrency changes timing" (design-doc L610, T12).

**The simpler system already exists in the outline**:
- `[cycles.smoke]` (L2817-2822) has the pilot's exact rows.
- `cycle_kind` already includes `pilot` (L910, L953).
- `next_slots` already returns baseline slots first (L957).

**Action**: the five required revisions at L4386-4398 above, covering Phases 5, 6, 7 and 9 and traceability.

Under the skill's intake rule, this is the first finding, and the Recommendation cannot be "Proceed".

## Claim-by-Claim Validation

| Slice | Outline lines | Claims checked | Validated | Partial | Inconclusive | Invalidated | Findings (blocker / major / minor / nit) |
|---|---|---|---|---|---|---|---|
| Header (coordinator) | L1-147 | 12 | 9 | 3 | 0 | 0 | 0 / 0 / 1 / 2 |
| Phase 1 (V1) | L148-654 | 60 | 45 | 8 | 3 | 4 | 0 / 6 / 5 / 2 |
| Phase 2 (V2, + coordinator C-1) | L655-1155 | 57 | 48 | 5 | 2 | 2 | 0 / 2 / 12 / 4 |
| Phase 3 (V3) | L1156-1701 | 93 | 73 | 16 | 4 | 0 | 0 / 6 / 14 / 2 |
| Phases 4-5 (V4) | L1702-2509 | 98 | 89 | 6 | 1 | 2 | 0 / 0 / 10 / 7 |
| Phases 6-7 (V5) | L2510-3458 | 64 | 45 | 7 | 2 | 10 | 0 / 4 / 15 / 5 (one duplicate nit removed) |
| Phases 8-9 (V6) | L3459-4283 | 50 | 38 | 11 | 1 | 0 | 0 / 1 / 9 / 3 |
| **Total** | | **434** | **347** | **56** | **13** | **18** | **0 / 19 / 66 / 25**, plus Finding 0 |

### Claim 1: The 9 phases cover the design's 10, numbered by dependency order
**Status**: VALIDATED
**Verification method**: read the design phase headings and every phase's Prerequisites.
**Evidence**:
- The design has 10 phase headings (design-doc L895, 913, 930, 946, 964, 980, 996, 1014, 1030, 1047).
- Design phases 2 and 3 merge into Phase 2.
- Design phase 3 "runs in parallel with phase 2" (design-doc L937), so the merge reorders no dependency.

### Claim 2: The direct-edge list (L44-53) governs, and matches each phase's Prerequisites
**Status**: VALIDATED
**Verification method**: extracted every `### Prerequisites` block with awk.
**Evidence**: every edge matches: 1→2; 2→3; 3→4; 3,4→5; 2,3,4,5→6; 6→7; 6,7→8; 7,8→9.

### Claim 3: The hard boundaries rest on spike records
**Status**: PARTIALLY VALIDATED
**Evidence**:
- S3 (design-doc L949-950) and S8 (design-doc L982-984) are cited correctly.
- The rung citation is wrong (H-2).

### Claim 4: Every AC is a runnable bash command with an `# Expected:` line, and fails on today's tree
**Status**: VALIDATED
**Evidence**: see Environment Verification. On a greenfield tree, failing today is close to trivial, so this says little about AC strength (Claim 5).

### Claim 5: Each AC proves the design criterion it names
**Status**: PARTIALLY VALIDATED, and INVALIDATED for the ACs listed under Gap G1.
**Evidence**: verifiers built a stub or wrong implementation for each such AC, and it still passed. Reproduced cases:
- V1-1: `check-private` always exits 0, yet all Phase 1 ACs pass.
- V2-7: AC 5's single fixed point.
- V3-7: AC 5 passes with no `test_collect.py`.
- V4-4.7: ACs 9-10 pass on stub rows.
- V6-2 and V6-3: the checkers print `OK` on wrong records.

### Claim 6: Each phase is self-contained, and its Required Changes cover its design phase
**Status**: PARTIALLY VALIDATED
**Evidence**:
- No design deliverable is missing outright.
- Contracts between phases are inconsistent in 13 places (Gap G2).
- Phase 9 has no cycle path for the later agent kinds (V6-10).

### Claim 7: Departures from the design are documented as Proposed readings, never silently fixed
**Status**: PARTIALLY VALIDATED
**Evidence**: departures that are stated as fact, or as a reading of an undefined term, are listed under Gap G3. Examples:
- V2-1: median instead of largest.
- V3-10: three identity fields.
- V5-11: the S9 fallback is narrowed.

### Claim 8: Current-state claims about this repository
**Status**: VALIDATED, with one count error.
**Evidence**:
- The tracked set is the six `.agentfactory/*.json` files, `.gitignore`, `LICENSE` and `README.md`.
- `.gitignore` has 40 lines; L37 is `pro-data/` and L40 is `IMPLREADME.md`.
- `models.json` holds 16 profiles, not 17 (V2-14).

### Claim 9: External facts (`$A`, `$S`, `$CC`)
**Status**: INCONCLUSIVE because of the containment limit.
**Evidence**:
- About 90 `$A/...:line` citations were cross-checked against `.designs/2/codebase-snapshot.md` and the investigation files. None was contradicted.
- One `$CC` fact conflicts between phases (V5-6, `--verbose`).

## Code Reference Verification

| Reference | Claimed | Actual | Status |
|---|---|---|---|
| `.gitignore` | 40 lines; L37 `pro-data/`, L40 `IMPLREADME.md` | identical (`git show HEAD:.gitignore`) | VALIDATED |
| `.agentfactory/models.json` (L717) | 17 profiles | 16 profiles; both named profiles present | INVALIDATED (nit, V2-14) |
| `.agentfactory/models.json` L30 (L2495) | the sub-agent routing key | `ANTHROPIC_DEFAULT_HAIKU_MODEL` | PARTIALLY VALIDATED (V4-5.5) |
| design-doc L937 (header cites L938) | "runs in parallel with phase 2" | the text is at L937 | PARTIALLY VALIDATED (H-1) |
| design-doc L917, L189-197 (header cites L921-928, L274-276) | S1/S2/S5 choose the rung | L274-276 is the S3 `sudo` fallback | PARTIALLY VALIDATED (H-2) |
| design-doc L108; data.md L189-191 | the pilot runs in a side cycle | identical | VALIDATED (Finding 0) |
| source.md L682-684; scale.md L131 | `screen-v1` compares the median saving with the "largest" baseline difference | the outline (L971) uses the median baseline difference | INVALIDATED (V2-1) |
| design-doc L50 (C-WE-H) | every dashboard page carries the claim limits and the repository list | the Phase 7 dashboard spec has neither | INVALIDATED (V5-3) |
| security.md L104-107 | cloud-provider selectors must be asserted absent | missing at L854, L857 and L993 | PARTIALLY VALIDATED (V2-9) |
| `$SK` `perfeval.py` L719, L727 (in-worktree copy) | raw tokens are recoverable from the IE-weighted parts | parts are rounded per step; grader sessions carry no per-part tokens | INVALIDATED (V5-4) |
| outline L893 (digest kind) against L1910 and L2279 | one digest kind | `sha256:<hex>` does not match `^[0-9a-f]{64}$` | INVALIDATED (V2-2) |
| outline L777 (`evals.l3.key`) against L1686 | a monitor edit changes the L3 identity | the monitor bytes are not a key input, so a cached L3 is reused | INVALIDATED (V3-4) |
| `$A/...`, `$S/...`, `$CC` (about 90 citations) | various | not readable under containment | INCONCLUSIVE |

## 5-Whys Logic Chain Review (here: the dependency chain and the hard boundaries)

| Link | Logical flow | Evidence support | Status |
|---|---|---|---|
| 1 \| 2 merge gate | The hooks, CI and ruleset must be on `main` before any other code is pushed | design-doc L911 supports it. No AC proves the hooks are installed (V1-3). | PARTIALLY VALIDATED |
| 2 \| 3 | The construction rung comes from S1, S2 and S5 | design-doc L917 supports it. The header citation is wrong (H-2). | VALIDATED (citation fix needed) |
| 3 \| 4 | The grader needs Phase 3's host fields and sealed diff | design-doc L484, L976; data.md L152 | VALIDATED |
| 4 \| 5 | Admission needs `graders.validate` | It does, but `Validation`'s fields are undefined (V4-4.2) | PARTIALLY VALIDATED |
| 5 \| 6 | The cycle runs only S8-proven environments | design-doc L982-984 supports it. With M13 lifted, the pilot moves into Phase 6 and the gate's stated reason is unchanged (L4375). | VALIDATED |
| 6 \| 7, 7 \| 8, 8 \| 9 | Deferrable increments, each with its own AC-INC row | design-doc L154-156 (the header cites L152-156, H-3) | VALIDATED |
| Phase 8 → Phase 3 back-reference | Phase 8 relies on Phase 3's `identity` voiding a missing or changed formula digest | Phase 3 never specifies that check (V3-6) | INVALIDATED |

## Environment Verification

**Environment tested**: this worktree. It is the factory container: Python 3.12.3 and git 2.43.0, with no container runtime (B1), no subscription token (B2) and no `pro-data`.

**Tests performed**:
1. **Every AC block and every single AC, re-run.** Each runs in a fresh clone of HEAD, extracted from L1-4283 by the GATE 0 extractor. The output went to `.jidoka-scratch/peer-review/env/`.
   - Result: 54 blocks and 108 ACs. Zero exited 0: 146 exited 1, 10 exited 127 and 6 exited 2.
   - The exit codes are identical to GATE 0's `2b-all.txt`.
2. **Original content intact.** The first 4283 lines have the same md5 as the committed outline, so the elevation append modified no existing content.
3. **Verifier reproductions.** All were run in scratch copies inside the worktree:
   - Python regex runs: V1-4 token grammar, V2-2 digest kind, V2-11 scrubber, V3-9 `gh`-call regex.
   - A unittest loader simulation: V1-1 and V3-7.
   - git worktree hook placement: V1-2.
   - Bare-remote HEAD: V2-3.
   - Statistics recomputed: V2-7, giving 0.2485 and 0.262.
   - jq and Python checkers run on synthetic records: V6-2, V6-3 and V4-4.7.
4. **Not testable here.** Every container-tier AC (needs B1 or B2), the `$A`/`$S`/`$CC` claims, and GitHub API behaviour (V1-6, V1-12).

## Falsification Attempts

Each attempt below disproved the claim it targeted:

| Attempt | Result |
|---|---|
| Can `check-private` be a no-op while every Phase 1 AC passes? | Yes. `-k` patterns are ORed, and `ran>=1` accepts one test (V1-1, reproduced). |
| Can a hook be installed where git never runs it? | Yes. In a linked worktree, `--git-dir` ≠ `--git-common-dir`, and the plain-repo tests cannot tell them apart (V1-2, reproduced). |
| Does the token grammar catch `acme-corp.`, `org/repo` and `bob@x.io.`? | No (V1-4, reproduced). |
| Does Phase 2's schema accept Phase 4's grade record? | No: `sha256:` is rejected (V2-2, reproduced). |
| Does the smoke AC match the planner? | No: the planner gives 3 slots and the AC expects `done=2/2` (V5-1, derived from L945-948). |
| Can a promotion AC pass with no held-out items ever admitted? | Yes. `condition=held_out_missing` prints `OK` (V6-2, reproduced). |
| Can AC 12 pass with no pilot at all? | Yes. `unpiloted` is accepted on tuning items (V6-3, reproduced). |
| Would a correct design-plan-impl output, this outline included, pass `graders.design_plan`? | No. Design References rows cite basenames, so "path exists" fails; 214 of the 449 table rows have no `Lines` cell in the stated form (V6-1, counted on this file). |
| Is the decomposition wrong: a missing design phase, or a forward dependency? | **Not disproved.** Every design phase maps, and every direct edge points backward. The one forward reference found is in an enum: V2-17, `held-constant:*` depends on Phase 3's file. |

## Gaps Identified

Five cross-cutting patterns cover most findings. A systemic fix per pattern is preferred over patching each finding.

- **G1. ACs that do not discriminate.** A wrong or stub implementation passes them. GATE 0 checked only "red on today's tree", which is trivial on a greenfield tree.
  - Findings: V1-1, V1-9, V2-5, V2-6, V2-7, V2-12, V3-7, V3-8, V3-20, V4-4.7, V4-5.10, V5-1, V5-18, V5-22, V6-2, V6-3, V6-5, V6-12.
- **G2. Contracts between phases that do not fit.**
  - Findings: V2-2, V2-10, V2-17, V3-4, V3-6, V4-4.2, V4-4.6, V4-5.3, V5-2, V5-5, V5-16, V6-8, C-1.
- **G3. Departures from stated design rules** presented as fact, or as a reading of an undefined term, without quoting the rule they change.
  - Findings: V2-1, V3-10, V4-4.3, V4-5.6, V4-5.8, V5-11, V5-15, V1-7, V6-4.
- **G4. Privacy and isolation wall.** The wall rests on mechanisms the ACs do not exercise end to end.
  - Findings: V1-2, V1-3, V1-4, V1-5, V1-6, V1-12, V2-9, V3-5, V6-6.
- **G5. Measurement validity (identity and `comparable`).** The list of held-constant fields is incomplete and wrongly scoped.
  - Findings: V3-1, V3-2, V3-3, V3-4, V3-6, and the `lanes` risk in Finding 0.

### Major findings (19)

| ID | Phase | Lines | Defect | Failure scenario | Correction | Status |
|---|---|---|---|---|---|---|
| V1-1 | 1 | L533, L545, L561, L577, L582, L593 | Multi-name `-k` ACs accept `ran>=1`, because the runner ORs patterns (L412) | `check-private` always exits 0 and 7 design-named tests are absent, yet every Phase 1 AC passes | Pin the exact `ran=N` per AC, or loop name by name. Add a direct AC that stages a canary and runs `check-private --staged`, expecting rc=1 and one `hit:` line | CONFIRMED (reproduced) |
| V1-2 | 1 | L387, L429-430, L504, L512, L560-564 | The hook tests use plain temp repos and a self-written stand-in for af's delegator, and doctor ignores the session's `core.hooksPath` | `hooks install` built on `--git-dir` lands in `.git/worktrees/<wt>/hooks`, which git never reads, so agent commits go unchecked while AC 6 is green | Test from a linked worktree. Assert the install path is `--git-common-dir`/hooks. Have doctor check the effective `core.hooksPath` delegates to it | CONFIRMED (reproduced; the af-delegator part is reasoned) |
| V1-3 | 1 | L596-604; L88, L644 | The design AC "No other code is pushed before this phase's hooks are installed" (design-doc L911) has no AC. AC 11 checks module names only | Phase 1 merges, the hooks are never installed, every Phase 1 AC passes, and Phase 2 agents commit with no local layer | Add a `[needs B3]` AC: `./evals hooks status` shows all three hooks installed. Make the 1\|2 gate require `hooks: ok` and `ruleset: ok` | CONFIRMED |
| V1-4 | 1 | L316-318, L358, L406 | `candidate_tokens` excludes `/`, so no token is ever path-shaped. Trailing punctuation stays attached to the token | Markers for `acme-corp` and `/home/op/prod-factory` miss "at acme-corp." and "…/prod-factory/notes." | Use a specified grammar: strip trailing punctuation, add a separate path tokenizer, make `--digest` refuse a literal the tokenizer cannot produce, and add one test per form | CONFIRMED (regex reproduced) |
| V1-5 | 1 | L290, L316, L460-465, L575 | The key file's encoding and minimum length are unspecified. CI writes the secret as text; AC 8 uses 32 binary bytes | A base64-stored secret gives CI different key bytes, so the keyed layer fails open in CI. An empty key is a valid HMAC key | Use 64 hex characters with `bytes.fromhex(strip())` and exit 2 otherwise. Add a `keycheck` digest line. Add empty-key and wrong-key tests | CONFIRMED (omission); the CI consequence is PLAUSIBLE |
| V1-6 | 1 | L294 against L373; header L118-120 | B5 is called "read-only", but `bypass_actors` is returned only with write access, and its absence fails closed | With the read-only token, every `doctor` and `run` exits 2 forever. With a writable token, the container can edit the very ruleset it verifies, and that residual is not stated | Name the exact permission, state the residual, and confine the credential to doctor's call; or record it as an operator decision | CONFIRMED (contradiction in the text) |
| V2-1 | 2 | L971 | `screen_v1` uses the median baseline-to-baseline difference. The requirement says "larger than the largest" (source.md L682-684; scale.md L131) | With differences 0.02, 0.03 and 0.30 and a candidate median of 0.27, the outline passes the candidate and the requirement fails it. `simulate_oc` then prints characteristics for the wrong rule | Keep "largest" (the maximum over items). Leave only the unit and the pairing as the proposed reading | CONFIRMED |
| V2-2 | 2 | L893 against L809, L1910, L2279 | The digest kind is `^[0-9a-f]{64}$`, but `runtime` returns `sha256:…` and the grade and event records carry it | Phase 4's `write_record` raises on `grader.image_digest`, or the kind is widened after trial records exist, without a version bump | Define the digest kind as `^sha256:[0-9a-f]{64}$`, or strip the prefix in `runtime` in one place, and align L1910 and L2279 | CONFIRMED (regex) |
| V3-1 | 3 | L1274, L1316, L1320-1323 | "start ≠ end gives void" is undefined when there is no `instance_end`. Rule 7 runs before rules 11, 12 and 14, which are exactly the paths with no `instance_end` | Hard-ceiling, task-escalation and PR-open trials become `void` instead of `finished`, and their slots end unresolved | Apply the start=end check only when `instance_end` exists. Otherwise compare the start digest with the requested digest (V3-6). Add a fixture test | CONFIRMED (spec ambiguity) |
| V3-2 | 3 | L1353-1355 against L1476, L1480, L1686, L1297 | The hold-constant list lacks posture and `sudo` state, the L3 or monitor version, `host_os` and `cpu_count`, though the text says comparisons across them are void | Posture A and B trials, or trials on two monitor versions, are compared as equal | Add these fields to `project_fields`, or delete the "never comparable" claims and state the residual risk | CONFIRMED |
| V3-3 | 3 | L1297, L1348-1358 | `comparable` checks fields "across all trials of a comparison", but `grade.image_digest` differs per item | Every multi-item comparison is void, or the check is weakened until it checks nothing | Scope each field as per-item or per-comparison. Add a two-item test that is not voided | CONFIRMED (by text) |
| V3-4 | 3 | L767, L777, L858 against L1583, L1686 | `evals.l3.key` = digest(L1, start_tree, formula, posture) leaves out the monitor's bytes. L767 says the build context holds `monitor.py` from Phase 3 on, but no step copies it | An edited monitor silently runs from a cached L3, so the identity no longer reflects the code that ran | Copy `monitor.py` in `l3_image`. Fold `sha256(monitor.py)` into the key and the posture digest. Add a test that editing the monitor changes the key | PARTIALLY CONFIRMED (key omission confirmed; the context half is stated only as intent) |
| V3-5 | 3 | L1477-1480, L1558, L1590 | With the `KEEP_SUDO=1` fallback the agent is root, yet only `managed-settings.json` is bound read-only | The agent can edit the monitor, its status file, its mirror, and the `managed-settings.d/` drop-ins | Bind those paths read-only from outside, or record the posture's weaker guarantees and make its trials non-comparable (V3-2) | CONFIRMED (deductive) |
| V3-6 | 3 → 8 | L1274, L1490 against L3916-3917 | Phase 8 relies on Phase 3's `identity` to void a missing or unequal formula digest. Phase 3 has no such rule and no enum value for it | A trial whose af omitted `formula_digest` (it is `omitempty`) passes as the candidate | Add to `identity.validity`: the start digest must be present and equal the requested digest, plus a `formula-digest-mismatch` enum value and tests | CONFIRMED |
| V5-1 | 6 | L2929 (AC 11) against L945-948 | The planner gives the smoke cycle 1 pass-1 slot plus 2 round-1 slots = 3, but the AC requires `done=2/2` | A correct implementation fails AC 11, or the planner gets special-cased | Expect `done=3/3`, or give side cycles a stated pass-1-only rule | CONFIRMED (derived) |
| V5-2 | 7 | L3131-3132, L3211-3212; Phase 6 L2741-2757 | From Phase 7 on, every non-baseline row needs a `[[row]]`, and the no_formula row is included. No Phase 7 file creates a prediction file with a no_formula row, and v1 files are not rewritten | `admit` returns `prediction-missing`, so the increment-2 cycle cannot open and ACs 10-11 fail | Ship `predictions/<increment-2 cycle>.toml` (v2) with candidate and no_formula rows, and say whether `next_rows` applies to side cycles | CONFIRMED (by text) |
| V5-3 | 7 | L3238-3264; tests L3312-3324 | C-WE-H (design-doc L50; ux.md L137) requires claim limits and the repository list on every dashboard page. `dashboard_data` has neither, and no test checks them | The leaderboard publishes no detectable-drop figure and no repository list | Add `claim_limits` and `repositories`, render them on every section, and test them | CONFIRMED |
| V5-4 | 6 | L2725, L2874, L2953 | `test_breakdown_reconciles_with_volume` asserts raw-token equality, but perfeval rounds each weighted part (perfeval.py L719) and gives grader sessions no parts (L727) | A correct implementation fails the test, or the test is weakened until it checks nothing | Reconcile per field (exact for output tokens), with a stated tolerance or grader exclusion; or reconcile on IE | CONFIRMED (code read; rounding reproduced) |
| V6-1 | 9 | L4069-4073, L4196, L4213 | `graders.design_plan` assumes a `Lines` grammar of `L12-40` and paths that exist. Real design-plan-impl output, this outline included, uses basenames, comma lists, `—`, `n/a` and `$A/` | A correct outline fails "path exists" on every Design References row, so the formula's trials always fail; or unparseable rows are silently skipped | Define the grammar from a real outline: comma ranges, non-citation tokens, placeholder prefixes counted apart, and basenames resolved against the design directory. Add a real fixture | CONFIRMED (counted on this file) |

## Errors Found

These are factual errors in citations and counts. None changes a design decision. All are CONFIRMED.
- **H-1** (nit): L938 → design-doc L937.
- **H-2** (minor): L921-928 and L274-276 → design-doc L917, L189-197 and L925.
- **H-3** (nit): L152-156 → L154-156.
- **V1-8** (nit): L172 labels design-doc L856 (gap 36, design phase 4) as rows 28 and 35.
- **V2-14** (nit): L717 "17 profiles" → 16.
- **V2-15** (nit): L755 cites the count to G8; it is at phase-1.md L124.
- **V3-21** (nit): L1297 (cites L832, the text is at L831); L1489 (L575 → L577); L1693 (L160-162 → L155-159); L1416 (`phase-5.md File 2` means outline Phase 5); L1409 (`cap_s: int` while `None` is passed).
- **V4-4.1** (nit): L2144 names a Phase 2 rename that does not exist.
- **V4-4.3** (nit): L2122's "not verdicts" is not in design-doc L886.
- **V4-5.5** (nit): L2495 cites models.json L30 for the wrong key.
- **V4-5.6** (nit): L2294-2296 overstates design-doc L547.
- **V5-21** (nit): L2851 (C-SEED-4 is L55); L2798 (api.md L43, L54); L3211 (DD L648 is ADR-029).
- **V6-11** (nit): L3577 (L506); L3532 and L4024 (`perfeval.py` L478-479); L3528 and L4000 (C21 L194); L3957 (L1053); `promotion-v1` (L1033); L3968 (L278-286); L4089; L4192 (label `refresh_api_max = 300` as unmeasured).

## Solution Assessment

**Proposed fix adequacy**: Partially adequate. The Required Changes are detailed, well cited and buildable phase by phase. The 19 majors and Finding 0 must be fixed before dispatch.

**Systemic**: Partly.
- The M13 lift is systemic: it deletes the second trial-running control plane and needs no per-case code.
- Most verifier corrections are local edits. For each gap pattern, the review requires the systemic form:
  - **G1**: the runner interlock below, not per-AC patches.
  - **G2**: one schema owner for each shared format, such as the digest kind or the `Validation` and `TrialOutcome` shapes, defined once in the phase that creates it and cited by every later phase.
  - **G3**: a departure ledger in the header. Every Proposed reading that changes a stated rule quotes the rule's line and is listed for the human outline review.

**Completeness**:
- Phase 9 has no path that opens a cycle for the later agent kinds (V6-10).
- AC-INC-4(vi), "appears on its own leaderboard", is never exercised end to end.

**Risk assessment**:
- The highest risk is a false sense of safety from green ACs: G1 means "all ACs pass" does not imply "the design's criteria hold".
- Next is the privacy wall (G4). Its failures cannot be undone once public (design-doc L610, T10).

### Enforcement Analysis

1. **Can the original failure still occur after this fix?** YES. The failure in question is an implementation that follows the outline but misses a design acceptance criterion, while its ACs pass.
   - V1-1: a no-op `check-private` passes every Phase 1 AC.
   - V2-7: a sizing function that ignores `p01` passes AC 5.
   - V6-2: a promotion stage that never admits held-out items passes AC 11.
2. **What type of enforcement does the fix use?**
   - [ ] Mechanical interlock (code prevents the action)
   - [x] Runtime guard (code detects and blocks at runtime): the AC commands and unit tests are executable checks.
   - [x] Instruction/configuration (relies on correct interpretation): many ACs bind only if the implementer happens to write the named tests (G1).
   - [ ] Advisory only (comments, docs, warnings)
3. **Enforcement Score**: **5/10**. The checks are executable, but their selectors and Expected values do not bind the behaviour they name.
4. **What would a mechanical interlock look like for this problem?**
   - **(a) Strict runner (Phase 1 File 10).** Make `./evals test` count each `-k` pattern that selects zero tests as a failure, so `failed>0` and the exit is non-zero. Print `ran` per pattern. Then a missing design-named test fails every AC that names it, now and in every later phase.
   - **(b) Exact counts.** Every AC that names tests passes one `-k` per name and pins `ran=<N>`, with N equal to the number of names. Module-wide selectors (`-k test_<module>`) are allowed only beside an exact count.
   - **(c) A negative control for each safety-critical rule.** Each must fail against a stub. Examples: a canary staged through `check-private` outside the unit tests; a `sha256:` record through `schema`; a hook committed from a linked worktree; `mcnemar_power(10, 0.40, 0.05) = 0.262`; a held-out-missing promotion record that must be rejected.
   - **(d) A stub run in the outline-quality gate.** Extend GATE 0's 2b check from "red on today's tree" to "red against a stub implementation". Each AC is run against a generated tree where every named function returns a constant and every named test is `pass`. An AC that is green there is rejected.

**GATE**: the Enforcement Score is below 7, so the Recommendation is "Needs revision" and includes interlocks (a)-(d).

## Final Verdict

**Root Cause Claim** (the decomposition, the dependency chain and the hard boundaries): **VALIDATED**. Three citation fixes are needed: H-1, H-2 and H-3.
**Solution Claim** (the Required Changes and ACs as an executable plan): **PARTIALLY VALIDATED**.
**Recommendation**: **Needs revision**. In order:
1. Apply the M13 lift (Finding 0; the revisions at L4386-4398).
2. Add the AC interlocks (a)-(d) above.
3. Fix the 19 majors in the table above.
4. Fix the minor findings and nits in the register below. The minors touch implementability; the nits are citations.

Phases 1-4 can be revised in parallel with the M13 lift, which affects only Phases 5, 6, 7 and 9.

## Reviewer Notes

- **Strengths**:
  - The citation discipline is high: 347 of 434 claims checked validated outright, and only 18 were contradicted.
  - Every Design References row was checked.
  - The direct-edge list and scope proportionality are sound.
  - The outline flags many of its own choices as Proposed readings. M13 itself was flagged, which is why the elevation gate could act on it.
  - Gotchas carry real investigation evidence.
- **Assembly hazard**: this Peer Review and the Architecture Elevation Assessment exist only in this assembled file, not in `.jidoka-scratch/outline/{header,phase-N}.md`. Running `.jidoka-scratch/outline/assemble.sh` would drop both. Revise the sources and re-append both sections, or edit this file directly.
- **Containment**: one verifier mistyped two Read paths outside the worktree. Both returned "File does not exist", so nothing outside was read or written. The coordinator's own `git -C` on the `$A` clone raised a containment alarm early in this step. After that, no file outside the worktree was touched.
- **Evidence files**: the per-verifier evidence is under `.jidoka-scratch/peer-review/verify-V{1..6}.md`, with the environment re-run under `.jidoka-scratch/peer-review/env/`. These files are untracked. This section is meant to stand alone without them.

### Register of minor findings (66) and nits (25)

| ID | Sev | Phase | Lines | Defect → correction | Status |
|---|---|---|---|---|---|
| H-2 | minor | header | L88-94 | Wrong citation for the rung gate → cite design-doc L917, L189-197, L925 | CONFIRMED |
| H-1 | nit | header | L67 | "design-doc.md L938" → L937 | CONFIRMED |
| H-3 | nit | header | L95 | "AC-INC row (L152-156)" → L154-156 | CONFIRMED |
| V1-7 | minor | 1 | L451-476, L647 | `check-private` never runs on macOS CI, although design-doc L898 and integration.md L315 require it, and L315 is wrongly listed as superseded → add a non-required macOS step, or record the deviation | CONFIRMED |
| V1-9 | minor | 1 | L520-521 | The "no af invocation" grep is evaded by `"af"` and `$AF` → use a non-word-bounded match; the tripwire test drives every subcommand | CONFIRMED (reproduced) |
| V1-10 | minor | 1 | L236, L259 | The image build uses cwd-relative `-f docker/control.Dockerfile docker/` and the shim never `cd`s → use `$ROOT/...`; add a test that calls the shim from a subdirectory | CONFIRMED |
| V1-11 | minor | 1 | L231-233 against L629 | The daemon-unreachable lane rule contradicts the gotcha → state one rule and test it | CONFIRMED |
| V1-12 | minor | 1 | L483-488, L463-465, L650 | The required check has no `integration_id`, and on `pull_request` the checker comes from the PR's own ref → pin the Actions app; use the base-ref checker and markers; or state both residuals | CONFIRMED (no `integration_id`); the exploit is PLAUSIBLE |
| V2-3 | minor | 2 | L770, L834-842 | The seed branch is never fixed, so `bare_remote_steps` fails when the seed is on `master` and `b=main` → `git init -b <default_branch>`, or assert the branch | CONFIRMED (git 2.43) |
| V2-4 | minor | 2 | L805, L812-814, L870 | `runtime` has no `network_connect`/`network_disconnect`, but the proxy needs two networks and rung B swaps networks → add both, with argv tests | CONFIRMED |
| V2-5 | minor | 2 | L1037-1044 | ACs 2-3 select whole modules → name the design tests (G1) | CONFIRMED |
| V2-6 | minor | 2 | L1019 against L1046-1049 | Five `test_plan` tests, including AC-2.3 (vi), are in no AC → add them, or run `-k test_plan` with an exact count | CONFIRMED |
| V2-7 | minor | 2 | L1051-1072 | ACs 5-7 pin only degenerate cases → add `mcnemar_power(10,0.40,0.05)=0.262`, one feasible `pairs_needed` case, and two noise fixtures that must differ | CONFIRMED (recomputed) |
| V2-8 | minor | 2 | L757, L882, L1026 | `test_web_tools_denied` has no positive control, and nothing places `.mcp.json` or the probe server → copy both in; assert they are listed without the managed file | PLAUSIBLE |
| V2-9 | minor | 2 | L854, L857, L993 | The billing checks omit the cloud-provider selectors that security.md L104-107 requires → add them, or prove they are unreachable | CONFIRMED (omission) |
| V2-10 | minor | 2 | L855 against L738, L826, L859, L987 | `assert_before_launch` calls `configs.admit`, against the plain-argument rule → use a pure `profile_key_refusals` helper | CONFIRMED |
| V2-11 | minor | 2 | L829-833 | The scrubber refuses hex colours and "GitHub.com" in prose, and no handler for `ScrubError` is named → case-insensitive removal, `(?<![\w&])#\d+\b`, and an admission reason | CONFIRMED (reproduced) |
| V2-12 | minor | 2 | L879, L1094-1103 | AC 12 never checks S1's `result`, and `rung` is ambiguous → require `result == "pass"`; define `rung` as the passing rung | CONFIRMED |
| V2-13 | minor | 2 | L990, L1145 | The `config_id` gotcha omits design-doc L565, which lists lineage fields as content-addressed → cite L565 beside L832 and api.md L224 | CONFIRMED |
| C-1 | minor | 2 | L1009 against L297, L305, L1995 | Phase 2 File 17 re-sets `repeats`, `lanes`, `max_attempts_per_slot` and `speed_gain_min`, which Phase 1 File 5 already writes. A repeated TOML key is a `tomllib` parse error, and Phase 4 guards this only for `c2_pass_threshold` → write "already present; do not add" for those four keys | CONFIRMED |
| V3-7 | minor | 3 | L1611, L1615, L1619 | ACs 3-5 pass with one stub per module, and AC 5 passes with no `test_collect.py` at all → name the tests with exact counts | CONFIRMED (simulated) |
| V3-8 | minor | 3 | L1622-1624 | AC 6 passes on placeholder data, including the outline's literal template key → assert key shapes, `af_checks` order and price keys | CONFIRMED (ran) |
| V3-9 | minor | 3 | L1298 | The `gh`-call regex misses quoted and absolute-path calls and flags text inside strings → use `shlex`, as L4094 does, and match argv[0]'s basename | CONFIRMED (reproduced) |
| V3-10 | minor | 3 | L1276, L1281, L1283 | Three silent departures from design-doc L123, L752 and data.md L102, L106 → mark each a Proposed reading and quote the rule (G3) | CONFIRMED |
| V3-11 | minor | 3 | L1211, L1259, L1287 | af's `intervention` step-record kind is ignored → list all seven kinds with fixtures | PLAUSIBLE |
| V3-12 | minor | 3 | L1389, L1401, L1662 | Watchdog nudges reset the stall clock, so the 300/600/900 s timeline cannot happen → exclude nudge turns from activity | PLAUSIBLE |
| V3-13 | minor | 3 | L1388, L1392, L1432, L1462 | The clean done path has no final mirror pass or teardown → stop agent processes, mirror, then write the status | PLAUSIBLE |
| V3-14 | minor | 3 | L1387, L1395, L1562 | It is ambiguous whether a transient API error tears the trial down, and two fault modes have no expected outcome → make only usage-limit and auth terminal; specify the outcome of every mode | PLAUSIBLE |
| V3-15 | minor | 3 | L1412-1416, L1554-1555 | `TrialOutcome` and the step that builds the trial record are unspecified → define both | CONFIRMED |
| V3-16 | minor | 3 | L1593 against L476; L1640-1648 | The new CI job duplicates Phase 1's ubuntu container step, and the isolation AC needs a token file → replace the step; use a dummy token, or label the AC B2 | CONFIRMED |
| V3-17 | minor | 3 | L1268, L1296, L1498 | `UnknownModelPrice` at trial time has no status mapping → map it to an explicit outcome and test it | PLAUSIBLE |
| V3-18 | minor | 3 | L1313-1344 | The subject-class and respawn vocabularies are not mapped onto the classifier rules → add both mapping tables | CONFIRMED |
| V3-19 | minor | 3 | L1453, L1466-1469, L1482 | Writing `sealed: true` contradicts the single no-clobber publish → keep `sealed` outside the archive | PLAUSIBLE |
| V3-20 | minor | 3 | L1503, L1536, L1549, L1606-1608 | The "all encodings" redaction test can pass without percent-encoding → use a secret with reserved characters; assert the three forms are distinct | CONFIRMED |
| V4-4.2 | minor | 4 → 5 | L1863-1867, L1901, L2262-2265 | `Validation`'s return shape is undefined, and the reference and probe may reuse one run id → define the fields; use consecutive `<n>` | PLAUSIBLE |
| V4-4.4 | minor | 4 | L1965-1969 | The `c2_project` fixture yields `no_tests`, not the asserted four-way result → have the agent diff edit `test_calc.py` | PLAUSIBLE |
| V4-4.5 | minor | 4 | L1801, L1875-1881 | Grade `n` is counted from records only, so a crash after the archive publish wedges re-grading → take the max over records and archives | PLAUSIBLE |
| V4-4.7 | minor | 4 | L2090-2108 | ACs 9-10 pass on stub rows and stub locks → assert non-empty classifiers, transitive locks and a real buildx line | CONFIRMED (ran) |
| V4-5.1 | minor | 5 | L2218 | The AC-8.5 retirement rule is assigned to Phase 7; it belongs to Phase 9 (design-doc L1052; L4090). V5-23 is the same finding | CONFIRMED |
| V4-5.2 | minor | 5 | L2348 against L2482 | Option B ownership: the sketch keeps root, the gotcha changes it → state one rule in both places | CONFIRMED |
| V4-5.3 | minor | 5 | L2278 against L1864 | The validation `reason` enum lacks `missing-test-group` and an L2-build failure → add both | CONFIRMED |
| V4-5.4 | minor | 5 | L2377, L2351-2356 | S8 runs once per repository but gates per `env_id` → run it per `env_id`, or gate per repository | PLAUSIBLE |
| V4-5.9 | minor | 5 | L2262-2263 | The start-tree check compares the commit object, not the working tree → also run `git diff --quiet <base> --` | PLAUSIBLE |
| V4-5.10 | minor | 4-5 | L2058-2088, L2409-2452 | Name-only ACs accept vacuous tests, and AC 8 accepts ids that are not content-addressed → add one content check per criterion | CONFIRMED (ran) |
| V5-5 | minor | 6 | L2669 | Stale reason: "`rules` may not import `identity`" (design-doc L458, L505-506) → drop the reason | CONFIRMED |
| V5-6 | minor | 6 | L2678 against L3057, L3163, L3423 | The canary argv omits `--verbose`, which Phase 7 states is required → add it | CONFIRMED (contradiction); the binary fact is INCONCLUSIVE |
| V5-7 | minor | 7 | L3130, L3143, L3211 | The one-factor rule has no baseline exemption → exempt the baseline row | CONFIRMED |
| V5-8 | minor | 6 | L2636; L393 | Parser defaults (`--repeats 3`) collide with "a different value on an open cycle is refused" → make the defaults `None` | CONFIRMED |
| V5-9 | minor | 6 | L2733, L2808 | `perfeval CYCLE AGENT` has no rule for which trials form the view (design-doc L852) → add `--config`, defaulting to the current best | PLAUSIBLE |
| V5-10 | minor | 6 | L2731, L2736 | Transcripts are placed where the skill does not look → place them under `$HOME/.claude/projects` in the analysis container | PLAUSIBLE |
| V5-11 | minor | 6 | L2739-2740 | The S9 fallback is narrowed to a refusal (design-doc L754; integration.md L215 option B) → implement the merged-report fallback, or mark it a Proposed reading | PLAUSIBLE |
| V5-12 | minor | 7 | L3167-3169, L3187, L3190, L3214 | The no_formula stream-json stdout has no home inside the container → write it to a root-readable file there | PLAUSIBLE |
| V5-13 | minor | 7 | L3262; L2858 | Private-bundle presence needs a `$EVALS_PRO_DATA` stat that the Phase 6 test forbids → name both allowed existence checks | PLAUSIBLE |
| V5-14 | minor | 7 | L3238-3262 | Side cycles are not excluded from trends (api.md L72-73) → read only `cycle_kind == "main"` | CONFIRMED |
| V5-15 | minor | 7 | L3143 | `next_rows` drops the held-quality condition (scale.md L209) and the planted arm → add both | PLAUSIBLE |
| V5-16 | minor | 6-7 | L2702 against L3031 | Phase 6 renders a label that Phase 7 treats as superseded → one reading in both phases | CONFIRMED |
| V5-17 | minor | 6 | L2589, L2621, L2914 | Projection is specified only as a console format → add `plan.project(...)` and a unit test | PLAUSIBLE |
| V5-18 | minor | 7 | L3370-3372 | AC 6 cannot tell a parser from a two-regex grep → add positive and negative fixtures | PLAUSIBLE |
| V5-19 | minor | 6 | L2833 | The shim's exit-1 → 2 mapping also catches a harness crash → probe the daemon first, or catch all exceptions and exit 3 | PLAUSIBLE |
| V6-2 | minor | 8 | L3880-3892 | AC 11 passes on a `held_out_missing` rejection → reject that condition; require non-empty item lists | CONFIRMED (reproduced) |
| V6-3 | minor | 9 | L4252-4253 | AC 12 accepts `unpiloted` on tuning items → allow it only for sealed or held-out items | CONFIRMED (reproduced) |
| V6-4 | minor | 9 | L4107-4110 | Two different clearing rules for the refusal hook (design-doc L1059) → state one rule; add clear and do-not-clear tests | CONFIRMED (`underpowered` status at L4099) |
| V6-5 | minor | 8 | L3806-3810, L3876-3878 | S10 passes without a formula candidate, and AC 10 may read a stale record → require a formula controller; check `ended_at` | CONFIRMED (by text) |
| V6-6 | minor | 8 | L3769-3780, L3858-3860 | AC 7's merge grep misses a GraphQL `mergePullRequest`, and the endpoint allow-list is untested and its scope unclear → extend the pattern; add an allow-list test; scope it to delivery | CONFIRMED (grep bypass); the scope part is PLAUSIBLE |
| V6-7 | minor | 9 | L4166-4169, L4122 | Refresh runs "at run start", so a resumed cycle mines again and re-creates `refresh.json` → run it once, at cycle open | CONFIRMED (by text) |
| V6-8 | minor | 8 | L3775-3781 against L3131-3133, L3143, L3211 | Run 2's rows are unstated against `next_rows` and the per-row prediction rule → state the row set; write a `[[row]]` for each row | CONFIRMED (by text) |
| V6-9 | minor | 9 | L4266, L4022-4045, L4140-4141 | The design-v7 governance-read contingency has no build path → build the `design` profile and route it, or drop design-v7 from increment 4 | PLAUSIBLE |
| V6-10 | minor | 9 | L4228-4250 | AC-INC-4(vi) "own leaderboard" has no end-to-end AC and no cycle path for the later kinds → add both | PLAUSIBLE |
| V1-8 | nit | 1 | L172 | A row label (gap 36) — see Errors Found | CONFIRMED |
| V1-13 | nit | 1 | L340, L574 | AC 8 over-claims day-one coverage, and `pending` has no expiry → reword; once the pin exists, a missing list exits 2 | CONFIRMED |
| V2-14 | nit | 2 | L717 | 16 profiles, not 17 | CONFIRMED |
| V2-15 | nit | 2 | L755 | Count cite → phase-1.md L124 | CONFIRMED |
| V2-16 | nit | 2 | L983-984 | The sixth allowed key is uncited → cite design-doc L826 | CONFIRMED |
| V2-17 | nit | 2 | L903 | The enum depends on Phase 3's `hold-constant.json` → Phase 3 adds those members, with a version bump | CONFIRMED |
| V3-21 | nit | 3 | several | Citation slips — see Errors Found | CONFIRMED |
| V3-22 | nit | 3 | L1386, L1444, L2950 | Rotated step logs `*.jsonl.1` are outside the mirror and `collect` globs → use `steps/*.jsonl*` | PLAUSIBLE |
| V4-4.1 | nit | 4 | L2144 | A nonexistent rename — see Errors Found | CONFIRMED |
| V4-4.3 | nit | 4 | L2122 | Verdict half of the claim is uncited — see Errors Found | CONFIRMED |
| V4-4.6 | nit | 4 | L1717, L1910-1911, L1920 | `cpu_count` is listed but absent from the sketch, and `host_arch` is an id in Phase 3 but an enum in Phase 4 → one definition | CONFIRMED |
| V4-5.5 | nit | 5 | L2495 | Wrong key cited — see Errors Found | CONFIRMED |
| V4-5.6 | nit | 5 | L2294-2296 | Overstates design-doc L547 — see Errors Found | CONFIRMED |
| V4-5.7 | nit | 5 | L2155-2157 | Prerequisites omit operator answer 4 (design-doc L987) | CONFIRMED |
| V4-5.8 | nit | 5 | L2466-2468 | AC 12 is stricter than AC-3.8 without saying so → label it, or drop the clause | CONFIRMED |
| V5-20 | nit | 7 | L3243 | Missing escape sequences in the embedded JSON | CONFIRMED |
| V5-21 | nit | 6-7 | L2798, L2851, L3211 | Citation slips — see Errors Found | CONFIRMED |
| V5-22 | nit | 6 | L2859, L2897-2900 | `test_claim_limit_exact_mcnemar` is gated by no AC → add it | CONFIRMED |
| V5-24 | nit | 7 | L3175-3176 | `template_digest` takes no configuration argument → add `cfg`, or define the template | CONFIRMED |
| V5-25 | nit | 6 | L2648 | Reconcile of `sealed`/`destroyed` assumes no grade exists → check for grades first | PLAUSIBLE |
| V6-11 | nit | 8-9 | several | Citation slips — see Errors Found | CONFIRMED |
| V6-12 | nit | 8-9 | Phase 8 AC 6, Phase 9 AC 6 | Two ACs count a test that already passes before the phase → name the extension as a test of its own | CONFIRMED |
| V6-13 | nit | 8-9 | L3881-3886, L4243-4253 | Container-tier ACs need a host `gh` and `jq` that the blockers don't name → list them, or run them in the control image | PLAUSIBLE |
