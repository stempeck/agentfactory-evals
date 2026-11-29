# Architecture Elevation Assessment

**Date**: 2026-11-29
**Target**: /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/.designs/2/source.md
**Mode**: advisory
**Verdict**: Frame-lift required

**The concern interrogated.** Trial attribution: a trial's score must be caused by the
configuration under test and by nothing else. The source carries it as a per-threat list (C-T-0 to
C-T-17, each "fixed across every trial or recorded per trial"), plus AC-3.7 (hindsight), AC-1.3 (no
real repository), AC-6.2 (transcripts copied out before deletion) and AC-8.1 (the improvement step
blind to held-out results).

**Path shorthand.** `$A` = `/home/dev/projects/agentfactory` (af source, the build installed here).
`$S` = `/home/dev/af/agentfactory-evals/.agentfactory/store/formulas`.
`$SK` = `/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent`. Every `file:line` below was
read in this session unless it says "snapshot".

**This repository holds no code**, so a "deletion" below is a control the design would otherwise have
to build (the "Requires" column of verification.md), not an existing line.

## Phase 0 — Concerning Abstractions

| Abstraction | file:line | Would removal eliminate the concern? (YES/NO + why) | Simpler system lacking this pattern |
|---|---|---|---|
| The long-lived factory as the place runs happen: one factory root per repository, whose state outlives every run | `$A/USING_AGENTFACTORY.md:805-807`; state constructors `$A/internal/config/paths.go:13-39`, `:72`, `:82` | **NO for the whole concern, YES for its carried-state part.** Removed, nothing written by trial N exists for trial N+1 inside the container: C-T-1, the learned-data half of C-T-2, two of the four channels of C-T-16 (earlier output, earlier telemetry), the "earlier trial output" clause of AC-3.7, the deletion race of AC-6.2 and the results channel of AC-8.1 stop being questions. C-T-4 to C-T-12, C-T-14, C-T-15 and C-T-17 remain, and so does provider-side state (load, C-T-7). | The SWE-bench harness grades each diff "in a fresh container, not the agent's", from an image that already holds the repository at its starting commit (snapshot section 8a). A brand-new factory has the same property: `$A/quickdocker.sh:600-608` creates one with no bind mount by default, so its vault, telemetry and transcripts are container-local |
| The vault as durable state that every teardown path must spare | `$A/internal/config/paths.go:64-72` (placed outside worktrees and agent directories for that reason); `$A/internal/cmd/reset.go:34-36` (`--reset` reports the vault "NOT touched") | NO alone. af has no verb that empties it: the verbs are add, list, show, graduate, expire, pin, unpin, import, export, status, check (`$A/internal/cmd/memory.go:103-208`). In a reused factory C-T-1 is met only by the harness deleting files inside af's own tree | same as row 1 |
| The learned-data cache | `$A/internal/telemetry/rebuild.go:10-16`; rebuilt from the step records at every step close and by `af telemetry rebuild` (`:27-28`, `:84`) | NO alone. Clearing the cache without clearing the records is undone at the next step close; the records are also what AC-6.2 must keep | same as row 1 |
| One git object store shared by every worktree of a factory | `$A/internal/worktree/worktree.go:505` (`git worktree add`); removal deletes only the worktree's own branch (`:749`, `:779`) | NO alone. Branches the agent creates and remote-tracking refs of what it pushed are untouched by those lines; this is the "refs created after the starting commit" channel of C-T-16 | same as row 1 |
| The GitHub issue as the carrier of the task | `$S/fable-implement.formula.toml:146-150` | NO: only the intake read goes. Step `load-context` accepts four input forms; the third and fourth are a problem file path and inline requirements (L149-150), both classified MODE=issue. The pull-request leg stays (`gh pr create`, L1292) | SWE-bench rows carry the task as text in `problem_statement` (snapshot section 8a) |
| The profile name as the label of what ran | tracked `.agentfactory/models.json` (snapshot section 6c) | NO. It removes one mislabel (C-T-2) only | `af` already records what ran on the run's own records: `$A/internal/cmd/sling.go:835-862` |

No abstraction's removal eliminates the concern as a whole, so the verdict cannot be "Frame
artificial". Row 1 is carried forward as Candidate 0 for the part it does eliminate.

