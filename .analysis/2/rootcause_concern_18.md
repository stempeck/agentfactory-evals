# Concern #18 Investigation: Infrastructure-caused trial failures can be detected mechanically, voided and re-run, and provider-load noise can be controlled

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The requirement assumes four things: a trial touched by an infrastructure failure can be told apart
mechanically from an agent failure; such a trial can be voided and run again; the time cap (3.1)
never turns an infrastructure stall into a "failure"; and interleaving profiles item by item
controls provider-load drift. Each assumption is only partly true today.

1. **Nothing detects these failures today.** The open-source `af` detects none of the six
   Anthropic-native failure classes. Its watchdog needle table covers only HTTP 502/503/504 phrases,
   LiteLLM error classes, and gateway connection errors scoped to `/v1/messages`. Replaying the
   error texts Claude Code documents through that table matched 0 of 19; the 503 control matched
   (Tests T1 and T2).
2. **The only per-trial evidence is a transcript whose format is not public.** Claude Code's own
   documentation calls the transcript format "internal to Claude Code" and says it "changes between
   versions".
3. **A usage limit does not stop a trial.** By default an interactive subscription session waits
   in the open session and continues after the reset. The af watchdog nudges any pane silent for
   300 s, and per the documentation a sent prompt cancels that wait.
4. **Silent retries are invisible to the time measures.** They cost time without any failure, and
   neither wall-clock nor any silence-removing busy time discounts them. Field names suggest Claude
   Code keeps aggregates with and without retries (`totalAPIDuration`,
   `totalAPIDurationWithoutRetries`), but their meaning is unverified.
5. **The ±50% guide is real but is not a measurement.** USING_TELEMETRY.md:256 and
   `internal/tokenomics/band.go:27-37` set ±50% as a per-step "is this run normal" band, chosen so
   it does not "fire on every busy afternoon".
6. **Interleaving item by item contradicts requirement 2.4.** 2.4 runs the whole baseline before
   any other configuration. Interleaving also does not cancel model-specific load, or pairs split
   by a usage-limit stop.

So the risk is real. The design has to build the classifier, define the cap clock and the "touched"
threshold, and resolve the 2.4 ordering conflict.

## Requirement text under test

| Ref | Text (IMPLREADME.md) |
|---|---|
| 3.1 (:123) | "A trial over the cap is a failure." |
| 2.3 (:109-111) | "it stops by itself when the model reports the usage limit … No finished trial is ever run again." |
| 2.4 (:112-113) | "Breadth first: every item runs once under the baseline before any repeat or any other configuration starts" |
| 5.2 (:172) | "Speed: wall-clock, busy time, time over the cap." |
| 10.3 (:250) | "Hitting the weekly limit is a normal stop, not a failure (2.3)." |
| Threat 5 (:504-506) | "Nudges and respawns change a run … every respawn is recorded against its trial." |
| Threat 6 (:510-513) | "usage-limit errors (the weekly limit and a separate limit on Fable models), 130 network errors, credential and login errors, and one run that sat 15.7 hours without progress. A trial touched by any of these is invalid and is run again. It is never counted as a failure or as slow." |
| Threat 7 (:514-515) | "agentfactory's own guide allows ±50% on duration for that reason. Profiles are interleaved item by item, never run one whole profile after another." |

## 5-Whys Analysis

### Why #1: Why can't requirement 6 ("invalid and run again, never a failure or slow") be met with what exists?

No component classifies Anthropic-native infrastructure failures.

- **The watchdog's pane detector does not know them.** Its signatures (`agentfactory-oss@54e6f11`
  `internal/cmd/watchdog.go:250-267`) are `502 Bad Gateway`, `503 Service Unavailable`,
  `504 Gateway Timeout`, `connection refused`/`connection timed out` (only when `/v1/messages` is
  also in the pane, `:174-182`, `:257-258`), `unsupported_api_for_model`, `Invalid model name`, and
  six `litellm.*` classes. It has nothing for "You've hit your … limit", 529/"Repeated 529
  Overloaded", "Server is temporarily limiting requests", "Unable to connect to API", "No response
  from API", "Login expired · Please run /login" or "OAuth token has expired". Test T1 shows 0 of 19
  documented messages detected.
