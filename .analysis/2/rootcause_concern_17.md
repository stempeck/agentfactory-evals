# Concern #17 Investigation: A cycle fits the shared budget and throughput, and stops and resumes exactly

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Requirements under test (IMPLREADME.md): 2.2 (a cycle covers the entire evaluation set), 2.3 (incremental:
the operator can stop it, it stops by itself when the model reports the usage limit, every finished trial is
kept, the next run continues the same cycle, no finished trial is ever run again), 2.5 (optional cap on spend
or wall-clock), 3.4 (pilot every candidate item on the baseline and on the cheapest fast configuration),
4.3 (every item under every configuration), 4.4 (repeats, default 3), 10.2 (projected trials printed before
the start; tokens, list-price equivalent and wall-clock printed at the stop), 10.3 (the weekly limit is a
normal stop), threat 14 (one agent name is one session; 4 worktrees by default), threat 6/7, Facts (the
weekly limit was reached twice in one month; evals spend from the same budget), E (40 runs, about 21
agent-hours) and E2 (hard items took 89 to 126 minutes at `xhigh`, so 21 agent-hours is a floor).

## Verdict: VALIDATED

## Summary

The arithmetic in E holds (40 x 31 min = 20.7 agent-hours), but almost nothing else this concern assumes
holds as written. (1) **Budget.** Under E2's figures the 40-run screen costs 59 to 84 agent-hours. The runs
E2, F and D also need, but E leaves out of its 40, double that. A full Increment-2 cycle (5 rows x 20 items x
3 repeats) is 300 trials, or 155 to 630 agent-hours. Piloting under 3.4 adds 80 to 320 trials more. The
weekly headroom left over by a production factory that already hits the weekly limit is not measured
anywhere, so the cycle's length in weeks cannot be projected. Running more factories in parallel does not
shorten a cycle once the budget binds. (2) **Stopping on the usage limit.** af has no detector for an
Anthropic subscription usage limit: the watchdog matches only LiteLLM gateway error classes, and the
statusline parser drops Claude Code's `rate_limits` field. Claude Code itself, in the interactive tmux
session af launches, does not stop at a limit. By default (v2.1.234+, installed 2.1.322) it waits and
continues the task by itself when the reset is less than 24 hours away (the 5-hour window). When the reset is
further away (the weekly window), it opens a usage-limit menu in the pane. af's own recovery then acts on
that wait: a silence nudge every 300 s, a `progress_backstop` respawn after 7,200 s, and, after the rate
cap, `RECOVERY HALTED`. A trial touched by a limit therefore either "finishes" with a gap of hours in it or
hangs. It does not stop. (3) **Exact resume.** af has no trial or cycle concept. Its tmux sessions outlive
the script, so stopping the script does not stop the spend. "No finished trial is ever run again" (2.3)
contradicts "a trial touched by [a usage-limit error] is invalid and is run again" (threat 6) unless
"finished" is defined as "finished, graded and valid". (4) **Throughput.** Threat 14 is mostly right but
imprecise. One agent name is one tmux session (`af-<name>`). `max_worktrees` is a configurable default (4
in code, 8 in the OSS seed config, 0 = no cap). An alias name can run the same formula, but af then renders
a different identity prompt (the generic `supervisor` template), so the alias is not the same
configuration. Several factories in one container collide on tmux session names, so parallel trials need
separate containers. (5) **Cost.** A live list-price figure *is* computable: Claude Code prices tokens at
list price locally, and per-message usage is in the transcripts. But af's fallback price table has no
Opus 5.5 or Sonnet 5.5 row (`rates_verified: false`), and the fidelity gate's separate `claude -p --model
haiku` calls fall outside the session's cost figure. The requirement is satisfiable only with new capability
the design must build. It cannot be met with what exists today.

## 5-Whys Analysis

### Why #1: Why can the requirement not be confirmed to "fit the shared budget and throughput"?

Because its own numbers make the cycle large and the budget unknown. Arithmetic (python3, `c17/calc.py`,
inputs only from IMPLREADME.md):

| Workload | Trials | @31 min (E) | @62 min (median run) | @89 min (E2 low) | @126 min (E2 high) |
|---|---|---|---|---|---|
| First experiment as E states (20 + 10 + 10) | 40 | **20.7 h** (E says "about 21") | 41.3 h | 59.3 h | 84.0 h |
| E plus what E2/F/D also require: bare-model row (10), sealed set at "the same two conditions" (baseline x2 + candidate = 30) | 80 | 41.3 h | 82.7 h | 118.7 h | 168.0 h |
| Increment-2 cycle: 5 Intended-outcome rows x 20 items x 3 repeats (4.3, 4.4) | 300 | 155 h | 310 h | 445 h | 630 h |
| Same, mixed set: 10 quality items at 107.5 min (mid of 89-126) + 10 speed items at 31 min | 300 | | | **346 h** | |
| Planted regression (D), weakest profile x 20 items x 1 | +20 | 10.3 h | | | 42 h |
| Piloting (3.4), 2 configs per candidate, keep-rate 1/2 to 1/4, 1 or 2 runs each | 80 to 320 | 41 to 165 h | | 143 to 573 h (@107.5) | |

Notes on the arithmetic:
- E's 40 runs use 1 to 2 repeats, while 4.4 sets the default at 3. E's 40 omits the bare-model row
  (E2, "the model alone is a profile"), the sealed set (F3) and the pilots (3.4). E2 already calls 21 h "a
  floor, not an estimate"; on hard items the 40-run screen alone is 59 to 84 agent-hours.
- 31 min is *busy* time. Wall-clock is larger by the 85-93% busy share in Facts, before any per-trial
  setup, reset or grading time.
- Cross-check: 370 k output tokens / 105 tok/s = 58.7 min of generation, which matches the 62-min median
  run (Facts).
- "Fable-implement median 62 min" (Facts) is **reproduced** on a wall-clock basis against the seed data.
  The 89-126 min range in E2 is **not reproduced as a range**: I only confirmed that it is not empty. The
  operator should recheck it locally.

### Why #2: Why can the cycle's wall-clock not be projected, and why does concurrency not fix it?

Because the binding constraint is the subscription's weekly headroom left after production, not the number
of factories, and that headroom is unmeasured. Facts: "The subscription's weekly usage limit was reached
twice in one month. Evals spend from the same budget." Weeks per cycle = agent-hours / H, where H = eval
agent-hours available per week:

| Workload | H = 5 | H = 10 | H = 20 | H = 40 |
|---|---|---|---|---|
| E 40 runs @31 (20.7 h) | 4.1 wk | 2.1 wk | 1.0 wk | 0.5 wk |
| Increment-2, mixed set (346 h) | 69 wk | 35 wk | 17 wk | 8.7 wk |
| Increment-2 @126 (630 h) | 126 wk | 63 wk | 32 wk | 16 wk |

Without a budget limit (the ideal case), wall-clock for N parallel factories is agent-hours / busy-share / N.
For the mixed Increment-2 cycle that is 15.5-17.0 days at N=1, 7.8-8.5 at N=2, 3.9-4.2 at N=4 and 1.9-2.1 at
N=8. Once H binds, N changes only how fast each 5-hour and weekly window is drained, so production is
starved sooner. Total tokens per cycle are the same. Public figures for weekly allowances are not
authoritative. The August-2025 rollout reported 24-40 "hours of Opus 4" per week for the $200 Max plan
([TechCrunch](https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/)).
That figure is for an older model and for interactive hours, not agent-hours, and current guidance says
Anthropic commits only to ratios ([Dupple, Nov 2026](https://dupple.com/learn/claude-usage-limits)). So H must
be **measured**, not assumed. Claude Code exposes the meter. The status line input carries
`rate_limits.five_hour.used_percentage`, `rate_limits.seven_day.used_percentage` and `resets_at`
([statusline docs](https://code.claude.com/docs/en/statusline), rows 205-206 of the fetched page; the field
is also in the 2.1.322 binary's embedded schema). af does not read it: `internal/statusline/payload.go:19-53`
decodes only `context_window` and `cost`.

Usage-limit stops also add waste. If a stop lands in the middle of a trial, that trial is discarded and
re-run, which costs about half a trial per stop. For the mixed Increment-2 cycle that is about 17 to 34
stops and 10 to 21 agent-hours (3-6%). At 126 min per trial it is 5-10%.

### Why #3: Why does the cycle not "stop by itself when the model reports the usage limit" (2.3, 10.3)?

Because neither af nor Claude Code, as af runs it, turns a usage limit into a stop.

1. **af runs Claude Code interactively in tmux:** `claude --dangerously-skip-permissions --model ...`
   (`internal/session/session.go:757`). af has no headless (`-p`) path for agents. The only `-p` call is
   `harness_window.go:92` and the fidelity gate.
2. **Claude Code's default at a limit, interactive and signed in with claude.ai:** "When a claude.ai usage
   limit stops Claude mid-task, Claude Code waits in the open session and continues the task on its own
   after the limit resets. Automatic continue is on by default in interactive sessions signed in with a
   claude.ai subscription. Requires Claude Code v2.1.234 or later." Claude Code does not start the wait
   when "a reset [is] more than 24 hours away: a weekly limit can reset days out". In that case "Claude
   Code opens the usage-limit options menu once per reset window"
   ([interactive-mode docs, "Wait for a usage limit to reset"](https://code.claude.com/docs/en/interactive-mode)).
   Installed version: `claude --version` = 2.1.322. The switch is `autoContinueAtUsageLimit`, whose scope
   is "User or managed" ([settings reference](https://code.claude.com/docs/en/settings-reference)). af's
   per-agent project `.claude/settings.json` therefore cannot set it. It has to go in the container's
   `~/.claude/settings.json` or in managed settings. Neither the OSS source nor the installed user settings
   set it (`grep autoContinueAtUsageLimit` returns nothing).
3. **af's detectors do not see it.** The watchdog's pane signatures match only `litellm.RateLimitError`
   (mapped to "upstream rate limit (plan window exhausted)", `internal/cmd/watchdog.go:247,262`), LiteLLM
   classes, 5xx and transport errors (`watchdog.go:250-264`). Nothing matches Claude Code's "You've hit
   your weekly limit" or "Usage limit reached · limit resets ...". The transcript parser knows the shape of
   an API-error record (`isApiErrorMessage` / model `<synthetic>`, `internal/statusline/startup_occupancy.go:19,100`),
   but it only *skips* such records for occupancy. It never classifies them. A repo-wide grep finds no
   "usage limit", "hit your" or `rate_limits` handling in `internal/`.
4. **af's recovery reacts to the wait.** `fable-implement` is in `watchdog_agents` in both the OSS seed
   config and the installed config. After `--silence-timeout` (default 300 s, `watchdog.go:119`) the
   watchdog types "your job is to `af prime`, execute, `af done`, are you doing your job?" into the pane
   (`watchdog.go:138-140`). Per the Claude Code docs, a typed prompt during the wait "sends your prompt
   instead of waiting. If your prompt hits the limit too ... Claude Code starts the wait again". So the
   trial's conversation fills with nudges. During a weekly-limit menu, the effect of typed keys on the menu
   is **unverified**: the nudge could pick a menu row, possibly a usage-credits row, which is separately
   billed and so against the spirit of 10.1. `progress_backstop` respawns a session with an open step and
   no progress after `progress_backstop_secs` = 7,200 (USING_RECOVERY.md:59; installed and OSS
   `startup.json`). That is shorter than a 5-hour window, and a respawn ends Claude Code's own wait ("You
   exit Claude Code: the wait doesn't restart"). After `rate_cap_max` = 6 recycles in 24 h, the breaker
   halts with `RECOVERY HALTED` (USING_RECOVERY.md:288-292).
5. **The fidelity gate fails open on the limit.** Each response triggers `claude -p --model haiku`
   (`internal/cmd/install_hooks/fidelity-gate.sh:287`) on the same subscription. When it returns nothing,
   the gate records `empty_verdict` and does not block (`fidelity-gate.sh:296-299`). The gate setting
   threat 4 requires to be "the same for every trial" therefore silently changes during a limit.

What Claude Code *does* emit, usable by a runner (verified in the 2.1.322 binary and public docs):
- On an HTTP 429 that carries plan quota headers, it builds a synthetic assistant message with
  `error:"rate_limit"`, `apiError:"usage_limit_reached"` and `apiErrorParams.rate_limit_info`.
  `rate_limit_info` carries `status` (`allowed` | `allowed_warning` | `rejected`), `resetsAt`, `utilization`
  and `rateLimitType` (`five_hour` | `seven_day` | `seven_day_opus` | `seven_day_sonnet` |
  `seven_day_overage_included` [the "Fable limit"] | `overage`). The pane text is composed from it:
  "You've hit your {5-hour|weekly|Opus|Sonnet|Fable} limit · resets <time>".
  [errors docs](https://code.claude.com/docs/en/errors) and [costs docs, "When a developer asks about a limit"](https://code.claude.com/docs/en/costs).
  That these fields are persisted into the transcript JSONL is *inferred*; it needs a real-limit fixture.
- Retries are written as `{"type":"system","subtype":"api_error","error":...,"retryInMs","retryAttempt","maxRetries"}`
  (binary). Throttle 429s without plan quota headers are retried up to 10 times
  ([errors docs](https://code.claude.com/docs/en/errors)), which adds wall-clock silently.
- Headless (`-p`, stream-json) has `rate_limit_event` messages, `system/api_retry` with `error`
  categories including `rate_limit` and `billing_error`, `result.is_error` / `api_error_status`, and a
  non-zero exit on failure ([headless docs](https://code.claude.com/docs/en/headless)). None of this is
  used, because af does not run agents headless.
- There are several limits, not one. "The usage limit" in 2.3 is ambiguous. A 5-hour hit resets within
  hours, a weekly hit days later, and an Opus-only limit still lets Sonnet rows run. 10.3 names only the
  weekly limit.

### Why #4: Why does stopping not automatically "keep every finished trial, continue the same cycle, and never re-run a finished trial"?

Because af has no trial or cycle state, its sessions outlive the caller, and the requirement's own terms
conflict.
- af sessions are tmux sessions (`session.go:485-503`) that keep running after the script exits. A Ctrl-C
  to the script therefore does not stop the spend. A 5-hour-limit wait would continue and *finish* the
  trial with nobody collecting it.
- af's completion marker is `instance_end`, written by `af done` (`internal/cmd/done.go:708`) and appended
  with `O_APPEND` to `.agentfactory/telemetry/steps/<agent>.jsonl` (`internal/telemetry/store.go:130`). That
  file is per agent *name*, so an aborted attempt and its re-run share it. It is rotated with one
  generation kept (`store.go` `maybeRotate`). It only exists with telemetry on (threat 15). It marks the end
  of the formula, not the end of grading, and is not a trial ledger.
- `af sling --input-digest` stamps a digest on `instance_start` (`af sling --help`). That is a usable link
  from af records to a trial id.
- Conflict: 2.3 says "no finished trial is ever run again", while threat 6 says a trial touched by a
  usage-limit error "is invalid and is run again". With Claude Code's auto-continue on, a limit-touched trial
  *does* finish. Threat 6 forces a re-run of a finished trial unless "finished" means finished, graded and
  valid.
- Resuming a week later can change the conditions. Claude Code auto-updates unless disabled, and model or
  harness drift is real (8.7). Threat 17's hold-constant list (af build, Claude Code version, formula
  digest, ...) must be re-checked on resume, or the two halves of a cycle are not comparable.

### Why #5: Why can throughput not simply be raised inside one factory (threat 14)?

- **One name, one session:** `SessionName(agent) = "af-" + agent` (`internal/session/names.go:15-17`).
  `Start` refuses a live session (`session.go:485-487`) and kills a same-named "zombie" (`session.go:488-492`).
- **Worktrees:** the cap is configurable. The code default is 4 (`internal/config/config.go:130`), the OSS
  seed `factory.json` and the installed factory both set 8, and 0 disables the check (`internal/worktree/worktree.go:475-482`).
  "4 by default" is true only for a factory initialised without a source tree.
- **Aliases:** `agents.json` can hold `fable-implement-2` with `"formula":"fable-implement"`, and
  `af install fable-implement-2` provisions it (`install.go:732-786`). But the identity template is looked
  up by *role name*, and a missing one falls back to `supervisor` with a warning
  (`internal/templates/identity.go:21-33`). `af prime` uses the same renderer (`internal/cmd/prime.go:300`).
  The `fable-implement` template is 289 lines and `supervisor` is 52 (`internal/templates/roles/`). An alias
  therefore runs a different prompt and is not the configuration under test. Building an alias template in
  means rebuilding af, which departs from "installs a pinned version" (1.1).
- **One factory serves one repository:** worktrees are `git worktree add` of the factory root
  (`worktree.go:505-506`). Items from several repositories (3.5) need one factory per repository or per
  trial anyway.
- **Several factories in one container collide.** tmux runs on its default server with no `-L`/`-S`
  socket flag (`internal/tmux/tmux.go`, grep), so two factories both running `af-fable-implement` (and
  `af-watchdog`) clash. Parallel trials need separate containers, or separate tmux servers (unverified).
- **Concurrency on one subscription (threat 7).** Total tokens per cycle are unchanged. Spend per hour
  rises N times, so the 5-hour windows run out sooner and production is starved. Speed: throttle 429s are
  retried silently with backoff, and Opus and Sonnet have separate buckets (`seven_day_opus`,
  `seven_day_sonnet`), so concurrency can inflate one row's wall-clock more than another's. Whether N
  sessions on one account lower per-session tokens/s is **unknown**. Running paired trials of one item
  *simultaneously* would expose both profiles to the same provider load, which helps threat 7. But the
  concurrency level becomes a condition that must be held constant and recorded. Note also that one
  `fable-implement` trial is already concurrent inside itself (parallel sub-agents; threat 9).

### Why #6 (root cause): Why do these gaps exist?

The requirement treats the subscription as a known, meterable budget and a trial as a process the script
can start and stop. Both assumptions are false today. (a) The budget is shared with production, already
exhausted twice a month, and not metered by af. The meter exists in Claude Code (`rate_limits`), but af
discards it. (b) The stop signal is consumed inside Claude Code's own wait-and-continue logic and af's
recovery loop, which are designed to *keep an agent working through* a limit. That is the opposite of a
clean, recorded stop. (c) "Trial", "finished" and "cycle" exist only in IMPLREADME. Nothing in af gives
them identity, atomic completion or teardown. Each piece is buildable, but none of it exists, and the size
of the cycle relative to the budget is an open number, not a fact.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| af launches agents as interactive Claude Code in tmux | `internal/session/session.go:757` | `claude := "claude --dangerously-skip-permissions"` |
| Watchdog recognises only gateway (LiteLLM) rate limits | `internal/cmd/watchdog.go:247,262` | `upstreamRateLimitCause = "endpoint failure: upstream rate limit (plan window exhausted)"`; `{"litellm.RateLimitError", "", upstreamRateLimitCause, true}` |
| No Anthropic usage-limit handling anywhere in af | grep of `internal/`, `hooks/` | no hits for "usage limit", "hit your", `rate_limits`, `five_hour`, `seven_day`, `autoContinueAtUsageLimit` |
| af knows API-error transcript records but only skips them | `internal/statusline/startup_occupancy.go:100` | `return rec.IsAPIError \|\| (rec.Message != nil && rec.Message.Model == "<synthetic>")` |
| Statusline parser drops `rate_limits` | `internal/statusline/payload.go:19-53` | struct has `context_window`, `cost` only |
| Claude Code auto-waits and continues at a limit (interactive, subscription) | code.claude.com/docs/en/interactive-mode | "Automatic continue is on by default in interactive sessions signed in with a claude.ai subscription. Requires Claude Code v2.1.234 or later." |
| Weekly limit: menu instead of wait | same page | "A reset more than 24 hours away ... Claude Code opens the usage-limit options menu once per reset window" |
| `autoContinueAtUsageLimit` scope | code.claude.com/docs/en/settings-reference | scope "User or managed" |
| Installed Claude Code version | `claude --version` | `2.1.322 (Claude Code)` |
| 429 to synthetic `usage_limit_reached` message | CC 2.1.322 binary | `js({content:tt,error:"rate_limit",...apiError:"usage_limit_reached",apiErrorParams:{rate_limit_info:...}})` |
| Limit kinds | CC 2.1.322 binary | `{five_hour:"5-hour limit",seven_day:"weekly limit",seven_day_opus:"Opus limit",seven_day_sonnet:"Sonnet limit",seven_day_overage_included:"Fable limit",overage:"usage credit limit"}` |
| Retry records | CC 2.1.322 binary | `{type:"system",subtype:"api_error",level:"error",error:e,retryInMs:n,retryAttempt:r,maxRetries:s,...}` |
| Live meter available to a statusline | code.claude.com/docs/en/statusline | `rate_limits.five_hour.used_percentage`, `rate_limits.seven_day.used_percentage`, `resets_at` |
| Silence nudge text and timeout | `watchdog.go:119,138-140` | default 300 s; "your job is to `af prime`, execute, `af done`, are you doing your job?" |
| fable-implement is pane-watched by default | OSS `.agentfactory/startup.json` | `watchdog_agents` includes `fable-implement`; `progress_backstop_secs` 7200; `rate_cap_max` 6 |
| Backstop and breaker | USING_RECOVERY.md:59, 288-292 | `progress_backstop` ... "no step progress and no occupancy growth"; "RECOVERY HALTED" |
| Fidelity gate spends the same subscription and fails open | `fidelity-gate.sh:287,298` | `claude -p --model haiku --max-turns 1`; `notify_grader_unavailable "empty_verdict"` |
| One name, one session | `names.go:15-17`, `session.go:485-492` | `"af-" + agent`; `ErrAlreadyRunning`; zombie kill |
| Worktree cap is a configurable default | `config.go:130`, `worktree.go:475-482`; OSS `factory.json` | `MaxWorktrees: 4`; `if opts.MaxWorktrees > 0`; `"max_worktrees":8` |
| Alias gets a different identity prompt | `templates/identity.go:21-33`; `prime.go:300` | falls back to `supervisor` with "formula-generated but its template is not embedded" warning |
| Worktrees come from the factory root's repo | `worktree.go:505-506` | `git worktree add ...; cmd.Dir = factoryRoot` |
| af completion marker | `done.go:708`; `telemetry/store.go:130` | `EventInstanceEnd`; `os.O_APPEND`, per-agent file, rotated |
| af price fallback cannot price the profiles under test | installed `.agentfactory/telemetry/views/pricing.json`; USING_TELEMETRY.md:402-410 | rows only `default`/`opus-4-8`/`sonnet-5`/`gpt-4o`; `"rates_verified": false`; missing profile renders NULL |
| Claude Code computes list-price cost locally | code.claude.com/docs/en/costs; statusline docs row 192 | "computes the dollar figure locally from token counts at list price"; `cost.total_cost_usd` "Estimated session cost ... at list price" |
| af snapshots session cost | `internal/statusline/daily.go:65-87` | `CostUSD float64 \`json:"cost_usd"\`` per session snapshot |
| List prices (cached 2026-11-03) | claude-api skill price table | Opus 5.5 $4 / $20, cache read $0.20; Sonnet 5.5 $2 / $10, $0.10; Haiku 5.5 $0.10 / $0.50; Fable 5.2 $8 / $40, $0.20; cache writes 1.25x (5 m) / 2x (1 h) |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| E arithmetic and cycle sizing | `python3 -I c17/calc.py` | PASS for E's statement (20.67 h, "about 21"); the cycle sizes listed in Why #1/#2 |
| Generation-time cross-check | same | 370 k / 105 tok/s = 58.7 min, consistent with the 62-min median |
| Seed-data check of "median 62 min" | private boolean-only script over `pro-data/derived/runs.csv` | reproduced (wall-clock basis); no values copied |
| Seed-data check of "89-126 min at xhigh" | same | not reproduced as a range (only non-emptiness checked); operator should recheck locally |
| Usage-limit strings in Claude Code | python mmap search of `~/.local/share/claude/versions/2.1.322` | FOUND: `usage_limit_reached`, `rate_limit_event`, `rateLimitType` enum, `autoContinueAtUsageLimit`, `system/api_error` |
| af detects Anthropic usage limits | `grep -rniE "usage limit\|hit your\|rate_limits\|five_hour\|seven_day" internal hooks` | FAIL: none (only LiteLLM needles) |
| `autoContinueAtUsageLimit` set anywhere | grep OSS source; read `~/.claude/settings.json` keys | not set (user settings hold only `skipDangerousModePermissionPrompt`, `theme`) |
| Alias provisioning path | read `install.go:732-786`, `identity.go:21-33` | possible, but the identity falls back to the `supervisor` template |
| Help text | `af install --help`, `af sling --help` | no multi-instance or alias option; `--input-digest` and `--model` exist |
| Factory worktree cap | read installed and OSS `factory.json`, `config.go:130` | 8 (seed), 4 (code default), 0 = uncapped |

