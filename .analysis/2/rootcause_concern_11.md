# Concern #11 Investigation: the agent's own environment can build and test each item's repository at its starting state inside the factory container

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

G (IMPLREADME.md lines 406–408) requires every repository's test suite to "run inside the factory
container on the starting state" before its items are admitted, "because `fable-implement` runs
the project's tests as one of its own steps". 3.1 (lines 121–123) then caps every item at one
per-agent figure "above that agent's measured floor (... 22 to 25 minutes)".

Both requirements assume three things. All three fail:

1. **The toolchain is not there.** The factory container is aarch64 Ubuntu 24.04 with only Python
   3.12. It has no conda and no docker CLI or socket. SWE-bench items each ship their own amd64-only
   image, built on Ubuntu 22.04, with a root user and a pinned conda env.
2. **The formula does not get the item's test command.** It works it out itself from
   `CLAUDE.md`/`Makefile`/`package.json`.
3. **The suite time is not small.** The formula as written runs the full suite at least 3 times, not
   twice. On typical SWE-bench repositories one full run takes 5 to 47+ minutes, so the suite
   alone exceeds a 22–25-minute cap.

Three options were evaluated:

- **(a) Install af, Claude Code and tmux into each instance image.** It works only after five
  specific fixes. The fixes concern Python 3.12 for af's issue store, the root user, the editable
  install against af's worktree, and CPU emulation.
- **(b) One factory container carrying many toolchains.** It cannot reproduce the grader's
  environment on this host: 78 of 80 env specs pin linux-64 builds.
- **(c) A sibling instance container for tests.** It contradicts G's wording ("inside the factory
  container") and needs a docker socket the factory container does not have.

None of this exists today: `origin/main` holds only README, LICENSE, .gitignore and six config
files.

## What `fable-implement` does with the project's build and tests

The formula was read at `/home/dev/af/agentfactory-evals/.agentfactory/store/formulas/fable-implement.formula.toml`.
It is byte-identical (`cmp`) to the copy agentfactory OSS ships at 54e6f11
(`internal/cmd/install_formulas/fable-implement.formula.toml`), so the line numbers below are
public.

| # | Step (formula line) | What it runs | Full suite? | Conditional? |
|---|---|---|---|---|
| 1 | `preflight-tests` (276–345) | `git stash; git checkout origin/{{default_branch}}`, then "Discover the project's test command from CLAUDE.md, Makefile, package.json, etc. Then run it." (287–291) | yes | always |
| 2 | `phase-5-pinning-tests-red` (689–707) | "Identify build/test commands from CLAUDE.md, Makefile, package.json" → `TEST_CMD`, `TEST_PATTERN_CMD` (689–691); runs `<TEST_PATTERN_CMD>` (707) | no (targeted) | always |
| 3 | `phase-6-implement-green` (750), `gate-6` (787) | "run the targeted tests after each edit" (750); `<TEST_PATTERN_CMD>` (787) | no (targeted, repeated) | always, once per edit |
| 4 | `phase-7-verify-wide-sideways` (799–815) | `<TEST_CMD> 2>&1 \| tee …/test_results.txt` (801); "Re-run and re-save … until the suite is green" (815); lint/format/type checks "as defined in CLAUDE.md or build configuration" (813–814) | yes, repeated until green | always |
| 5 | Phase 7 PRE-EXISTING rows (811) | "Prove it fails on main (stash -> checkout -> run)" | yes, on main | per unclassified failure |
| 6 | `gate-8` loop (912–913) | blind review < 8 → "re-run GATES 6-7" | yes | up to 3 iterations |
| 7 | `gate-9` loop (967–969) | clause audit MISSING → "re-run GATE 6 …, GATE 7 (suite + sideways)" | yes | per failure |
| 8 | `run-tests` (1072–1078) | "Run the full test suite … ALL TESTS MUST PASS" | yes | always |
| 9 | `run-tests` (1087–1093) | re-run on `{{default_branch}}` to check a failure is pre-existing | yes, on main | on failure |

On timeouts and toolchain the formula says nothing:

- **No timeouts.** No step names a timeout for any test command.
- **Discovery is the agent's.** The formula never takes a test command from the bead. It
  "discovers" one each time (289, 689, 1074, 1090).
