# Concern #12 Investigation: Enough real, discriminating, uncontaminated items exist across repositories that differ in language, size and test tooling, including a held-out repository

**Investigated by**: Sub-agent
**Date**: 2026-11-29

**Concern (from the concerns table).** IMPLREADME 3.4 (each candidate piloted on the baseline and
the cheapest fast configuration; same-result items dropped), 3.5 (real issues with merged fixes and
tests, from repositories that differ in language, size and test tooling: other repositories where
agentfactory has run, public sets with held-back tests, agentfactory's own history), 3.8 (tuning
set and held-out set; at least one whole repository held out), 3.9 (each item earns its place; no
target count), E (20 distinct real items: 10 screen and 10 sealed), E2 (quality items from the band
the baseline passes some but not all of the time, picked from SWE-bench instances by published
per-instance results and Verified fix-time estimates; contamination), G (public items newer than
the training cutoff of the newest model under test; older public items only for comparing two
profiles of one model, and labelled; at least one repository other than agentfactory; one
repository in the sealed set only; private agentfactory items stay in `pro-data/`; "Open: which
repositories supply the 20 items"), and B consequence 2 (this repository's own history is too
uniform).

## Verdict: VALIDATED

## Summary

The raw supply exists, but only from one source. Every current Claude model (Fable 5.2, Opus 5.5,
Sonnet 5.5, Haiku 5.5) has a June 2026 training-data cutoff. Of nine public sets checked, only
**SWE-bench-Live/MultiLang** has real issues with merged fixes, FAIL_TO_PASS/PASS_TO_PASS tests and
Docker images that are newer than that cutoff. It has 210 instances whose issue was opened and whose
fix was merged in July 2026, across 50 repositories and six languages (Rust, Java, C, C++, C#, JS),
with repository sizes from 1.7 MB to 2 GB. That covers G's date rule, 3.5's spread of language, size
and test tooling, and a held-out repository: 32 of the 50 repositories have two or more such items.

The requirements as written still cannot be met, for five reasons:

1. **The quality-item source named in E2 cannot serve the rows that need it.** SWE-bench Verified's
   newest instance is from 2023-08-07. Under G it is usable only for same-model comparisons. The
   Intended-outcome table has a Sonnet 5.5 row, and D's planted regression uses the smallest model,
   so both are cross-model. Because 4.3 makes every item run under every configuration, the whole
   set has to be post-cutoff or private, and E2's Verified items cannot be used.
2. **The "continuously updated" public sets are not current.**
   - SWE-bench-Live Python stops at 2025-09-02.
   - The public SWE-rebench data stops at 2026-05-12.
   - MultiLang gained no instances after July 2026.
   - There are no post-cutoff Python, Go or TypeScript items anywhere. Go is agentfactory's own
     language.
3. **There is no cheap way to find the discriminating band.** None of the 231 post-cutoff MultiLang
   instance ids appears in the published per-instance submissions, so E2's "choose by published
   per-instance results" does not apply to usable items. The project must pilot candidates itself.
   E2's two-run check confirms a true band item at most 50% of the time. A rough estimate is about
   160–550 pilot trials for the 10-item screen, against E's budget of 40 runs.
4. **The sealed half cannot meet 3.4 without breaking G.** G says the sealed set "is never run while
   items or profiles are being chosen". 3.4 says every candidate is piloted.
5. **G's contamination argument for agentfactory history is wrong for the open-source repository.**
   `stempeck/agentfactory` is public under AGPL-3.0 (created 2026-05-01). Its few small fix-with-test
   PRs are all from May–June 2026, so they are not after the cutoff. Its AGPL content cannot be
   committed into the MIT repository (1.1). For the private repository, the dates do the work, not
   the privacy.

## 5-Whys Analysis

### Why #1: Why can the item set not be assembled as the requirements describe it?

The requirements put five filters on every item at once:
- real, with a merged fix and tests (3.5, C1);
- discriminating, piloted on two profiles (3.4);
- uncontaminated for every model in the comparison (G);
- from two or more repositories that differ in language, size and test tooling (3.5);
- a split into tuning and held-out sets with one whole repository sealed (3.8, G).

The sources the requirements name do not pass all five together:
- **E2's named quality source is SWE-bench Verified** (IMPLREADME.md:362-365). Its `created_at`
  runs from 2013-01-25 to **2023-08-07** (HF datasets-server statistics, table below), and
  IMPLREADME.md:376 itself says "SWE-bench Verified issues predate current models".
- **agentfactory's own history.** B consequence 2 (IMPLREADME.md:301-302) says the smallest items
  are "nearly all the same kind of task". This was checked locally against `pro-data/` and is
  **reproduced**; no detail is given here. The open-source repository's history is also thin (Why #5).
- **"Other repositories where agentfactory has run"** (IMPLREADME.md:135-136) are not named
  anywhere in IMPLREADME and cannot be checked publicly. That source is unverified.

### Why #2: Why does the date filter remove almost every public source?

All current models share one cutoff. platform.claude.com's *Models overview* (fetched 2026-11-29)
lists "Reliable knowledge cutoff: Jun 2026" and "Training data cutoff: Jun 2026" for **Claude Fable
5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5**. The bundled claude-api skill says the same for Opus 5.5
(`shared/model-migration.md:1898`, "Knowledge cutoff June 2026") and Fable 5.2 (`:2422`). Sonnet
5.5's cutoff is not unknown: it is June 2026. Under G (IMPLREADME.md:397-400), an item for a
cross-model row must therefore be newer than June 2026.

Checked against that date:

| Public set | Newest instance (field) | After June 2026? |
|---|---|---|
| SWE-bench Verified | 2023-08-07 (`created_at`) | no |
| SWE-bench Multilingual (300, 9 languages) | 2025-03-12 | no |
| SWE-PolyBench (2,110) | 2024-10-18 | no |
| SWE-Gym (2,438, train) | 2024 (sampled) | no |
| SWE-rebench-V2 (32,079, 20 languages, training-oriented) | 2025-10-31 | no |
| SWE-rebench leaderboard, HF (860; monthly splits 2025_01–2026_03) | **2026-05-12** | no |
| SWE-rebench leaderboard site, current window | "15/05/2026"–"01/07/2026" (not on HF) | no (≤ cutoff month) |
| SWE-bench Pro (v1 731 / V2 642 / hard 51; Go, Python, JS, TS) | no date field; 2025 paper; v1 published 2026-02-23 | no (inferred, not per-instance checked) |
| Multi-SWE-bench (1,632, 7 languages, CC0) | data uploads 2025; Kotlin addition 2026-07-08 (dates not checked) | not shown |
| SWE-bench-Live Python (`full` 1,888) | **2025-09-02**; last "Upload dataset" commit 2025-09-18 | no |
| SWE-bench-Live Windows (66) | 2026-07-14; **2** post-cutoff rows, 1 repo; Windows/PowerShell only | 2, unusable in a Linux container |
| **SWE-bench-Live MultiLang (1,077)** | **2026-07-31** | **231 PRs; 210 with issue and merge both after the cutoff** |

### Why #3: Why do the cross-model rows force post-cutoff items onto the whole set?

- The Intended-outcome table (IMPLREADME.md:27) has "Sonnet 5.5 `high` with the formula", which is
  a two-model comparison.
- D's planted regression (IMPLREADME.md:331) uses "the weakest available profile (smallest model,
  lowest thinking level)", which is a different model again (Haiku 5.5 today). On contaminated
  items, memorisation can lift the weak model's score and hide the regression the check exists to
  catch.
