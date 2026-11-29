# Concern #14 Investigation: The sizing arithmetic in the requirements is correct and the 10-item screen can detect what it claims

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

Every multiplication in IMPLREADME.md section E is right. 2.485² × 0.2 ÷ 0.35² = 10.08, 8 × √10 ÷ 2.485 = 10.18, 2 × (2.485 × 10 ÷ 8)² = 19.3, the two-proportion count for 45% to 80% is 22.6, which rounds up to 23, 40 × 31 min = 20.7 h, and 8 ÷ 31 = 25.8%. Most of the statistics behind those numbers do not hold, though.

1. **The quality premise is impossible.** In a paired binary design the pass-rate difference δ = p₁₀ − p₀₁ cannot be larger than the discordant proportion ψ = p₁₀ + p₀₁. "Disagreeing on 1 trial in 5" (ψ = 0.2) therefore caps the detectable drop at 0.20, so δ = 0.35 cannot happen. Any feasible model of a 0.35 drop needs ψ ≥ 0.35, and then the Connor (1987) count is 16 to 26 items. The exact McNemar test needs 18 to 27. At n = 10 the exact one-sided McNemar test has about 25% power, not 80%, against a 0.35 drop. The smallest drop it sees with 80% power is about 0.585.
2. **The speed count uses z where t applies.** With t (df = 9), 10 pairs give 75% power, and 12 pairs are needed. At n = 10 the paired-difference SD must be at most 9.4 minutes, not 10. The 10-minute SD that E uses is a between-item SD of different tasks. Section B's figures (median 31, SD 10) reproduce from `runs.csv` only when the SD is computed by dividing by n. The paired-difference SD itself is unmeasured: one identical pair cannot bound it below about 24 minutes at 95%.
3. **The decision rule in F.2 does not have the error rates E assumed.** In simulation, its quality half rejects an equally good candidate 21–25% of the time on C1 alone, and 38–44% with C1 and C2, against the assumed 5%. Its speed half accepts a candidate that is truly 25% faster at most about half the time, because it compares a point estimate against the bar itself. A genuinely good, 25%-faster candidate passes the whole screen only about 18–32% of the time.
4. **H's limits describe neither test.** "Invisible below about 35 points" fits neither the exact test (about 58 points at n = 10) nor the F.2 rule, which already rejects a 20-point loss 63–73% of the time.
5. **The live count is right but rests on loose inputs.** 23 = max(19→20, 23) is correct for the uncorrected pooled formula. With continuity correction the count is 29. The 45% baseline is itself uncertain: 9 of 20 has a Wilson 95% interval of 25.8%–65.8%. F.4's rule that "both predictions held" has no tolerance, so no error rate can be attached to it.
6. **The other counts are floors.** The 40-run, 21-hour and 20-item figures follow from the 10-item count, which is too small. They also leave out the bare-model profile, 4.4's repeats and the sealed-set runs.

The arithmetic holds. The statistical validity does not.

### Sub-claim scorecard

