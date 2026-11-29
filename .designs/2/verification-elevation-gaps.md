# Fidelity Verification Report

Scope: `elevation_assessment.md` and `six_sigma_gaps.md`. Checked 2026-11-29 against the real files.
Path shorthand: `$A` = `/home/dev/projects/agentfactory` · `$S` =
`/home/dev/af/agentfactory-evals/.agentfactory/store/formulas` · `$SK` =
`/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent` · `$ROOT` = this worktree.
`E` = elevation_assessment.md, `S6` = six_sigma_gaps.md. Every "read" below is `sed -n` or `grep -n`
on the absolute path. The store copy and the source copy of `fable-implement.formula.toml` are
byte-identical (`cmp`), so formula line numbers hold for both. Inside table cells the regex
alternation bar is written OR and a shell or jq pipe is written "piped to", so that every row
parses into its columns.

## Summary
- Total claims checked: 136
- Verified: 113
- Inaccurate: 6 (with corrections)
- Unverifiable: 3 (excluded)
- Unverifiable-external (documentation outside the repo): 14 (listed below)

INACCURATE rows: 13, 14, 23, 45, 55 (elevation_assessment.md) and 73 (six_sigma_gaps.md).
None of the six overturns a verdict or a gap; rows 55 and 73 change what the design may rely on.
Rows classed VERIFIED that carry a note in the Correction column: 3, 17, 35, 43, 70, 72, 98.

## Claim Details