- Threat 9 (IMPLREADME.md:522-524) names sub-agent-model rows, which mix models.
- 4.3 (IMPLREADME.md:165) requires "Every item runs under every configuration in the comparison".

G allows older public items "only to compare two profiles of the same model". Together these rules
mean every item in a set that includes the Sonnet or planted-regression rows must be post-cutoff
public or private. Otherwise the table needs two item sets: one for same-model rows and one for
cross-model rows. That would break 4.3 and E's sizing (10 + 10). **E2's SWE-bench-Verified-sourced
quality items are therefore incompatible with the table they are meant to fill.** This is a
contradiction between E2, G, 4.3 and the Intended outcome, not just a labelling task.

### Why #4: Why can the discriminating band not be selected cheaply from the post-cutoff pool?

E2's selection method is "the published per-instance results of strong systems and … the
fix-time estimate SWE-bench Verified records". Both exist only for pre-cutoff data:

- **Verified:** the `difficulty` field exists (`<15 min fix` 194, `15 min - 1 hour` 261, `1-4 hours`
  42, `>4 hours` 3). The SWE-bench/experiments repository publishes `per_instance_details.json` per
  submission (182 Verified submissions). The newest Claude submission there is
  `20260217_mini-v2.0.0_claude-4-6-opus`. E2's recall is confirmed, but only for contaminated items.