## Conclusion

**VALIDATED.** Sub-claims:

| Sub-claim | Holds? | Why |
|---|---|---|
| E: 40 runs is about 21 agent-hours at 31 min | Holds (arithmetic) | 20.7 h. But E omits the bare-model row, sealed set, pilots and the default 3 repeats |
| E2: 21 h is a floor | Holds | hard items: 59-84 h for the same 40 runs |
| 2.2 + Facts: a whole-set cycle fits the shared budget | **Unverified; risk real** | 300-trial cycle = 155-630 agent-h, plus 80-320 pilot trials; weekly headroom unmeasured and production already hits the limit |
| Parallel factories shorten a cycle | Only until the budget binds | weeks = agent-h / headroom, independent of N |
| 2.3/10.3: stops by itself on the usage limit | **Fails today** | no af detector; Claude Code waits and auto-continues (5-hour) or shows a menu (weekly); af nudges and respawns into the wait |
| 2.3: every finished trial kept, none re-run | **Contradiction to resolve** | conflicts with threat 6 re-runs; af has no trial ledger; sessions outlive the script |
| 2.5: spend or wall-clock cap | Holds with new work | list-price from transcripts or the statusline cost is computable; af's price table lacks the rows; the subscription meter needs `rate_limits` capture |
| 10.2: projected trials, tokens, list price, wall-clock at stop | Holds with new work | needs the ledger, plus harvesting of sub-agent transcripts and the gate's `claude -p` sessions |
| Threat 14 | Mostly holds; imprecise | one name = one session, true; "4 worktrees" is only a default; aliases change the prompt; one container holds one factory per agent name |