| # | Claim | Source File | Classification | Correction (if inaccurate) | How verified |
|---|---|---|---|---|---|
| 1 | "One Factory Per Repo" at `$A/USING_AGENTFACTORY.md:805-807` | E | VERIFIED | | read L803-808: heading at L805, text at L807 |
| 2 | State path constructors at `$A/internal/config/paths.go:13-39`, `:72`, `:82` | E | VERIFIED | | read L1-90: constructors L13-39, `MemoryDir` L72, `AgentMemoryDir` L82 |
| 3 | `$A/quickdocker.sh:600-608` creates a factory container with no bind mount by default; vault, telemetry and transcripts are container-local | E | VERIFIED | Note: `docker run` spans L600-609 and also sets `--tmpfs /tmp` | read L536-630; `grep -nE '(^ OR [^a-zA-Z])-v  OR --mount OR --volume'` shows only three conditional `-v` args (L562, L582, L596) |
| 4 | Vault placed outside worktrees and agent directories for durability, `paths.go:64-72` | E | VERIFIED | | read L64-72 (comment names both directories and gives durability as the reason) |
| 5 | `$A/internal/cmd/reset.go:34-36`: `--reset` reports the vault "NOT touched" | E | VERIFIED | | read L31-37; the phrase is at L36 |
| 6 | af has no verb that empties the vault; verbs are add, list, show, graduate, expire, pin, unpin, import, export, status, check (`memory.go:103-208`) | E | VERIFIED | | `grep -nE 'Use: +"' memory.go` gives exactly those 11 at L103-208; `grep -nE 'Use: +"(delete OR clear OR purge OR rm OR remove OR wipe OR reset)'` returns nothing; `af memory --help` lists the same 11 |
| 7 | Learned-data cache at `$A/internal/telemetry/rebuild.go:10-16`; rebuilt at every step close and by `af telemetry rebuild` (`:27-28`, `:84`) | E | VERIFIED | | read L1-90: comment and const L10-16, two writers named L27-28, `RebuildLearnedDigests` L84; `done.go:239-242` refreshes the cache after each `step_end` |
| 8 | `git worktree add` at `$A/internal/worktree/worktree.go:505`; removal deletes only the worktree's own branch (`:749`, `:779`) | E | VERIFIED | | `grep -n` gives L505, L749, L779 (`git branch -D meta.Branch`) |
| 9 | `load-context` accepts four input forms; the third and fourth are a problem file path and inline requirements (`$S/fable-implement.formula.toml:149-150`), both MODE=issue | E | VERIFIED | | read L110-150: pull request L113, issue link L146, problem file L149, inline L150 |
| 10 | The pull-request leg stays: `gh pr create` at L1292 | E | VERIFIED | | read L1279-1322 |
| 11 | Profile names live in the tracked `.agentfactory/models.json` | E | VERIFIED | | `git ls-files .agentfactory` (6 files); `jq` on `models.json` |
| 12 | `instance_start` records formula digest, af version and commit, tokenomics state, checkout commit, input digest at `$A/internal/cmd/sling.go:835-862` | E | VERIFIED | | read L828-866 (fields set at L849-862) |
| 13 | "Correction to the snapshot. Its superseding fact 8 says no plain-text mode was found." | E | INACCURATE | Stale. The current snapshot fact 8 says the formula accepts four forms, two of them plain text (L149, L150), and notes its own correction dated 2026-11-29. The snapshot and the formula now agree; no correction to the snapshot is outstanding | read `codebase-snapshot.md` L53-58 |
| 14 | "MODE has two values, but MODE=issue covers four input forms" | E | INACCURATE | MODE has two values (`pr`, `issue`). MODE=issue covers THREE of the four forms (issue link, problem file path, inline requirements); the pull-request link form is MODE=pr (L113-115). The same file's Phase 0 row 5 states it correctly | read formula L110-150 |
| 15 | `compareChecks` at `$A/internal/cmd/telemetry_compare.go:365-385` runs 16 checks: distinct ids, arm size, formula, completion, steps closed, coverage, af commit, model, host version, checkout commit, input digest, attestation, base commit, digest, posture, nesting | E | VERIFIED | | read L360-385: function L365-384, 16 entries in that order |
| 16 | A failed check voids the verdict at `telemetry_compare.go:738-747` | E | VERIFIED | | read L730-750 |
| 17 | The verb voids on a model difference (`:374`) and on a short arm (`:432`) | E | VERIFIED | Note: the arm-size comparison is at L438 (function from about L430); arm size is 5 (`$A/internal/tokenomics/protocol.go:25`) | `grep -n 'compareCheckModel OR ProtocolArmSize'` |
| 18 | `instance_end` written at `$A/internal/cmd/done.go:706-720`; the formula is hashed again there | E | VERIFIED | | read L695-725: event L708, re-hash L719-721 |
| 19 | Host version field at `$A/internal/telemetry/event.go:293`, set from the harness version at `$A/internal/cmd/startup_cost.go:231` | E | VERIFIED | | read both lines |
| 20 | `--input-digest` flag at `sling.go:115`; a malformed digest is rejected at `:205-216` | E | VERIFIED | | `grep -n` L115; `validateInputDigest` L212-221, comment from L205 |
| 21 | `sling.go:700-706` refuses when a prior formula is still active | E | VERIFIED | | read L690-712 |
| 22 | Worktree cap at `worktree.go:475-481`; default 4 at `$A/internal/config/config.go:130`; 8 in the tracked `factory.json` | E | VERIFIED | | `grep -n` L475, L481, config.go L130; snapshot 6c (`max_worktrees: 8`) |
| 23 | `reset.go:16-88` "cleans beads, the worktree, `.runtime`, the checkpoint"; "af's reset owns four locations and deliberately spares a fifth" | E | INACCURATE | Incomplete. The function (L16-88) also removes the agent's integration pin (L42) and three files at the FACTORY root: the recovery breaker state `.runtime/recovery/<agent>.json` (L77), the startup measurement `.runtime/startup_turn/<agent>.json` (L80) and the startup mail latches under `.runtime/startup_signal/` (L83). So reset touches at least seven locations, three of them outside the agent directory | read reset.go L1-95; `grep -n 'func startupTurnDir OR func recoveryStateDir OR func startupSignalDir'` |
| 24 | Reset does not name telemetry, the formula store or transcripts | E | VERIFIED | | `grep -n -iE 'telemetry OR formula OR transcript OR projects' reset.go`: one hit, the words "formula beads" in a message (L27) |
| 25 | SessionStart hook entry for vault injection at `memory.go:1115-1122` | E | VERIFIED | | read L1105-1125 |
| 26 | Tokenomics state derived at `$A/internal/cmd/telemetry_attribution.go:68-78`; effort selection `tokenomics_admission.go:530-531`; boundary relaunch `:719` | E | VERIFIED | | read all three ranges (`tokenomicsState` L68-78; `boundaryEfficiencyRelaunch` L719) |
| 27 | Improvement hook at `$A/internal/cmd/improvement.go:30-36`, `:94`; a fired hook edits the factory's store copy of the formula | E | VERIFIED | | read L26-38 and L88-97 |
| 28 | Fidelity gate file `$A/internal/cmd/fidelity.go:93-94`; grader launch `install_hooks/fidelity-gate.sh:287`; log `:302`; mail `:343` | E | VERIFIED | | read each line |
| 29 | Watchdog flags at `$A/internal/cmd/watchdog.go:118-119`; recovery log path `recovery.go:272` | E | VERIFIED | | read L112-121; `grep -n -A` on `recoveryLogPath` |
| 30 | `DISABLE_AUTOUPDATER` at `$A/quickstart.sh:547`, `:1767` and `$A/internal/cmd/harness_window.go:152` | E | VERIFIED | | read each line |
| 31 | Push to the default branch at formula `:310-316` | E | VERIFIED | | read L296-336 (push at L315) |
| 32 | Formula `:1286-1292` opens the pull request on `origin`; the closing-reference check and the lock (`:1309-1319`) run only when the bead holds an issue link | E | VERIFIED | | read L1279-1322 (`if [ -n "$ISSUE_URL" ]` at L1309) |
| 33 | `$SK/SKILL.md:17-21`: never run `claude` in the factory environment (a launch can purge transcripts); never run `af` outside it | E | VERIFIED | | read L15-48 |
| 34 | `.gitignore:37`, `:40` keep private data untracked | E | VERIFIED | | `grep -n -E '^(pro-data/ OR IMPLREADME.md)' .gitignore` |
| 35 | Fast mode has no site in af: `grep -rnE 'FAST_MODE([^L] OR $) OR fast_mode OR fast mode OR fastMode'` over `$A/internal`, `$A/cmd`, both bootstrap scripts and the `USING_*.md` guides, tests excluded, returns nothing | E | VERIFIED | Note: true only when `testdata/` is excluded along with `_test.go`. Excluding `_test.go` alone, the grep returns three fixture lines under `$A/internal/statusline/testdata/` (`README.md:18`, `payload/effort_2_1_281.json:38`, `payload/full_2_1_212.json:27`). No production Go, shell or guide file matches, so "no site" holds | re-ran the grep with `grep -v _test.go` |
| 36 | `/home/dev/.cache/go-build` and `/home/dev/go/pkg/mod` exist on this machine | E | VERIFIED | | `ls -d` on both |
| 37 | Base image `agentfactory-base` at `quickdocker.sh:44` | E | VERIFIED | | `grep -n 'BASE_IMAGE='` |
| 38 | Reset failure paths at `reset.go:45-57` | E | VERIFIED | | read L39-63 |
| 39 | `--steps-log` takes one path and `--transcripts` repeats (`$SK/SKILL.md:39-45`) | E | VERIFIED | | SKILL.md L39-45; `perfeval.py:1025` (`--steps-log`, single) and `:1027` (`--transcripts`, `action="append"`) |
| 40 | `effort_level` is on `session_start` and `step_end` records | E | VERIFIED | | snapshot 6a key sets; `prime.go:125`, `done.go:236` |
| 41 | The task string given to `af sling --agent` is the inline form of L150 | E | VERIFIED | | `af sling --help` (task "embedded in the bead description"); formula L150 |
| 42 | Live `gh issue view` at intake, formula L147-148 | E | VERIFIED | | read L146-148 |
| 43 | "the only mounts are opt-in, `:562`, `:582`" | E | VERIFIED | Note: a third opt-in mount exists at L596 (`AF_CODEX_HOST_DIR`, read-only `~/.codex`). All three are conditional, so the statement holds; a design that lists the variables never to set needs all three | `grep -nE` for `-v ` in quickdocker.sh |
| 44 | ADR-019 L57-59: af must "not assume the container was built by our `quickdocker.sh`" | E | VERIFIED | | read ADR-019 L47-82; the phrase is at L58 |
| 45 | The documented bootstrap is `quickdocker.sh:645-717`, "ending in `af install --init` at `quickstart.sh:1802-1803`" | E | INACCURATE | Partial. `af install --init` is at L1802-1803, but it is not where the bootstrap ends. In the same function quickstart then provisions the manager and supervisor agents (L1809-1831); `main` (L3598-3651) then configures the shell, converges components, launches the optional web UI in the background, and sets up the telemetry backend by default. `quickdocker.sh` also runs steps after step 8 (vault link, build-host). The conclusion drawn (empty vault, no step records) is not contradicted, but an image taken after bootstrap holds two provisioned agents and an installed telemetry backend | read quickstart.sh L1798-1840 and L3584-3660; quickdocker.sh L640-800 |
| 46 | `af telemetry report` is computed from local records | E | VERIFIED | | `af telemetry --help`: "Timing comes from local records" |
| 47 | No container runtime on this machine | E | VERIFIED | | `command -v docker podman nerdctl colima`: all absent |
| 48 | Bootstrap described as taking "a few minutes" at `quickdocker.sh:714` | E | VERIFIED | | `grep -n 'a few minutes'` |
| 49 | ADR-019 Scope (L70-79) "does not constrain what a brand-new container is created with" | E | VERIFIED | | read L70-79; the sentence ends "at first `docker run`" |
| 50 | ADR-022 (L26-48) makes the vault durable by design | E | VERIFIED | | read ADR-022 L24-50 |
| 51 | ADR-015 (L58-115) makes the store copy the formula a factory runs | E | VERIFIED | | read ADR-015 L56-62 and L100-116 |
| 52 | The tracked `telemetry.json` holds a backend endpoint | E | VERIFIED | | snapshot 6c; file is tracked |
| 53 | One GitHub identity exists, with admin on both real repositories | E | VERIFIED | | snapshot 7c (recorded `gh api` output; not re-queried) |
| 54 | Bootstrap asks for a token "with repo and read:org scopes" (`quickdocker.sh:18`) and logs `gh` in with whatever token it is handed (`:29`, `:625`) | E | VERIFIED | | read L11-46; `grep -n 'gh auth login'` gives L625 |
| 55 | "Request speed is visible only as an OpenTelemetry attribute (snapshot fact 15), not on a step record" | E | INACCURATE | Partial. "Not on a step record" is right (no speed key in any step-record key set, snapshot 6a). "Only as an OpenTelemetry attribute" is wrong: the recorded transcript fixture `$A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl` (Claude Code 2.1.221) carries `speed` in the usage object of all 30 assistant records, value `standard`, and the statusline payload fixture carries a `fast_mode` boolean (`testdata/payload/effort_2_1_281.json:38`). six_sigma_gaps.md gap 7 is right; snapshot fact 15 rests on external documentation. Not confirmed for the pinned 2.1.322 | `jq -r 'select(.type=="assistant") piped to (.message.usage piped to keys piped to join(","))' <fixture> piped to sort piped to uniq -c`; `jq ... .message.usage.speed` |
| 56 | `instance_end` was not observed in this factory | E | VERIFIED | | `grep -c '"instance_end"'` on the four factory step files: 0 each |
| 57 | With no issue link the delivery block sets a plain closing line (L1291), still opens the pull request (L1292) and skips the self-check and lock (L1309-1319) | E | VERIFIED | | read L1279-1322 |
| 58 | `paths.go:13-82` is af's inventory of state locations; af offers no verb for the vault clear or the learned-data clear | E | VERIFIED | | rows 2 and 6; `af telemetry --help` verbs are on, off, status, report, band, usage, compare, rebuild, startup (no clear) |
| 59 | Clearing the cache without the records is undone at the next step close | E | VERIFIED | | `done.go:238-242` (`updateLearnedDigest` after each `step_end` append); rebuild.go L55-60 |
| 60 | MODE has two values | E | VERIFIED | | `grep -nE 'MODE='` (snapshot 3a): only `pr` and `issue` |
| 61 | This repository has no ADRs and no prior design | S6 | VERIFIED | | `ls $ROOT/docs` fails; `.designs/` holds only `2/` |
| 62 | Autonomous settings deny one tool (`$A/internal/claude/config/settings-autonomous.json:3-5`) and hold no web-tool, network or sandbox rule (grep count 0) | S6 | VERIFIED | | `cat -n` of the file (deny list is `AskUserQuestion`); `grep -ciE 'webfetch OR websearch OR network OR sandbox'` = 0 |
| 63 | Its Bash hook checks path containment; its permission-request hook is `af plugin guard-event permission` | S6 | VERIFIED | | settings L8-17 (`af containment-check` on `Bash OR Write OR Edit`), L39-48; `grep -lniE 'curl OR wget OR network' $A/internal/cmd/containment*.go` returns nothing |
| 64 | The vault survives every reset verb, `af sling --agent <name> --reset` included (`$A/USING_MEMORY.md:34-35`) | S6 | VERIFIED | | read L30-37 |
| 65 | Agent mail is delivered at session start (listed as a candidate carry-over channel) | S6 | VERIFIED | | settings-autonomous.json L82 (`af mail check --inject` under SessionStart) |
| 66 | `AF_MEMORY_HOST_DIR` documented at `quickdocker.sh:31-37` | S6 | VERIFIED | | read L31-37 |
| 67 | ADR-019 binds changes to `af`, not a harness that creates its own containers | S6 | VERIFIED | | ADR-019 Decision L51-59 and Scope L70-79 |
| 68 | The bootstrap asks for a token "with repo and read:org scopes" (`quickdocker.sh:16-18`, `:471-478`, `:625`) | S6 | VERIFIED | | read L16-18 and L465-480; L625 |
| 69 | The bootstrap token is a "classic" token that can write to every repository the account can | S6 | VERIFIED | | the script says "Personal Access Token (PAT)" with `repo` and `read:org`; `repo` is a classic-token scope name. The word "classic" is the analysis's, not the script's |
| 70 | Watchdog failure table (`watchdog.go:250-267`) holds HTTP 5xx, connection and LiteLLM signatures and no subscription-limit message | S6 | VERIFIED | Note: the table also holds two model-not-served signatures, and one LiteLLM row (`litellm.RateLimitError`, L263) whose cause text reads "plan window exhausted" (L247). That row matches a gateway error string only; no Claude Code limit message is in the table | read L244-270 |
| 71 | The acting identity is admin on both real repositories (snapshot fact 5) | S6 | VERIFIED | | snapshot 7c |
| 72 | A silent pane is nudged and respawned, up to `recovery.max_attempts` (3 in the tracked `startup.json`) | S6 | VERIFIED | Note: the cap is per `attempt_window_secs` (`$A/USING_RECOVERY.md:291`) | `jq .recovery.max_attempts` = 3; `af watchdog --help` (silence timeout, respawn); `grep -ci nudge watchdog.go` = 16 |
| 73 | `grep -rniE 'weekly limit OR usage limit OR hit your OR session limit'` over `$A/internal`, `$A/hooks`, `$A/cmd` "returns no hit" | S6 | INACCURATE | The grep returns three lines, all in `$A/internal/cmd/install_formulas/rapid-soldesign-plan.formula.toml` (L652, L653, L1183; the installed store copy has the same lines). That formula already detects a usage limit by grepping the last 15 pane lines for `API Error OR reached your .* limit OR usage limit`. Restricted to `*.go` and `*.sh` the grep returns nothing, so the conclusion about the watchdog stands; the limit strings and the pane-capture method are a precedent the design can reuse, and the formula's pattern (`reached your`) differs from the documented messages (`hit your`) | re-ran the grep; `sed -n '652,654p;1183p'` on the formula |
| 74 | `effort_level` on `session_start` and `step_end` is `os.Getenv` of the profile key (`$A/internal/cmd/prime.go:558-564`, `:125`; `done.go:236`) | S6 | VERIFIED | | read each range |
| 75 | A transcript captured from Claude Code 2.1.221 has no effort key in its per-request usage object, across all 30 assistant records of `main_excerpt.jsonl` | S6 | VERIFIED | | `jq` on the fixture: 30 assistant records, one key set (cache_creation, cache_creation_input_tokens, cache_read_input_tokens, inference_geo, input_tokens, iterations, output_tokens, server_tool_use, service_tier, speed); `.version` = 2.1.221 on all |
| 76 | The host reports the effort level at session scope in the statusline payload (`$A/internal/statusline/payload.go:35-36`) | S6 | VERIFIED | | read L28-40 (struct at L34-36) |
| 77 | No tracked profile sets `CLAUDE_CODE_SUBAGENT_MODEL` | S6 | VERIFIED | | `jq` select on `models.json` returns no profile |
| 78 | The cooperative handoff at a step boundary is a recovery rung (`$A/USING_RECOVERY.md:381`) that tokenomics off does not stop; tracked `startup.json` has `recovery.enabled: true`, `step_context.handoff_pct: 75` | S6 | VERIFIED | | read L377-383; `done.go:471` fires on occupancy at or above `HandoffPct` independently of the tokenomics operands; `jq` on `startup.json` |
| 79 | The window gate refuses a launch at `sling.go:244-251` unless `--accept-window` | S6 | VERIFIED | | read L200-256 |
| 80 | The transcript carries `speed` in each request's usage object, value `standard`, in all 30 records | S6 | VERIFIED | | `jq -r '... .message.usage.speed' piped to sort piped to uniq -c`: 30 `standard` |
| 81 | The statusline payload carries a `fast_mode` boolean (`testdata/payload/effort_2_1_281.json:38`) | S6 | VERIFIED | | read L30-42 |
| 82 | The fidelity gate grades through `claude -p` (`$A/hooks/fidelity-gate.sh:287`) | S6 | VERIFIED | | read L284-289; `cmp` shows this file identical to `internal/cmd/install_hooks/fidelity-gate.sh` |
| 83 | The capture is 2.1.221; this machine runs 2.1.322 | S6 | VERIFIED | | fixture `.version`; snapshot 7b; pin at `quickstart.sh:105` |
| 84 | `af sling` starts the agent in a tmux session; the next `af sling` for that agent errors on the active formula | S6 | VERIFIED | | `af sling --help`; `sling.go:700-706` |
| 85 | `instance_end` has one writer, `af done` at the last step (`done.go:702-708`) | S6 | VERIFIED | | `grep -rn EventInstanceEnd` non-test: only `done.go:708` writes it |
| 86 | The formula mails a supervisor at twelve sites (L169, 326, 439, 575, 645, 762, 916, 1286, 1288, 1311, 1315, 1318), several ending in `exit 1` | S6 | VERIFIED | | `grep -c 'af mail send supervisor'` = 12; `grep -n` gives exactly those lines; `exit 1` on L1286, 1288, 1311-1312, 1315, 1318 |
| 87 | `preflight-tests` branches on a failure on the default branch (`:300-308`): fix and push (`:310-318`), or file a bead, mail the supervisor and proceed (`:321-333`) | S6 | VERIFIED | | read L296-336 |
| 88 | The six tracked files were edited again the day they were first tracked (`90bdc3d`, then `bf413de`) | S6 | VERIFIED | | `git log` with ISO dates: 2026-11-29 01:20 UTC and 01:27 UTC; `bf413de` changed `models.json` and `startup.json` |
| 89 | Tracked `startup.json` has `start_dispatch: true`; `af up` then starts the dispatcher (`$A/internal/cmd/up.go:514`); it polls every 300 seconds (tracked `dispatch.json`) | S6 | VERIFIED | | `jq` on both files; read up.go L508-518 |
| 90 | `opus-5-5`, `opus-5-5-high`, `opus-5-5-medium` differ only in the effort key; `sonnet-5-5-high` differs from `opus-5-5-high` only in the model key; `default` differs from `opus-5-5` in three further keys | S6 | VERIFIED | | `jq` key-by-key diff of the four pairs |
| 91 | Six one-word switch files exist at the factory root | S6 | VERIFIED | | snapshot 6d |
| 92 | The pinned build defines sixteen named checks (`telemetry_compare.go:42-57`), among them tokenomics state per arm, nesting comparability, measured-step coverage and run completion | S6 | VERIFIED | | read L36-60; `grep -c 'compareCheck[A-Za-z]* *= "'` = 16 |
| 93 | The source's line citation for the default-branch push has drifted by three lines | S6 | VERIFIED | | push at L315 against the cited 318 |
| 94 | Profiles use undated model names | S6 | VERIFIED | | `jq '[.models[].ANTHROPIC_MODEL] piped to unique'` |
| 95 | af's settings set `DISABLE_AUTOUPDATER` (`settings-autonomous.json:2`) | S6 | VERIFIED | | `cat -n` L2 |
| 96 | The bootstrap installs Claude Code at a checksummed pin (`quickstart.sh:189`) | S6 | VERIFIED | | L189 labels claude's integrity as sha256; the pin and digests are at L105-107 and the verified download at L1330-1367 |
| 97 | `af sling --bare` slings an agent with no task | S6 | VERIFIED | | `af sling --help` |
| 98 | `minimalworker` ships with two steps (`$S/minimalworker.formula.toml:51, 84`) | S6 | VERIFIED | Note: the cited lines are the `id =` lines; the `[[steps]]` headers are L50 and L83 | `grep -c '^\[\[steps\]\]'` = 2; `grep -n '^id = '` |
| 99 | Without a formula there are no step records, no `instance_end` and no fidelity grading | S6 | VERIFIED | | `instance_start` has one writer (`sling.go:837`, at formula instantiation); `instance_end` one (`done.go:708`); the gate exits ok when no step is ready (`install_hooks/fidelity-gate.sh:124-134`) |
| 100 | The `af telemetry compare` bar is defined for five runs per arm | S6 | VERIFIED | | `af telemetry --help`; `protocol.go:25` |
| 101 | `grep -ci busy $SK/scripts/perfeval.py` is 0 | S6 | VERIFIED | | re-ran: 0 (also 0 in SKILL.md) |
| 102 | Gap-charging rules at `$SK/SKILL.md:162-165` | S6 | VERIFIED | | read L160-167 |
| 103 | The formula reacts to repository visibility only at `:1317-1318` | S6 | VERIFIED | | read L1317-1318 |
| 104 | af keeps one step-record file per agent with every run appended | S6 | VERIFIED | | snapshot 6a (`steps/<agent>.jsonl`, several `instance_start` per file) |
| 105 | The skill needs `af root`, `af agents list --json`, `af telemetry status`, `af telemetry report --agent … --json` (`SKILL.md:29-44`) and forbids `af` outside the factory (`:17-21`) | S6 | VERIFIED | | read L15-48 (L33, L40, L42, L43); `af agents list --help` shows `--json` |
| 106 | The skill picks the factory with the most records under `~/af/*` (`:31-33`) | S6 | VERIFIED | | read L31-33 |
| 107 | The skill measures by medians over runs and names model as a confound (rule 5, `:90-92`) | S6 | VERIFIED | | read L86-94 |
| 108 | The skill forbids starting `claude` in the factory environment (`:20-21`) | S6 | VERIFIED | | read L20-21 |
| 109 | The skill stops at the Verdict and applies a lever "only when asked" (`:209-210`) | S6 | VERIFIED | | read L205-212 (heading at L212) |
| 110 | The skill asks for five fresh runs per arm (`:239-240`) | S6 | VERIFIED | | read L239-240 |
| 111 | The word "payload" occurs in neither `SKILL.md` nor `perfeval.py` | S6 | VERIFIED | | `grep -ci payload` = 0 on each |
| 112 | Transcript directory naming at `SKILL.md:274-276` | S6 | VERIFIED | | read L272-277 |
| 113 | `af install` overwrites the store copy on any byte difference | S6 | VERIFIED | | `improvement.go:36-37`; snapshot section 4 |
| 114 | A title or description change turns two agentfactory tests red until the agent is regenerated; generated agent files must not be hand-edited (`SKILL.md:220-232`) | S6 | VERIFIED | | read L220-232; both test functions exist (`internal/cmd/formula_template_drift_test.go`, `identity_parity_test.go`) |
| 115 | The re-hash at `instance_end` is existing architecture (`done.go:702-713`) | S6 | VERIFIED | | read L702-721 (comment L711-714, re-hash L719-721) |
| 116 | macOS-specific handling at `SKILL.md:35-36`; af's bootstrap names Docker (`quickdocker.sh:17`) | S6 | VERIFIED | | read both |
| 117 | The installed af is v0.5.0-1-g54e6f11 | S6 | VERIFIED | | snapshot section 4 and 7b |
| 118 | `agentfactory-evals` `main` is unprotected | S6 | VERIFIED | | snapshot 7c |
| 119 | Formula text is agentfactory source under AGPL-3.0; this repository is MIT | S6 | VERIFIED | | `head -3` of both LICENSE files |
| 120 | A factory image taken after bootstrap starts cleanly in a new container; an af-launched session runs unattended in a home that has only the token (both marked UNVERIFIED by the analysis) | E | UNVERIFIABLE | | needs a container runtime; none here (row 47) |
| 121 | `af telemetry report` reproduces a multi-run report from concatenated per-trial step records with no bead store (marked UNVERIFIED by the analysis) | S6 | UNVERIFIABLE | | about a replay step that does not exist yet |
| 122 | Closed beads, shell history, build caches and test caches carry state between trials (listed "to be checked against the pinned build") | S6 | UNVERIFIABLE | | about a reused eval factory that does not exist yet |
| 123 | The SWE-bench harness grades each diff in a fresh container, from an image holding the repository at its starting commit | E | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 124 | SWE-bench rows carry the task as text in `problem_statement` | E | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 125 | A subscription token is injected by environment variable | E | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 126 | No exit code or structured field is documented for the usage-limit stop; the limit shows as a pane message | S6 | UNVERIFIABLE-EXTERNAL | | snapshot fact 16 and 8b; row 73's formula text is consistent with the pane message |
| 127 | A per-call `model` argument outranks `CLAUDE_CODE_SUBAGENT_MODEL`; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` overrides it | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 128 | The documented fast-mode evidence is the OpenTelemetry `speed` attribute with values `fast` or `normal` | S6 | UNVERIFIABLE-EXTERNAL | | snapshot fact 15 and 8b only |
| 129 | In `-p` an API key "is always used when present"; an API key outranks a subscription token | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 130 | The transcript format "changes between versions" | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 131 | `claude --bare` skips hooks and accepts only API-key authentication | S6 | UNVERIFIABLE-EXTERNAL | | the flag exists (snapshot 4b); the authentication limit is snapshot 8b only |
| 132 | SWE-bench verdict classes, the two failure flags, caching by run id and instance id, the 1800 s default timeout, the custom-instance path | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a only; `swebench` is not installed here |
| 133 | An audit found most of a sampled set of hard Verified problems reject correct fixes; fail-only repositories count a missing test as passed; the dataset licence is not verified | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 134 | SWE-bench needs Docker and its socket; prebuilt images are x86_64; arm64 is "experimental" | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a and fact 3 only |
| 135 | The subscription token lasts one year; a Claude Code start can run the retention sweep over existing transcripts; auto-compaction acts at `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b (the sweep-at-start is NOT VERIFIED there); the profile key itself is present (snapshot 6c) |
| 136 | GitHub behaviours the analyses mark UNVERIFIED: a fork offers its parent as pull-request base; a mention creates a cross-reference event; a pull request cannot be deleted; an unreferenced commit may become unretrievable; token types and scoping | E, S6 | UNVERIFIABLE-EXTERNAL | | not checked by the analyses and not checkable in this repository |