**Correction to the snapshot.** Its superseding fact 8 says no plain-text mode was found. The
formula has two (L149-150, above). MODE has two values, but MODE=issue covers four input forms.
C-T-12's open question ("Whether the formula accepts a task as plain text instead is not known") is
answered: it does.

## Ownership Map

Policy: what must be equal, clean or recorded for two runs to be comparable.

| Layer | Location (file:line) | Enforcement | Policy carried |
|---|---|---|---|
| af comparator | `$A/internal/cmd/telemetry_compare.go:365-385`; verdict voided at `:738-747` | runtime (voids) | 16 checks: distinct ids, arm size, formula, completion, steps closed, coverage, af commit, model (`:374`), host version, checkout commit, input digest, attestation, base commit, digest, posture, nesting |
| af run record, start | `$A/internal/cmd/sling.go:835-862` | recorded | formula digest, af version and commit, tokenomics state, checkout commit, input digest |
| af run record, end | `$A/internal/cmd/done.go:706-720` | recorded | `instance_end`; the formula is hashed again, so an edit inside a run shows as two digests |
| af host version | `$A/internal/telemetry/event.go:293`; set from the harness version at `$A/internal/cmd/startup_cost.go:231` | recorded | Claude Code version |
| af sling | `$A/internal/cmd/sling.go:115`, `:205-216` | runtime (rejects a malformed digest) | the caller's attestation of frozen inputs |
| af sling | `$A/internal/cmd/sling.go:700-706` | runtime (refuses) | one active formula per agent workspace (C-T-14) |
| af worktree cap | `$A/internal/worktree/worktree.go:475-481`; default 4 at `$A/internal/config/config.go:130`; 8 in the tracked `factory.json` (snapshot section 6c) | runtime | lanes per factory (C-T-14) |
| af reset | `$A/internal/cmd/reset.go:16-88` | runtime | cleans beads, the worktree, `.runtime`, the checkpoint; spares the vault (`:34-36`); does not name telemetry, the formula store or transcripts |
| af vault injection | `$A/internal/cmd/memory.go:1115-1122` (SessionStart hook entry) | none for emptiness | C-T-1 has no owner inside af |
| af tokenomics | state derived at `$A/internal/cmd/telemetry_attribution.go:68-78`; effort selection `$A/internal/cmd/tokenomics_admission.go:530-531`; boundary relaunch `:719` | runtime switch, recorded on `instance_start` | C-T-2 |
| af improvement hook | `$A/internal/cmd/improvement.go:30-36`, `:94` | runtime switch | C-T-3; the hook edits the factory's store copy of the formula |
| af fidelity gate | `$A/internal/cmd/fidelity.go:93-94`; grader launch `$A/internal/cmd/install_hooks/fidelity-gate.sh:287`; log `:302`; mail `:343` | runtime switch, recorded | C-T-4 |
| af watchdog, recovery | `$A/internal/cmd/watchdog.go:118-119`; log path `$A/internal/cmd/recovery.go:272` | configuration, recorded | C-T-5 |
| af Claude Code pin | `$A/quickstart.sh:547`, `:1767`; `$A/internal/cmd/harness_window.go:152` | mechanical within one install | no self-update inside a factory (C-T-17) |
| Formula text | `$S/fable-implement.formula.toml:310-316` | instruction | the push to the default branch (C-T-13) |
| Formula text | `$S/fable-implement.formula.toml:1286-1292`, `:1309-1319` | instruction | pull request opened on `origin`; the closing-reference check and the lock run only when the bead holds an issue link |
| Skill text | `$SK/SKILL.md:17-21` | instruction | never run `claude` in the factory environment (it can purge transcripts); never run `af` outside it |
| This repository | `.gitignore:37`, `:40` (snapshot section 2) | mechanical for `git add` only | private data stays untracked |
| Fast mode | no site. `grep -rnE 'FAST_MODE([^L]\|$)\|fast_mode\|fast mode\|fastMode'` over `$A/internal`, `$A/cmd`, both bootstrap scripts and the `USING_*.md` guides, tests excluded, returns nothing | none | AC-4.2 has no owner inside af |

**Duplicated ownership (flagged).**

