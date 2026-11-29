# Concern #16 Investigation: The requirements are internally consistent

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The assumption that `IMPLREADME.md` is internally consistent does not hold. A line-by-line read
found **six true contradictions** where no reading in the text reconciles the two passages:

- (a) breadth-first baseline (2.4) vs profiles interleaved item by item (threat 7);
- (c) never opening a PR on a real repository (1.3) vs delivering promoted changes to agentfactory as a PR (7.7), made worse by pro-data rule 4 when the evidence rests on private items;
- (h) the sealed set "run once" and "never run while items or profiles are being chosen" (F.3, G) vs held-out promotion every cycle (7.4, 8.2), the whole-set cycle (2.2, 2.4), pilots of every item (3.4) and the noise-floor run of "the whole set" (D);
- (j) the bare-model row at `xhigh` (outcome table) vs "the baseline model and thinking level" (E2);
- (l) 40 first-experiment runs (E) that leave out the bare-model row, which is "always included";
- (m) "exactly one of three verdicts", when verdict 3 is not exclusive of verdicts 1 and 2.

A seventh conflict, (e), is a true contradiction only where the two rules overlap. Promotion rule 7.4 and decision rule F are mostly written for different things: loop candidates in Increment 3, and the first profile decision. But 7.2 sends configuration candidates (model, thinking level) through 7.4. For those candidates, 7.4 and F are incompatible standards: different quality test, different speed test, no 25% bar in 7.4, a different reference and different item sets.

Several more are **apparent conflicts that need a decision**: (b) repeats (default 3) vs 2/1/1 in E; (g) "no target count" vs 10 and 20 items; and the Increment 1 vs 3.4 piloting dependency. Others are **reconciled by the text itself**: (d) is a stale "Not known" entry; (f) `fable-implement` is the cheapest listed agent; (i) the Increment 1 Verdict is a storage check under 6.3. The same holds for the Terms drift ("Cycle", "Baseline"), "No finished trial is ever run again" vs repeats and re-runs, busy time vs wall-clock, and the planted regression vs one factor at a time.

The root cause is structural. The general requirements (sections 1–10) and the worked example (A–H) each specify the same mechanisms on their own. The document says the worked example "applies the requirements" (line 254) but has no precedence rule, and later decisions were not carried through every section.

## Candidate-by-candidate findings

Classes: **(i)** true contradiction; **(ii)** apparent conflict reconcilable by a reading the text supports (marked *needs decision* when the text does not settle which reading applies); **(iii)** no conflict.