- **MultiLang post-cutoff:** the per-instance submissions (`swe-bench-live/submission`,
  `submissions/multilang/all_languages/claudecode/*`, last arranged 2026-06-04) contain **0 of
  the 231** post-cutoff instance ids (checked against three submissions). There are no published
  per-instance results and no fix-time estimate. MultiLang has no `difficulty` column.

So the band has to be found by piloting, and E2's own confirmation rule is weak. An item the
baseline passes with probability *p* gives a split result in two runs with probability 2p(1−p):
0.50 at p = 0.5 and 0.42 at p = 0.3 or 0.7. "An item the baseline passes twice or fails twice in
that run is a candidate for replacement" (IMPLREADME.md:365-366) would therefore flag 50–58% of
genuine band items for replacement.

### Why #5: Why is this a capacity and sourcing problem rather than a detail?

**Band yield (estimate, labelled).** The SWE-rebench leaderboard (fetched 2026-11-29; bare agent,
Python tasks from May–June 2026; not `fable-implement`) shows:
- Fable 5 [high]: 64.5% resolved, Pass@5 78.4%;
- Opus 5 [high]: 63.4% / 74.8%;
- Sonnet 5 [high]: 56.8% / 74.8%.

Let *s* be the share of "sometimes" items and m̄ their mean pass rate. Then
s = (Pass@5 − mean)/(1 − m̄), so s ≥ 11–18 points, and s ≈ 23–36% at m̄ = 0.5. A working range for
*s* is 14–50%, where the top end assumes a good pre-filter.

**Pilot cost for the 10-item screen.** Assume about 10 quality items in the band, k baseline runs
plus one cheapest-profile run per candidate, and candidates N = 10 / (s × P_detect).

| Case | s | k | P_detect | Candidates | Pilot trials |
|---|---|---|---|---|---|
| optimistic (pre-filtered) | 0.50 | 4 | 0.875 | 23 | ~115 |
| central | 0.25 | 2 | 0.50 | 80 | ~240 |
| pessimistic | 0.14 | 2 | 0.42 | 170 | ~510 |

- Speed items still need pilots: 3.4 drops items "both pass in the same time", and threat 7 allows
  ±50% load noise.
- The total is roughly **160–550 trials**. At the 62-minute median (Facts), and E2's 89–126 minutes
  for hard items, that is about 165–1,000+ agent-hours.
- E's first experiment is 40 runs, about 21 agent-hours (IMPLREADME.md:347-348).
- Threat 14 makes trials of one agent serial in one factory, and the weekly limit was "reached
  twice in one month" before any evals ran.

**The sealed half cannot be piloted.** "The sealed set is never run while items or profiles are
being chosen" (IMPLREADME.md:396), yet 3.4 says "Each candidate item is piloted". The 10 sealed
items must be admitted blind or the seal is broken. If admitted blind from the post-cutoff pool,
where there are no external difficulty signals, roughly 50–86% (1 − s) of them will not
discriminate.

