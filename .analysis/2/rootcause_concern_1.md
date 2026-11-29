# Concern #1 Investigation: the open-source agentfactory can be installed at a pinned version, and it ships the agents named in requirement 3.6 and the `/perfeval-agent` skill

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

Most of the assumption holds, but not all of it. Pinning is possible. The public repository has release tags `v0.1.0` to `v0.5.0`, and `v0.5.0` points to commit `637fa50742220c38b8a413413664b1eca8bb5a77`. It also has release tarballs for linux amd64 and arm64 with a `SHA256SUMS` file. Seven of the eight agents in 3.6 ship in every tag, are embedded in the v0.5.0 release binary, and are written into a new factory by `af install --init`. `/perfeval-agent` has shipped since `v0.4.0`. Nothing is dev-factory-only: the installed factory's store and skills are byte-identical to the open-source tree.

Three things fail:

1. **`tdd-implement` does not ship.** It is in no tag, no branch, not in the release binary, not in the README catalogue and not in the dev factory. The only trace is a code comment. So 3.6 contradicts 1.1 and the "Agents in scope" decision.
2. **The stock tooling cannot produce a pinned install.**
   - `quickdocker.sh` clones the default branch with no ref, then overwrites the clone's `quickstart.sh` and Python lock files with the host's copies.
   - The release tarball holds only the `af` and `webui` binaries. It has no `py/` issue-store package, so it cannot bootstrap a factory on its own.
   - `go install …@v0.5.0` would report `dev` as its version and would also lack `py/`.
3. **Recording the version is fragile.**
   - `af version`, which `quickstart.sh` and `agent-gen-all.sh` use, is not a command. Only `af --version` works.
   - The version string is `git describe --dirty` output.
   - The telemetry copy of the version is recorded only when telemetry is on, and the code itself calls it "best-effort".

The design has to supply its own pin and bootstrap, and the operator has to resolve the `tdd-implement` row.

## 5-Whys Analysis

### Why #1: Why might requirement 1.1 plus the 3.6 table fail as written?
IMPLREADME 3.6 (line 143) names `tdd-implement` as an implementing agent. IMPLREADME 1.1 (lines 90–92) and Decisions "Agents in scope" (line 566) allow "only agents that ship with the open-source agentfactory".

The open-source tree's embedded formula set has 26 files and no `tdd-implement`:
- `internal/cmd/install_formulas/` holds design-plan-impl, design-v3, design-v7, design, fable-implement, fable-increment, fable-review, fable-secure, factoryworker, gherkin-breakdown, github-issue, gpt-fable-review, gpt-rootcause-all, investigate, lineage, marketing-cycle, mergepatrol, minimalworker, multi-agent, rapid-implement, rapid-increment, rapid-soldesign-plan, rapid-soldesign, rootcause-all, ultra-review and web-design.
- `internal/templates/roles/` has no `tdd-implement.md.tmpl`.
- README.md:270 lists the shipped implementation agents as `rapid-implement`, `rapid-increment`, `fable-implement` and `fable-increment`.

The only occurrence of the string in the entire tree is a comment, `internal/cmd/dispatch.go:849`: "factoryworker/tdd-implement/rapid-implement/ ultra-implement emit one". It also names `ultra-implement`, which does not ship either.

### Why #2: Could `tdd-implement` ship somewhere other than HEAD (an older tag, a branch, the release binary, or only in this factory)?
No.

