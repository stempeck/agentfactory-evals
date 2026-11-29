# Concern #2 Investigation: a container the project creates runs `af` and Claude Code on the Max subscription without touching the host, and the script and its tests run on Linux and macOS without extra tools

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Requirements under test (IMPLREADME.md, read in full; quoted by section and line):

- 1.2 (line 93): "Agents run in a container the project creates. `af` is never installed or run on the host."
- 1.4 (line 97): "The script and its tests run on Linux and on macOS without extra tools installed."
- 6.4 (line 189): "Nothing stored contains a credential."
- 9.1 (lines 234-235): "viewable by opening it locally. No service has to be running."
- 10.1 (lines 246-247): "Eval runs spend from the Max subscription. No separately billed key is used"
- Environment (line 593) and the Fact at lines 74-75 ("starting it in a container can trigger that deletion").

`pro-data/` was not opened for this concern. No figure stated in IMPLREADME.md depends on it here.

## Verdict: VALIDATED

## Summary

The sub-claims split. Three can be met with work: running Claude Code on the Max subscription inside a project-built container without an API key (10.1), a dashboard that needs no service (9.1), and keeping `af` off the host (1.2). This dev environment already proves the first one. It is a Docker container whose Claude Code signs in with a `subscriptionType=max` OAuth credential file, and no API-key variable is set.

Two do not hold as written:

1. **1.2 and 1.4 contradict each other.** A container the project creates needs a container runtime on the host. Stock macOS ships none, and stock Ubuntu ships none. agentfactory itself lists Docker as a prerequisite (`quickdocker.sh:16-18`, `README.md:109`). The SWE-bench harness that C names for grading also needs Docker plus Python/pip on whatever machine grades. It recommends x86_64 and calls arm64 support "experimental".
2. **Nothing in agentfactory or Claude Code guarantees 6.4.**
   - On Linux, Claude Code keeps the subscription credential in `~/.claude/.credentials.json`, next to the session transcripts that 6.2 says to copy.
   - `af` exports the dereferenced telemetry `Authorization` header into every agent's process environment, and `af` never clears an ambient `ANTHROPIC_API_KEY`.
   - Claude Code's subprocess credential scrub is opt-in. `af` does not set it, and it leaves GitHub tokens in place.

The existing container tooling (`quickdocker.sh`) is also unusable for this project as written. It is interactive, demands a broad GitHub PAT, clones agentfactory's default branch rather than a pin, and never signs Claude Code in. Its tests are written in Go, which is itself an extra tool on the host.

The requirements treat the host as needing nothing and the container as holding no credentials. Neither is true, so the design must make both explicit.

| Sub-claim | Holds? | Deciding evidence |
|---|---|---|
| 1.2: the project can create a container that runs `af` + Claude Code, with `af` never on the host | **Holds with new work.** The agentfactory Dockerfile is multi-arch and quickstart pins Claude Code. `quickdocker.sh` cannot be reused as-is. | `Dockerfile:1,25-30`, `quickstart.sh:105,1322-1394`, `quickdocker.sh:478,540,646,716,805` |
| 1.4: script **and tests** run on Linux and macOS **without extra tools** | **Fails as written.** 1.2 forces a container runtime, and no stock macOS or Ubuntu has one. Grading via SWE-bench adds Docker, Python and pip. | runtime probe below; `quickdocker.sh:16-18`; SWE-bench README |
| 1.4: a host-side script language exists that runs unmodified on both | **Holds.** POSIX sh plus POSIX awk, in a bash-3.2-safe subset. agentfactory's host script already keeps to it. | bash-4 / GNU-only grep of `quickdocker.sh` = none; prototype run under `dash` and `bash --posix` |
| 6.4: nothing stored contains a credential | **Not guaranteed by anything that exists.** It is achievable only with an allowlisted copy-out plus a credential-scan gate the project must build. | Claude Code credential storage docs; `USING_AGENTFACTORY.md:868-879`; `models.go:265-266`; IMPLREADME seed item 9 (lines 474-475) |
| 9.1: dashboard viewable locally, no service | **Holds.** A single self-contained HTML file with inline SVG, generated with POSIX tools. | prototype: SVG well-formed, 0 external URLs |
| 10.1: Max subscription, no separately billed key | **Holds with conditions.** It breaks if an API key is ambient, if `--bare` is used, or if a `/login` sign-in lapses during an unattended run. | auth precedence docs; `models.go:265-266`; headless docs on bare mode |