**What the design must do:**
1. **Measure the budget before promising a cycle.** Read `rate_limits.five_hour/seven_day.used_percentage`
   and `resets_at` live, by chaining a status line command that records them before or after af's own, or
   by a small af change. Report per-trial utilisation deltas, derive H (eval agent-hours per week of
   headroom), and print the projected weeks with the projected trial count (10.2). Give the operator a
   reserve, for example "stop when weekly utilisation reaches X%", so production is not starved. That is
   the useful form of the 2.5 spend cap.
2. **Turn a usage limit into a stop.** In the container's `~/.claude/settings.json` (user scope; af's
   project settings cannot do it) set `autoContinueAtUsageLimit: false`. Tail the trial's main and
   sub-agent transcripts for `isApiErrorMessage` records with `error:"rate_limit"` /
   `apiError:"usage_limit_reached"`, falling back to pane text "You've hit your ... limit". On a hit, tear
   the trial down at once (`af down <agent> --reset` or a tmux kill) before the silence nudge (300 s) or
   the progress backstop (7,200 s) acts. Mark the attempt `interrupted:usage_limit:<rateLimitType>`, copy
   out the raw material, print the 10.2 totals and exit 0. Decide in writing what "the usage limit" means.
   Recommended: a weekly limit stops the cycle (10.3). A 5-hour limit either stops it or makes the script
   wait until `resetsAt`, with the in-flight trial discarded either way. An Opus-only limit either stops
   it or continues only the non-Opus rows. That last option breaks interleaving (threat 7), so the
   recommendation is to stop. Also capture a real usage-limit transcript as a synthetic, id-scrubbed
   fixture to confirm the record shape.