**Root cause.** The requirements name sources that are either contaminated for the rows that need
them (Verified, via E2) or too uniform and too thin (agentfactory's history). They treat finding
discriminating items as free. The one public post-cutoff source that exists today is a single-month
(July 2026) snapshot, with no Python, Go or TypeScript and no published per-instance results.
Twenty discriminating items from two or more repositories plus a sealed repository is reachable only
if the design adds a costed pilot stage and its own fresh-item supply. Neither is in the
requirements.

### Reconciling G's claim about agentfactory's history (focus c)

- `gh repo view stempeck/agentfactory` returns `"visibility":"PUBLIC"`, `"isPrivate":false`,
  licence **AGPL-3.0**, created **2026-05-01**, primary language Go.
- IMPLREADME uses two names: "the open-source agentfactory" (1.1) and "the private agentfactory
  repository" (1.5, G, seed note 11). The public repository's PR list since 2026-10-25 has 8 PRs,
  mostly release and marketing merges. The 20 implement PRs in B (IMPLREADME.md:255-256;
  "reproduced" locally) therefore cannot be the public repository's PRs. That fits IMPLREADME's
  statement that they live in a separate private repository. Nothing more is said about it here.
- **G's sentence "not in any model's training data, because the repository is private" is false
  for the open-source repository.** 3.5's "agentfactory's own history as one source" does not say
  which repository it means.
- **For the private repository, the reasoning is fragile but the conclusion holds today.** B's PRs
  were opened after 2026-10-25, after the June 2026 cutoff, so they are uncontaminated by date.
  Privacy protects an item only until its fix is published. If private work is later released
  into the public repository (whose post-July history is mostly large release merges: #92 +44,133,
  #104 +58,636, #111 +56,919, #117 +61,474, #124 +28,046, #135 +32,342 lines), the item's
  uncontaminated status ends for any model whose cutoff falls after that release. A date-and-publication rule is
  needed for private items too.
- **The public repository as a source is small and dated.** Its 60 merged PRs include only a few
  small source-plus-test fixes linked to issues:
  - #26 (05-13), #32 (05-16, `done.go` + `done_test.go`), #34 (05-16), #56 (06-09,
    `quickstart.sh` + `quickstart_test.go`), #61 (06-13, `worktree.go` + `worktree_test.go`); #10,
    #30, #38 and #40 are larger.
  - All are from May–June 2026, so none is after the cutoff. Fail-to-pass was not verified.
  - The post-cutoff PRs are release merges, marketing commits, #127 (config and model-profile
    change plus test) and #139 (CI timeout in the Makefile plus tests). Both are configuration-type
    and uniform.
- **What the public repository could still contribute.** It is Go (887 `.go` files, 671 tests,
  about 302k lines) with `go test ./...` (Makefile:61) and a tmux-backed integration tier with
  `-timeout=6m` (Makefile:101). It could fill the Go gap for **same-model rows only, labelled**.
- **Its content cannot be committed.** 1.1 says the evals repository "contains no copy of
  agentfactory's source", and the source is AGPL-3.0. Its items would have to be stored as
  references (commit ids) and fetched at trial time.
- **The held-out repository must be external.** If the open-source agentfactory were held out, 8.1
  ("never sees anything from the held-out repository") would fail by construction, because the
  improvement step reads and edits agentfactory's formulas.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| All current models: cutoff June 2026 | https://platform.claude.com/docs/en/about-claude/models/overview.md (fetched 2026-11-29) | "Reliable knowledge cutoff \| Jun 2026 \| Jun 2026 \| Jun 2026 \| Jun 2026"; "Training data cutoff \| Jun 2026 …" for Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 |