- **It assumes the toolchain is already on PATH.** The only toolchain-specific clause is terraform
  (1101–1112).
- **Pre-existing failures have two exits.** The preflight "Quick fix" path commits and pushes to
  the default branch (`git push origin {{default_branch}}`, line 315). Threat 13 cites line 318,
  probably from another formula version. The "Big fix" path mails the Supervisor (321–333).
- **`{{default_branch}}` comes from `origin/HEAD` or the GitHub remote.** It is resolved at
  `af sling` time (OSS `internal/cmd/sling.go:795–808`). Preflight therefore tests whatever the
  throwaway remote's default branch holds, which must be exactly the item's starting commit.

## 5-Whys Analysis

### Why #1: Why can the requirement not be met as written?

Because the environment the agent tests in and the environment that defines the item are
different machines, and nothing in the project bridges them.

- **Factory container** (verified in this container):
  - `uname -m` = `aarch64`, Ubuntu 24.04.4.
  - `python3` = 3.12.3, git 2.43.0, tmux 3.4, node v22.23.5, claude 2.1.322,
    `af v0.5.0-1-g54e6f11`.
  - `conda`: NOT FOUND. `docker`: NOT FOUND. `/var/run/docker.sock`: absent.
- **SWE-bench Verified item**:
  - 500 rows, one image each (`image` field). All 500 are `swebench/sweb.eval.x86_64.*`.
  - Docker Hub lists only `amd64`, about 1.09–1.48 GB compressed per sampled image.
  - The image config history shows `org.opencontainers.image.version=22.04`, Miniconda
    `py311 … Linux-x86_64`, `ENV PATH=/opt/miniconda3/bin:…`, and
    `echo "source /opt/miniconda3/etc/profile.d/conda.sh && conda activate testbed" > /root/.bashrc`.
    It also sets `WORKDIR /testbed/` and no `User` (root).
  - The harness pins `CONTAINER_USER = "root"`
    (SWE-bench `swebench/image_builder/constants/__init__.py:6` @02e7a74).

### Why #2: Why does the gap matter to `fable-implement` in particular?

Because the formula runs the project's tests at least five times per trial, three of them full
suites (table above). It runs them with whatever `python`/`pytest` is on PATH, using a command it
works out itself from `CLAUDE.md`, `Makefile` or `package.json` (lines 289, 689, 1074).

SWE-bench repositories at their base commits are run with repo-specific runners. Verified from the
`eval_script` field of all 500 rows:

| Repository | Runner |
|---|---|
| django (231 items) | `./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1 <labels>` |
| sympy (75) | `bin/test -C --verbose <files>` |
| sphinx (44) | `tox --current-env -epy39 -v -- <files>` |
| the other 9 repos | `pytest -rA <files>` |

Every script first runs `source /opt/miniconda3/bin/activate; conda activate testbed`. None of that
is in a `CLAUDE.md` [Inferred]: the newest item was created 2023-08-07, before Claude Code existed
(recalled, not checked). So TEST_CMD is a fresh model judgement in every trial. Its cost varies by
trial and by profile, and nothing pins it.

### Why #3: Why can't the factory simply be made to carry the toolchains, option (b)?

Because the item environments are many, old and platform-pinned:

- **80 distinct environments.** Verified's 500 items span 80 distinct (repo, version)
  environments across 12 repositories, each with its own `environment.yml` (SWE-bench
  `swebench/resources/swebench-og/<repo>/<id>/environment.yml` @02e7a74).
- **Old Python versions.** Python minors across the 80: 3.5 ×2, 3.6 ×7, 3.7 ×1, 3.8 ×3, 3.9 ×58,
  3.10 ×4, 3.11 ×5. None is 3.12. Django alone spans 3.5 to 3.11.
- **Platform-pinned builds.** 78 of the 80 pin linux-64 builds (e.g. `ld_impl_linux-64`,
  build-hash strings like `h12debd9_1`) and none names aarch64.
- **amd64 is the default.** `ImageSpec.arch` defaults to `"amd64"`
  (`swebench/image_builder/image_spec.py:19`). arm64 is a supported value (lines 29, 60–61) but no
  published image uses it.