3. **Build a resumable trial ledger.** Use a deterministic trial id = hash(cycle id, agent, item id +
   item digest, configuration digest [formula digest, model profile, thinking level, sub-agent model],
   repeat index). Each attempt gets an attempt id passed as `af sling --input-digest`, and af records are
   joined by `instance_id`. Write one record per attempt to a per-trial file via temp + fsync + rename
   (atomic on Linux and macOS, 1.4), never rewritten (6.1). States: `started`, `finished-valid`,
   `invalid:<cause>`, `interrupted`. Define **finished = graded and valid**. An `interrupted` or `invalid`
   attempt is not finished and is re-run from scratch under a new attempt id: fresh repository state, af
   reset, memory vault emptied (threat 1), learned telemetry cleared (threat 2). This reconciles 2.3 with
   threat 6. The ordering is a pure function of the ledger, so a resumed cycle takes the same next trial.
   Trap SIGINT/SIGTERM to tear down the live session. On start, detect and kill any `af-<agent>` session
   left by an earlier run (SIGKILL, crash). On resume, re-check threat 17's hold-constant list (pin Claude
   Code and disable its auto-updater) and refuse, or start a new cycle, if anything changed.
4. **Run parallel trials only in separate containers**, one factory each, never as alias names (they
   change the identity prompt). Hold the concurrency level constant per cycle and record it per trial.
   Record `system/api_error` retries and fidelity-gate `empty_verdict` events per trial and treat them as
   infrastructure touches (threat 6). Prefer running the paired profiles of one item at the same time over
   running whole profiles in sequence (threat 7). Note that 2.4's breadth-first baseline pass runs one
   whole profile before any other, which is in tension with threat 7. That belongs to another concern,
   but the ordering has to be settled before the ledger is built.