| # | Sub-claim (IMPLREADME line) | Arithmetic | Statistically valid as used? |
|---|---|---|---|
| a | (1.645+0.84)² × 0.2 ÷ δ² = 10 at δ = 0.35 (336–338) | holds (10.08; a sample size is rounded *up*, so 11) | **No.** δ = 0.35 > ψ = 0.2 is infeasible. The simplified formula is only the large-n, δ² ≪ ψ limit of Connor. Exact power at n = 10 is about 0.25. |
| b | 10 pairs detect 25% (8 min) gain if SD of paired diff ≤ 8√10/2.485 = 10 (338–341) | holds (10.18) | **No.** With t (df = 9) the power is 0.754 and 12 pairs are needed. The SD used is between-item, not paired-difference, and the paired-difference SD is unmeasured. The rule tests a median, not a mean. |
| c | live speed 2(2.485×10/8)² = 19; live quality 45%→80% needs 23; "23 per profile" (351–355) | holds (19.3, which is 20 rounded up; 22.6, which is 23) | **Partly.** 23 = max(20, 23) holds for the uncorrected pooled formula. With continuity correction it is 29. The 45% baseline is n = 20 (CI 26–66%). F.4's decision is not the test that was sized. |
| d | 40 runs × 31 min ≈ 21 agent-hours (347–348) | holds (20.7 h) | **Floor only.** Uses busy minutes of small items. Omits the bare-model row, 4.4 repeats and the sealed-set runs. At the 62-min median it is 41.3 h. E2 (373–375) already says it is a floor. |
| e | "8 of 31 minutes" is a 25% gain (338) | holds (25.8% ≥ 25%; 25% of 31 = 7.75) | Yes, negligible. Sizing at 8 min is about 3% optimistic. |
| f | F.2 rule carries E's 5% / 80% error rates (385–387) | n/a | **No.** Simulated false rejection is 21–44%. Speed acceptance at a true 25% gain is ≤ 0.53. |
| g | Sealed set 10 more, 20 distinct (349–350) | holds (10 + 10) | **Inherits (a)–(b).** It must be resized with the screen. F.3 "run once" leaves "the lower of the two baseline runs" undefined. |
| h | H: loss < ~35 pts invisible offline; < 45%→80% invisible live (417–418) | n/a | **Offline: no** (≈ 58 pts at 80% exact power, n = 10). **Live: consistent with the 23-per-profile calculation.** |
| i | B: eight ≤60-line runs, median 31, SD 10 (293–294) | **reproduced** from `runs.csv` (count of eight, median 31, SD 10 computed by dividing by n). **Not reproduced** as the n−1 sample SD. | The n−1 SD equivalent of a divide-by-n SD of 10 over 8 runs is 10 × √(8/7) = 10.69 (algebra on the stated figure, not data). |

## 5-Whys Analysis

### Why #1: Why can the 10-item screen not detect "a drop of δ = 0.35 in pass rate" with 80% power, as E claims?

The premise is internally inconsistent. E (IMPLREADME.md:336–338) sets "two profiles disagreeing on 1 trial in 5" (ψ = 0.2) and a drop δ = 0.35. In a paired binary design:

- p₁₀ = P(baseline passes, candidate fails)
- p₀₁ = P(candidate passes, baseline fails)
- ψ = p₁₀ + p₀₁
- δ = p₁₀ − p₀₁

Both p's are ≥ 0, so |δ| ≤ ψ. With ψ = 0.2 the largest possible drop is 0.20. The SAS PROC POWER documentation gives the exact-conditional alternative as p₁ = (1 − δ/ψ)/2, which must lie in [0, 1]. That is the same constraint.

The formula still returns a number (10.08) because (z_α+z_β)²·ψ/δ² has no feasibility check. Connor's form keeps a √(ψ − δ²) term, which is real here (0.2 − 0.1225 = 0.0775), so it also does not flag the problem. It returns 7.68 for a scenario that cannot occur.

Evidence (Test T1):
```
psi=0.2 delta=0.35 -> 10.082  (ceil 11)
feasibility: |delta|<=psi ? False  (delta=p10-p01, psi=p10+p01 -> max |delta| = psi = 0.2)
```

### Why #2: If the premise is repaired, does 10 items suffice?

No. Every feasible model of a 0.35 drop needs ψ ≥ 0.35, and the count rises well above 10 (Test T1, T3):

| Model | ψ | E's simplified | Connor 1987 | Miettinen | Exact McNemar, ≥80% |
|---|---|---|---|---|---|
| all disagreement one way (p₀₁ = 0, p₁₀ = 0.35) | 0.35 | 17.6 → 18 | 15.4 → 16 | 11.3 → 12 | 18 |
| p₀₁ = 0.05, p₁₀ = 0.40 | 0.45 | 22.7 → 23 | 20.5 → 21 | | |
| E2 band: baseline passes w.p. 0.5, candidate 0.15, independent runs | 0.50 | 25.2 → 26 | 23.1 → 24 | 21.2 → 22 | 27 |
| p₀₁ = 0.10, p₁₀ = 0.45 | 0.55 | 27.7 → 28 | 25.6 → 26 | | |

The normal approximation badly overstates power at n = 10. The exact one-sided conditional test cannot reject at α = 0.05 with fewer than 5 discordant pairs (0.5⁴ = 0.0625 > 0.05). Exact power at n = 10 against a 0.35 drop is 0.249–0.262 in every feasible scenario (Test T3). The smallest drop with ≥ 80% exact power at n = 10 is 0.585 when p₀₁ = 0, and 0.685 when p₀₁ = 0.05.