| Same, in the bundled skill | claude-api `shared/model-migration.md:1898`, `:2422` | "Knowledge cutoff June 2026" (Opus 5.5); "the June 2026 knowledge cutoff" (Fable 5.2) |
| Cross-model row in the outcome table | IMPLREADME.md:27 | "Sonnet 5.5 `high` with the formula" |
| Planted regression uses another model | IMPLREADME.md:331 | "the weakest available profile (smallest model, lowest thinking level)" |
| Every item under every configuration | IMPLREADME.md:165 | "Every item runs under every configuration in the comparison" |
| Older public items only for same-model use | IMPLREADME.md:397-400 | "older public items may be used only to compare two profiles of the same model" |
| Sealed set never run during selection | IMPLREADME.md:396 | "The sealed set is never run while items or profiles are being chosen." |
| Every candidate piloted | IMPLREADME.md:128-129 | "Each candidate item is piloted on the baseline and on the cheapest fast configuration." |
| Verified predates models | IMPLREADME.md:376; HF `SWE-bench/SWE-bench_Verified` stats | `created_at` max `2023-08-07 19:30:22`; `difficulty` buckets 194/261/42/3 |
| MultiLang post-cutoff pool | HF `SWE-bench-Live/MultiLang` rows (all 1,077 read) | 231 rows with `created_at` ≥ 2026-07-01 (c 43, cpp 34, cs 22, java 51, js 13, rust 68; **go 0, ts 0**); 57 repos; all have `FAIL_TO_PASS` and `docker_image` |
| Issue and merge both after the cutoff | GitHub API per instance (231 calls) | issue opened ≥ 2026-07-01: **210** (50 repos); 21 issues earlier (2020-12 to 2026-06); all 231 merged ≥ 2026-07-01; 32 repos with ≥ 2 items |
| Size and tooling spread | patches and `gh api repos/*` | changed lines median 32 (IQR 13–76; 157 ≤ 60, 61 in 61–300, 13 > 300); repo size 1.7 MB–2.0 GB, median about 111 MB; test commands include `make check`, cargo, Maven/Gradle, dotnet, npm |
| Upstream licences of the post-cutoff items | `gh api repos/*` (50 repos) | items: Apache-2.0 88, MIT 77, **GPL-3.0 30**, NOASSERTION 11, BSD 2, MPL-2.0 1, LGPL-3.0 1 |
| MultiLang not refreshed after July 2026 | HF commits API; https://github.com/microsoft/SWE-bench-Live README | dataset commits after 2026-08 are only "Fix issue(s)" and README; README: "21/Aug/2026: … MultiLang has grown to 1077 task instances, covering 431 repositories and 8 languages" |
| SWE-bench-Live Python is stale | HF stats `full` split | `created_at` max `2025-09-02 09:55:04`; last "Upload dataset" 2025-09-18, despite "Each month, we will add 50 newly verified … issues" |
| SWE-bench-Live Windows | HF rows (66) | max 2026-07-14; 2 post-cutoff rows, 1 repo |
| SWE-rebench public data ends before the cutoff | HF datasets-server `nebius/SWE-rebench-leaderboard` | splits 2025_01–2026_03 (860 rows); 2026_03 `created_at` 2026-03-01 → **2026-05-12**; CC-BY-4.0; lastModified 2026-07-28 |
| SWE-rebench site window | https://swe-rebench.com/ | "15/05/2026" to "01/07/2026", "111 problems from 65 repositories"; Fable 5 [high] 64.5% / Pass@5 78.4% |
| Other sets are older | HF stats | Multilingual max 2025-03-12 (MIT); PolyBench max 2024-10-18; SWE-rebench-V2 max 2025-10-31, 20 languages; SWE-Gym 2024 |
| SWE-bench Pro: real tasks, curated instructions, no dates | HF `ScaleAI/SWE-bench_Pro` README | "V2 (2026-09-22) … 642 tasks (go 256, python 237, js 145, ts 4)"; "529 problem statements were rewritten"; images "linux/amd64"; "`hard` … 51 tasks failed by at least two of five model families" |
| Per-instance results exist only before the cutoff | `gh api repos/SWE-bench/experiments/...`; `swe-bench-live/submission` | Verified: `per_instance_details.json`, newest Claude `20260217_…claude-4-6-opus`; MultiLang submissions: 0 of 231 post-cutoff ids present |
| Open-source agentfactory is public | `gh repo view stempeck/agentfactory --json visibility,...` | `"visibility":"PUBLIC"`, `agpl-3.0`, `createdAt 2026-05-01`, Go |
| G's privacy claim | IMPLREADME.md:397-398 | "not in any model's training data, because the repository is private" |
| Public repo: few small fix-and-test PRs, all before the cutoff | `gh pr view N --json files,...` | #32 `done.go done_test.go` (2026-05-16); #56 `quickstart.sh quickstart_test.go` (06-09); #61 `worktree.go worktree_test.go` (06-13); post-cutoff only #127 (config + test), #139 (Makefile + tests) |
| Public repo test tooling | agentfactory-oss Makefile:61, :101 | `go test ./...`; `go test -tags=integration -timeout=6m ./...` |
| No agentfactory source in the evals repo | IMPLREADME.md:90-91 | "It contains no copy of agentfactory's source" |
| B's 20 PRs and B consequence 2 | `pro-data/` (local check only) | **reproduced** (no contents reported) |
| E's run budget | IMPLREADME.md:347-348 | "Runs in the first experiment: 40 … about 21 agent-hours" |
| E2's confirmation rule | IMPLREADME.md:365-366 | "an item the baseline passes twice or fails twice in that run is a candidate for replacement" |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Model cutoffs | WebFetch platform.claude.com models overview; grep in claude-api skill | All four current models: Jun 2026 (reliable and training-data) |
| agentfactory visibility | `gh repo view stempeck/agentfactory --json visibility,isPrivate,createdAt,licenseInfo,primaryLanguage` | PUBLIC, AGPL-3.0, 2026-05-01, Go: G's privacy premise FAILS for this repository |
| Public agentfactory PRs and issues | `gh pr list -R stempeck/agentfactory --state all --limit 200 --json …`; `gh issue list …`; `gh pr view N --json files,closingIssuesReferences` | 65 PRs (60 merged), 75 issues; about 5–9 small source+test fixes, all May–June 2026; 2 config-type after the cutoff |
| SWE-bench-Live dates | `curl datasets-server.huggingface.co/statistics?dataset=SWE-bench-Live/...` | Python max 2025-09-02; Windows max 2026-07-14 |
| MultiLang post-cutoff count | `curl datasets-server…/rows?dataset=SWE-bench-Live/MultiLang&split=<lang>` (all 8 splits), Python `-I` summary | 231 PRs after the cutoff; 0 Go and 0 TS; F2P and image present in all |
| Issue and merge dates | `gh api repos/<repo>/issues/<n>` and `/pulls/<n>` for 231 instances | 210 have issue and merge both ≥ 2026-07-01, across 50 repos |
| Licences and sizes | `gh api repos/<repo>` for 50 repos | 32 copyleft items (30 GPL-3.0); sizes 1.7 MB–2 GB |
| SWE-rebench recency | `curl datasets-server…/size` and `/rows` for `nebius/SWE-rebench-leaderboard` | latest instance 2026-05-12: FAILS the date rule |
| Other sets | `curl datasets-server…/statistics` for Verified, Multilingual, Pro, Gym, PolyBench, Rebench-V2 | all newest instances before the cutoff; Pro has no date field |
| Published per-instance results on post-cutoff items | `gh api repos/swe-bench-live/submission/contents/...` and id match | 0 of 231: E2's selection method is unavailable for post-cutoff items |
| B figures | local read of `pro-data/` (nothing copied) | reproduced |
| Build or tests | none | repository has no code (`origin/main`); no item was executed, and fail-to-pass of the public agentfactory candidates was not verified |