## 5-Whys Analysis

### Why #1: Why can the requirement set not be met exactly as written?

1.2 puts the agents in "a container the project creates" (IMPLREADME line 93). Creating a container needs a container runtime (CLI plus daemon or VM) on the machine that runs the script. 1.4 (line 97) requires that machine to have no extra tools.

- agentfactory's own container creator states the prerequisite at `quickdocker.sh:16-18`: "Prerequisites: Docker installed and running; GitHub PAT with repo and read:org scopes".
- agentfactory's README lists "Docker (optional, for containerized setup)" among the prerequisites (`README.md:100-109`).
- macOS ships no container runtime. Docker Desktop, Colima, OrbStack, Podman Desktop and Apple's open-source `container` CLI are all separate installs.
- Ubuntu ships neither docker nor podman by default. Fedora Workstation ships podman. That is recalled, not checked.

So under any literal reading, 1.4 forbids what 1.2 requires.

### Why #2: Why can the project not avoid needing a runtime on the host, for example by nesting inside the operator's existing container?

The development environment is itself a container, and it has no runtime or socket.

- `/.dockerenv` exists, the kernel is `7.0.14-linuxkit` on `aarch64`, and the root filesystem is an overlay under `desktop-containerd`. That is Docker Desktop's VM, most likely on an Apple-silicon Mac (inferred, not confirmed).
- `command -v docker podman nerdctl colima limactl buildah` finds nothing, and there is no `/var/run/docker.sock`.

Nesting from here is impossible, so container creation must run on the real host. IMPLREADME's Environment section (line 593) confirms that `pro-data` sits at `~/af/agentfactory-evals/pro-data` "in the container". The operator already works inside a container, and the eval container would be a sibling of it, created from the host.

