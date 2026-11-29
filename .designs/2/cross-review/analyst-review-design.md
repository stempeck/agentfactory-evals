# Analyst review of `design-doc.md` (issue #2, round 1)

**Reviewer**: rootcause-all (analyst)
**Reviewed**: `.designs/2/design-doc.md` as of 2026-11-29 03:09Z, all 966 lines. I also searched the six
dimension files for the specific controls named below.
**Evidence base**: `.analysis/2/rootcause_analysis.md` and `rootcause_concern_1.md` … `rootcause_concern_21.md`
(cited as #n). Requirements are cited by section id only. Nothing from `pro-data/` is quoted.

## Verdict

The design gets the frame right. Construction per attempt, identity read from the run's own records,
`finished` as an allow-list, a fresh noise-floor pair, the four-way C2 result and the no-formula row
outside any factory all match what the analysis found independently. Two CRITICAL findings need a change
before Phase 2 is built. Both concern network hindsight (3.7), and both make an accepted residual risk
avoidable. Seven HIGH findings are design changes that can be made inside the current structure.

| Severity | Count |
|---|---|
| CRITICAL | 2 |
| HIGH | 7 |
| LOW | 6 |

## CRITICAL

### C-1. The GitHub trial remote is not needed. Keeping it turns 3.7 into detect-and-void over an open set

- **Where**: Overview and the trial-repository paragraph (L218-256); X1 (L536); Decisions "GitHub credential
  for trials", "Hindsight over the network" and "Task carrier" (L593-595); gap 1 and the declined clauses
  (L671, L751-752, L762); risks at L636 (Critical) and L638 (High); operator questions 2 and 12.
- **Finding**: The design rejects "no egress but the model provider" on the grounds that "the agent must
  reach GitHub to open its pull request" (L594, also L751). That premise does not hold:
  - `af sling --agent fable-implement "<text>"` accepts a plain-text task. Sling turns it into a bead, and
    the formula takes its inline path.
  - A local bare remote passes every git step the formula runs, including default-branch detection.
  - On that path the formula's only `gh` call is `gh pr create` (F:1292). A `gh` stand-in that records
    the PR and fails every other subcommand satisfies it, and logs any attempt at a live query (#8).
  - With the remote local, the trial container can deny all GitHub egress. That is the
    cross-concern interaction 1 in the analysis: the conflict between 3.7 and threat 12 resolves itself
    (#8, #9).
- **Why CRITICAL**: The design's own frame-lift argument is "a scrub is a deny-list over an open set;
  construction is an allow-list" (L169-171). The forbidden-reference scan is exactly that deny-list,
  applied to the one channel that decides the quality grade. #9 fetched a real Verified fix and its
  held-back test from `api.github.com` with no credential. A scan of tool inputs catches the upstream URL
  only when the agent names it. Content reached any other way passes, for example through `git fetch` of
  a mirror, a search API, or a decoded payload. Keeping GitHub also creates the design's only Critical risk
  (L636: a write to a real public repository). It brings in spike S6, the sandbox organisation (operator
  question 2), the `github` module, the issue-text rewriter, per-attempt repository create and delete, and
  API rate limits.
- **Required change**:
  1. Replace the trial repository with a per-attempt local bare remote, seeded with the start commit only.
  2. Put a `gh` stand-in first on PATH and leave no real `gh` and no GitHub token in the trial factory.
  3. Restrict egress to the model-provider hosts.
  4. Pass the task as plain text, with GitHub links scrubbed.
  5. Re-ask operator question 12 with these consequences stated. "C-T-12 asks for an issue" reads a threat
     description as a requirement; the threat itself says it is not known whether plain text is
     accepted, and #8 answers that it is.
  6. Keep the forbidden-reference scan as a second layer, not the control.
  7. Keep `deliver`, with its own credential, as the one GitHub writer. It never runs in a trial factory.

  This removes risk L636, risk L638, gap 3, spike S6 and operator question 2, and closes the declined
  clauses at L751, L752 and L762.

### C-2. Web tools and connectors are not denied, and an egress proxy cannot stop them

- **Where**: Trial-factory paragraph (L245-250: hooks and settings "as shipped"); X1 (L536) scans
  "web-tool results"; ADR-026 row (L570). None of the seven design files mentions `WebSearch`, `WebFetch`,
  `mcp__` or managed settings (searched).
- **Finding**: `WebSearch` runs server-side, on the model provider's backend. The egress proxy never sees
  it, and in #9 it returned oracle datasets for an item. Connectors (`mcp__claude_ai_*`) reach the session
  the same way. Scanning results for an item's forbidden references misses any page that reproduces the
  fix without the reference string. The agent also has passwordless `sudo` in the af base image (the
  design notes this at `security.md:24`), so any in-container setting is editable by the party under test.
- **Required change**:
  1. In L3, install a root-owned `/etc/claude-code/managed-settings.json` (managed scope, highest
     precedence) with `permissions.deny: ["WebSearch", "WebFetch", "mcp__*"]` and env
     `CLAUDE_CODE_DISABLE_WEB_FETCH=1`.
  2. Run the agent as a user with no `sudo`. Remove `sudo` in L3 or create a new user, so the agent cannot
     edit that file.
  3. Keep the subscription login as `CLAUDE_CODE_OAUTH_TOKEN`, which the design already chooses. A token
     login does not fetch claude.ai connectors (#9).
  4. Add a post-trial check that voids any attempt whose transcript shows a web-tool or `mcp__` call.
  5. Add a probe per key to the format canary, since a managed file that cannot be parsed stops Claude
     Code from starting.

## HIGH

### H-1. The usage-limit stop ignores auto-continue and the watchdog's nudge

- **Where**: "Usage-limit stop" (L303-314); the watchdog with shipped settings (L248, L596); operator
  question 10; `scale.md:175`. `autoContinueAtUsageLimit` appears in no design file (searched).
- **Finding**:
  - On Claude Code 2.1.234 and later, an interactive subscription session auto-continues by default when
    the five-hour limit resets. The switch is user or managed scope only.
  - The weekly limit puts a menu in the pane.
  - The shipped watchdog nudges after 300 s of pane silence. That cancels the wait, and on the weekly menu
    its keystrokes may select an option. Whether that option is a usage-credits row is unverified, and it
    would breach 10.1.
  - `progress_backstop` respawns at 7,200 s (#17, #18).

  The design's fallback claim, "the cut-off attempt never reaches `instance_end`, so it is never scored"
  (L313), is false under auto-continue. The attempt resumes after the reset and finishes with an hours-long
  gap, and it is scored as `finished`.
- **Required change**:
  1. Set `"autoContinueAtUsageLimit": false` in the same managed settings as C-2.
  2. Run the limit detector on the live transcript at an interval well under the watchdog's 300 s silence
     timeout, and tear the trial down on a hit, before any nudge.
  3. Record the limit type.
  4. Add a gap check to `finished`: no interval with no request in flight longer than a pre-registered
     bound. It catches a missed limit that auto-continued anyway.

### H-2. The sizing reproduces an infeasible formula, and the printed claim limit is wrong in the unsafe direction

- **Where**: C-WE-E (L40); "Decision rules" (L351-352); Phase 3 acceptance "`pairs_needed` reproduces the
  requirements' worked example" (L835); `scale.md:122`; Executive Summary (L29-31) and Practical ceiling
  (L769-771): "a loss smaller than about 35 points … is invisible".
- **Finding (#14)**:
  - **Infeasible input.** In a paired binary design δ ≤ ψ. With ψ = 0.2, δ = 0.35 cannot occur, so the
    worked example's inputs are infeasible. Recomputing n from a measured ψ through the same formula keeps
    that unchecked precondition.
  - **Wrong claim limit.** Exact power at n = 10 against a 0.35 drop is 0.249–0.262. The smallest drop
    with 80% exact power is about 58 points. "About 35 points" is the claim limit that every report prints
    (C-WE-H), so every report would overstate what the screen can see.
  - **Speed sizing.** It uses z. With t (df = 9) power is 0.754, and 12 pairs are needed.
  - **Screen rule not simulated.** Operating characteristics are simulated only for `promotion-v1`. The
    screen rule (F.2 as worded) rejects an equally good candidate 21–44% of the time. A candidate that is
    truly 25% faster with no loss passes the whole screen only 18–32% of the time.
- **Required change**:
  1. Size quality with an exact McNemar test (or a non-inferiority form) and refuse inputs with δ > ψ.
  2. Size speed with t, and measure σ_d on runs that did not select items.
  3. Simulate and print operating characteristics for `screen-v1` as well as `promotion-v1`, before the
     first trial.
  4. Replace the "about 35 points" text with the value computed from the actual n.
  5. The worked example can stay as a regression test of the arithmetic, labelled infeasible, but not as
     the sizing.

### H-3. The C1 prediction does not drop the test patch's paths

- **Where**: Sequence step 7 ("the diff from the starting commit, excluding the paths agentfactory
  manages", L279); C1 (L318-324). No design file mentions the test patch (searched).
- **Finding (#10)**: `fable-implement` writes tests. When the agent's diff creates a file that the item's
  held-back test patch also adds, the harness's test-patch checkout fails. The eval script does not stop
  on it (no `-e`), and the harness does not notice, so the held-back tests are not applied and the grade is
  silently wrong. This happens on 17 of the 500 Verified items.
- **Required change**:
  1. Build the C1 prediction as the diff from the start commit minus every path in the item's test patch.
  2. Keep the agent's own test changes as a separate artefact for C2.
  3. Add a fixture that reproduces the collision.

### H-4. The time cap ignores each item's suite time

- **Where**: AC-3.1 (L99, "caps above the floor"); Phase 6 (L875); L2 "runs its suite once" (L239).
- **Finding (#11, #15)**:
  - The cap belongs to an (agent, item environment) pair, not to an agent.
  - `fable-implement` runs the full suite at least three times unconditionally (formula lines 287-291,
    801 and 1072-1078).
  - Measured suite times include django ≥ 15 min, astropy 12–42, scikit-learn 18–45, and sympy about
    141 min. A cap set only above the agent's floor therefore fails whole repositories as over-cap, which
    biases the set against 3.5's diversity.
  - A multi-minute suite also dilutes any token-driven saving below 25% on speed items.
- **Required change**:
  1. Admission already runs the suite three times. Record its duration S.
  2. Set `cap(agent, item) = floor(agent) + N_full × S × margin`, with N_full = 3 for `fable-implement`
     taken from the formula text.
  3. Require speed items to have S under a plan limit.

### H-5. The privacy wall is unkeyed and client-side, and af bypasses the client side

- **Where**: "Privacy wall" (L369-375); Decision "Privacy marker file" (L610); Phase 1 (L791, L802); gap 28.
  None of HMAC, ruleset or `GIT_CONFIG` appears in any design file (searched).
- **Finding (#19)**:
  - **Digests can be reversed.** Unkeyed SHA-256 digests of low-entropy identifiers can be brute-forced
    offline (a 12-digit account id is a 10¹² space). The design concedes this for paths (L610) and sends it
    to the operator.
  - **The hook does not run for agents.** af sets `core.hooksPath` for every agent session through
    `GIT_CONFIG_COUNT/KEY_0/VALUE_0` (`internal/session/session.go:709-716`) to its own githooks directory.
    That directory has `pre-commit` and `prepare-commit-msg` only, with no `pre-push` delegate. This
    repository is being built by af agents, so the tracked pre-push hook never runs for their pushes. The
    "refuses unless `core.hooksPath` …" preflight checks the operator's git configuration, not theirs.
  - **No server-side layer.** None exists; `main` is unprotected.
- **Required change**:
  1. Make markers `hmac-sha256` digests, with the key outside the repository and a CI secret in Actions.
     That removes the dilemma in operator question 13.
  2. Run `check-private` in CI on every push and pull request.
  3. Have the operator add a branch ruleset on `main` once, requiring a pull request and that check. A
     ruleset is available on a public personal repository.
  4. Have `doctor` read the ruleset back and refuse to start without it.
  5. Keep the hooks as the first layer, not the only one.

### H-6. The infrastructure classifier has never seen an error record

- **Where**: "How a trial's end is classified" (L289-301); gaps 5 and 9; format canary (Phase 4, L841).
- **Finding (#18)**:
  - The format canary captures key shapes from one normal run, so no error record is ever observed.
  - Replaying 19 documented Claude Code error texts against af's watchdog needles detected 0 of 19.
  - The transcript format is documented as internal and version-dependent.
  - Silent retries (up to 10, with backoff) leave no reliable trace.

  The classifier's "named infrastructure cause" and "recovered retry is counted" therefore have no tested
  source. A trial slowed by retries is scored as a valid slow run, which biases the speed decision.
- **Required change**:
  1. Add a fault-injection spike: point `ANTHROPIC_BASE_URL` at a local proxy that returns 529, a 429 with
     `usage_limit_reached`, a 401, a stalled first byte and a dropped stream.
  2. Commit the scrubbed transcripts as fixtures per pinned Claude Code version, and re-run on every
     version change.
  3. Key the classifier to those fixtures. An unknown shape is `invalid` (unclassified), never `finished`.

### H-7. Cross-model rows on pre-cutoff items contradict G and 4.3

- **Where**: `integration.md:352-358` (Verified and Multilingual items are "pre-cutoff", given a label;
  SWE-bench-Live/MultiLang only "when a cross-model row must be unlabelled"); labels at `data.md:112`.
- **Finding (#12)**:
  - All four current models share a June 2026 cutoff.
  - G limits older items to same-model comparisons. 4.3 runs every item under every configuration, so
    any comparison that includes a cross-model row needs the whole item set post-cutoff. That includes the
    Increment 2 Sonnet row, and the planted-regression arm if it uses a different model.
  - Labelling instead of restricting departs from G.
  - The only post-cutoff public pool is MultiLang: 210 items, all from July 2026, with no Python, Go or
    TypeScript.

  The first decision (Opus 5.5 `high` against `medium`) is unaffected.
- **Required change**:
  1. State the date rule as a filter for cross-model comparisons: `issue_created`, `fix_merged` and
     `first_public` all later than every compared model's cutoff.
  2. Plan a separate post-cutoff item set for Increment 2's cross-model rows, or raise the conflict as an
     operator question.
  3. Make the planted-regression profile same-model, for example Opus 5.5 at its lowest effort, or check
     its items against the date rule.

## LOW

- **L-1. Fidelity is kept on, which contradicts "no other model session spends tokens"**
  (C-T-4 at L61; `integration.md:261` against `integration.md:280`).
  - The gate runs a `claude -p` grader session at each Stop of a formula session. Those sessions spend
    tokens, land in the transcript tree the bundle copies, and never run for the `no_formula` row (#4, #7).
  - It fails open (`empty_verdict`) during a usage limit, so the treatment changes silently (#17).
  - Recommendation: turn fidelity off for every row. If it stays on, exclude grader sessions from trial
    volume and busy time, and record per-trial gate verdict counts, including fail-open counts.
- **L-2. Set the sub-agent model in every profile, not only sub-agent-only ones** (gap 6, L717).
  - Since Claude Code 2.1.251, `CLAUDE_CODE_SUBAGENT_MODEL` alone is outranked by the model the main
    session passes. Built-in agents (Explore, Plan, claude-code-guide) then run their own model (#3).
  - Set `CLAUDE_CODE_SUBAGENT_MODEL=<main model>` and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` in every
    profile. A main-model row then changes one factor, rather than `comparable` voiding its pairs.
- **L-3. Tamper surface.** The passwordless `sudo` that C-2 removes also lets the agent edit its own step
  records and transcripts before `collect`. With `sudo` gone, a root-owned tail of the transcripts gives
  tamper evidence at no extra cost.
- **L-4. Phase order.**
  - Increment 1 needs a cheap configuration: the 3.4 pilot (Phase 6) uses "the cheapest quick
    configuration", and `instrument-v1`'s planted-regression arm (Phase 7) gates the first decision. But
    "the weakest … profiles" are built in Phase 8 (L908).
  - Move the one profile both need into Phase 6.
- **L-5. L2 can be the item's own environment.**
  - Gap 11's clause was declined because one image "means copying agentfactory's Dockerfile" (L755). A
    multi-stage `COPY --from=<L1> /opt/af /opt/af` into the item's instance image copies a build output,
    not source, so the no-copy rule holds.
  - That gives grader parity by construction and removes most of spike S8's cross-check for SWE-bench
    items. #11 lists the five adjustments it needs: a Python 3.12 path for af's issue store only, the
    distribution bootstrap, a non-root user, the editable install, and amd64.
- **L-6. Only infrastructure-class respawns should invalidate** (L296).
  - The step-boundary hand-off cannot be disabled (#4), and long trials recycle routinely.
  - Only infrastructure-class respawns should count as a blocking cause: `crash`, `error_pattern`,
    `progress_backstop` and `dark_at_high_occupancy`. Hand-offs stay as their own count, which the
    `observed` block already keeps. Otherwise long, hard trials are invalidated disproportionately.

## Agreements, so they are not re-litigated

The design and the analysis reached these conclusions independently:
- construction per attempt, never a scrub (#4, #9);
- `finished` means a valid, completed run, and only it closes a slot (#16, #17, #18);
- identity, effort and speed come from per-request transcript records, not step records (#3, #5);
- fast mode is forced off, with a speed check on every response (#3);
- subscription-only: `CLAUDE_CODE_OAUTH_TOKEN` plus an asserted absence of any API key (#2);
- `af up` is never run in a trial factory (#4);
- `tdd-implement` is out of scope (#1);
- the no-formula row runs headless outside any factory, at the baseline's thinking level, with verdict 3
  judged on C1 only (#20);
- the noise floor is measured on a fresh pair (#14);
- a named non-verdict exists for "quality held, saving below the bar" (#15);
- C2 uses a four-way result, with build failure not evaluable (#13);
- the sealed set and the held-out set are the same items, with exposure counted (#16 h);
- `af telemetry compare` is rejected as the comparator (#5, #6);
- formula text stays out of this MIT repository (#6, #12).