## Conclusion

**VALIDATED.**

**Sub-claims that hold:**
- A public, post-cutoff, mechanically graded pool exists today: SWE-bench-Live MultiLang, 210
  instances with both issue and fix after June 2026, 50 repositories, 6 languages, sizes from 1.7 MB
  to 2 GB, varied test tooling, Docker images, F2P/P2P, MIT dataset licence.
- It is enough in raw count for 20 items, two or more repositories and a sealed-only repository.
- The Verified fix-time field and per-instance result files exist, so E2's recall is correct for
  Verified.
- Sonnet 5.5's cutoff is known: June 2026, the same as Opus 5.5 and Fable 5.2.
- B consequence 2 and the 20-PR figure are reproduced.
- The private items in B are post-cutoff by date.

**Sub-claims that fail:**
1. E2's Verified items cannot serve the Sonnet row or D's planted regression. Combined with 4.3,
   that contradicts the Intended-outcome table.
2. The public sets described as continuously updated are not current. There are no post-cutoff
   Python, Go or TypeScript items, and MultiLang stops at July 2026.
3. No published per-instance results exist for post-cutoff items. Band selection must be piloted,
   and E2's two-run confirmation keeps at most half of true band items. Piloting costs roughly
   160–550 trials for the screen, versus E's 40 runs, and none of it is budgeted.