1. *The hold-constant list would have two owners.* `compareChecks` owns it for af; C-T-17 asks the
   harness to apply "the same list". The af verb cannot be reused: it voids on a model difference
   (`telemetry_compare.go:374`) and on a short arm (`:432`). Candidate 2 gives the list one data
   owner.
2. *"What a clean start is" would have N owners.* af's reset owns four locations and deliberately
   spares a fifth; a harness scrub would own the rest: vault, step records, learned cache, formula
   store, `~/.claude/projects`, the shared object store, and the home-level build caches, which sit
   outside every worktree (`/home/dev/.cache/go-build` and `/home/dev/go/pkg/mod` exist on this
   machine, checked with `ls -d`). Candidate 0 reduces the owners to one.

## Elimination Candidates

| # | Candidate | Altitude | Target boundary | Invariant carried | Deletion ledger | Addition ledger | Category eliminated? | Subtraction gate |
|---|---|---|---|---|---|---|---|---|
| 0 | **A trial's start state is constructed, never cleaned.** One factory per trial, started from an immutable image and removed after its raw bundle is verified; one throwaway repository per trial, created from the item's starting commit | abstraction removal | the container image the project builds (AC-1.2), in the way `$A/quickdocker.sh:600-608` starts a factory from `agentfactory-base` (`:44`); the per-trial repository on the throwaway owner | nothing a trial can write is readable by a later trial | (a) vault clear and verify-empty (verification.md C-T-1); (b) learned-data clear and its ordering against record copy-out (C-T-2); (c) telemetry clear and clean-workspace controls (C-T-16); (d) `af sling --reset` between trials and its failure paths (`reset.go:45-57`); (e) slicing shared `steps/<agent>.jsonl` and shared `~/.claude/projects` into per-trial bundles by instance id (AC-6.2); (f) a held-out filter over a shared factory (AC-7.1, AC-8.1); (g) restoring the store copy of a formula between interleaved formula versions (AC-4.1 with C-T-7); (h) remote reset between trials (C-T-13) | (1) image build keyed by af pin, Claude Code version and item environment, with the image digest as an identity field; (2) per-trial container lifecycle: create, inject credential, run, copy out, verify, remove; (3) a merged multi-trial view for `/perfeval-agent`: `--steps-log` takes one path and `--transcripts` repeats (`$SK/SKILL.md:39-45`); (4) per-trial repository create and remove | **YES.** "Is residue from an earlier trial present?" stops being a runtime decision for every in-container channel | **PASS** (dimension 2; dimension 1 also, 8 against 4) |
| 1 | **Two GitHub credentials with disjoint reach.** The trial container holds one that reaches only the throwaway owner; the AC-7.7 delivery step holds another and never runs in a trial container | handle separation | the token mounted into the trial container | a trial cannot write to a real repository whatever it runs | the pre-launch check that refuses a real repository URL (verification.md AC-1.3 evidence); run-time confinement of `gh` (verification.md C-T-16) | a second GitHub identity or scoped token [UNVERIFIED: token types and their scoping were not checked]; a preflight asserting the trial token is refused by `stempeck/agentfactory` and `stempeck/agentfactory-evals` | **YES.** AC-1.3 moves from detect-and-block to impossible | **PASS** (dimension 2) |
| 2 | **Identity is read from the run, never from the request.** Every identity field the system under test reports is projected from its own records; one function compares them; a mismatch with the requested configuration voids the trial | single interface method | the record fields at `sling.go:835-862`, `done.go:706-720`, `event.go:293`, and `effort_level` on `session_start` and `step_end` (snapshot section 6a) | the label on a row is what ran | a harness-side identity block written at launch from configuration; a second hold-constant list (ownership flag 1) | none beyond the record parsers C-SEED-1 already requires | **YES.** "Configured, but did it run?" becomes one comparison | **PASS** (both) |
| 3 | **The task travels as text, not as an issue on the remote.** The task string given to `af sling --agent` (snapshot section 4) is the inline form of L150 | abstraction removal | `$S/fable-implement.formula.toml:149-150` | intake reads nothing from the network | per-item issue creation; the live `gh issue view` at intake (L147-148); issue-number bookkeeping | none | **YES** for intake hindsight through live issue state | **PASS** (both) |
| 4 | Keep `pro-data/` and the raw store outside the checkout | handle separation | the one setting of C-SEED-6 | a tracked path can never hold private material | nothing: the pre-push marker check is itself a requirement (C-SEED-5) | a second location to configure | NO | **FAIL**; also declined by C-DEC ("`pro-data/` in the checkout, git-ignored") |
| 5 | Use `af telemetry compare` as the comparator | single interface method | `telemetry_compare.go:365-385` | one owner of the list | the harness comparator | changes to af | NO | **FAIL**: the verb voids on a model difference (`:374`), which is the comparison the source asks for, and changing it is an af change (AC-1.1) |