On this aarch64 host the exact envs cannot be re-solved natively. Rebuilding them for aarch64
produces an environment that is not the grader's (C, lines 319–324: "the instance's container
returns pass or fail"). The agent's "suite green" could then disagree with the grader's verdict.
Emulating amd64 for the whole factory slows every trial by an amount nobody has measured.

### Why #4: Why can't the instance image simply receive af + Claude Code + tmux, option (a)?

It can, but only after five changes the requirements do not mention.

1. **af needs `python3` to be 3.12, and the image's `python3` is not.**
   - `checkPython312` runs `python3 --version` and rejects anything not "Python 3.12"
     (OSS `internal/cmd/install.go:1689–1697`). `af install --init` aborts on it before touching
     the filesystem (168–173).
   - af later lazily spawns `exec.Command("python3", "-m", "py.issuestore.server", …)` with
     `cmd.Env = append(os.Environ(), …)` (`internal/issuestore/mcpstore/lifecycle.go:172–181`). So
     `python3` resolves to whatever the calling shell's PATH holds.
   - In the instance image that is Miniconda's 3.11 (image `ENV PATH`), or the activated
     `testbed` env (3.5–3.11) from `/root/.bashrc`. The agent's shell must keep `testbed` active
     to run tests, while af's must not.
   - The af binary itself is portable: it is built `CGO_ENABLED=0` (OSS `Makefile:31`).
2. **The bootstrap assumes af's own image.**
   - `quickstart.sh` "assumes the base image (from Dockerfile) provides Go, Node, git, gh, tmux,
     jq, build-essential, sqlite3, openssh-client, and Python 3.12" (`quickstart.sh:23–24`).
   - It pins Node via NodeSource apt (86–87) and checks for a `python3.12` binary (953–958).
   - af's Dockerfile is `FROM ubuntu:24.04` (Dockerfile:1), whose distro Python is 3.12
     (Dockerfile:33–41). The instance image is 22.04.
   - The minimums tmux ≥ 3.0 and git ≥ 2.20 (`quickstart.sh:51–52`, README.md:105–107) are likely
     met on 22.04 (recalled tmux 3.2a / git 2.34, not checked).