## External-documentation claims

| # | Claim | Source File | Which analyses depend on it |
|---|---|---|---|
| 123 | SWE-bench grades in a fresh container from an image at the starting commit | E | Elevation Phase 0 row 1 (the "simpler system" for Candidate 0); six-sigma gap 11 |
| 124 | The task travels as `problem_statement` text | E | Elevation Phase 0 row 5 and Candidate 3 |
| 125 | Subscription token by environment variable | E | Elevation Candidate 0 Q2; six-sigma gaps 7 and 29 |
| 126 | The usage limit has no documented machine-readable signal | S6 | Six-sigma gaps 4 and 36 |
| 127 | Sub-agent model precedence and the FORCE variable | S6 | Six-sigma gap 6 (c) and its ideal state |
| 128 | OpenTelemetry `speed` with `fast` or `normal` | S6 | Six-sigma gap 7; elevation Candidate 2 Q2 (row 55) |
| 129 | API key precedence, and `-p` always using a key | S6 | Six-sigma gap 7 (billing path through the grader) |
| 130 | Transcript format changes between versions | S6 | Six-sigma gaps 7 and 36 |
| 131 | `claude --bare` is API-key only | S6 | Six-sigma gap 15 |
| 132 | SWE-bench verdict classes, flags, cache key, timeout, custom instances | S6 | Six-sigma gaps 16 and 18 |
| 133 | Flawed-test audit, fail-only repositories, dataset licence | S6 | Six-sigma gaps 17 and 19 |
| 134 | Docker requirement, x86_64 images, arm64 experimental | S6 | Six-sigma gaps 11, 29 and 35 |
| 135 | Token lifetime, retention sweep at start, auto-compaction point | S6 | Six-sigma gaps 6 (d) and 29; elevation ownership row "Skill text" quotes the skill's own warning, which is verified as skill text (row 33) |
| 136 | GitHub fork, cross-reference, deletion, commit-retention and token-scope behaviours | E, S6 | Elevation Candidate 1 and "What the invariant demands on the remote"; six-sigma gaps 3 and 30 |