## Self-Challenge

### Candidate 0 — start state constructed, never cleaned

| # | Question | Rejection succeeds? | Grounding provided | Grounding passes? |
|---|---|---|---|---|
| Q1 | Boundary exists in the topology? | NO | A factory is created by `docker run` from one image with container-local state (`$A/quickdocker.sh:600-608`; the only mounts are opt-in, `:562`, `:582`). The source already requires "a container the project creates" (AC-1.2) and expects re-creation (C-SEED-8). af itself must "not assume the container was built by our `quickdocker.sh`" (ADR-019, L57-59) | YES |
| Q2 | Runtime supports the invariant? | NO | The documented bootstrap (`$A/quickdocker.sh:645-717`, ending in `af install --init` at `$A/quickstart.sh:1802-1803`) yields an empty vault and no records by construction. A subscription token is injected by environment (snapshot section 8b). `af telemetry report` is computed from local records (snapshot section 4), so a fresh container from the same image can serve a stored cycle (AC-6.3). **Two points are not proven here and need a spike before build:** that a factory image taken after bootstrap starts cleanly in a new container, and that an af-launched session runs unattended in a home directory that has only the token [UNVERIFIED, both; no container runtime on this machine, snapshot section 5]. Neither blocks the invariant: without the image, the bootstrap runs per trial ("a few minutes", `quickdocker.sh:714`) | YES, with the spike as a carried obligation |
| Q3 | ADR or operator decision declines it? | NO | ADR-019 forbids an **af change** from requiring re-creation of an **existing** factory; its Scope "does not constrain what a brand-new container is created with" (L70-79). The harness changes no af code and each trial factory is new. ADR-022 (L26-48) makes the vault durable by design; a new factory per trial meets C-T-1 without deleting from a live vault. ADR-015 (L58-115) makes the store copy the formula a factory runs; a formula version becomes an input of construction. C-DEC and C-ENV say "its container" in the singular about where `pro-data/` may be copied, not about how trials run | YES |
| Q4 | Worse defect class? | NO | Considered and not worse: (i) a bundle lost if a container is removed first: removal is ordered after bundle verification, and a trial without a bundle is invalid and re-run (C-T-6); (ii) an image that captures a credential or account id if taken after login: build before login, inject at run, never push the image (AC-6.4); (iii) cold build caches in every trial: equal for every row, and it removes a bias the reused factory has, where AC-2.4 puts the baseline first on every item and later rows inherit warm home-level caches [UNVERIFIED size of effect]; (iv) per-trial start cost: wall-clock of the cycle, which AC-2.2 ranks below a true baseline | YES |
| Q5 | Outside the concern's domain? | NO | It stays inside AC-1.2's container and the C-T list; it touches no af source (AC-1.1) and no production system (AC-1.3) | YES |

All five rejections fail.

**What the invariant demands on the remote.** A throwaway repository reused across trials keeps
earlier trials' pull requests, which are earlier trial output (AC-3.7) [UNVERIFIED: that a pull
request cannot be deleted]. So the repository is per trial. Earlier trials' repositories under the
same owner must also be unreadable to the next trial: removed after collection, or outside the trial
token's reach. This joins Candidate 0 to Candidate 1.

**Fallback boundary if the image spike fails:** the same invariant at the directory boundary, by
restoring the factory root and the home directory from a snapshot inside one container. It leaves
long-running processes and the telemetry backend's own data in place (`telemetry.json` endpoint,
snapshot section 6c), so it is the weaker form.

### Candidate 1 — two credentials with disjoint reach