3. **Root.**
   - af launches every agent as `claude --dangerously-skip-permissions`
     (OSS `internal/session/session.go:757`).
   - Public issue reports say Claude Code refuses that flag under root/sudo
     (https://github.com/anthropics/claude-code/issues/927 and the mirrors in the search results).
     The behaviour of 2.1.322 was not checked.
   - The instance image and harness run as root with conda initialised in `/root/.bashrc`. A
     non-root user must be given `/testbed` and `/opt/miniconda3`.
4. **The worktree is not the installed package.**
   - af gives the agent `git worktree add … <factoryRoot>/.agentfactory/worktrees/wt-XXXXXX`
     (OSS `internal/worktree/worktree.go:460–508`).
   - The image's `testbed` env holds the package installed editable from `/testbed` (e.g. the
     astropy item's `eval_script` runs `python -m pip install -e .[test]`).
   - Tests run from the worktree can therefore import the unmodified `/testbed` copy. For
     example, `tests/runtests.py` puts `tests/` on `sys.path`, not the repo root, and imports the
     installed django [Inferred, not run].
   - For repositories with compiled extensions (astropy, scikit-learn, matplotlib) the worktree
     has no built extensions until it is rebuilt [Inferred].
   - Either way the agent can test code other than what it changed.
5. **Architecture.** Every published image is amd64 and this host is aarch64, so the whole agent
   stack runs under emulation. The slowdown is not measured.

### Why #5: Why can't the agent call into a sibling instance container, option (c)?

Three reasons:

- **G's wording.** G explicitly requires the suite to run "inside the factory container", which
  (c) would contradict.
- **No docker in the factory.** The factory container has no docker CLI or socket (verified).
  Mounting the host socket gives the agent root-equivalent control of the host's docker daemon
  (recalled). That defeats the isolation 1.2/1.3 rely on.
- **Code sync and instructions.** The formula's per-edit targeted runs (line 750) would each need
  the worktree synced into `/testbed`, via bind mount or `git diff | docker exec -i … git apply`.
  The agent would also have to be told, through a `CLAUDE.md` it reads at 289/689/1074, that its
  test command is a `docker exec`.

### Root cause

The requirements treat "the project's tests run in the factory container" as a property of a
**repository**, checked once, and the time floor as a property of an **agent**. Both are
properties of an **(agent, item environment)** pair:

- **Environments are per item.** Verified has 500 images and 80 distinct environments for 12
  repositories.
- **Time is dominated by suite length.** `fable-implement`'s fixed cost on an item is roughly the
  model-driven steps plus N_full × S. N_full ≥ 3 by the formula text; S is that environment's
  full-suite time.
- **Nothing supplies the environment.** The formula has no input for "here is your environment and
  your test command". It assumes the toolchain is on PATH and finds the command itself.

## Time cost and the per-agent cap (3.1, threat 11)

These are public CI job durations on current default branches, measured from the public GitHub
Actions API on 2026-11-28/29. They are not the SWE-bench base commits and not SWE-bench's serial
commands. GitHub's standard runners are 4-vCPU x86_64 (recalled).

| Repository (Verified items) | Full-suite job(s), parallel | ×3 (formula's unconditional full runs) | Source |
|---|---|---|---|
| django (231) | "Ubuntu, SQLite, Python 3.15t" 5 min. SWE-bench's command forces `--parallel 1`, so serial is longer (not measured) | ≥ 15 min | https://github.com/django/django/actions/runs/45967116961 |
| astropy (22) | 4–14 min per tox job | 12–42 min | https://github.com/astropy/astropy/actions/runs/44563398412 |
| scikit-learn (32) | 6–15 min per Linux job (32 min macOS x86-64) | 18–45 min | https://github.com/scikit-learn/scikit-learn/actions/runs/46170162011 |
| sympy (75) | "Tests" 13 min (`pytest -n auto --timeout 10`) + "Slow Tests" 27 min (`pytest -m slow -n auto`) + "Doctests" 7 min = 47 min | ≈ 141 min | https://github.com/sympy/sympy/actions/runs/46153894243 (commands from `.github/workflows/runtests.yml` lines 176, 381) |
| sympy, serial, historical | about 5 h for a full `bin/test` run (2012 mailing-list report, taken from a search-result summary, not opened) | — | https://groups.google.com/d/msg/sympy/-/DQx8Cprb0WIJ |

What follows from these figures:

- **The suite alone uses or exceeds the cap.** For django it is already 15 of the 22–25 minutes,
  before any model step. Threat 11's own fixed steps (18 + 7 + 5 minutes) do not fit beside it.
  For sympy the suite alone is about 6× the cap.
- **3.1's floor does not transfer.** The 22–25-minute floor was measured on the private
  agentfactory repository (B, lines 290–295), whose suite time is unstated. A single per-agent cap
  makes every sympy trial, and most astropy and scikit-learn trials, a time failure under every
  profile.
- **3.4 then drops them as items "every configuration fails"** (lines 131–132). The set ends up
  biased toward repositories with fast suites, against 3.5's "differ in language, size and test
  tooling".
- **"Run time follows output tokens" does not transfer either.** The fact (lines 51–53, "busy
  generating 85–93% of the time") is a property of a repository whose suite is short. Where the
  suite takes tens of minutes, wall-clock is dominated by non-generating test time. The decision
  metric must stay busy time (A, line 266), and the cap must budget N_full × S separately.
- **Claude Code will not kill a long suite.** A foreground Bash command that reaches its timeout
  (2 min default, 10 min ceiling) "moves … to the background instead of stopping it"
  (https://code.claude.com/docs/en/tools-reference). Sessions "from a terminal" have no
  background limit. af runs agents as interactive `claude` in tmux, so no limit applies
  [Inferred]. The dev factory's `models.json` sets neither `BASH_DEFAULT_TIMEOUT_MS` nor
  `BASH_MAX_TIMEOUT_MS`. The cost is wall-clock spent polling, not a hard failure.
- **Threat 11 understates the count.** It says the suite "runs twice". The formula text prescribes
  three unconditional full runs (preflight 287–291, Phase 7 801, run-tests 1072–1078), plus one
  per blind-review or clause-audit loop. Threat 11's 18/7/5-minute step figures were **not
  reproduced** from the seed step records by per-step or per-run medians. The operator should
  recheck locally; the figures may come from a different measure.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| G: suite must run in the factory container before admission | IMPLREADME.md:406–408 | "Every repository's test suite must run inside the factory container on the starting state …" |
| 3.1: one cap per agent above 22–25 min | IMPLREADME.md:121–123 | "time cap set per agent above that agent's measured floor (… 22 to 25 minutes)" |
| Harness: the instance container grades | IMPLREADME.md:319–324 | "the instance's container returns pass or fail … interface is recalled, not checked" |
| Formula discovers the test command itself | fable-implement.formula.toml:289, 689–691, 1074, 1090 | "Discover the project's test command from CLAUDE.md, Makefile, package.json, etc." |
| Full suite run ≥3× unconditionally | formula:287–291, 799–801, 1072–1078 | preflight on `origin/{{default_branch}}`; `<TEST_CMD> … tee test_results.txt`; "Run the full test suite … ALL TESTS MUST PASS" |
| Extra suite runs in loops | formula:811, 912–913, 967–969, 1087–1093 | "Prove it fails on main"; "re-run GATES 6-7"; "re-run … GATE 7 (suite + sideways)" |
| Preflight can push to the default branch | formula:306–319 (push at 315) | `git push origin {{default_branch}}` |
| Default branch comes from the remote | OSS internal/cmd/sling.go:795–808 | `detectDefaultBranch(params.WorkDir)`, "origin/HEAD unset" warning |
| af requires `python3` == 3.12 | OSS internal/cmd/install.go:168–173, 1689–1697 | `exec.Command("python3", "--version")`, `!strings.Contains(ver, "Python 3.12")` |
| Issue store spawns `python3` from the caller's PATH | OSS internal/issuestore/mcpstore/lifecycle.go:172–181 | `exec.Command("python3", "-m", "py.issuestore.server" …)`, `cmd.Env = append(os.Environ(), …)` |
| af binary is static | OSS Makefile:31 | `CGO_ENABLED=0 go build` |
| af's image is Ubuntu 24.04 with Python 3.12 | OSS Dockerfile:1, 7–10, 33–43, 47–52 | `FROM ubuntu:24.04`; `tmux … sqlite3`; "Python 3.12 — required by the in-tree MCP issue-store server" |
| Bootstrap assumes that image | OSS quickstart.sh:23–24, 51–52, 953–958 | "assumes the base image (from Dockerfile) provides …"; `GIT_MIN_VERSION="2.20"`, `TMUX_MIN_VERSION="3.0"`; `python3.12` check |
| af launches Claude Code with permission bypass | OSS internal/session/session.go:757 | `claude := "claude --dangerously-skip-permissions"` |
| Agent works in a worktree under the factory root | OSS internal/worktree/worktree.go:463, 506 | `.agentfactory/worktrees/<wtID>`; `git worktree add --quiet -b …` |
| Instance images: amd64, Ubuntu 22.04, conda first on PATH, root | Docker Hub registry config for `swebench/sweb.eval.x86_64.django_1776_django-11099` | `arch amd64`; `image.version=22.04`; `PATH=/opt/miniconda3/bin:…`; `conda activate testbed` > `/root/.bashrc`; `User None` |
| Harness runs as root and needs a docker daemon | SWE-bench @02e7a74 image_builder/constants/__init__.py:6–8; harness/run_evaluation.py:89–99, 115–126 | `CONTAINER_USER = "root"`; `client.images.get/pull`, `client.containers.create(… user=CONTAINER_USER …)` |
| Harness test timeout default is 30 min per instance | SWE-bench run_evaluation.py:833–839 | `"--timeout" … default=1_800` |
| Images default to amd64 | SWE-bench image_builder/image_spec.py:19, 29, 55–63 | `arch: str = "amd64"`; arm64 accepted but unused by published images |
| Verified: 500 items, 12 repos, all Python, 500 images, all x86_64 | HF datasets-server rows API, `SWE-bench/SWE-bench_Verified` | repo counts; `image arch {'x86_64': 500}`; created 2013-01-25 … 2023-08-07 |
| SWE-bench runs only the test-patch files, inside `testbed` | `eval_script` field, e.g. astropy__astropy-12907 | `conda activate testbed` … `pytest -rA astropy/modeling/tests/test_separable.py` |
| 80 environments; Python 3.5–3.11; 78/80 linux-64 pinned | 80 `environment.yml` files, SWE-bench @02e7a74 `swebench/resources/swebench-og/` | e.g. django-10097 `python=3.5.6=h12debd9_1`; astropy-12907 `ld_impl_linux-64` |
| Factory container lacks the toolchain | this container | `aarch64`; `conda NOT FOUND`; `docker NOT FOUND`; no docker.sock; python3 3.12.3 |
| Long Bash commands move to background, not killed | https://code.claude.com/docs/en/tools-reference ; https://code.claude.com/docs/en/env-vars | "moves it to the background instead of stopping it"; `BASH_DEFAULT_TIMEOUT_MS` default 120000, `BASH_MAX_TIMEOUT_MS` default 600000 |
| Nothing is built yet | `git ls-tree -r origin/main` | 9 files: six `.agentfactory/*.json`, .gitignore, LICENSE, README.md |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Find every test-running step in the formula | `grep -n -i "TEST_CMD\|test suite\|full suite\|CLAUDE.md\|timeout"` on the formula, plus reads of lines 276–345, 519–1343 | PASS: 3 unconditional full-suite runs and 4 conditional sites; no timeouts |
| Installed formula equals the OSS-shipped one | `cmp` against OSS `internal/cmd/install_formulas/fable-implement.formula.toml` | PASS: IDENTICAL |
| af's Python requirement | read `install.go:1683–1697`, `lifecycle.go:150–200` | Confirmed: `python3` must be 3.12, taken from the caller's PATH |
| Toolchain in the factory container | `command -v` / `--version` for tmux, git, python3, node, claude, af, gh, sqlite3, docker, conda; `uname -m`; `ls /var/run/docker.sock` | Confirmed: aarch64; docker and conda NOT FOUND; no socket |
| Shape of SWE-bench Verified | datasets-server rows API (5 × 100 rows), parsed with `python3 -I` | 500 rows, 12 repos, 500 images, 100% x86_64; difficulty `<15 min` 194, `15m–1h` 261, `1–4h` 42, `>4h` 3 |
| Per-instance environments | fetched one `environment.yml` per (repo, version) pair (80) at SWE-bench @02e7a74 | Python 3.5–3.11, no 3.12; 78/80 contain `linux-64`; 0 contain `aarch64` |
| Instance image base, user and PATH | anonymous Docker Hub registry token → manifest → config blob | Ubuntu 22.04; conda first on PATH; testbed activated in `/root/.bashrc`; root |
| Image sizes and arch | `hub.docker.com/v2/repositories/swebench/sweb.eval.x86_64.<id>/tags/latest` × 4 | amd64 only; 1.09–1.48 GB compressed |
| Full-suite durations | `gh api repos/<repo>/actions/runs/<id>/jobs` for sympy, django, astropy, scikit-learn | Figures in the table above |
| Claude Code Bash timeout behaviour | WebFetch of code.claude.com env-vars and tools-reference | Defaults 2 min / 10 min; timed-out foreground commands auto-background; no background limit in terminal sessions |
| Threat 11 figures (18/7/5 min) | per-step and per-run medians over the seed step records (private; only the verdict is reported) | NOT REPRODUCED (operator should recheck locally) |
| Whether the full suite of each repo passes at its base commit in its image | not run: no docker in this container, and container runs are out of scope | NOT CHECKED: the design must measure this at admission |

## Sub-claims: which hold and which do not

| Sub-claim | Holds? | Basis |
|---|---|---|
| `fable-implement` runs the project's tests as one of its steps (G's premise) | Holds, understated | 3 unconditional full runs + targeted runs after each edit |
| "the project's test suite runs twice" (threat 11) | Not as written in the formula | Formula text gives ≥3; the measured figure was not reproduced |
| The factory container can build and test SWE-bench items today | Does not hold | No conda, no docker, aarch64 vs amd64-only images, Python 3.12 only |
| A repository-level admission check is enough | Does not hold | 80 environments over 12 repos in Verified; django alone spans Python 3.5–3.11 |
| Option (a): af + Claude Code + tmux in each instance image | Feasible with 5 fixes | Python 3.12 PATH split, Ubuntu 22.04 bootstrap, non-root user, worktree vs editable install, emulation |
| Option (b): one multi-toolchain factory container | Not at grader parity on this host | linux-64 pins; 80+ envs, each needing a per-trial reset; more languages needed for 3.5 |
| Option (c): sibling instance container | Contradicts G; needs a docker socket | Factory has no docker; host socket is root-equivalent |
| A per-agent cap of about 22–25 min works for every item | Does not hold | Suite alone is ≥15 min (django) to ≈141 min (sympy) at ×3 |
| Claude Code's Bash timeout kills long suites | Does not hold | Auto-backgrounding; no background limit in terminal sessions [Inferred for af/tmux] |

## Conclusion

**VALIDATED.** Four things must be resolved before G and 3.1 can be met. The agent's environment
cannot build and test SWE-bench-style items in the factory container today. The formula
discovers its own test command and runs the full suite at least three times. Admission is keyed
to repositories when environments are per item. The cap is keyed to agents when the floor is
dominated by each item's suite time.

What the design must do:

1. **Admit per item environment, not per repository.**
   - For each candidate item, in the exact container the agent will use and at the starting
     commit, run the test command the agent will be given. Run it twice.
   - Record that it completes, its pass/fail set (pre-existing failures named), and its wall-clock
     S.
   - Admit only if the result is deterministic and the pre-existing failures are recorded. This
     replaces G's "must run" with a mechanical check that also satisfies 3.3.
2. **Pin the test command per item, without hindsight.**
   - Supply TEST_CMD/TEST_PATTERN_CMD through a `CLAUDE.md` in the item's starting state, which
     the formula already reads (289, 689, 1074). Keep it identical across configurations and
     include it in the item's input digest (threat 17).
   - It must not name the held-back test files. SWE-bench's own command lists exactly the
     test-patch files, which would point at the fix (3.7).
   - It must state the pre-existing failures. Without that, preflight's "fix main and push" path
     (306–319) and run-tests' "ALL TESTS MUST PASS" (1078) stall or alter the starting state.
3. **Set the cap per (agent, item).** Make it the measured fixed floor on that item: the
   model-driven fixed steps plus N_full × S with N_full ≥ 3 by the formula text, times a margin.
   Replace it with the noise-floor run's measurement (D). Drop the single 22–25-minute figure,
   which is a private-repository number. Report S and the suite's share of wall-clock per trial,
   and judge speed on busy time (A).
4. **Choose option (a)** (derived image `FROM` the instance image), because it alone satisfies G
   literally and keeps parity with the grader (C). Build in five things:
   - a separate Python 3.12 (with the issue-store requirements) and an `af` wrapper whose PATH puts
     it first, while the agent's shell keeps `testbed` active;
   - a Claude Code native install, tmux and gh;
   - a non-root user owning `/testbed` and the conda env;
   - a post-worktree step that installs the worktree editable into `testbed`, and rebuilds
     extensions where the repository has them;
   - a measured emulation overhead on the operator's aarch64 machine. Otherwise build arm64 images
     (`ImageSpec.arch="arm64"`), accepting that old linux-64-pinned envs may not resolve.
5. **Confirm the harness before building on it.** IMPLREADME C says its interface is recalled. The
   current SWE-bench (@02e7a74) reads `image` and `eval_script` from each dataset row, needs a
   docker daemon the factory container lacks, and defaults to a 1800-second test timeout. Grading
   therefore runs outside the factory container, on the host or in a separate runner. That runner
   is itself a tool 1.4 must allow for.
6. **Plan for other environment formats.** Verified is all Python and all older than 2023-08-07,
   so newer public items (G) and other languages (3.5) must come from other sources with their
   own environment formats. Steps 1–4 must not be SWE-bench-specific.

Public sources: SWE-bench @02e7a74 (https://github.com/SWE-bench/SWE-bench/tree/02e7a74ffd0b707aab73d203fe87bdc7c76afc8e);
SWE-bench Verified (https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified); Docker Hub
`swebench/sweb.eval.x86_64.*`; the GitHub Actions runs linked above; Claude Code docs
(https://code.claude.com/docs/en/tools-reference, https://code.claude.com/docs/en/env-vars);
Django unit-test docs (https://docs.djangoproject.com/en/5.0/internals/contributing/writing-code/unit-tests/,
"the entire suite … takes a while", no figure given). Items marked "recalled" were not checked.