The simplified formula is the large-sample limit of Connor's when δ² ≪ ψ. Here δ² = 0.1225 is not small relative to any feasible ψ, so it is not a valid approximation for this design.

### Why #3: Why is the 1-in-5 disagreement rate the wrong anchor even before the feasibility problem?

E2 (IMPLREADME.md:362–366) fills the screen with quality items "from the band the baseline passes some but not all of the time". It also replaces "an item the baseline passes twice or fails twice in that run", meaning the noise-floor run. Two independent runs of one profile on an item with pass probability p disagree with probability 2p(1−p). That is 0.42–0.50 for p in 0.3–0.7. 1-in-5 needs p ≈ 0.887 or 0.113, which is outside the band E2 asks for (Test T1).

The noise-floor run is also used both to *select* items (E2:365–366) and to *measure* ψ for the recalculation that E:342–343 promises. After replacement, every retained item disagreed in that run, so the measured ψ is biased upward by construction. The disagreement rate has to come from a run that did not choose the items.

E (336–341) also sizes one 10-item screen with both the quality formula, which needs band items, and the 31-minute / SD-10 speed figures. Section B (290–294) takes those speed figures from runs of ≤ 60 lines, and E2:359–360 says of such small changes that "every profile is likely to pass". E2:373–375 gives hard items 89–126 minutes at `xhigh`. One set of 10 items cannot satisfy both premises:

- hard items invalidate the speed inputs;
- small items invalidate the quality inputs;
- a split leaves each half at about 5.

### Why #4: Why does the speed calculation not support "10 pairs detect a 25% gain"?

Three separate gaps:

1. **z instead of t.** With n = 10 the paired test uses t with df = 9 (t₀.₉₅ = 1.833, t₀.₈₀ = 0.883, not 1.645 and 0.84).
   - Noncentral-t power at n = 10, Δ = 8, σ_d = 10 is **0.754**. The z-approximation gives 0.812.
   - n = 11 gives 0.795 and **n = 12 gives 0.829**.
   - At n = 10, 80% power needs σ_d ≤ **9.38**, not 10.18 (Test T2).
2. **Wrong SD.** E:340 justifies "at most 10" with "across different small tasks it is 10". That is the between-item SD of busy time (B:293–294), not the SD of a paired difference. The paired-difference SD is driven by within-item run-to-run noise plus item × profile interaction, and neither has been measured:
   - The single identical pair (difference 1.5 min, E:341) gives a point estimate σ_d ≈ 1.9 min. With one degree of freedom its 95% upper bound is **23.9 min** (Test T5).
   - agentfactory's own band tolerates ±50% on duration because it "is dominated by backend latency, which is a property of the host on the day" (`internal/tokenomics/band.go:28–36`, `USING_TELEMETRY.md:253–256`; cited by IMPLREADME threat 7, lines 514–515). That is a chosen tolerance, not a measured SD. Read as ±2σ at 31 min, it implies a per-run SD of 7.75 and σ_d ≈ 11.0 > 10. This is an inference, flagged as such.
   - Section B's SD of 10 reproduces only when computed by dividing by n. The n−1 equivalent (×√(8/7)) is 10.69, which on its own would need 11.0 pairs (z) or 22.1 per profile live (Test T7).
3. **Mean vs median.** E sizes a test on the *mean* difference. F.2 judges the *median* paired saving. For normal data a median (sign) test has asymptotic relative efficiency 2/π ≈ 0.637, so it needs about 15.2 → 16 pairs (z). The exact sign test on N(8, 10) differences has power 0.341 at n = 10 and reaches 0.836 only at n = 18 (Test T7).

### Why #5: Why does the decision rule in F.2 not inherit E's 5% / 80% error rates?

F.2 (IMPLREADME.md:385–387) is not the test E sized. It is a heuristic comparison of point estimates. A Monte Carlo with 20,000 replicates per cell, 10 items, the baseline run twice and the candidate once (Test T4), gives:

- **Quality half: "candidate's pass count … not below the lower of the two baseline runs".**
  - With no true quality difference the rule rejects the candidate **21–25%** of the time on C1 alone, and **38–44%** when C1 and C2 must both hold (C2 modelled as an independent replicate). E assumed 5%.
  - It rejects a 0.35 drop 89–94% (C1 alone) and a 0.20 drop 63–73%.
  - So the rule is more sensitive than H says ("a loss smaller than about 35 points … is invisible offline", line 417), but at 4–9× the stated false-rejection rate.
  - By symmetry this is close to P(a run is strictly the lowest of three exchangeable runs) < 1/3.
