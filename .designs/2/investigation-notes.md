# investigation-notes.md — issue 2

## Main-context verification of the elevation verdict

`elevation_assessment.md` returned **Frame-lift required** (Candidate 0: a trial's start state is
constructed, never cleaned). Before acting on it, each claim the verdict rests on was checked in
the main context on 2026-11-29 against the agentfactory source clone
(`$A` = `/home/dev/projects/agentfactory`, the build installed here) and the installed formula
(`$S` = `/home/dev/af/agentfactory-evals/.agentfactory/store/formulas`). All seven hold.

| # | Claim the verdict rests on | Command run | Result |
|---|---|---|---|
| 1 | `af sling --reset` spares the memory vault | `sed -n '30,38p' $A/internal/cmd/reset.go` | CONFIRMED. L36 prints "memory vault NOT touched by --reset". |
| 2 | `af memory` has no verb that empties the vault | `grep -nE 'Use: +"' $A/internal/cmd/memory.go`; `grep -ciE 'Use: +"(clear\|delete\|purge\|wipe\|reset\|rm)'` | CONFIRMED. Eleven verbs (add, list, show, graduate, expire, pin, unpin, import, export, status, check at L103-208); 0 clearing verbs. |
| 3 | The learned-data cache is rewritten from the step records at every step close, so clearing the cache alone is undone | `sed -n '8,30p;80,86p' $A/internal/telemetry/rebuild.go`; callers of `writeLearnedDigests` | CONFIRMED. `rebuild.go:27-28` names two writers, "one at af done's step close and one behind af telemetry rebuild"; `telemetry_digest.go:155` (step close) and `:173` (rebuild) both call `writeLearnedDigests`, which calls `RebuildLearnedDigests` at `:78`. |
| 4 | The inventory of where a factory keeps state belongs to agentfactory | `awk 'NR>=13 && NR<=82 && /^func /' $A/internal/config/paths.go` | CONFIRMED. 27 path constructors between L13 and L82, covering config, telemetry, statusline, hooks, store, formulas, plugins and the memory vault. The learned-data cache is deliberately not in that file (`rebuild.go:19-22`), which strengthens the point: the list is open. |
| 5 | A new factory container has container-local state unless a mount is asked for | `grep -nE '^docker run\|if .*(AF_MEMORY_HOST_DIR\|AF_CODEX_HOST_DIR)' $A/quickdocker.sh` | CONFIRMED. `docker run` at L600; the vault mount (L580) and the Codex mount (L594) are each inside an `if` on an environment variable. |
| 6 | ADR-019 does not forbid creating a new container per trial | `sed -n '57,59p;70,79p'` on `ADR-019-no-container-recreation.md` | CONFIRMED. Its Scope applies to capabilities that target an **existing** factory, and ends: "It does not constrain what a brand-new container is created with at first `docker run`." |
| 7 | `af telemetry compare` cannot be the comparator, because it voids when the two arms differ in model | `sed -n '365,385p' $A/internal/cmd/telemetry_compare.go` | CONFIRMED. `compareConstantCheck(compareCheckModel, …)` at L374 is one of 16 checks. |

**Correction the assessment makes to the snapshot, also confirmed.** `sed -n '143,151p'
$S/fable-implement.formula.toml` shows step `load-context` accepts four input forms: a pull
request, a GitHub issue link, a **problem file path** (L149) and **inline requirements** (L150).
The last three are all classified MODE=issue. The snapshot's superseding fact 8 said no plain-text
mode was found; that was wrong and has been corrected in `codebase-snapshot.md`. C-T-12's open
question is answered: the formula accepts the task as plain text. Its pull-request step still
needs a GitHub remote.

**What was not verified, and stays open.** The assessment marks four points `[UNVERIFIED]`, and
they remain so: that a factory image taken after bootstrap starts cleanly in a new container; that
an af-launched session runs unattended in a home directory holding only the subscription token;
how GitHub tokens can be scoped to one owner; and that a pull request cannot be deleted. No
container runtime is installed on this machine, so the first two cannot be tested here. The design
must carry them as its first build step (a spike), with the directory-snapshot fallback the
assessment names.

**Action taken.** The Dimensions analyst's first pass was stopped (only `api.md` had been
written), archived to `pre-elevation/`, and the analyst re-spawned alone with
`elevation_assessment.md` as a fourth, binding input.