- **af does not read the statusline's `rate_limits` fields.** A search of `internal/` for
  `rate_limits|five_hour|seven_day|resets_at` returned nothing (T4).
- **perfeval does not separate infra time.** `/perfeval-agent`'s time attribution charges "the gap
  before an entry … to it: model time before thinking/text/tool_use" (`perfeval-agent/SKILL.md:162-164`).
  `classify()` (`perfeval.py:779-799`) has no case for API-error records, so retry and error time is
  booked as model time.
- **`af telemetry compare` has no infra check.** Its closed void vocabulary
  (USING_TOKENOMICS.md:185-190) lists `distinct_runs`, `arm_size`, `formula_matches`, …,
  `nesting_comparable`. None concerns errors, retries, limits, respawns or stalls.

### Why #2: Why is building the classifier harder than "grep the transcript"?

Because the only per-trial record of a model-side failure is the Claude Code transcript, and:

- **The format is not a contract.** The public documentation says: "The entry format is internal to
  Claude Code and changes between versions, so scripts that parse these files directly can break on
  any release." (https://code.claude.com/docs/en/sessions.md, "Where transcripts are stored").
- **Only two error markers are confirmed.** OSS af reads `isApiErrorMessage` and treats
  `message.model == "<synthetic>"` as "how Claude Code writes a failed request"
  (`internal/statusline/startup_occupancy.go:19`, `:97-101`).
- **The documented retry events belong to a different output.** The `system/api_retry` event and
  its fields (`attempt`, `max_retries`, `retry_delay_ms`, `error_status`, `no_response`, `error`)
  are documented for `claude -p --output-format stream-json`
  (https://code.claude.com/docs/en/headless.md, "Handle API retries"). af runs interactive sessions
  in tmux panes (USING_RECOVERY.md:14-15), so those events are not the af transcript.
- **The transcripts here hold no error records at all.** In this environment's transcripts (Claude
  Code 2.1.322) the record types present are `assistant`, `user`, `system/turn_duration`,
  `system/stop_hook_summary`, `api-request`, `api-request-blob`, `api-request-shape`, `attachment`,
  `queue-operation`, `cost-state` and others. No record carries `isApiErrorMessage`. The shape this
  Claude Code version writes for 429, 529, network, auth and usage-limit failures therefore could
  not be observed (T3).
- **Older shapes are recalled, not checked.** From memory, older versions wrote `system` records
  with subtype `api_error` and fields such as `retryInMs`, `retryAttempt` and `maxRetries`.

### Why #3: Why can't "touched by any of these" be applied as written?