- **Speed half: "median paired saving … at least 25% and larger than the largest baseline-against-baseline difference".**
  - When the true gain equals the bar, the point estimate clears it about half the time: P(median ≥ 25% | true gain 25%) = 0.52–0.55. E's "80% power to detect a 25% gain" cannot hold for a rule whose threshold is the effect size itself.
  - Adding "larger than the largest baseline-against-baseline difference" makes it worse when that difference is read per item:

    | True gain | Acceptance at within-run CV 0.044 / 0.10 / 0.20 |
    |---|---|
    | 25% | 0.51 / 0.32 / 0.03 |
    | 35% | 1.00 / 0.87 / 0.12 |

  - Read as the difference of the two runs' medians, acceptance at a true 25% gain is about 0.51–0.53.
  - F.2 states neither the unit (minutes or percent) nor which baseline run the candidate is paired with. It also says "pass count on C2", but C2 is a share of hunks pinned (C.2, lines 309–312), not a pass/fail.
- **Combined.** A candidate with no quality loss and a true 25% gain passes the whole screen about **0.18–0.32** of the time. A true 35% gain passes about 0.49–0.54 (Test T7). Verdict 1 ("a cheaper profile holds quality", lines 32–33) is therefore usually missed even when it is true.
- **Corollary for F.1 / D.** "Planted regression is caught" with the same comparison (C1 or C2 below the lower baseline run) also passes by chance 38–44% of the time when the planted profile is no worse. The instrument check is weak evidence that the set can see quality.

**Root cause.** E carries the textbook z-approximation sample-size formulas across without checking three things:

- that its inputs are feasible (δ ≤ ψ);
- that the small-n conditions hold (t and exact binomial, not z);
- that F's decision rule is the test the formulas size.