4. 3.4 (pilot every candidate) conflicts with G (never run the sealed set during selection).
5. G's "private, so uncontaminated" is false for the open-source agentfactory, which is public under
   AGPL-3.0, and fragile for the private one. The public repository gives only a handful of
   pre-cutoff Go items, which cannot be committed in content (1.1), and cannot be the held-out
   repository (8.1).
6. "Other repositories where agentfactory has run" are unnamed and unverifiable.
7. 32 post-cutoff items come from copyleft repositories, so G's "Items from public repositories are
   committed" needs a licence rule.
8. 3.9 ("no target count") and E (20 items needed for power) need a rule for what happens when fewer
   discriminating items survive.

**What the design must do:**
1. **Use one date rule for every item, private ones included.** For each item, record
   `issue_created_at`, `fix_merged_at` and, for private items, `first_public_at`. Admit the item to a
   comparison only if all three are after the training cutoff of every model in it. Today that means
   after 2026-06-30. Tag pre-cutoff items `same-model-only` and keep them out of any cross-model row.
   Reword G's privacy sentence.
2. **Resolve E2, 4.3 and G together.** Either build the screen and sealed sets only from post-cutoff
   public items (MultiLang July 2026) plus private post-cutoff items, so every row, including Sonnet
   and the planted regression, uses the same items. Or split the table explicitly into same-model
   rows (Verified, Pro, open-source agentfactory items allowed) and cross-model rows (post-cutoff
   only), each with its own sizing. Drop "SWE-bench Verified" as the default quality source.
3. **Budget and specify a pilot stage.** Run at least 3–4 baseline runs per candidate, or a
   sequential stop rule, plus the cheapest profile. Pre-filter cheaply first, for example with a
   bare-model run at low effort, or by restricting to fixes of about 13–76 changed lines in
   repositories whose suites fit the time cap. Project the trial count before starting (10.2), and
   say whether pilot trials count toward a cycle (2.3).
4. **Decide how sealed items are admitted without running them.** For example: well-formedness
   (3.3) only, plus pool-level difficulty proxies. Or accept a weaker seal in which only the baseline
   pilots them. State the resulting loss of power.
5. **Pick an external held-out repository** with several post-cutoff items. 32 MultiLang
   repositories qualify, for example duckdb/duckdb (19) or langchain4j/langchain4j (17). Never hold
   out an agentfactory repository.
6. **Plan a refresh supply.** Build its own fresh-item miner, or watch SWE-bench-Live and SWE-rebench
   (both MIT-licensed tooling). This covers Python, Go and TypeScript, keeps 8.5 working, and
   replaces the July 2026 pool once a model with a later cutoff becomes the newest under test.
7. **Commit public items as references, not content.** Store dataset, revision and `instance_id`,
   or commit ids for the open-source agentfactory, and fetch patches and tests at trial time. That
   respects 1.1 (no agentfactory source, which is AGPL-3.0) and the copyleft upstream licences of 32
   post-cutoff items.
8. **Cross-references.** MultiLang images are `linux/amd64` per-instance images, and MultiLang
   builds "one commit per repo … and other commits are checked out from that image". That affects
   running each suite inside the factory container (concern 11), macOS hosts (concern 2) and
   hindsight leaks through later commits in the image (concern 9).