| # | Question | Rejection succeeds? | Grounding provided | Grounding passes? |
|---|---|---|---|---|
| Q1 | Boundary exists? | **YES** | One identity exists, with admin on both real repositories (snapshot section 7c); the af bootstrap asks for a token "with repo and read:org scopes" (`$A/quickdocker.sh:18`). A second identity or a narrower token has to be created by the operator, outside this repository | YES |
| Q2 | Runtime supports it? | NO | The af bootstrap logs `gh` in with whatever token it is handed (`$A/quickdocker.sh:29`, `:625`), so which token a trial container holds is the creator's choice | YES |
| Q3 | Declined? | NO | AC-1.3 and AC-7.7 together ask for exactly this split (verification.md, reading 1) | YES |
| Q4 | Worse defect class? | NO | One caution: a trial of a private item pushes private source to the throwaway owner. C-WE-G says such items "run only on the operator's machine"; whether a private throwaway repository satisfies that is the operator's call | YES |
| Q5 | Outside the domain? | NO | | YES |

One rejection counts (Q1): offered, and it needs an operator action.

### Candidate 2 — identity read from the run

| # | Question | Rejection succeeds? | Grounding provided | Grounding passes? |
|---|---|---|---|---|
| Q1 | Boundary exists? | NO | Fields exist at the cited lines | YES |
| Q2 | Runtime supports it? | **YES, in part** | Request speed is visible only as an OpenTelemetry attribute (snapshot fact 15), not on a step record; item, trial number and image digest are the harness's own. `instance_end` was not observed in this factory (snapshot fact 14) | YES |
| Q3 | Declined? | NO | C-T-2 and C-T-17 ask for it | YES |
| Q4 | Worse defect class? | NO | A void trial is re-run, never scored (C-T-6) | YES |
| Q5 | Outside the domain? | NO | | YES |

One rejection counts in part (Q2): offered, with the named fields as exceptions that keep their own owner.

### Candidate 3 — the task as text

| # | Question | Rejection succeeds? | Grounding provided | Grounding passes? |
|---|---|---|---|---|
| Q1 | Boundary exists? | NO | L149-150 | YES |
| Q2 | Runtime supports it? | NO | With no issue link in the bead, the delivery block sets a plain closing line (L1291), still opens the pull request (L1292) and skips the self-check and lock (L1309-1319) | YES |
| Q3 | Declined? | **YES** | C-T-12: "each item needs an issue there". The sentence was written with the plain-text question open, but C-0 makes the file the source of truth, so dropping the issue needs the operator's word | YES |
| Q4 | Worse defect class? | **YES, in part** | The trial then runs a branch of `load-context` and of delivery that issue-driven work does not take; a problem file placed in the worktree could enter the agent's diff and distort the scope measure (C-WE-C item 3), so the inline form is the safe one | YES |
| Q5 | Outside the domain? | NO | | YES |

Two rejections count: offered as a question for the operator, not adopted.

## Verdict

**Frame-lift required**, for the carried-state part of the concern. The source's frame stands: no
abstraction's removal makes trial attribution disappear, and the threats that are not carried state
(C-T-4 to C-T-12, C-T-14, C-T-15, C-T-17) keep the per-threat controls the source prescribes.

**Required (Candidate 0).** The design states one invariant, "nothing a trial can write is readable
by a later trial", and meets it by construction: a factory per trial from an image, a throwaway
repository per trial. The reason it is required and not a preference: the list of places a factory
keeps state belongs to another project and moves with each af pin (`$A/internal/config/paths.go:13-82`
is its inventory today), af offers no verb for two of the clears the source demands (vault, learned
data), and C-T-16 records that the leak list was found one leak at a time. A scrub is a deny-list
over that open set; construction is an allow-list of image plus item inputs. The design must carry
the Q2 spike as its first build step and name the directory-boundary fallback.

**Offered.** Candidate 1 (disjoint credentials) makes AC-1.3 impossible to breach but needs the
operator to create an identity. Candidate 2 (identity from the run's records) gives the hold-constant
list one owner, with request speed and the harness's own fields as exceptions. Candidate 3 (task as
text) is feasible in the formula as shipped and conflicts with the wording of C-T-12; it goes to the
operator as a question.

**Rejected.** Candidate 4 (C-DEC fixes where private data lives, and nothing is deleted).
Candidate 5 (`af telemetry compare` voids the comparison the source asks for).