- **Tags:** a presence matrix over the release tags shows `tdd-implement=N` at `v0.1.0`, `v0.2.0`, `v0.3.0`, `v0.4.0`, `v0.5.0` and HEAD. All seven other named agents are `Y` at every tag.
- **Branches and tags:** a scan of the tree of every one of the 33 remote refs plus all tags found no `tdd-implement` file. The public remote has 32 heads plus HEAD, so this covers every published ref.
- **GitHub code search:** searching the public repo returns only `internal/cmd/dispatch.go`. The contents API returns `404` for `internal/cmd/install_formulas/tdd-implement.formula.toml` on `main`.
- **Release binary:** the strings embedded in the v0.5.0 linux_amd64 `af` list exactly the 26 formulas above and 13 skills. `tdd-implement` is not among them.
- **Dev factory:** `/home/dev/af/agentfactory-evals/.agentfactory/store/formulas/` has the same 26 files. `diff -rq` against the open-source embedded set is empty, and the same holds for `.claude/skills/`.

So `tdd-implement` exists in no open-source artefact. The likeliest explanation is that the name comes from the private agentfactory, consistent with the dispatch.go comment. That source is not available here, so this is inferred, not checked.

### Why #3: Why can't the stock open-source tooling install a pinned version as it stands?

**`quickdocker.sh` does not take a ref.**
- `quickdocker.sh:646` runs `gh repo clone "$AF_REPO"`, which clones the default branch's HEAD.
- `quickdocker.sh:658` and `:664-667` then `docker cp` the host's `quickstart.sh`, `py/requirements.txt` and `py/litellm-requirements.txt` over the clone. The comment at `:664` says: "a clone of an older revision would pair the new script with stale locks".

The result is a tree that mixes the host checkout's revision with the remote HEAD. `Makefile:18` (`VERSION := $(shell git describe --tags --always --dirty …)`) would then stamp a `-dirty` suffix whenever the two differ.

**`quickstart.sh` builds only from a local source tree.**
- `quickstart.sh:1096` says "Must run from the agentfactory source tree — no remote install fallback".
- `:1145-1147` run `make sync-formulas`, `make sync-skills` and `make build`.
- `make build` (`Makefile:30`) depends on `check-formulas` and `check-skills`, which compare against the tree's own `.agentfactory/store/formulas` and `.claude/skills`.

**The release tarball alone is not enough.**
- `agentfactory_v0.5.0_linux_amd64.tar.gz` contains only `CHANGELOG.md`, `LICENSE`, `af` and `webui`. There is no `py/`.
- The issue store finds `py/` through `ResolvePyPath`, which checks three places in turn: the factory root, the build-time `sourceRoot`, then `AF_SOURCE_ROOT`. It fails otherwise (`internal/issuestore/mcpstore/lifecycle.go:31-46`).
- No `sourceRoot` path is stamped into the release binary: a strings scan found no source-root path. The installed source build, by contrast, has `-X main.sourceRoot=/home/dev/projects/agentfactory`.
- The `install` help says that without a source tree "only agents.json, messaging.json and factory.json are written" (`internal/cmd/install.go:61-63`). So `models.json`, `startup.json`, `telemetry.json` and `dispatch.json` all need the clone.

**`go install github.com/stempeck/agentfactory/cmd/af@v0.5.0` would bypass the Makefile ldflags.**
- `Version` would stay at its default `"dev"` and `Commit` at `"unknown"` (`internal/cmd/root.go:10-13`).
- `sourceRoot` would be empty (`cmd/af/main.go:10-15`), so the `py/` lookup fails without `AF_SOURCE_ROOT`.

**How the release binaries are built is not in the tree.** `.github/workflows/` holds only `test.yml` and `visibility-health.yml`, and there is no GoReleaser config. README.md:487 still lists "Prebuilt release binaries (GoReleaser)" under Roadmap, even though v0.5.0 has them.

### Why #4: Why is "records which one" not met just by installing?

**`af version` does not exist.** Running it gives `Error: unknown command "version" for "af"`. Yet `quickstart.sh:974`, `:1180`, `:3668` and `agent-gen-all.sh:270` all call `af version 2>/dev/null | head -1`, so their "af installed:" lines print an empty version. Only `af --version` works. The cobra root sets `Version: Version` (`internal/cmd/root.go:19`), and the output is `af version v0.5.0-1-g54e6f11` for the installed source build.