| # | Passage 1 (line) | Passage 2 (line) | Class | Reading / question to settle |
|---|---|---|---|---|
| a | 2.4, L112–113: "every item runs once under the baseline before any repeat or any other configuration starts, so a cycle stopped early still holds a baseline across the whole set" | Threat 7, L514–515: "Profiles are interleaved item by item, never run one whole profile after another" | **(i)** | The baseline's first pass *is* one whole profile run before any other starts. No text limits either rule. Possible hybrid, not stated: 2.4 sets coverage order only; every later trial (baseline repeats, candidate, regression, bare model) is interleaved item by item; speed pairs use only interleaved, time-adjacent baseline trials. **Question:** does the first baseline pass count in F.2's paired saving and in "the lower of the two baseline runs"? If it does, threat 7's control fails for that pass. If it does not, the noise floor (D) compares a non-interleaved pass with an interleaved one. |
| b | 4.4, L166: "Each trial is repeated (default 3) and the spread is reported" | E, L347: "Baseline twice (20), planted regression (10), candidate (10)"; D, L330: "runs the whole set twice"; F.2, L385–386: "the lower of the two baseline runs" | **(ii) needs decision** | "default" (L166) implies the count can be overridden, so E can be read as an explicit plan. But 4.4 says "Each trial", i.e. the same count for every configuration, while E uses 2/1/1. F.2 is written for exactly two baseline runs. A candidate run once has no spread to report, which breaks 4.4. At default 3 the experiment is 90 runs (about 46 agent-hours), not 40 (about 21). **Question:** is the repeat count set per configuration (baseline 2, others 1) for the first experiment, with the spread reported only where there are 2 or more trials? Or is it 3 everywhere, with F.2 restated for three baseline runs? |
| b2 | 2.3, L111: "No finished trial is ever run again" | 4.4, L166 "repeated"; threat 6, L512–513: "invalid and is run again" | (ii) reconciled | 5.5 (L176) records a "trial number", so a repeat is a new trial. An invalid trial does not count as finished. It is replaced by a new record, and the old one is kept, because records are append-only (6.1, L183–184). Design rule: "finished" means completed and valid. |
| c | 1.3, L94–96: "never opens a pull request or issue on a real repository. Agents that open pull requests do so against a throwaway remote" | 7.7, L210–211: "A promoted change is delivered to the agentfactory repository as a pull request that carries its evidence" | **(i)** | 1.3's "never" has no exception. 7.8 (L212) says runs need "nobody present", so 7.7 reads as the script opening the PR itself. A second conflict comes from pro-data rule 4 (L458–459: nothing "copied, quoted or summarised into … a pull request"). Private items are "private data … stored under `pro-data/`" (G, L403–405), and promotion rests on the tuning and held-out sets, which may include them (3.5, L136–137). 8.3 (L221) also requires every claim to "name the repositories it rests on". So the PR's evidence either leaves out what the promotion rested on, or breaks rule 4. "The agentfactory repository" is also ambiguous between the public open-source repo (README L3) and "the private agentfactory repository" (1.5, L98–99). **Questions:** Is 7.7 a deliberate exception to 1.3, or does the script only prepare a branch and PR text for the operator to open? Which repository? May promotion rest on private-item results, and what evidence may the PR carry? The same applies to 6.1 (L180–181, "identifiers" in committed records): private items need opaque identifiers, because the document treats PR identities as private references (L445). |
| d | 6.1, L181–182: raw material "is never committed" | Not known, L587–588: "How large the repository becomes with transcripts stored in it" | (ii) reconciled by text | The "Not known" entry is stale. Decisions row L574 records that "raw trial material [is] kept out of it", "derived, not stated by the operator". 6.5 (L190) and README L20 agree. The design adopts 6.1 and treats the unknown as the size of the local raw store (3.4 GB a month, uncompressed, across all agents; 6.1 says raw material is compressed). No operator question is needed. |
| e | 7.4, L202–205: candidate "passes at least as many items as the current best, fails none the current best passed, and its median busy time is below the current best's fastest trial, on the tuning set and on the held-out set" | F.2–F.4, L385–392: pass count "not below the lower of the two baseline runs", "median paired saving … at least 25% and larger than the largest baseline-against-baseline difference"; sealed set run once; live, 23 per profile | **(ii) in scope, (i) where they overlap** | Different scope, supported by the text: F governs the first profile decision. H (L424–425) says the loop is "not needed for this decision", and F.4 replaces "the baseline". 7.4 governs loop candidates (Increment 3, L559). Overlap: 7.2 (L198–199) turns configuration levers (model, thinking level) into candidates that 7.4 judges, which is F's subject. On that overlap the rules conflict. Quality: per-item "fails none" vs a count at or above the worse baseline run. Speed: below the "fastest trial", with no 25% bar, vs a paired saving of at least 25%. Reference: current best vs baseline. Sets: tuning and held-out every cycle vs a screen, a sealed set run once, and live. Both claim to be fixed in advance (L202 "fixed in advance", L381 "Fixed before the runs"). Verdict 1 (L32, "solves the same items … at least 25% faster") matches neither exactly. 7.4 is also undefined under repeats: is "fastest trial" per item or across the whole set, and what does "passed" mean with three trials? The simulation (T5, T6) shows the rules accept the same true candidate at very different rates. **Questions:** Which rule judges a configuration candidate the loop produces? Does 7.4 carry the 25% bar? Define "fastest trial" and "passed" under repeats. |
| f | 4.5, L167: "tried on an expensive agent only after it has held quality on a cheap one" | Decisions, L567: "First agent: `fable-implement`" | (iii) | Facts L54–56: `fable-implement` has the lowest output tokens per run (370 k, against 1.30–2.45 M) and the joint-shortest median (62 min, the same as `rootcause-all`). It is the cheap agent, so 4.5 is met. Minor wording point: a "Configuration" includes "an agent's formula version" (Terms, L80), so only the model-profile change can carry over to another agent. 4.5 has to be read that way. Also, "cheap" and "expensive" are not defined, and `rapid-implement` and `tdd-implement` (3.6, L143) have no figures. In the tracked factory config, `design-v7` runs on a Fable 5.2 profile (`.agentfactory/models.json:129`), not Opus, so what carries over is a *step*, such as one thinking level down, not an absolute profile. |
| g | 3.9, L152: "There is no target count and no list of categories to fill" | E, L336: "Items in the screen: 10"; L349–350: "20 distinct real items are needed in all"; Decisions L570: "numerous small items" | (ii) mostly reconciled; one decision | E's 10 is a statistical floor that "is recalculated from the measured value" (L342–343), not a quota. 3.9 governs admission. Because "A cycle covers the entire evaluation set" (2.2, L107), every qualifying item runs, so E's 40 runs is a minimum. "Small" in L570 means smaller than full-size work (8.4, L223; L579). The text never says what happens when fewer items than the computed N earn their place. **Question:** in that case, does the screen proceed under-powered and labelled, or not run? "Numerous" (L570) against "A few such items are better" (L154) is a difference of emphasis, not a contradiction. |
| h | G, L396: "The sealed set is never run while items or profiles are being chosen"; F.3, L388: "Sealed set, run once" | 8.2, L219: "Promotion requires the held-out set (rule 7.4)"; 7.4, L204–205 (every promotion); 2.2, L107 "entire evaluation set"; 2.4, L112; D, L330 "the whole set twice"; 3.4, L129 "Each candidate item is piloted" | **(i)** | E (L349–350) gives 10 screen plus 10 sealed, "20 distinct real items … in all". That leaves no room for a third set, so for `fable-implement` the sealed set *is* the held-out set (G L401–402 "one repository is in the sealed set only" mirrors 3.8 L151). It then runs in every promotion cycle (7.4, 8.2), not once. It is also part of "the entire evaluation set" that every cycle covers (2.2, 2.4) and that D runs twice. And a sealed item must be either piloted, which breaks G, or not piloted, which fails 3.4 and therefore 3.9 (L153 "stays … only while it … tells configurations apart (3.4)"). **Questions:** Is the sealed set the held-out set? Is it outside "the entire evaluation set" of 2.2, 2.4 and D? Is it admitted on 3.3 and 3.5 only, without 3.4 piloting? If the sets are distinct, E's "20 in all" becomes 30 or more. |
| i | Increment 1, L557: "`/perfeval-agent` produces a Verdict from the stored results alone" | H, L424–425: loop and dashboard "stay as later increments" | (iii) for the Verdict; (ii) needs decision for piloting | The Increment 1 criterion tests 6.3 (L188), a storage requirement in section 6. Applying levers, candidates and promotion (7.2–7.8) are Increment 3 (L559). Related tensions: Increment 1 requires every item to meet 3.3–3.5 (L557), and 3.4 (L129–130) requires a pilot on "the cheapest fast configuration", but configurations arrive only in Increment 2 (L558). The decision needs Increment 2's configurations and repeats (D, E), yet H calls the dashboard bundled into Increment 2 "later". The sealed set (F.3) has no increment before "the held-out set" in Increment 3 (L559). No increment row names the decision or the live stage (F.4). **Question:** does Increment 1 include running one non-baseline configuration for pilots, and which increment delivers the A–H decision? |
| j | Outcome table, L28: "Opus 5.5 `xhigh`, no formula" | E2, L370–371: "The same items run with the baseline model and thinking level and no formula" (baseline = Opus 5.5 `high`, L25) | **(i)** | Two different thinking levels for the same row. The table's version differs from the baseline in two factors (thinking level and formula), which 4.1 (L161) forbids. The tracked config maps `fable-implement` to `opus-5-5-high` (`.agentfactory/models.json:130`, `:95–97`). **Question:** `high` (E2, one factor, consistent with 4.1) or `xhigh` (the table)? Adopt `high` unless the operator says otherwise. |
| k | Outcome table row L24: "Opus 5.5 `xhigh` with the formula" | L39–40: "Start from today's profile and step down one factor at a time"; verdict 1 "A cheaper profile" | (ii) needs decision | `xhigh` is a step up, which the row-selection rule never produces. E's first experiment has no `xhigh` row. **Question:** is the `xhigh` row an upper reference to run, or left over from an earlier draft? |
| l | E, L347–348: "Runs in the first experiment: 40 … about 21 agent-hours" | L40–41: "The bare-model row is always included"; E2 L370: "The same items run with … no formula" | **(i)** | With the bare-model row the experiment is 50 runs, about 26 agent-hours (T2). **Question:** is the bare-model row part of the first experiment? |
| m | L30: "the table supports exactly one of three verdicts" | L32–37: verdicts 1 and 2 are complements (a cheaper profile holds, or every cheaper profile loses); verdict 3 is about the formula | **(i)** | Verdict 3 can hold together with verdict 1 or verdict 2, so "exactly one" cannot be met. F.1's "Otherwise stop" (L383) is a fourth, unsuccessful outcome, which the wording "A successful outcome" allows. **Reading:** two independent outputs, the profile decision (1 or 2) and the formula finding (3). The operator should confirm. |
| n | Terms, L83: "Cycle: one execution of the script" | 2.3, L110–111: "the next run of the script continues the same cycle"; 2.5 L114 "runs or resumes"; 7.8 L213 "a run finishes the open cycle" | (ii) reconciled by text | The body overrides the Term: a cycle is a persistent unit that one or more script runs complete. The Term also lists "improvement, dashboard", which H defers, so what a cycle contains depends on the increment. |
| o | Objective L13 "least wall-clock time"; table L22 "Time per run"; verdict 1 L32 "25% faster"; 9.2 L236 "wall-clock on the other" | A L266 "25% less busy time"; F.2 L386; 7.4 L204 "median busy time" | (ii) reconciled by text | The decision rules (A, F, 7.4) state busy time explicitly. Wall-clock is for display. Busy time is 85–93% of a run (L52), so the two differ by at most about 8 points. |
| p | 4.1, L161: "differ from the baseline in one factor at a time" | D L331 planted regression: "smallest model, lowest thinking level"; 3.4 L129–130 "cheapest fast configuration" | (ii) reconciled by text | These are instrument profiles. D's heading (L326) says they are "run before any candidate is judged", so they are not compared configurations. The text does not say whether the two are the same profile. |
| q | Terms L84: "Baseline: the configuration each agent ships with today" | pro-data rule 2, L449 "the accepted starting baseline"; rule 3 L453; Decisions L573 | (ii) reconciled by text | Two senses of one word: a configuration, and seed data. The design should use "baseline configuration" and "seed baseline". |
| r | pro-data rule 3, L456–457: "used only for development and for the instrument checks. It is never counted as a trial" | G L403–405: private items "are stored under `pro-data/` and run only on the operator's machine"; 3.5 L136–137 | (ii) needs decision | Read rule 3 as covering the 2026-11-28 export, not items stored there later. Private items are then trials, and whether their results may be committed (6.1) or put in a PR (7.7) depends on rule 4. This is the same question as (c). |
| s | 3.1, L123: "A trial over the cap is a failure" | Threat 7, L508/L514: under "A trial can fail for reasons that are not the agent's", load varies ±50%; threat 6 L513: such a trial is "never counted as a failure or as slow" | (ii) needs decision | Provider load is handled by interleaving, not by voiding the trial. A load-slowed trial over the cap therefore becomes a quality failure. **Question:** is the cap set above the floor plus the ±50% band? |
| t | Facts L61: "`fable-implement` took 30 minutes on a 20-line change" | B L292: "25 for 20 lines" (busy minutes) | (ii) | Reconcilable if L61 is wall-clock and B is busy time. But 25/30 = 83%, just below the stated 85–93% busy share (L52). Label which measure each figure is. |
| u | B L291–293 lists seven runs of 60 lines or fewer: 24, 30, 31, 25, 42, 54, 22 | B L293: "Eight runs of 60 lines or fewer: median 31 minutes" | (ii) | The seven listed runs have a median of 30 (T1). A median of 31 needs an eighth, unlisted run of 31 minutes or more, with 30.5 rounded up. Check against the source named at L291. That file was not read for this concern (privacy rule). |
| v | Facts L54–56 list `fable-increment` | 3.6 L141–146 agent kinds | (iii) | `fable-increment` has no agent kind in 3.6, and `rapid-implement`, `tdd-implement` and `ultra-review` have no Facts figures. These are gaps, not contradictions. Whether they ship with open-source agentfactory is concern 1. |