5. **Price from tokens.** Per message, dedupe by message id and take usage `input` / `output` /
   `cache_read` / `cache_creation` (5 m vs 1 h). Do this for the main session, the sub-agents *and* the
   gate's `claude -p --model haiku` sessions, times a project-owned, dated price table: Opus 5.5 $4 / $20,
   cache read $0.20; Sonnet 5.5 $2 / $10, $0.10; Haiku 5.5 $0.10 / $0.50; cache writes 1.25x / 2x input.
   Cross-check it against Claude Code's own `cost.total_cost_usd` (af already snapshots it in
   `statusline/daily.go`). Do not rely on af's `pricing.json`, which has no rows for these profiles and is
   unverified.
6. **Budget the pilots and the repeats explicitly.** Either reconcile E's 1-2 repeats with 4.4's default
   of 3, or state that the first experiment overrides 4.4. Count 3.4 pilots, the bare-model row and the
   sealed set in the projection that 10.2 prints.

Sources: [code.claude.com/docs/en/interactive-mode](https://code.claude.com/docs/en/interactive-mode),
[code.claude.com/docs/en/settings-reference](https://code.claude.com/docs/en/settings-reference),
[code.claude.com/docs/en/statusline](https://code.claude.com/docs/en/statusline),
[code.claude.com/docs/en/costs](https://code.claude.com/docs/en/costs),
[code.claude.com/docs/en/headless](https://code.claude.com/docs/en/headless),
[code.claude.com/docs/en/errors](https://code.claude.com/docs/en/errors),
[TechCrunch, 2025-07-28](https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/),
[Dupple, 2026](https://dupple.com/learn/claude-usage-limits). The weekly-hour figures from these articles
are quoted from secondary reporting and are not authoritative for current models. The official Max-plan
help article (support.claude.com 11014257) returned 404 and was not read.