1. **Silent retries leave no failure and no reliable trace.** Claude Code "retries transient
   failures up to 10 times with exponential backoff before showing you an error" (529, 5xx,
   timeouts, dropped connections, temporary 429s).
   - The 529 backoff runs from 500 ms up to a 32,000 ms ceiling
     (`CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS`/`…_MAX_DELAY_MS`).
   - A single attempt can wait for the first-byte deadline: "waited 3m, then 10m on the retry"
     (https://code.claude.com/docs/en/error-reference.md, "Automatic retries", "No response from
     API").
   - The only aggregate seen here is the field-name pair `totalAPIDuration` /
     `totalAPIDurationWithoutRetries` in `cost-state` records. It is present in some session files
     only, and its meaning is unverified (T3).
   - If "touched" includes silently recovered retries, the void rate can be large (Why #6).
2. **A usage limit is a wait, not a stop.**
   - "Automatic continue is on by default in interactive sessions signed in with a claude.ai
     subscription" (https://code.claude.com/docs/en/interactive-mode.md, "Wait for a usage limit to
     reset").
   - The wait ends without continuing when "You send a prompt", or when "the reset moves past
     24 hours" (the weekly limit can).
   - The af watchdog sends a prompt to every pane unchanged for 300 s: `--silence-timeout` default
     300 (`watchdog.go:119`, confirmed by `af watchdog --help`). The nudge text is at
     `watchdog.go:138-141`. `fable-implement` is in the tracked `watchdog_agents`
     (`.agentfactory/startup.json:54` on `origin/main` bf413de).
   - So a limit hit inside an af trial becomes a long run of nudges and limit errors, or a resume
     hours later. It does not become a clean stop.
   - 2.3 ("stops by itself when the model reports the usage limit") therefore needs a detector
     outside the session.
3. **Per-model limits are not visible in advance.** The statusline's `rate_limits` exposes only
   `five_hour`, `seven_day` and `spend_limit` (https://code.claude.com/docs/en/statusline.md). The
   Opus, Sonnet and (per IMPLREADME) Fable limits show only as an error message: "You've hit your
   Opus limit · resets …".
4. **Credential failures cannot recover unattended.** "Login expired · Please run /login" means
   Claude Code "cleared the saved credentials" (error-reference.md, "Login expired"). Every later
   trial would fail the same way, so this is a stop-the-cycle event, not a re-run.

### Why #4: Why doesn't af's stall and respawn machinery give the "recorded against its trial" evidence?

- **Nudges leave no af record.** `handleSilenceNudge` sends keys and resets a counter only
  (`watchdog.go:155-160`, called at `:1329-1334`). A nudge is visible only in the transcript, as a
  user prompt carrying the nudge text, which `perfeval.py:277-278` recognises as "watchdog nudge".
- **Respawns are logged, but not their cause or their run.** Each respawn appends to
  `.runtime/recovery_log.jsonl` with `v, at, agent, trigger, observed_pct, threshold_pct,
  session_id, instance_id, resumed_step, attempt, outcome` (`recovery.go:301-320`;
  USING_RECOVERY.md:269-273).
  - The watchdog's `crash` and `error_pattern` respawns pass no `TriggerDetail` (`watchdog.go:674-681`),
    so `instance_id` is empty (`recovery.go:1238`).
  - The matched cause text goes only to `<agentDir>/.runtime/last_error`, which is overwritten each
    time (`watchdog.go:594-601`) and lives inside the agent's worktree.
  - A trial can still be attributed by agent plus time window, because one agent name is one
    session at a time (IMPLREADME.md:541).
- **Stall backstops are coarse, and conditional.**
  - `progress_backstop` fires after 7200 s (tracked `startup.json:16`), and only when "an agent
    holds an open ready step but shows no step progress and no occupancy growth"
    (USING_RECOVERY.md:59).
  - `backend_stall_respawn` is an after-the-fact observation (`recovery.go:957-960`).
  - Neither bounded the 15.7-hour run IMPLREADME cites. That figure was **not reproduced (operator
    should recheck locally)**.

### Why #5: Why does the 3.1 cap collide with "never counted as a failure or as slow"?

- **No clock is named.** 3.1 says "A trial over the cap is a failure"; 5.2 records wall-clock, busy
  time and time over the cap. Neither says which clock the cap applies to.
  - On wall-clock, any infra stall or silent-retry burst that pushes a trial over the cap becomes a
    "failure". That contradicts Threat 6.
  - On busy time, an agent that idles without finishing (waiting for a prompt, being nudged) is
    never capped. Wall-clock is still needed as a kill bound.
- **Provider load can cause cap failures with no error event at all.** Load shows up as slower
  streaming or longer time to first byte. af itself treats duration as dominated "by backend
  latency on the day" (USING_TELEMETRY.md:256). A cap set without ±50% headroom can therefore fail
  a trial for load.
- **A trial killed at the cap needs a cause.** The classifier must read what the trial was doing
  at the kill (Conclusion, item 3).

### Why #6: Why don't interleaving and busy time already "control" load noise? (root cause)

1. **2.4 forbids interleaving the first baseline pass.** 2.4 runs "every item … once under the
   baseline before any … other configuration starts", which is "one whole profile after another"
   (Threat 7). With af's own ±50% day-scale tolerance, a whole-pass factor in [0.5, 1.5] on each
   arm maps a true 0.75 time ratio onto anything from 0.25 to 2.25 (T6). A 25% bar cannot be judged
   across sequential passes.
2. **Interleaving cancels only drift that is slower than a pair.** Trials of one agent run one at a
   time (IMPLREADME.md:541), and runs are about an hour each (`fable-implement` median 62 min, :54).
   A pair therefore spans one to several hours, and three cases escape it:
   - Hour-scale load swings stay as variance. Fixed order within a pair turns a diurnal trend into
     bias unless the order is randomised or counterbalanced.
   - Load specific to one model is not cancelled. "Opus is experiencing high load" is per model
     (error-reference.md). An Opus-vs-Sonnet row measures each model's load during the experiment.
   - A cycle stopped by the weekly limit (2.3, 10.3) can leave a pair's members days apart.
3. **Busy time does not remove retries or load.**
   - Retry backoff gaps (≤ 32 s for 529) and in-flight attempts sit inside "model" time
     (`perfeval.py:779-799`).
   - A silence-removal definition removes only gaps above its threshold. If in-flight request time
     counts as busy (it must, or one long thinking block with no intermediate record is dropped as
     a "silence"), then retries in flight count as busy too.
   - Slow streaming under load is busy by any definition.
   - IMPLREADME.md does not define busy time, and neither does the OSS tree (`grep -i busy` finds no
     definition).
4. **Voiding every "touched" trial is costly, and biased near the bar.** At an assumed Poisson
   infra-event rate λ, the void rate is 1−e^(−λT). Simulated with IMPLREADME's figures (62-minute
   median baseline, 25% faster candidate), T6 gives:
   - λ = 0.3/h: 27% of baseline trials voided.
   - λ = 0.6/h: 47% voided, about 1.9× the trials.
   - Because longer runs are voided more often, a true 25.0% saving measures as 23.7% at λ = 0.6/h,
     just under the ≥25% bar of A and F.2.
   - IMPLREADME gives 130 network errors in a month but no exposure hours, so λ is unknown.
   - The "130 network errors" figure was **not reproduced (operator should recheck locally)**. The
     export holds full transcripts for one agent only (IMPLREADME.md:441, :477-478).

**Root cause.** Requirement 6/7 states the outcome (void infra trials, cancel load) but rests on
three things that do not exist:
- an infrastructure classifier,
- a stable, documented transcript contract for it to read,
- a defined cap clock and "touched" threshold.

It also prescribes an ordering (interleaving) that 2.4 contradicts and that does not cover
model-specific load or split pairs.

## Evidence Gathered

### A. Per-class detection matrix

| Class | (i) Claude Code transcript / UI (public docs; field NAMES only from local transcripts) | (ii) af records today | Mechanically detectable today? |
|---|---|---|---|
| Usage limit: session, weekly, per-model (Opus/Sonnet; IMPLREADME adds Fable) | UI: "You've hit your session/weekly/Opus/Sonnet limit · resets …"; "Usage limit reached · limit resets …" / "Continuing automatically at … · Esc to cancel" (error-reference.md; interactive-mode.md). Transcript: failed-request records carry `isApiErrorMessage` / `message.model == "<synthetic>"` (startup_occupancy.go:19, :97-101). The exact usage-limit record shape for 2.1.322 was not observed. Statusline: `rate_limits.five_hour` / `seven_day` only, no per-model window | None. No needle (T1). `rate_limits` not read (T4). The watchdog nudge (watchdog.go:1329-1334) cancels the auto-wait | No |
| API overload (529 / `overloaded_error`) | API: "529 - `overloaded_error`: The API is temporarily overloaded." (https://platform.claude.com/docs/en/api/errors). Retried silently up to 10× (backoff 500 ms→32 s); after that "API Error: Repeated 529 Overloaded errors…". SDK category `overloaded` on retries, `server_error` when a 529 ends the turn (agent-sdk/typescript) | None for Anthropic-native text; only 502/503/504 phrases (watchdog.go:254-256) | Terminal: yes, via `isApiErrorMessage` (format version-bound). Silent retries: no, except unverified `cost-state` aggregates |
| Rate limit (429 `rate_limit_error`) | "API Error: Server is temporarily limiting requests (not your usage limit)" after retries; quota 429 is the usage-limit row | Only `litellm.RateLimitError`, mail-only (watchdog.go:262) | Same as 529 |
| Network (ECONNRESET, timeouts, "API Error" retries) | "Unable to connect to API", "Socket is closed", "Connection dropped", "API Error: No response from API (waited 3m, then 10m on the retry)", "API Error: The response stopped arriving. The response above may be incomplete.", "Connection lost before a response was produced". A mid-stream failure after a completed block keeps partial output and continues the turn | Only `connection refused/timed out` with `/v1/messages` co-present (watchdog.go:257-258) | Terminal: yes (version-bound). Mid-stream partials: only if the "may be incomplete" marker is persisted (unverified). Silent: no |
| Credentials / login (401, OAuth expiry, "Please run /login") | "Login expired · Please run /login", "OAuth token revoked · Please run /login", "Please run /login · API Error: 401 OAuth token has expired"; "401 - `authentication_error`" | Only `litellm.AuthenticationError` and the codex-subscription gateway path (watchdog.go:261, :326-373) | Terminal: yes (version-bound). Cannot recover unattended |
| Stall (no progress for hours) | No record while stalled. The last record tells the state: request in flight, error, tool call without a result, or waiting for a prompt | Pane silence 300 s → nudge, no durable record (watchdog.go:119, :155-160). `progress_backstop` 7200 s → `recovery_log` (startup.json:16; USING_RECOVERY.md:59). `backend_stall_respawn` observation (recovery.go:957-960) | Partly: needs a harness wall-clock and progress monitor |
| Watchdog nudge | User prompt containing "are you doing your job?" (watchdog.go:140) | No af record. perfeval classifies it (perfeval.py:277-278) | Yes, from the transcript |
| Respawn / recycle | New session file | `recovery_log.jsonl` trigger enum (recovery.go:55-87). No cause text, no `instance_id` for watchdog paths (watchdog.go:674-681; recovery.go:1238) | Yes, by agent + time window |
| Silent model switch (related to Threat 2) | Fallback chain is opt-in, per turn, "showing a notice when it switches"; a separate `switchModelsOnFlag` exists for Fable (model-config.md). Per-request `message.model` | Not checked by af | Yes, if each assistant `message.model` is compared to the profile |

### B. The "±50% on duration" guide (quoted)

| Finding | Source | Evidence |
|---|---|---|
| The band output | USING_TELEMETRY.md:248 | `duration_ms        612000             within_baselines (median 600000 ±50% ⇒ 300000..900000)` |
| The stated reason | USING_TELEMETRY.md:253-256 | "The tolerances widen with how much of the figure belongs to the host rather than to the step: peak occupancy is the tightest at ±20% … duration the loosest at ±50% because it is dominated by backend latency on the day." |
| The constant | internal/tokenomics/band.go:27-37 | "Duration is the loosest by a wide margin — it is dominated by backend latency, which is a property of the host on the day, not of the step — and a duration band tight enough to be interesting would fire on every busy afternoon." `BandDurationTolerancePct = 50` |
| What it is | band.go:108-114; USING_TELEMETRY.md:240-242 | A per-step "is this run normal" band around a learned median per (formula, step, model). It is a chosen tolerance, not a measured noise figure, and it is not a run-level comparison rule |

### C. Other evidence

| Finding | Source | Evidence |
|---|---|---|
| Transcript format is not a contract | https://code.claude.com/docs/en/sessions.md | "The entry format is internal to Claude Code and changes between versions, so scripts that parse these files directly can break on any release." |
| Retry budget and timeouts | https://code.claude.com/docs/en/agent-sdk/typescript | `CLAUDE_CODE_MAX_RETRIES` "Default `10`, capped at `15`. Each retry gets its own `API_TIMEOUT_MS` window"; `API_TIMEOUT_MS` "Default `600000`" |
| Error categories | agent-sdk/typescript; headless.md | `authentication_failed`, `oauth_org_not_allowed`, `account_on_hold`, `billing_error`, `rate_limit`, `overloaded`, `invalid_request`, `model_not_found`, `server_error`, `max_output_tokens`, `cloud_credential_error`, `unknown` (stream-json / SDK surfaces) |
| Retry-time aggregates exist (names only) | This environment's transcripts, Claude Code 2.1.322 | `cost-state` keys include `totalAPIDuration`, `totalAPIDurationWithoutRetries`, `totalDuration`, `totalToolDuration`. Present in some session files only. Meaning unverified |
| Per-request timing fields (names only) | Same | `api-request` keys `timestamp`, `requestDigest`, `params.model`, `params.output_config.effort`, …; `assistant` keys `requestId`, `timestamp`, `thinkingDurationMs`, `toolInputStreamMs`, `requestedModel`, `effort` |
| Dev factory recovery log uses the same schema | `/home/dev/af/agentfactory-evals/.runtime/recovery_log.jsonl` (key names only) | keys `agent, at, attempt, instance_id, observed_pct, outcome, resumed_step, session_id, threshold_pct, trigger, v`; trigger names seen: `backend_stall_respawn`, `unattributed_respawn` |
| Recovery defaults in force | tracked `.agentfactory/startup.json` (origin/main bf413de) :9-23, :46-58 | `"enabled": true`, `"progress_backstop_secs": 7200`; `watchdog_agents` includes `fable-implement` |
| Ordering contradiction | IMPLREADME.md:112-113 vs :515 | "every item runs once under the baseline before … any other configuration starts" vs "never run one whole profile after another" |
| "Finished" vs "run again" | IMPLREADME.md:111 vs :512-513 | "No finished trial is ever run again" vs "A trial touched by any of these is invalid and is run again" |
| IMPLREADME infra figures | IMPLREADME.md:510-513 | "130 network errors": not reproduced (operator should recheck locally). "15.7 hours": not reproduced (operator should recheck locally) |

## Tests Performed

| # | Test | Command | Result |
|---|---|---|---|
| T1 | Replay Claude Code's 19 documented native error texts through af's watchdog needle table, parsed from source (not retyped) | `python3 -I <scratchpad>/c18/needles.py <oss>/internal/cmd/watchdog.go` | 13 needles parsed. 0 of 19 detected: usage limit ×4, 529 ×2, 429 ×2, network ×6, retry spinner, auth ×4 |
| T2 | Positive control in the same run | same | "503 Service Unavailable" → `endpoint failure: HTTP 503 Service Unavailable [respawn]` (detected) |
| T3 | Record-type and field-name census of this environment's transcripts (names only, no values) | `python3 -I <scratchpad>/c18/fieldnames.py ~/.claude/projects` | No `isApiErrorMessage` records, no `system` error subtypes. `cost-state` carries `totalAPIDurationWithoutRetries`. Error-record shapes for 2.1.322 are unobservable here |
| T4 | Does af read `rate_limits` or detect usage limits? | `grep -rnE 'rate_limits\|five_hour\|seven_day\|resets_at' internal/` and `grep -riE 'usage.?limit\|hit your limit\|overloaded_error\|529\|ECONNRESET\|run /login'` | No matches in af code (only unrelated 401 handling for the telemetry backend and gateway paths) |
| T5 | Installed watchdog defaults | `af watchdog --help` | `--silence-timeout … (default 300)`, `--interval … (default 30)`, matching watchdog.go:118-119 |
| T6 | Arithmetic: load drift across whole passes, and survivorship bias of voiding "touched" trials (λ assumed) | inline `python3 -I` simulation, lognormal durations, median 62 / 46.5 min | Whole-pass factors in [0.5, 1.5] map a true 0.75 ratio to 0.25–2.25. Void rate 10% / 27% / 47% at λ = 0.1 / 0.3 / 0.6 per hour. Measured saving 24.7% / 24.2% / 23.7% for a true 25% |
| T7 | Run OSS Go unit tests for `isAPIErrorRecord` / `detectErrorPattern` | `go test ./internal/statusline/ …` | Not run: `/tmp` (and so the scratchpad) is mounted `noexec` ("fork/exec … permission denied"), and temp files are confined to the scratchpad. T1 replays the needle logic instead |
| T8 | IMPLREADME's 15.7 h figure against the seed export (boolean only) | inline `python3 -I` | Not reproduced (operator should recheck locally) |

## Sub-claims: which hold, which do not

| Sub-claim | Holds? | Why |
|---|---|---|
| Infrastructure failures can be detected mechanically | Partly | Terminal API errors carry `isApiErrorMessage` / `<synthetic>`; respawns are in `recovery_log.jsonl`; nudges are in the transcript. But no detector exists, the format is version-internal, silent retries leave no confirmed per-attempt record, usage limits wait instead of stopping, and per-model limits show only as text |
| A touched trial can be voided and re-run | Yes, with definitions | Append-only records (6.1) allow a VOID record and a new trial number (5.5). Needs: what "finished" means against 2.3; the re-run's place in the interleaving; the void-rate cost in 10.2's projection |
| Never counted as a failure or as slow | Not as written | The cap clock is unspecified (3.1 vs 5.2). Load slowness has no error signature. Silent-retry time is inside wall-clock and busy time |
| "agentfactory's own guide allows ±50% on duration" | Yes, as a quotation | USING_TELEMETRY.md:256; band.go:27-37. It is a chosen per-step tolerance, not a measurement. It argues against judging a 25% gain across separate passes |
| Interleaving item by item controls load drift | Partly | Cancels drift slower than a pair, but contradicts 2.4, does not cancel model-specific load, needs counterbalanced order, and breaks when a stop splits a pair |
| Busy time already discounts retries | No | Retry backoff and in-flight attempts count as model or busy time (perfeval.py:779-799). Only gaps above a silence threshold are removed. Busy time is undefined in IMPLREADME and the OSS tree |

## Conclusion

**VALIDATED.** Requirement 6/7 (with 3.1, 2.3, 5.2, 10.3) states outcomes that rest on a capability
that does not exist (Why #1, T1, T4) and on an unstable input format (Why #2). It leaves the cap
clock and the meaning of "touched" undefined (Why #3, #5). It prescribes an ordering that
requirement 2.4 contradicts and that does not by itself control load (Why #6). The ±50% citation is
accurate, but it describes a chosen per-step tolerance, not evidence that interleaving suffices.

**What the design must do:**

1. **Build an infra classifier in agentfactory-evals.** af supplies none, and its source cannot be
   copied (1.1).
   - Inputs per trial window: the main and every sub-agent transcript, the factory-root
     `recovery_log.jsonl` lines for the agent inside the window (matched by agent and `at`, since
     `instance_id` is empty on watchdog paths), af step records, and the harness's own
     wall-clock/progress monitor.
   - Pin the parser to the trial's recorded Claude Code version (5.5).
   - Treat any unknown record shape, missing transcript or unreadable log as **VOID-UNCLASSIFIED**.
     Count it separately and alarm on it; never grade it as a FAIL.
2. **Learn the record shapes by fault injection, not by recall.**
   - In the container, point `ANTHROPIC_BASE_URL` at a local fault proxy that returns 529, 429
     (with and without quota headers), 401/expired-OAuth, a usage-limit response, connection reset,
     no-first-byte and mid-stream cut.
   - Commit the resulting transcripts as synthetic fixtures, with ids removed (seed-data rules 4
     and 7). Re-run them whenever the pinned Claude Code version changes.
   - Verify what `totalAPIDuration` and `totalAPIDurationWithoutRetries` mean, and whether the
     pinned version writes per-attempt records.
3. **Fix the verdict order in advance (the F rule).**
   - (a) Any of the following makes the trial **VOID**, whatever the cap or the grade: a
     usage-limit, auth/login or turn-ending API-error record; a partial-response marker; an
     infra-class respawn (`crash`, `error_pattern`, `progress_backstop`, `dark_at_high_occupancy`,
     `backend_stall_respawn`, `unattributed_respawn`); a per-request `message.model` that differs
     from the profile; fast-mode speed (4.2).
   - (b) A usage-limit or auth event also **stops the cycle** (2.3, 10.3). Disable Claude Code's
     "Continue automatically at usage limit", and confirm its settings key, so that a trial never
     resumes hours later.
   - (c) If no hard event occurred, measured silent-retry time R is recorded. If wall-clock > cap
     but wall-clock − R ≤ cap, the verdict is VOID ("infra pushed it over"). Otherwise over the cap
     is FAIL.
   - (d) A trial killed at the stall or kill bound is classified by its last records:
     - a request in flight or an API error → VOID;
     - a tool call without a result → FAIL, unless the tool is an infra dependency (`gh`, the
       throwaway remote, package fetch) with a recognised infra error → VOID;
     - waiting for a prompt, or nudged without progress → FAIL.
4. **Define the clocks.**
   - Name the clock the 3.1 cap applies to. Keep a separate hard wall-clock kill bound, well below
     15.7 h. 5.2's "time over the cap" can only be measured up to that bound.
   - Set each cap with ±50% load headroom over the item's baseline upper quantile, or apply it to
     load-normalised time (output tokens ÷ request time per trial, from the transcripts).
   - Define busy time in a tracked file, so that in-flight request time counts as busy and R is
     reported beside it.
5. **Decide what "touched" means before any run.** Recommended: void on terminal and hard events
   only. Do not void silently recovered retries; record them, and void only above a pre-registered
   share of busy time. Voiding every retry inflates trials by 1/(1−void rate) and shifts savings
   near the 25% bar (T6). Measure the void rate and R per profile in the noise-floor run (D), and
   fold the expected void rate into the projected trial count (10.2).
6. **Resolve 2.4 against Threat 7, and specify the interleaving.**
   - The breadth-first baseline pass serves coverage and resumption only.
   - Every comparison (D, F.2, F.3, 7.4) uses baseline trials run interleaved with the candidate, in
     blocks of one trial per profile per (item, repeat), with randomised or counterbalanced order.
   - Pre-register a maximum time span per block. A block split by a stop or a void re-run beyond
     that span is dropped from paired timing analysis but kept for pass/fail.
   - Record the per-trial tokens-per-second and time-to-first-byte covariates, so model-specific
     load (which interleaving cannot cancel) is visible and claims are labelled with the period
     they rest on.
   - With several factories (Threat 14), interleave within each factory. Never assign one profile
     per factory.
7. **Reconcile 2.3 with Threat 6.** "No finished trial is ever run again" must mean "no completed,
   valid trial". A voided trial stays as an append-only VOID record (6.1), and its re-run is a new
   trial number (5.5).
8. **Record every nudge and respawn against its trial.** Nudges come from the transcript (af keeps
   none). Respawns come from `recovery_log.jsonl` by agent and time window. Copy the `last_error`
   cause text out of the worktree before teardown, because af overwrites it and does not log it.