## 5-Whys Analysis

### Why #1: Why can the requirements not be met as written?
Several pairs of passages prescribe incompatible behaviour for the same object:
- trial order: IMPLREADME.md:112–113 vs :515;
- PR delivery: :94–96 vs :210–211;
- use of the sealed or held-out set: :388, :396 vs :204–205, :219, :107, :129, :330;
- the bare-model row's thinking level: :28 vs :370–371;
- the run count: :347 vs :40–41, :370;
- verdict exclusivity: :30 vs :32–37.

An implementation that meets one passage of each pair breaks the other (rows a, c, h, j, l, m above).

### Why #2: Why do passages prescribe different behaviour for the same mechanism?
The same mechanisms are specified twice, independently:
- in the general requirements (sections 1–10): repeats 4.4 :166, promotion 7.4 :202–205, held-out use 8.2 :219, cycle order 2.4 :112;
- in the worked example (A–H): repeats E :347, decision rule F :381–392, sealed set G :396 and F.3 :388, threat-7 ordering :515.

Each block is self-consistent on its own (T2–T4 confirm E's arithmetic as stated). They differ from each other.

### Why #3: Why were the two layers not reconciled?
The worked example says it "applies the requirements to one agent and one decision" (IMPLREADME.md:254). It presents itself as an instance of sections 1–10, not as an amendment, so it never says which general rule it overrides. Yet it sets its own counts (2/1/1 against default 3), its own rule (F against 7.4) and its own set (sealed, run once, against held-out every cycle). Both rule blocks claim to be fixed in advance (:202, :381). Neither says which one governs where they overlap (7.2 :198–199 sends configuration candidates to 7.4).

### Why #4: Why do terms drift between sections?
The Terms section (IMPLREADME.md:77–84) defines Cycle, Configuration and Baseline narrowly, and later text uses them in other senses:
- a cycle spanning several runs (:110–111, :213);
- a configuration with "no formula" (:28, :370);
- baseline as a data set (:449, :453, :573).

"Sealed set" and "held-out set" are never defined, and the document uses both for the repository held out (:151 and :401–402) without saying whether they are the same items.

### Why #5 (root cause): Why did the inconsistencies survive into the authoritative document?
Decisions were added over time and not carried through every section. The Decisions table says one row was "derived, not stated by the operator" (:574), yet the "Not known" list still asks about transcripts stored in the repository (:587). The xhigh row (:24, :28) does not follow the row rule (:39–40) or E2 (:370–371). E's run count (:347) leaves out the always-included bare-model row (:40–41). With no precedence clause and no single glossary binding A–H to sections 1–10, each edit was locally consistent but globally inconsistent.

**Root cause:** IMPLREADME.md has two overlapping specification layers, general and worked-example, with no stated precedence and no shared definitions for the sets, the cycle and the repeat plan. Every conflict above comes from that.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Breadth-first baseline | IMPLREADME.md:112–113 | "every item runs once under the baseline before any repeat or any other configuration starts" |
| Interleaving rule | IMPLREADME.md:515 | "Profiles are interleaved item by item, never run one whole profile after another." |
| Repeats default 3 | IMPLREADME.md:166 | "Each trial is repeated (default 3) and the spread is reported." |
| First-experiment plan 2/1/1 | IMPLREADME.md:347–348 | "Baseline twice (20), planted regression (10), candidate (10)" |
| F.2 hard-codes two baseline runs | IMPLREADME.md:385–386 | "not below the lower of the two baseline runs" |
| No PR on a real repository | IMPLREADME.md:94–95 | "never opens a pull request or issue on a real repository" |
| Promoted change goes out as a PR | IMPLREADME.md:210–211 | "delivered to the agentfactory repository as a pull request that carries its evidence" |
| Nothing from pro-data in a PR | IMPLREADME.md:458–459 | "nothing in it is copied, quoted or summarised into a tracked file, a commit message, a pull request or an issue" |
| Private items are pro-data | IMPLREADME.md:403–405 | "are private data. They are stored under `pro-data/` and run only on the operator's machine" |
| Raw material never committed | IMPLREADME.md:181–182 | "stored in a git-ignored local directory and is never committed" |
| Stale unknown | IMPLREADME.md:587 | "How large the repository becomes with transcripts stored in it." |
| Derived decision | IMPLREADME.md:574 | "raw trial material kept out of it. The second half is derived, not stated by the operator" |
| Public statement agrees with 6.1 | README.md:20 | "This repository holds code, eval definitions and result tables. Raw agent transcripts are not published" |
| Promotion rule | IMPLREADME.md:202–205 | "fails none the current best passed, and its median busy time is below the current best's fastest trial, on the tuning set and on the held-out set" |
| Configuration levers become candidates | IMPLREADME.md:198–199 | "Levers controlled by configuration (model, thinking level) become candidate configurations." |
| Decision rule | IMPLREADME.md:386–388 | "median paired saving in busy time is at least 25% … Sealed set, run once" |
| Loop is not needed for the decision | IMPLREADME.md:424–425 | "stay as later increments and are not needed for this decision" |
| Cheap agent | IMPLREADME.md:54–56 | `fable-implement` 62 min, 370 k; `rootcause-all` 62 min, 1.32 M; `design-v7` 2.9 h, 1.30 M; `design-plan-impl` 2.6 h, 2.45 M |
| No target count | IMPLREADME.md:152 | "There is no target count and no list of categories to fill." |
| Count is recalculated | IMPLREADME.md:342–343 | "the item count is recalculated from the measured value before a candidate is judged" |
| 20 items in all | IMPLREADME.md:349–350 | "Sealed set: 10 more items … so 20 distinct real items are needed in all." |
| Sealed set never run while choosing | IMPLREADME.md:396 | "The sealed set is never run while items or profiles are being chosen." |
| Held-out set in every promotion | IMPLREADME.md:219 | "Promotion requires the held-out set (rule 7.4), including the held-out repository." |
| Every item is piloted | IMPLREADME.md:129–130 | "Each candidate item is piloted on the baseline and on the cheapest fast configuration." |
| Bare-model row (table) | IMPLREADME.md:28 | "Opus 5.5 `xhigh`, no formula" |
| Bare-model row (E2) | IMPLREADME.md:370–371 | "the baseline model and thinking level and no formula" |
| Today's setting | IMPLREADME.md:25; .agentfactory/models.json:130, :95–97 | "Opus 5.5 `high` … (today's setting)"; `"fable-implement": "opus-5-5-high"`; that profile has `"CLAUDE_CODE_EFFORT_LEVEL": "high"` |
| Bare-model row always included | IMPLREADME.md:40–41 | "The bare-model row is always included." |
| Exactly one verdict | IMPLREADME.md:30 | "the table supports exactly one of three verdicts" |
| Cycle term vs body | IMPLREADME.md:83 vs :110–111 | "one execution of the script" vs "the next run of the script continues the same cycle" |
| Increment 1 requires 3.4 | IMPLREADME.md:557 | "an item set for `fable-implement` in which every item meets 3.3 to 3.5" |
| Configurations arrive in Increment 2 | IMPLREADME.md:558 | "configurations, repeats, the dashboard" |
| Held-out set arrives in Increment 3 | IMPLREADME.md:559 | "the improvement loop, the held-out set, promotion and rollback, lineage" |
| Two values for a 20-line change | IMPLREADME.md:61 vs :292 | "30 minutes on a 20-line change" vs "25 for 20 lines" |
| Seven listed runs, "eight" stated | IMPLREADME.md:291–293 | values listed: 24, 30, 31, 25, 42, 54, 22; "Eight runs of 60 lines or fewer: median 31" |