**The version string is `git describe` output.** It reads `v0.5.0` at the tag, `v0.5.0-1-g54e6f11` one commit later, and gains a `-dirty` suffix on a modified tree. Two builds can therefore differ in string while running the same code: the `v0.5.0..HEAD` diff touches only four `.marketing/*.md` files. The string is not a stable key on its own.

**af does record its build in telemetry, but only conditionally.**
- `af_version` and `af_commit` are written on `session_start` (`internal/cmd/prime.go:121`, guarded by `verbTelemetryFrom(ctx).enabled` at `:110`) and on `instance_start` (`internal/cmd/sling.go:858`).
- `internal/telemetry/event.go:351-355` says that under a plain `go build` they are the unstamped defaults `dev`/`unknown`, and that "a reader must treat them as a best-effort attestation, not a guarantee".
- IMPLREADME Known threat 15 notes that telemetry is off by default.

So the evals must record the pin themselves rather than rely on af.

**Formula version is not in the formula.** Every named formula declares `version = 1`. The formula identity that actually exists is `formula_digest`, a hash of the raw file bytes carried on `instance_start` (`internal/telemetry/event.go:201-206`).

### Why #5: Even with the right pinned tree installed, are the named agents usable at once?
Not without one more provisioning step.

- A new factory's `agents.json` starts with only the built-in `manager` and `supervisor` (`internal/cmd/seed_configs.go:36-42`; `internal/cmd/install.go:61`).
- `quickstart.sh:1803-1826` runs `af install --init`, `af install manager` and `af install supervisor`, and nothing else.
- Specialist dispatch (`af sling --agent <name>`) needs "an agent with a formula field in agents.json" (`af sling --help`).
- Formula agents are added by `af formula agent-gen <name>` (`internal/cmd/formula.go:225-282`) or by `af install --agents`. The latter wraps `af down --all`, refuses inside an agent session, and needs the source tree (`internal/cmd/install.go:1095-1118`).

The open-source repo's own tracked `.agentfactory/agents.json` lists all 26 formula agents, but that file is not seeded into new factories.