## Cross-analysis contradictions

The other verifier's report is "none", so only the two files in scope are compared.

1. **Where request speed is visible (a real contradiction).**
   - elevation_assessment.md, Candidate 2 Q2: speed "is visible only as an OpenTelemetry attribute
     (snapshot fact 15)".
   - six_sigma_gaps.md, gap 7: the transcript carries `speed` in each request's usage object, value
     `standard`, and the statusline payload carries a `fast_mode` boolean.
   - **The code supports six_sigma_gaps.md.** Command:
     `jq -r 'select(.type=="assistant") | .message.usage.speed' $A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl | sort | uniq -c`
     prints `30 standard`; `sed -n '38p' $A/internal/statusline/testdata/payload/effort_2_1_281.json`
     prints the `fast_mode` line. Snapshot fact 15 is wrong on the word "only"; it rests on external
     documentation that names no transcript field. Limit of this finding: the fixture is Claude Code
     2.1.221 and the pin is 2.1.322, and af's own code reads neither field (row 35), so the design
     must re-capture the vocabulary on the pinned version, as gap 7 already says.

2. **Fast mode "no site" against the `fast_mode` fixture (compatible, with a caveat).**
   - elevation_assessment.md, Ownership Map: the fast-mode grep "returns nothing".
   - six_sigma_gaps.md, gap 7: cites `testdata/payload/effort_2_1_281.json:38`.
   - Both hold. The elevation grep returns nothing only with `testdata/` excluded; with only
     `_test.go` excluded it returns the three fixture lines of row 35. No production file reads the
     field, so "AC-4.2 has no owner inside af" stands.