## Tests Performed

Scripts are in `/tmp/claude-1001/-home-dev-af-agentfactory-evals--agentfactory-worktrees-wt-7c41f0--agentfactory-agents-rootcause-all/85b7804f-38f1-41f4-a698-36a00ed4386d/scratchpad/c16/checks.py` and `/tmp/claude-1001/-home-dev-af-agentfactory-evals--agentfactory-worktrees-wt-7c41f0--agentfactory-agents-rootcause-all/85b7804f-38f1-41f4-a698-36a00ed4386d/scratchpad/c16/q74.py`, run with `python3 -I`. They use only figures quoted in IMPLREADME.md. `pro-data/` was not read.

| Test | Command | Result |
|---|---|---|
| T0: line-anchored quotes for every candidate | `grep -n -E "<phrase>" IMPLREADME.md` (several calls) | PASS: every quoted passage was located; the line numbers are in the tables above |
| T1: B's runs of 60 lines or fewer | `checks.py` | FAIL (consistency): 7 runs are listed, not 8; median 30, population SD 10.7. A median of 31 is reachable only as 30.5 with an unlisted eighth run of 31 minutes or more |
| T2: E's run count against the bare-model row | `checks.py` | FAIL (consistency): 40 runs as stated (20.7 agent-hours); 50 runs (25.8 agent-hours) with the always-included bare-model row |
| T3: E's plan against 4.4's default | `checks.py` | 90 runs (46.5 agent-hours) at default 3 for baseline, regression and candidate, against 40 in E |
| T4: threat 10's "about 15%" | `checks.py` | PASS: xhigh to high with non-thinking tokens held gives 14.5% fewer tokens; consistent with L526 and with "36–46%" (L44) |
| T5: 7.4 and F.2 on the same true candidate (10 items: 4 at pass rate 0.5, 6 always pass; busy-time CV 10%; 3 repeats for 7.4, 2/1 for F.2) | `checks.py` | Acceptance by true saving. 0%: 7.4 set-wide 0.000, 7.4 per-item 0.000, F.2 0.000. 15%: 0.000 / 0.026 / 0.007. 25%: 0.000 / 0.247 / 0.396. 35%: 0.005 / 0.315 / 0.784. Under the set-wide reading of "fastest trial", 7.4 almost never promotes. The rules give different answers on the same candidate. |
| T6: 7.4's quality clause alone, candidate identical in quality | `q74.py` | P(pass) = 0.314 (10 items, 1 repeat), 0.317 (3 repeats), 0.098 (tuning plus held-out, 20 items). The "fails none" clause rejects an unchanged candidate 69–90% of the time; F.2's count clause is far more lenient |
| T7: today's profile in the tracked config | `python3 -I -c` over `.agentfactory/models.json` | PASS: `fable-implement` maps to `opus-5-5-high` (claude-opus-5-5, effort high). This matches L25 and conflicts with the `xhigh` bare-model row at L28 |