The inputs are also taken from the wrong population: between-item SD of small changes, and a disagreement rate inconsistent with E2's item band. So every downstream count (10 screen items, 10 sealed, 20 distinct, 40 runs, 21 hours) and H's offline limit rest on a sizing that does not describe the experiment as specified.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Screen sizing formula and δ = 0.35, ψ = 0.2 | IMPLREADME.md:336–338 | "two profiles disagreeing on 1 trial in 5 … (1.645 + 0.84)² × 0.2 ÷ δ². For δ = 0.35 that is 10." |
| Speed sizing and SD justification | IMPLREADME.md:338–341 | "8 × √10 ÷ 2.485 = 10 minutes; across different small tasks it is 10, and on the one identical task the difference was 1.5." |
| Disagreement rate assumed, to be recalculated | IMPLREADME.md:342–343 | "The 1-in-5 disagreement rate is assumed. The noise-floor check measures it, and the item count is recalculated" |
| Run count and hours | IMPLREADME.md:347–348 | "Runs in the first experiment: 40. Baseline twice (20), planted regression (10), candidate (10) … about 21 agent-hours." |
| Sealed set size | IMPLREADME.md:349–350 | "10 more items … so 20 distinct real items are needed in all." |
| Live sizing | IMPLREADME.md:351–355 | "2 × (2.485 × 10 ÷ 8)² = 19 per profile … 9 of 20 (45%): detecting a rise to 80% needs 23 per profile." |
| Source of 31 / SD 10 is ≤60-line runs | IMPLREADME.md:290–294 | "Eight runs of 60 lines or fewer: median 31 minutes, standard deviation 10." |
| Quality items are a different (hard, band) population | IMPLREADME.md:359–366, 373–375 | "A screen made only of those would show speed and hide quality"; "an item the baseline passes twice or fails twice in that run is a candidate for replacement"; "Large changes took 89 to 126 minutes … 21 agent-hours in E is a floor" |
| Bare-model profile always in the table | IMPLREADME.md:39–41, 370–372 | "The bare-model row is always included."; "The model alone is a profile." (not in E's 40 runs) |
| Default 3 repeats | IMPLREADME.md:166 | "Each trial is repeated (default 3) and the spread is reported." (E runs each non-baseline profile once) |
| Decision rule (screen) | IMPLREADME.md:385–388 | "pass count on C1 and on C2 is not below the lower of the two baseline runs, and its median paired saving … at least 25% and larger than the largest baseline-against-baseline difference"; "Sealed set, run once: the same two conditions." |
| Decision rule (live) | IMPLREADME.md:389–392 | "write down the predicted busy time and the predicted share … only if both predictions held." (no tolerance) |
| C2 is a share, not a pass count | IMPLREADME.md:309–312 | "The measure is the share of hunks pinned." |
| Claimed limits | IMPLREADME.md:417–418 | "A loss smaller than about 35 points of pass rate is invisible offline, and one smaller than 45% to 80% in first-review findings is invisible live." |
| Median run wall-clock | IMPLREADME.md:54 | "`fable-implement` 62 min" |
| Duration noise acknowledged | IMPLREADME.md:514–515 | "agentfactory's own guide allows ±50% on duration" |
| agentfactory duration tolerance | agentfactory-oss@54e6f11 `internal/tokenomics/band.go:31–36` | "Duration is the loosest by a wide margin — it is dominated by backend latency … `BandDurationTolerancePct = 50`" |
| Same, documented | agentfactory-oss@54e6f11 `USING_TELEMETRY.md:248, 253–256` | "duration_ms … median 600000 ±50% ⇒ 300000..900000"; "duration the loosest at ±50% because it is dominated by backend latency on the day" |
| McNemar sample-size forms | SAS/STAT PROC POWER, McNemar details: https://support.sas.com/documentation/cdl/en/statug/68162/HTML/default/statug_power_details57.htm | Connor: N = [z₁₋α√p_D + z_power√(p_D − δ²)]² / δ²; exact conditional alternative p₁ = (1 − δ/p_D)/2, so δ ≤ p_D; Connor "slightly conservative", Miettinen "slightly anticonservative" (checked via fetch) |
| Original reference | Connor R.J. (1987), Biometrics 43(1):207–211 (via https://nivedi.res.in/Nadres_v2/sample_size_calculator/mcnemar.php) | normal approximation conditional on discordant pairs; exact conditional binomial preferred when the expected discordant count is small |
| Two-proportion formula, continuity correction, sign-test ARE 2/π | recalled (Fleiss, *Statistical Methods for Rates and Proportions*; standard nonparametrics texts), not fetched | used in T6, T7 |
| B's median/SD reproduce from private data | `pro-data/derived/runs.csv` joined to `fable-implement-pull-requests.json` (values withheld) | count of eight: reproduced; median 31: reproduced; SD 10: reproduced as a divide-by-n SD, **not reproduced** as the n−1 sample SD (operator may recheck locally) |

## Tests Performed

All scripts live under `<scratchpad>/c14/`. Each ran with `python3` (standard library only: `statistics.NormalDist`, `math`, `random`).

| Test | Command | Result |
|---|---|---|
| T1 Recompute every E number; feasibility of δ vs ψ; alternative feasible models | `python3 c14/arith.py` | Arithmetic **PASS** (10.08, 10.18, 19.30, 22.59, 20.67 h, 25.8%). Feasibility **FAIL**: δ = 0.35 > ψ = 0.2 |
| T2 Noncentral-t power, paired (df = n−1) and unpaired (df = 2n−2) | `python3 c14/tpower.py` | **FAIL** for "10 pairs": power 0.754; 12 pairs needed; σ_d ≤ 9.38 at n = 10. Live speed: n = 20 gives 0.799, n = 21 gives 0.817 |
| T3 Exact one-sided McNemar power by enumeration | `python3 c14/mcnemar_exact.py` | **FAIL**: power 0.249–0.262 at n = 10 for δ = 0.35; 18 (ψ = 0.35) to 27 (ψ = 0.5) needed |
| T4 Monte Carlo of F.2 rule (quality and speed halves) | `python3 c14/rule_sim.py` (seed 14, 20,000 reps) | **FAIL**: false rejection 0.21–0.25 (C1), 0.38–0.44 (C1&C2) vs 0.05; speed acceptance at a true 25% gain ≤ 0.53 |
| T5 Upper bound on σ_d from one identical pair | inline `python3 -c` | 95% upper bound 23.9 min; point estimate 1.9 min (per-run CV ≈ 0.044) |
| T6 Two-proportion live count, four methods | `python3 c14/arith.py` | 23 holds (pooled-H0 22.59, arcsine 22.36); unpooled 20.57 → 21; Fleiss continuity-corrected 28.01 → 29 |
| T7 Corrected counts: Miettinen, detectable δ at n = 10, sign test, n−1 SD, overall acceptance | `python3 c14/corrected.py` | δ₈₀ at n = 10 = 0.585; sign test needs 18; overall screen acceptance of a good candidate 0.18–0.32 at a 25% gain |
| T8 Reproduce B's "eight runs ≤ 60 lines: median 31, SD 10" | `python3 -I c14/repro.py` (prints booleans only) | additions-based line count: count == 8 True; median → 31 True; divide-by-n SD → 10 True; n−1 SD → 10 False. Values withheld (private) |

### T1 code and output (`c14/arith.py`, abridged to the computing lines)

```python
from statistics import NormalDist; import math
N=NormalDist(); za=N.inv_cdf(0.95); zb=N.inv_cdf(0.80); s=1.645+0.84
psi=0.2; d=0.35; n_simple=s**2*psi/d**2
def connor(psi,d): return (za*math.sqrt(psi)+zb*math.sqrt(psi-d*d))**2/d**2
sig=8*math.sqrt(10)/s                      # max paired SD for 10 pairs
n_live_speed=2*(s*10/8)**2
p1,p2=0.45,0.80; pbar=(p1+p2)/2
n_pooled=(za*math.sqrt(2*pbar*(1-pbar))+zb*math.sqrt(p1*(1-p1)+p2*(1-p2)))**2/(p2-p1)**2
n_cc=n_pooled/4*(1+math.sqrt(1+4/(n_pooled*abs(p2-p1))))**2
```
```
z_0.95=1.6449  z_0.80=0.8416  sum=2.4865  E uses 1.645+0.84=2.485
  psi=0.2 delta=0.35 -> 10.082  (ceil 11)
  feasibility: |delta|<=psi ? False  (delta=p10-p01, psi=p10+p01 -> max |delta| = psi = 0.2)
  Connor 1987 with psi=0.2, delta=0.35 (formally computable but infeasible): 7.679
  largest delta detectable at psi=0.2 is 0.2; n(simple) at delta=0.2: 30.88; Connor: 28.74
    p01=0.00 p10=0.35 psi=0.35: simple= 17.64 (ceil 18), Connor= 15.42 (ceil 16)
    p01=0.05 p10=0.40 psi=0.45: simple= 22.68 (ceil 23), Connor= 20.51 (ceil 21)
    p01=0.10 p10=0.45 psi=0.55: simple= 27.73 (ceil 28), Connor= 25.58 (ceil 26)
  E2 band model: p10=0.425 p01=0.075 psi=0.500 delta=0.350 simple=25.21 Connor=23.05
  disagreement 2p(1-p): p=0.5: 0.500  p=0.7: 0.420  p=0.8: 0.320  p=0.887: 0.200
(b) sigma_d max = 10.180 ; z-based n for delta=8, sd=10: 9.649 (ceil 10)
(c) live speed unpaired: 19.2976 ceil 20
    45%->80%: pooled-H0 22.59 (ceil 23); unpooled 20.57 (ceil 21); Fleiss CC 28.01 (ceil 29); arcsine 22.36 (ceil 23)
    23 per profile = max(19,23)? True; with ceilings max(20,23)=23
    months for 46 issues at 20/month: 2.30 ; at 29/month: 1.59
    9/20=45%: Wilson 95% CI 0.258-0.658
(d) 40 runs x 31 min = 1240 min = 20.67 h
    40 x 62 min = 41.33 h; at 89-126 min: 59.33 - 84.0 h
(e) 8/31 = 0.2581 ; 0.25*31 = 7.75
```

### T2 code and output (`c14/tpower.py`)

```python
def nct_sf(c,df,lam):   # P(T'>c), T'=(Z+lam)/sqrt(V/df); Simpson's rule over V~chi2(df)
    ... s+=w*(1-N.cdf(c*math.sqrt(v/df)-lam))*chi2_pdf(v,df) ...
def t_ppf(p,df): bisection on 1-nct_sf(x,df,0)
power(n) = nct_sf(t_ppf(0.95,n-1), n-1, 8/(10/sqrt(n)))
```
```
t_0.95,9=1.8331  t_0.80,9=0.8834
  n=10: power=0.754  (z-approx power=0.812)
  n=11: power=0.795  (z-approx power=0.843)
  n=12: power=0.829  (z-approx power=0.870)
Max sd_d for 80% power at n=10 with t(df=9):  sd_d <= 9.380
Unpaired two-sample t: n=19: power=0.781  n=20: power=0.799  n=21: power=0.817
```

### T3 code and output (`c14/mcnemar_exact.py`)

```python
def crit(d): smallest k with P(Bin(d,.5)>=k) <= 0.05
def power(n,p10,p01): sum_d Bin(n,psi)(d) * P(Bin(d, p10/psi) >= crit(d))
```
```
min discordant pairs needed to reject at all: 5
  psi=0.2 all one way (max feasible delta=0.2)  power=0.033
  psi=0.35 delta=0.35                           power=0.249
  psi=0.45 delta=0.35                           power=0.262
  E2 band p_b=0.5 p_c=0.15                      power=0.259
Smallest n for 80% exact power, E2 band: n= 27 ; p01=0: n= 18
```

### T4 code and output (`c14/rule_sim.py`, seed 14)

```python
# quality: 10 items, per-item baseline pass prob p_i; B1,B2 ~ baseline, C ~ max(0,p_i-drop)
reject if C < min(B1,B2)      # [C1&C2: either of two independent replicates rejects]
# speed: item time lognormal(median 31, sd 10); runs x exp(N(0,cv)); candidate x (1-g)
saving_i=(mean(B1_i,B2_i)-C_i)/mean(B1_i,B2_i); accept if median(saving)>=0.25 and > bb
bb = max_i |B1_i-B2_i|/mean   (or |median(B1)-median(B2)|/mean)
```
```
- E: all p=0.887 (1-in-5 disagree)
    drop 0.00: P(reject)=0.220 [C1&C2: 0.392]   drop 0.20: 0.708 [0.913]   drop 0.35: 0.910 [0.993]
- mix: 6 items p=1, 4 items p=0.5 (1-in-5 disagree)
    drop 0.00: P(reject)=0.213 [C1&C2: 0.384]   drop 0.20: 0.725 [0.924]   drop 0.35: 0.940 [0.996]
- E2 band: p=0.5 all (disagree 0.500)
    drop 0.00: P(reject)=0.254 [C1&C2: 0.444]   drop 0.20: 0.631 [0.864]   drop 0.35: 0.889 [0.987]
- E2 band: p=0.3..0.8 spread (disagree 0.444)
    drop 0.00: P(reject)=0.243 [C1&C2: 0.427]   drop 0.20: 0.642 [0.873]   drop 0.35: 0.892 [0.989]
SPEED, per-item max:
    CV 0.044: g=0.20:0.00  g=0.25:0.51  g=0.30:1.00
    CV 0.100: g=0.20:0.05  g=0.25:0.32  g=0.30:0.67  g=0.35:0.87  g=0.45:0.98
    CV 0.200: g=0.25:0.03  g=0.35:0.12  g=0.45:0.34
SPEED, difference of run medians:
    CV 0.100: g=0.20:0.08  g=0.25:0.52  g=0.30:0.94
    CV 0.250: g=0.15:0.17  g=0.20:0.31  g=0.25:0.53  g=0.30:0.73
P(median >= 25% | true gain 25%) = 0.521 (CV 0.044) ... 0.553 (CV 0.25)
```

### T5, T7 output (inline and `c14/corrected.py`)

```
chi2_1 0.05 quantile 0.003932   upper 95% bound sd_d = 23.92 min
point estimate sd_d: 1.88 -> per-run sd 1.329, CV at 30.5 min 0.0436
+-50% as +-2sd: per-run sd 7.75, paired-diff sd 10.96
Miettinen n, delta=0.35: psi=0.35 -> 11.25  psi=0.5 -> 21.24
Smallest delta with >=80% exact McNemar power at n=10: p01=0.00: 0.585 ; p01=0.05: 0.685
Sign test, diffs ~ N(8,10): n=10: power 0.341 ; n=16: 0.761 ; n=18: 0.836 ; ARE-adjusted z n = 15.16
n-1 SD equivalent of a divide-by-n SD of 10 over 8 runs = 10.690 -> paired z n 11.04; unpaired 22.08
Live quality, 60% -> 80%: 63.86 per profile (if the true baseline sits at the upper part of its CI)
Overall acceptance of a no-loss candidate: gain 25%: 0.18-0.32 ; gain 30%: 0.38-0.42 ; gain 35%: 0.49-0.54
```

### T8 (`c14/repro.py`): booleans only, nothing from pro-data printed

```
lines=additions            effort=high: count==8 True; median->31 True; sample SD->10 False; population SD->10 True
lines=additions            effort=any : count==8 True; median->31 True; sample SD->10 False; population SD->10 True
lines=additions+deletions  effort=high: count==8 False; ...
```
Status: **reproduced** (eight runs, median 31, SD 10 when divided by n). **Not reproduced** as an n−1 sample SD. The operator should recheck locally which definition E intends.

## Conclusion

**VALIDATED.** The arithmetic in E is correct, but the claim that "the 10-item screen can detect what it claims" is false.

- The quality premise is infeasible (δ = 0.35 > ψ = 0.2; T1, SAS reference).
- At n = 10 the correct small-sample tests give about 25% (exact McNemar, T3) and 75% (paired t, T2) power, not 80%.
- The speed SD input is a between-item SD standing in for an unmeasured paired-difference SD (T5).
- The decision rule actually written in F.2 has 21–44% false rejection and ≤ 53% speed acceptance at the 25% bar (T4), not the 5% / 80% E assumed.
- H's offline limit ("about 35 points") describes neither the exact test (≈ 58 points) nor the F.2 rule.

What holds:

- every product and quotient in E;
- 8/31 ≥ 25%;
- 40 × 31 min ≈ 21 h, as a floor;
- "23 per profile" as max(19 → 20, 23) under the uncorrected pooled two-proportion formula;
- "about two months" (46 issues at 20–29 a month = 1.6–2.3 months);
- B's median and SD, which reproduce from `runs.csv` when the SD is divided by n.

**What the design must do:**

1. **Restate the quality sizing with feasible inputs.** Specify p₁₀ and p₀₁ (or ψ ≥ δ), and size with an exact conditional McNemar (or Connor as a check), rounding up. For a 0.35 drop that is **16–18 items** at minimal discordance (ψ = 0.35) and **22–27 items** in E2's band (ψ ≈ 0.5: Miettinen 22, Connor 24, exact 27). If the count stays at 10, H must say that the offline screen sees only drops of about **0.58 or more** (exact, 80% power).
2. **Use t (and exact binomial) for small n.** Speed: **12 pairs** for Δ = 8, σ_d = 10, or state the requirement σ_d ≤ 9.4 at n = 10. If the rule keeps the *median*, size for a sign or Wilcoxon test (about 16–18 pairs).
3. **Measure σ_d and ψ on runs that did not choose the items.** E2's replacement rule and E's recalculation must not use the same noise-floor run. Until then, label the counts provisional; E:342–346 already promises replacement.
4. **Rewrite F.2 as a test with stated α and power, or publish its simulated error rates.** Concretely:
   - for quality, a one-sided exact McNemar (or a non-inferiority margin) against the pooled baseline instead of "not below the lower of two runs";
   - for speed, either a lower confidence bound on the saving, or a point threshold sized so that a true gain at the bar is accepted with ≥ 80% probability (which requires the true gain to exceed 25% by about 0.84 SE);
   - define the unit and pairing of "largest baseline-against-baseline difference", and define what a "pass count on C2" is.

   Otherwise verdict 1 is missed about 70–80% of the time even when it is true.
5. **Size the quality items and the speed items separately** (E2:359–367), or show that one set serves both. The 31-minute and SD-10 inputs do not apply to hard items (89–126 min).
6. **Recompute the dependent counts:**
   - sealed set equal to the corrected screen size, giving **32–54 distinct items** in place of 20;
   - first-experiment runs including the bare-model row: 50 at 10 items, more at corrected sizes and under 4.4's three repeats (120 runs, 62 h at 10 items);
   - hours at the wall-clock median (62 min, line 54), not the small-item busy median.
7. **Live.** Round up (speed 20; with t, 21). State whether 23 or the continuity-corrected **29** is intended, and carry the uncertainty of the 45% baseline (Wilson 26–66%). Give F.4 a numeric tolerance for "the prediction held" so it has an error rate.
8. **Say which SD B reports.** The divide-by-n SD reproduces; the n−1 equivalent is ≈ 10.7.