3. **How many input forms MODE=issue covers (elevation against the snapshot and against itself).**
   - elevation_assessment.md, "Correction to the snapshot": "MODE=issue covers four input forms".
   - elevation_assessment.md, Phase 0 row 5, and the snapshot's fact 8: four forms in all, the last
     three MODE=issue.
   - **The code supports three.** Command: `sed -n '110,150p' $S/fable-implement.formula.toml`
     (pull request link is MODE=pr at L113-115). The elevation's statement that the snapshot denies
     a plain-text mode is stale (row 13); six_sigma_gaps.md makes no claim on this point.

4. **Checked and found consistent** (same code, different citations):
   - The 16 compare checks: elevation cites the function (`telemetry_compare.go:365-385`), six-sigma
     the constants (`:42-57`). Both are right.
   - The `instance_end` writer: elevation `done.go:706-720`, six-sigma `:702-708` and `:702-713`.
     One block, L702-725.
   - The grader launch: elevation `internal/cmd/install_hooks/fidelity-gate.sh:287`, six-sigma
     `hooks/fidelity-gate.sh:287`. Two byte-identical files (`cmp`).
   - The vault and reset: elevation `reset.go:34-36`, six-sigma `USING_MEMORY.md:34-35`. Both say
     reset spares the vault.
   - The bootstrap token: both quote the same phrase from `quickdocker.sh`.