## Conclusion

**VALIDATED.** The document is not internally consistent.

**True contradictions** that the design cannot satisfy on both sides:
- (a) 2.4 vs threat 7;
- (c) 1.3 vs 7.7, with pro-data rule 4;
- (h) sealed set vs held-out promotion, whole-set cycles, piloting and the noise floor;
- (j) bare-model row at `xhigh` vs `high`;
- (l) 40 runs leaves out the bare-model row;
- (m) "exactly one of three verdicts";
- (e) 7.4 vs F, for configuration candidates produced by the loop (7.2).

**Apparent conflicts that need a decision:** (b), (g) (the under-supplied case), (i) (piloting in Increment 1), (k), (r) and (s).

**Reconciled by the text, no question needed:** (b2), (d), (f), (n), (o), (p), (q), (t) and (u) as wording or labelling fixes. (v) is a gap, not a conflict.

**What the design must do.** It needs a precedence rule, and these questions answered before design:

1. **Ordering (a).** Proposed reading: the first baseline pass runs breadth-first (2.4); every later trial is interleaved item by item (threat 7); speed comparisons pair each candidate trial with the time-adjacent interleaved baseline trial. Confirm, or choose to interleave from the first trial and drop 2.4's coverage guarantee.
2. **Repeats (b).** Is the first experiment baseline ×2, regression ×1, candidate ×1 (40 runs, overriding 4.4), with the spread reported only where there are 2 or more trials? Or 3 everywhere (90 runs), with F.2 restated?
3. **PR delivery (c).** Is 7.7 an explicit exception to 1.3, with the script opening a PR on the public open-source agentfactory repository, or does it only prepare the PR for the operator? May promotion and PR evidence include results on private items? Proposed design either way: private items get opaque identifiers in committed records, and their results never enter a PR or a tracked file.
4. **Rules (e).** Which rule judges a configuration candidate from the loop? Does 7.4 inherit the 25% bar? Define "fastest trial" (per item is the only reading under which 7.4 can ever pass, per T5) and "passed" under repeats.
5. **Sets (h).** Is the sealed set the held-out set? Proposed reading: the same items; they sit outside "the entire evaluation set" of 2.2, 2.4 and D; they are admitted on 3.3 and 3.5 only; they are run once for the first decision and then become the loop's held-out set, at which point they are no longer sealed. Otherwise E's "20 in all" becomes 30 or more.
6. **Bare-model row (j, l).** Adopt Opus 5.5 `high`, no formula (E2, one factor, 4.1), and include it in the first experiment (50 runs, about 26 agent-hours) unless the operator says otherwise. Say whether the `xhigh` with-formula row (k) is run.
7. **Verdicts (m).** Treat the profile decision (verdict 1 or 2) and the formula finding (verdict 3) as two independent outputs.
8. **Increments (i).** Confirm that Increment 1 may run one non-baseline configuration for 3.4 pilots, and say which increment delivers the A–H decision and its sealed set.

For the readings reconciled by the text, the design adopts:
- a cycle is a persistent unit across script runs;
- "finished" means completed and valid, re-runs are new records, and repeats are numbered;
- decisions use busy time and the dashboard shows wall-clock;
- instrument profiles are exempt from 4.1;
- "baseline configuration" and "seed baseline" are separate terms;
- 6.1 holds, and the "Not known" entry becomes the size of the local raw store;
- `fable-implement` is the cheap agent under 4.5, and what carries over to another agent is a profile step.