Grading compounds the dependency. C "Harness" (lines 319-324) uses the SWE-bench harness, whose README says: "SWE-bench uses Docker for reproducible evaluations"; install with `pip install -e .`; "We recommend running on an `x86_64` machine with at least 120GB of free storage, 16GB of RAM, and 8 CPU cores"; and "Support for `arm64` machines is experimental" (checked: https://github.com/SWE-bench/SWE-bench). That adds Python and pip, and an arm64 risk on the likely host.

### Why #3: Why does agentfactory's existing container tooling not already satisfy 1.2 and 1.4 for this project?

`quickdocker.sh` is built for a person at a terminal, and it cannot honour the pin that 1.1 requires.

- **Interactive.** It prompts with `read -rsp "  GitHub PAT: "` (`quickdocker.sh:478`) and `read -rp "  Remove and recreate? (y/N): "` (`:540`). It runs quickstart with `docker exec -it` (`:716-717`) and ends in an interactive shell (`:805`). Without a TTY, `-it` fails, which breaks "runs it with nobody present" (2.1).
- **Broad GitHub credential.** It requires a PAT with "repo and read:org scopes" (`:18`, `:471-485`) and installs it with `gh auth login --with-token` (`:625`). Every agent in the container can then reach every repository the operator can, which pulls against 1.3.
- **No pin.** It clones agentfactory with `gh repo clone "$AF_REPO"` (`:646`), which takes the default branch. The script has no `--branch`, `checkout` or ref option (grep returned none), so 1.1's "installs a pinned version" is not met.
- **No Claude sign-in.**
  - `quickstart.sh` installs a pinned Claude Code (`CLAUDE_CODE_VERSION="2.1.322"`, `quickstart.sh:105`; `_install_claude`, `:1322-1394`) but never signs it in.
  - The README's only instruction is "After installation, run `claude` once to authenticate" (`README.md:149-152`).
  - `af` source contains no `CLAUDE_CODE_OAUTH_TOKEN` or `.credentials.json` handling (grep of `internal/`, `cmd/`, `hooks/`, `py/`).
- **Its tests are Go.** `quickdocker_test.go:1-5` is `package main`, run with `go test`, and Go is not on a stock macOS or Linux host.

One part does work. The host-side path of `quickdocker.sh` has no bash-4 constructs and no GNU-only utilities (both greps returned none), and it handles macOS deliberately (`setsid`→`nohup` fallback at `:322-326`, `open`/`xdg-open` at `:330-333`). A bash-3.2/POSIX host script that drives Docker on both OSes is therefore feasible. It is the runtime itself that is the extra tool.

### Why #4: Why are the Max subscription (10.1) and "nothing stored contains a credential" (6.4) not automatically true once Claude Code runs in a container?

Because of how Claude Code and `af` handle credentials. All quotes below were checked against the public docs.

**Where the credential lives.** "On Linux, credentials are stored in `~/.claude/.credentials.json` with file mode `0600`." On macOS they live "in the encrypted macOS Keychain" (https://code.claude.com/docs/en/authentication).
- A macOS host's login therefore cannot be mounted into a Linux container. The credential has to be created inside the container, or minted with `claude setup-token`, which "does not save the token anywhere".
- The devcontainer page says `~/.claude` holds "its authentication token, user settings, and session history". The transcripts that 6.2 copies sit beside the credential.
- The same page warns that containers "do not prevent a malicious project from exfiltrating anything accessible inside the container, including the Claude Code credentials stored in `~/.claude`" (https://code.claude.com/docs/en/devcontainer).

**Precedence: an API key beats the subscription.** The order is `ANTHROPIC_AUTH_TOKEN` (2), then `ANTHROPIC_API_KEY` (3), then `apiKeyHelper` (4), then `CLAUDE_CODE_OAUTH_TOKEN` (5), then `/login` subscription credentials (7). "In non-interactive mode (`-p`), the key is always used when present."
- `af` deliberately does not protect against this. `internal/config/models.go:265-266`: "ANTHROPIC_API_KEY is deliberately EXCLUDED: security.md I2 decides it is never auto-cleared, since default-profile agents may legitimately authenticate via an ambient Anthropic key."
- An API key inherited by the container would therefore silently bill outside Max, breaking 10.1.

**Bare mode never reads the subscription.** "In bare mode, Claude Code never reads OAuth credentials or the system keychain", and "`--bare` ... will become the default for `-p` in a future release" (https://code.claude.com/docs/en/headless).
- The "model alone" row (E2) is the natural place to reach for `claude -p --bare`. That would require an API key and break 10.1.

**Sign-ins expire.** "Using Claude Code doesn't extend the login". Once a stored login lapses, "model requests fail with `Login reached its time limit` or `Login expired`" (authentication docs).
- The dev credential file has `refreshTokenExpiresAt` (structure inspected, values never printed). An unattended multi-day cycle can outlive it.
- `setup-token` gives "a one-year OAuth token".

**Credentials in the agent environment.**
- `af` puts dereferenced secrets on the claude process's environment. `USING_AGENTFACTORY.md:868-879` shows a recipe that has to redact `ANTHROPIC_AUTH_TOKEN|ANTHROPIC_API_KEY|OTEL_EXPORTER_OTLP_HEADERS` because "The process holds `file:` secret references already dereferenced". `USING_TELEMETRY.md:88` shows that header is `"Authorization": "file:.agentfactory/secrets/telemetry.auth"`.
- Claude Code's Bash children inherit that environment unless `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` is set (https://code.claude.com/docs/en/env-vars). `af` never sets it (grep: none).
- Even when set, the scrub "leaves GitHub tokens ... in place". On Linux it also isolates Bash in a PID namespace so "`ps`, `pgrep`, and `kill` can't see or signal host processes". Whether `af` tolerates that is unverified.
- File credentials are not covered by any scrub: `~/.claude/.credentials.json`, the gh `hosts.yml` (present in this container), and `.agentfactory/secrets/` (present: `telemetry.auth`, `telemetry.root`).

**The project's own requirements already show raw factory material can carry credentials.** Seed item 9 (lines 474-475): "Credentials, account ids and personal email addresses were removed from the export and the result scanned again."

### Why #5 (root cause): Why do the requirements not already account for this?

The requirements treat the container boundary as free on both sides, and it is not:

- **Host side:** creating and grading in containers needs a container runtime on the host, plus Python/pip for SWE-bench. Those are extra tools on every stock macOS and Ubuntu install. 1.4 is written as though the host needed nothing.
- **Container side:** running on the Max subscription needs a live OAuth credential inside the container. Agents can read it, it sits next to the transcripts that must be stored, and `af` exports other secrets into the agent environment. 6.4 is stated as a property of the store, but nothing in agentfactory or Claude Code enforces it.

Neither gap is missing *capability*:
- a POSIX host script, a static dashboard and subscription auth in a container all exist or were demonstrated;
- what is missing is an explicit allowance for the runtime in 1.4, and a project-owned enforcement point for 6.4 and 10.1.

## Evidence Gathered

agentfactory references are to the public repository at commit `54e6f11` (the same commit as the installed `af v0.5.0-1-g54e6f11`).

| Finding | Source | Evidence |
|---|---|---|
| agentfactory's container creator requires Docker and a broad PAT | `quickdocker.sh:16-18` | "Docker installed and running"; "GitHub PAT with repo and read:org scopes" |
| Docker is a listed prerequisite | `README.md:100-109` | "Docker (optional, for containerized setup)" |
| Claude sign-in is a manual step | `README.md:149-152` | "After installation, run `claude` once to authenticate." |
| quickdocker prompts and needs a TTY | `quickdocker.sh:478,540,716-717,805` | `read -rsp "  GitHub PAT: "`, `read -rp "  Remove and recreate? (y/N): "`, `docker exec -it ... ./quickstart.sh`, `docker exec -it -u dev ... bash` |
| quickdocker installs the PAT in the container | `quickdocker.sh:625` | `echo "$GH_TOKEN" \| docker exec -i -u dev "$CONTAINER_NAME" gh auth login --with-token` |
| quickdocker does not pin agentfactory | `quickdocker.sh:646` | `gh repo clone "$AF_REPO"`; no ref/branch/checkout option anywhere in the file |
| Base image is multi-arch Ubuntu | `Dockerfile:1,25-30` | `FROM ubuntu:24.04`; `ARCH=$(dpkg --print-architecture)` with amd64 and arm64 SHA256 values |
| Claude Code is pinned and Linux-only, no sign-in | `quickstart.sh:105,1324-1326` | `CLAUDE_CODE_VERSION="2.1.322"`; "the pinned release binary is a Linux build; not installing it on $(uname -s)" |
| quickdocker's tests need Go | `quickdocker_test.go:1-5` | `package main` / "`go test . -run 'TestQuickdocker' -v`" |
| `af` never clears an ambient API key | `internal/config/models.go:265-266` | "ANTHROPIC_API_KEY is deliberately EXCLUDED ... never auto-cleared" |
| `af` puts dereferenced secrets in the agent process env | `USING_AGENTFACTORY.md:868-879`; `USING_TELEMETRY.md:88` | redaction of `OTEL_EXPORTER_OTLP_HEADERS`; `"Authorization": "file:.agentfactory/secrets/telemetry.auth"` |
| `af` sets no env scrub and no transcript retention | grep of `internal/`, `cmd/`, `hooks/`, `quickstart.sh` | no `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`, no `cleanupPeriodDays` |
| perfeval warns that launching claude in the factory can purge transcripts | `.claude/skills/perfeval-agent/SKILL.md:18-21` | "never run `claude` inside the factory environment: a launch there can purge the old session transcripts" |
| perfeval needs only python3 + git | `.claude/skills/perfeval-agent/scripts/perfeval.py:1,434,1211` | `#!/usr/bin/env python3`; `subprocess.run(["git", ...])` only |
| Subscription auth precedence and setup-token | https://code.claude.com/docs/en/authentication (checked) | precedence list 1-7; "generate a one-year OAuth token with `claude setup-token`"; "requires a Pro, Max, Ultra, Team, or Enterprise plan" |
| macOS credentials live in the Keychain; Linux in a file | same page (checked) | "On macOS, credentials are stored in the encrypted macOS Keychain"; "On Linux ... `~/.claude/.credentials.json` with file mode `0600`" |
| Bare mode never uses the subscription | https://code.claude.com/docs/en/headless (checked) | "In bare mode, Claude Code never reads OAuth credentials or the system keychain." |
| Env scrub is opt-in and keeps GitHub tokens | https://code.claude.com/docs/en/env-vars (checked) | `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` "Set to `1` to strip credentials ..."; `GITHUB_TOKEN`, `GH_TOKEN` "Leaves it in place" |
| Container credentials can be exfiltrated by the agent | https://code.claude.com/docs/en/devcontainer (checked) | "do not prevent a malicious project from exfiltrating anything accessible inside the container, including the Claude Code credentials stored in `~/.claude`" |
| SWE-bench needs Docker + pip; arm64 is experimental | https://github.com/SWE-bench/SWE-bench (checked) | "SWE-bench uses Docker"; "`pip install -e .`"; "Support for `arm64` machines is experimental"; x86_64, 120GB, 16GB RAM recommended |
| macOS arm64 GitHub runners cannot run Docker | https://github.com/actions/runner-images/issues/9460 (checked) | "Unfortunately it's an architectural issue. We can do nothing about it." (2024; current status not re-confirmed) |
| jq is supplied by macOS only from Sequoia | https://formulae.brew.sh/formula/oq (checked, third-party) | "Uses from macOS: jq (since macOS Sequoia)" |
| IMPLREADME says raw factory exports needed credential removal | IMPLREADME.md lines 474-475 | "Credentials, account ids and personal email addresses were removed from the export and the result scanned again." |
| IMPLREADME already has a skip pattern for absent prerequisites | IMPLREADME.md lines 469-471 | "a test that needs `pro-data/` reports itself skipped" |

Recalled, not checked:

- Stock macOS ships bash 3.2.57, zsh, BWK awk, BSD sed/date/stat/find, `perl`, `curl`, `sqlite3` and `shasum`.
- On stock macOS, `/usr/bin/python3` and `/usr/bin/git` are shims that ask for the Xcode Command Line Tools. With CLT installed, Python is 3.9.x.
- GNU `timeout` is absent on macOS.
- Chromium blocks `fetch()` of sibling files from a `file://` page, while `<script src>` works.
- Docker Desktop's licence is free for personal use, education, non-commercial open source and small businesses, and paid otherwise.

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Container runtime present in this environment | `command -v docker podman nerdctl colima limactl buildah` | **FAIL**: all absent; `/var/run/docker.sock` absent |
| Is this environment a container (nesting needed)? | `ls /.dockerenv; uname -a; cat /proc/1/cgroup; grep ' / ' /proc/self/mountinfo` | **Yes**: `/.dockerenv` present; `7.0.14-linuxkit ... aarch64`; cgroup `0::/`; overlay root under `desktop-containerd` (Docker Desktop VM) |
| Max subscription works inside a container today | `jq 'paths' ~/.claude/.credentials.json` (keys only); `subscriptionType`; env presence tests | **PASS**: credential file 0600 with `claudeAiOauth.{accessToken,refreshToken,expiresAt,refreshTokenExpiresAt,subscriptionType,...}`; `subscriptionType=max`; `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN` all unset. No value printed. |
| Dev factory profiles do not carry an API key | `jq '.models[] .env | keys' .agentfactory/models.json` | **PASS**: env keys limited to `ANTHROPIC_MODEL`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS` |
| Host script portability of agentfactory's creator | grep `quickdocker.sh` for `declare -A`, `mapfile`, `${x,,}`, `\|&`, `&>>`, `coproc`, `[[ -v`; and for `readlink -f`, `sed -i`, `date -d`, `stat -c`, `find -printf`, `xargs -r`, `grep -P`, `timeout`, `sha256sum`, `realpath` | **PASS**: none found; bash-3.2-safe host path |
| Pin support in quickdocker | grep `--branch\|checkout\|AF_REF\|AF_VERSION\|--ref` | **FAIL**: none; clones the default branch (`:646`) |
| Static dashboard from POSIX tools | prototype `c2/proto/dash.sh` (POSIX sh + POSIX awk; synthetic 5-row TSV) run under `dash` and `bash --posix` | **PASS**: rc=0 under both; outputs byte-identical; 5 `<circle>` points; SVG parses as well-formed XML; 0 external URLs. Not run under macOS BWK awk (no macOS host). |
| Credential-shaped strings in dev transcripts | count-only `grep -l -E` for `sk-ant-oat01-`, `sk-ant-api03-`, `gh[opsu]_`, `github_pat_`, `"accessToken"/"refreshToken"`, `Authorization ... Basic` over 37 `~/.claude/projects/**/*.jsonl` | **0 files matched**. No leak in this sample, but this does not show leaks cannot happen. |
| Credential-shaped strings in dev step telemetry | same patterns over `.agentfactory/telemetry/` | **0**. Step record fields are identity/timing only (`agent`, `step_id`, `model`, `formula_digest`, `af_version`, `checkout_commit`, ...) |
| `af` handles Claude OAuth / env scrub / retention | grep `CLAUDE_CODE_OAUTH_TOKEN\|.credentials.json\|SUBPROCESS_ENV_SCRUB\|cleanupPeriodDays` in af source | **None**: `af` relies on Claude Code's own login and sets neither the scrub nor retention |
| perfeval runs from stored files on a modest Python | `ast.parse(src, feature_version=(3,8/3,9/3,10))`; grep `subprocess.run` | **PASS**: parses as 3.8, 3.9 and 3.10 grammar; external commands are `git` only. Runtime APIs not exercised. |
| Not performed | creating or running any container; running on macOS; running `claude auth status` | Forbidden by the task rules (no container runs, no state change), no runtime present, and no macOS host. A `claude` launch here could also purge transcripts (`SKILL.md:18-21`). macOS claims rest on docs or recall as labelled. |

## Conclusion

**VALIDATED.**

- **The contradiction.** As written, 1.4 cannot coexist with 1.2. Every way of creating a container needs a runtime that neither stock macOS nor stock Ubuntu ships (Why #1, #2). The SWE-bench grading named in C also adds Docker, Python and pip, and is "experimental" on arm64, the architecture of the likely host.
- **The unenforced requirements.** Nothing guarantees 6.4 or keeps 10.1 safe. The subscription credential lives beside the transcripts that must be stored. `af` exports other secrets into agents' environments and never clears an ambient API key. Claude Code's scrub is opt-in and partial (Why #4).
- **What holds.** Subscription auth inside a container works today (this container). A host script in POSIX sh is feasible, and agentfactory's own host script already keeps to that subset. A service-free HTML dashboard was demonstrated. 1.2, 9.1 and 10.1 are reachable, with the conditions listed below.

What the design must do:

1. **Resolve 1.2 against 1.4 explicitly.** Read 1.4 as "no tools beyond one container runtime (Docker Engine or Docker Desktop, or Podman), which 1.2 makes necessary", and record that as an operator decision. The script detects `docker` or `podman` and exits with one clear message if neither is present. Flag Docker Desktop's licence condition (recalled) to the operator.
2. **Make the host side one POSIX sh script**, bash-3.2-safe.
   - No `timeout`, `sed -i`, `date -d`, `readlink -f`, `find -printf`, `xargs -r` or `grep -P`. No jq or python3 on the host (jq exists only on macOS 15+, and python3 is a CLT shim).
   - All JSON handling, `af`, `claude`, grading and perfeval run inside containers.
   - Copy results out with `docker cp` rather than writing through a bind mount. The image's `dev` user is uid 1001 here (ubuntu:24.04 already owns uid 1000), so on a Linux host, bind-mounted writes would leave repository files owned by another uid. That effect is inferred, not tested.
3. **Build the project's own image and container non-interactively** from the pinned agentfactory commit's `Dockerfile` and `quickstart.sh` (1.1). Do not reuse `quickdocker.sh`: it prompts, needs a TTY, takes a repo-wide PAT and clones an unpinned default branch. Give the container a GitHub token scoped only to the throwaway remote (1.3).
4. **Place grading deliberately.** Run the SWE-bench harness either in a separate grader container that holds the host's Docker socket and contains no agent, or on the host (which needs Python, another extra tool). Never mount the socket into the agent container, because that hands agents control of the host and breaks "without touching the host". Record arm64 "experimental" and the x86_64/120 GB guidance as a risk for an Apple-silicon host, to be tested in Increment 1.
5. **Split the tests into tiers.**
   - Tier 1: POSIX sh unit tests that need no runtime, run on Linux and macOS (CI: ubuntu and macos).
   - Tier 2: container tests that report themselves skipped when no runtime is present, mirroring seed rule 7 (lines 469-471).
   - Tier 2 cannot run on GitHub's arm64 macOS runners, or in this dev factory container, which has no socket. It runs on the operator's host and on Linux CI.
6. **Authenticate on Max without a key, and check before every run.**
   - Sign in once inside the eval container (`claude auth login`, or `claude setup-token`, which gives a one-year token). Keep the credential in a named volume through `CLAUDE_CONFIG_DIR`, or in a host file outside the repository and the raw directory (mode 0600), passed in per `docker exec`. Never mount it from a macOS host, where it lives in the Keychain.
   - Preflight before each cycle and each trial:
     - `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` and `apiKeyHelper` are absent;
     - the sign-in end date (`claude auth status --text`) lies beyond the projected cycle;
     - Claude Code is the pinned version with auto-update off (`DISABLE_AUTOUPDATER=1`);
     - no trial uses `--bare`, including the "model alone" row.
   - Record the auth method per trial, and mark a trial invalid if it was not the subscription.
7. **Enforce 6.4 in the project's copy-out step.**
   - Copy an allowlist only: step JSONL, the telemetry report JSON, transcripts under `projects/<dir>`, and the formula text. Never copy `~/.claude` or `.agentfactory/` wholesale (`.credentials.json`, `secrets/`).
   - Before compression, run a credential scan over every file: `sk-ant-oat01-`, `sk-ant-api03-`, `gh[opsu]_`, `github_pat_`, Bearer/Basic headers, `accessToken`/`refreshToken` keys, plus hash matches against the container's own secrets. A hit quarantines the trial, and the scan runs again as a pre-push check.
   - Consider `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` only after testing that `af` still works with its PID-namespace side effect.
8. **9.1:** generate one self-contained HTML file with inline SVG and the data embedded. No CDN, no `fetch()` of local files, no server.
9. **Container start:** set Claude Code's transcript retention (`cleanupPeriodDays`) high in the container's user settings before the first `claude` launch. `af` does not set it, and IMPLREADME lines 74-75 warn that starting in a container can trigger the 30-day deletion.