**Root cause:** IMPLREADME 3.6 names one agent the open-source project has never shipped. IMPLREADME also assumes that "installs a pinned version … and records which one" is something agentfactory provides. It is not: agentfactory's installers track a moving HEAD, its version probe in its own scripts is broken, and its own build attestation is optional. The pin, the install from that pin, the version record and the agent provisioning all have to be built by agentfactory-evals.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| 3.6 names `tdd-implement` | IMPLREADME.md:143 | "Implementing (`fable-implement`, `rapid-implement`, `tdd-implement`)" |
| Scope is limited to shipped agents | IMPLREADME.md:90-92, :566 | "Only agents that ship with the open-source agentfactory are evaluated"; "Agents in scope: only agents that ship with the open-source agentfactory" |
| Embedded formula and skill sets | internal/cmd/install.go:37-41 | `//go:embed install_formulas/*`, `//go:embed install_skills/*` |
| `af install --init` writes all embedded formulas and skills | internal/cmd/install.go:320-335, :564-611 | `writeFormulas(formulasDir)`, `writeSkills(skillsDir)` |
| `tdd-implement` only in a comment | internal/cmd/dispatch.go:849 | "factoryworker/tdd-implement/rapid-implement/ ultra-implement emit one" |
| README catalogue lacks it | README.md:270 | Implementation: `rapid-implement`, `rapid-increment`, `fable-implement`, `fable-increment` |
| Review, root-cause and design agents ship | README.md:271-273 | `design-v7`, `design-plan-impl`, `ultra-review`, `fable-review`, `rootcause-all` listed |
| `/perfeval-agent` ships | README.md:279, :295; internal/cmd/install_skills/perfeval-agent/SKILL.md (290 lines) + scripts/perfeval.py (1386 lines) | "Thirteen skills are embedded…"; `/perfeval-agent` row; CHANGELOG.md:246 "Two new skills (10 → 12): `/improve-solution` and `/perfeval-agent`" |
| Named formulas and step counts (OSS) | internal/cmd/install_formulas/*.formula.toml | fable-implement 32 (matches E2 "32-step agent"), rapid-implement 21, fable-review 32, ultra-review 16, rootcause-all 14, design-v7 17, design-plan-impl 16; all `version = 1` |
| Public tags and commits | `git ls-remote https://github.com/stempeck/agentfactory.git` | `v0.5.0` = `637fa50742220c38b8a413413664b1eca8bb5a77`; HEAD = `54e6f114fd54ee3555d34593c11331fd14f6208d` |
| HEAD vs v0.5.0 | `git diff --stat v0.5.0 HEAD` | 4 files, all `.marketing/*.md`; no code, formula or skill change |
| Release assets | https://github.com/stempeck/agentfactory/releases/tag/v0.5.0 | `agentfactory_v0.5.0_linux_amd64.tar.gz`, `..._linux_arm64.tar.gz`, `SHA256SUMS`; no darwin build (acceptable: af runs only in the Linux container, 1.2) |
| Tarball contents | `tar -tzvf` | `CHANGELOG.md`, `LICENSE`, `af`, `webui` only; no `py/`, no `quickstart.sh` |
| Release binary embeds | `strings` on the extracted `af` | 26 `install_formulas/*.formula.toml` (no tdd-implement), 13 `install_skills/*/SKILL.md` incl. `perfeval-agent`; version string `v0.5.0`; no source-root path |
| `py/` resolution | internal/issuestore/mcpstore/lifecycle.go:31-46 | checks factoryRoot, build-time sourceRoot, `AF_SOURCE_ROOT`, else error "cannot locate py/ package" |
| No source tree means partial init | internal/cmd/install.go:61-63 | "Without a source tree only agents.json, messaging.json and factory.json are written." |
| quickdocker clones HEAD | quickdocker.sh:646 | `gh repo clone "$AF_REPO"` (no `--branch` or ref) |
| quickdocker overwrites with host files | quickdocker.sh:658, :664-667 | `docker cp "$QUICKSTART_SRC" …/quickstart.sh`; lock files copied from `$SCRIPT_DIR` |
| quickstart is source-only | quickstart.sh:1096, :1145-1147 | "Must run from the agentfactory source tree — no remote install fallback"; `make sync-formulas`, `make sync-skills`, `make build` |
| Version stamp | Makefile:18, :22-26 | `VERSION := $(shell git describe --tags --always --dirty …)`; `-X …cmd.Version`, `cmd.Commit`, `cmd.BuildTime`, `main.sourceRoot` |
| Unstamped defaults | internal/cmd/root.go:10-13 | `Version = "dev"`, `Commit = "unknown"`, `BuildTime = "unknown"` |
| `af version` used but broken | quickstart.sh:974, :1180, :3668; agent-gen-all.sh:270 | `af version 2>/dev/null \| head -1` |
| Telemetry build attestation | internal/cmd/prime.go:110-121; internal/cmd/sling.go:858; internal/telemetry/event.go:351-363 | `ev.AFVersion, ev.AFCommit = Version, Commit`; "best-effort attestation, not a guarantee" |
| Formula identity | internal/telemetry/event.go:201-206 | `FormulaDigest` "hashes the file's RAW bytes" on `instance_start` |
| Claude Code pinned by the same tree | quickstart.sh:105 | `CLAUDE_CODE_VERSION="2.1.322"` (installed: `2.1.322 (Claude Code)`) |
| New factory has no formula agents | internal/cmd/seed_configs.go:36-42; quickstart.sh:1803-1826 | built-in roles only; quickstart installs `manager` and `supervisor` only |
| Formula agent provisioning | internal/cmd/formula.go:225-282; `af install --help` | `af formula agent-gen` adds the agents.json entry and CLAUDE.md; `--agents` wraps `af down --all` and needs a source tree |
| Dev factory equals OSS | `diff -rq` | formulas identical; skills identical |
| evals repo has no pin yet | `git ls-tree -r origin/main` | `.agentfactory/{dispatch,factory,messaging,models,startup,telemetry}.json`, `.gitignore`, `LICENSE`, `README.md` only |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Named agents per tag | `git cat-file -e <tag>:internal/cmd/install_formulas/<agent>.formula.toml` for 6 refs × 8 agents, plus the perfeval-agent SKILL.md | PASS for 7/8 agents at every tag. FAIL for `tdd-implement` at every tag. `perfeval-agent` N at v0.1.0–v0.3.0, Y at v0.4.0, v0.5.0 and HEAD |
| `tdd-implement` in any ref | `git ls-tree -r --name-only <ref> \| grep tdd-implement` over all 33 remote refs and all tags | FAIL: 0 refs contain it |
| `tdd-implement` anywhere in tree | `grep -rIn tdd-implement` (excluding .git) | FAIL: 1 hit, a comment at internal/cmd/dispatch.go:849 |
| Public code search | `gh search code "tdd-implement" --repo stempeck/agentfactory` | FAIL: only `internal/cmd/dispatch.go` |
| Public contents API | `gh api repos/stempeck/agentfactory/contents/internal/cmd/install_formulas/tdd-implement.formula.toml?ref=main` | FAIL: HTTP 404 |
| Dev factory vs OSS | `diff -rq install_formulas store/formulas`; `diff -rq install_skills .claude/skills` | PASS: identical, nothing dev-only |
| Release list | `gh release list -R stempeck/agentfactory` | PASS: v0.1.0 … v0.5.0 (Latest, 2026-11-15) |
| Release integrity | `gh release download v0.5.0 …`; `sha256sum` vs `SHA256SUMS` | PASS: amd64 `b1ac5e6a…d1c` matches |
| Release contents | `tar -tzvf agentfactory_v0.5.0_linux_amd64.tar.gz` | FAIL as a standalone install: no `py/`, no starter configs, no quickstart.sh |
| Release binary embeds | `strings af \| grep install_formulas/…` | PASS for 7 agents and perfeval-agent; `tdd-implement` absent |
| Release binary stamp | `strings af`; `go version -m af` | `v0.5.0` present; ldflags not visible (`-trimpath`); no source-root path. The stamped commit is inferred from a `637fa507` string, not confirmed |
| Installed build stamp | `go version -m ~/.local/bin/af` | `-ldflags=… Version=v0.5.0-1-g54e6f11 … Commit=54e6f11 … sourceRoot=/home/dev/projects/agentfactory`; `vcs.revision=54e6f11…`, `vcs.modified=false` |
| Version probe | `af --version`; `af version` | `af version v0.5.0-1-g54e6f11`; `Error: unknown command "version" for "af"` (FAIL for the form the af scripts use) |
| HEAD vs tag | `git diff --stat v0.5.0 HEAD` | Only `.marketing/` files (4 files, +232/-1) |
| Clean-tree describe | `git status --porcelain`; `git describe --tags --always --dirty` | clean; `v0.5.0-1-g54e6f11` |

The release binary was inspected without being executed. No container was run, no state was changed, and nothing from `pro-data/` was read.

## Conclusion

**VALIDATED.** The concern is mixed, so it is VALIDATED, with the sub-claims split as follows.

**What holds:**
- A pinned version is available. The tag is `v0.5.0` (`637fa50742220c38b8a413413664b1eca8bb5a77`), with sha256-checked linux amd64 and arm64 release tarballs. Building HEAD (`54e6f11`) gives the same code, because its only additions are `.marketing/` files.
- `fable-implement`, `rapid-implement`, `fable-review`, `ultra-review`, `rootcause-all`, `design-v7` and `design-plan-impl` all ship in every release, are embedded in the binary, and are written by `af install --init` (install.go:320-335).
- `/perfeval-agent` ships from `v0.4.0` on, as SKILL.md plus `scripts/perfeval.py`.
- No named agent or skill exists only in the dev factory: the dev store equals the OSS tree byte-for-byte.
- fable-implement has the 32 steps IMPLREADME E2 cites.

**What fails:**
1. `tdd-implement` has never shipped in the open-source agentfactory: no tag, branch, release binary, README entry or dev-factory copy (Why #1–#2). IMPLREADME 3.6 therefore contradicts 1.1 and the "Agents in scope" decision. Under 1.1, it cannot be evaluated.
2. No stock path installs a pinned version.
   - `quickdocker.sh` clones HEAD with no ref and overwrites the clone with host files (quickdocker.sh:646, :658-667).
   - `quickstart.sh` builds whatever tree it sits in (:1096, :1145-1147).
   - The release tarball lacks `py/` and the starter configs (lifecycle.go:31-46, install.go:61-63).
   - `go install …@tag` yields a `dev`, source-rootless binary (root.go:10-13, main.go:10-15).
3. No reliable built-in record of "which one".
   - The af scripts call a non-existent `af version` (quickstart.sh:974, :1180).
   - The `--version` string is `git describe --dirty` output (Makefile:18).
   - Telemetry's `af_version`/`af_commit` is optional and documented as best-effort (prime.go:110-121, event.go:351-355).
   - Formulas all carry `version = 1`, so formula identity is only the digest (event.go:201-206).
4. A fresh factory has no formula agents registered until `af formula agent-gen` or `af install --agents` runs (seed_configs.go:36-42; quickstart.sh:1803-1826).

**What the design must do:**
1. **Resolve the 3.6 row with the operator.** Remove `tdd-implement`, and do not substitute a private agent: 1.1 forbids it. The Implementing row becomes `fable-implement` and `rapid-implement`. If the operator wants a third, both `fable-increment` and `rapid-increment` ship, but each needs its own item kind, because they act on an existing pull request's review comments. Flag the dispatch.go:849 comment as the likely source of the name. This blocks only increment 4, not the first `fable-implement` increment.
2. **Commit a pin file** in agentfactory-evals: repository URL, tag `v0.5.0` and the full 40-hex commit `637fa50742220c38b8a413413664b1eca8bb5a77`. Optionally add the release-asset sha256 values.
3. **Write the project's own container bootstrap.** Do not use `quickdocker.sh` unmodified. The bootstrap should:
   - clone the repository and check out the pinned commit;
   - assert that `git rev-parse HEAD` equals the pin and that `git status --porcelain` is empty;
   - run that tree's own `quickstart.sh`, so its pinned Claude Code `2.1.322` and its lock files come from the same revision;
   - then assert `af --version` = `af version v0.5.0` with no `-dirty` suffix.

   If the release tarball is used to skip the Go build, verify it against `SHA256SUMS`, and still keep the source clone at the same commit for `py/`, the starter configs and `AF_SOURCE_ROOT`.
4. **Record identity in every trial record, from the project's own probes:**
   - the pinned commit;
   - the `af --version` output (never `af version`);
   - `claude --version`;
   - the sha256 of each formula file that ran, cross-checked against `formula_digest` on `instance_start`.

   Turn telemetry on (Known threat 15), so that af's own `af_version`/`af_commit` also land, and treat them as corroboration only.
5. **Provision each agent under test explicitly** after `af install --init`, with `af formula agent-gen <agent>` from the factory root. `af install --agents` also works, but from a host shell inside the container, because it refuses inside agent sessions and runs `af down --all`. Fail the bootstrap if any in-scope agent is missing from `agents.json` or `.agentfactory/store/formulas/`, or if `/perfeval-agent` is missing from `.claude/skills/`. That makes "only shipped agents" a mechanical check rather than an assumption.
