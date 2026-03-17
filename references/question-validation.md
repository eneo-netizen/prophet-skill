# Prophet — Question Validation & Probability Generation Framework

This reference file is read during Capability 1, Steps 2 and 4. It contains the complete validation checklist, rephrasing archetypes, the superforecaster-grade probability generation framework, base rate tables, Fermi decomposition guides, confidence interval construction, and Brier scoring instructions.

---

## Part 1 — The Five Pillars of a Resolvable Market Question

Every question submitted to `/prophet` must pass all five pillars before odds can be generated. A question that fails any pillar must be rephrased before proceeding.

| Pillar | Criterion | Failure Example | Fixed Example |
|---|---|---|---|
| **Binary** | Resolves YES or NO (or a scalar with defined thresholds) | "What will Bitcoin do in 2025?" | "Will Bitcoin close above $100,000 on Dec 31 2025?" |
| **Bounded** | Has a clear, specific deadline or resolution date | "Will AI replace programmers?" | "Will AI replace >50% of entry-level programming jobs by Jan 1 2030?" |
| **Verifiable** | Outcome can be confirmed by a named, publicly accessible source | "Will the economy improve?" | "Will US GDP growth exceed 3% in 2026 per BEA official release?" |
| **Unambiguous** | No room for definitional dispute at resolution time | "Will Elon Musk leave Tesla?" | "Will Elon Musk resign or be removed as Tesla CEO before Jan 1 2027?" |
| **Independent** | Does not depend on a subjective judge or the question author | "Will this seem like a good deal?" | "Will Tesla's stock price exceed $400 on NYSE close Dec 31 2026?" |

---

## Part 2 — Rephrasing Archetypes

Use these templates to rephrase common question types that fail one or more pillars.

### Price / Financial Threshold
```
Will [ASSET] [close / trade / reach] [above / below / at] $[PRICE] on [EXCHANGE]
at any point [before / on] [DATE], as reported by [SOURCE]?
```
- **Raw input:** "What will the price of Bitcoin be in 2028?"
- **Rephrased:** "Will Bitcoin (BTC) trade above $[X] USD on Binance at market close on December 31, 2028?"
- **Resolution source:** CoinGecko, Binance official close price, or CoinMarketCap daily close.

### Election / Political Outcome
```
Will [ENTITY] officially [take action / announce / achieve] [SPECIFIC OUTCOME]
[before / by / on] [DATE], as confirmed by [OFFICIAL SOURCE]?
```
- **Raw input:** "Will [candidate] win the election?"
- **Rephrased:** "Will [Candidate Full Name] win the [Office] election held on [Date] in [Jurisdiction], as certified by [official body]?"
- **Resolution source:** Official government electoral commission announcement.

### Technology Milestone
```
Will [SYSTEM / PRODUCT] achieve [MEASURABLE BENCHMARK]
as independently verified by [BENCHMARK BODY / PUBLICATION] before [DATE]?
```
- **Raw input:** "Will AGI be achieved by 2030?"
- **Rephrased:** "Will any AI system pass a pre-specified AGI benchmark (e.g., ARC-AGI score ≥ 85%) before January 1, 2030, as reported by [source]?"
- **Resolution source:** Official benchmark leaderboard or peer-reviewed publication.

### Regulatory / Legal Event
```
Will [BODY] officially [pass / reject / announce] [SPECIFIC MEASURE]
[before / by] [DATE], as reported in [OFFICIAL REGISTER / SOURCE]?
```
- **Raw input:** "Will crypto be regulated?"
- **Rephrased:** "Will the US Congress pass a comprehensive federal cryptocurrency regulatory framework into law before January 1, 2027?"
- **Resolution source:** congress.gov official bill signing record.

### Geopolitical Event
```
Will [COUNTRY / ORGANISATION] [take specific action]
as confirmed by [UN / official government source / named wire service] before [DATE]?
```

### Sports / Competition
- **Raw input:** "Will [team] win the championship?"
- **Rephrased:** "Will [Team Name] win the [League Name] [Season Year] championship title?"
- **Resolution source:** Official league website final standings.

---

## Part 3 — Disqualifying Patterns (Auto-Reject)

Immediately flag and refuse to generate odds for questions that match any of the following patterns. Explain why and suggest a compliant rephrase.

| Pattern | Reason | Example |
|---|---|---|
| "Will X be good / bad / better?" | Subjective — no objective resolution | "Will the economy be better next year?" |
| "Will anyone ever…?" | No bounded time horizon | "Will anyone ever break the 2-hour marathon?" |
| "What will X be?" | Not binary | "What will the S&P 500 be in December?" |
| "Will X probably…?" | Probability embedded in question | "Will it probably rain tomorrow?" |
| "Will my [personal asset]…?" | Potential manipulation | "Will my NFT collection increase in value?" |
| No resolution source possible | Unverifiable | "Will aliens make contact with Earth?" |
| Already resolved | Event has already occurred | — |
| Tautological | >99.9% certainty, no market value | "Will the sun rise tomorrow?" |

---

## Part 4 — Probability Generation Framework (Superforecaster Protocol)

All sub-steps are mandatory. Execute in order.

### Step 4a — Reference Class Base Rates

Before reasoning about the specific question, identify the historical base rate for the class of event. Use the table below. If the question does not fit a listed class, state "Base rate: uncertain" and start at 50% with a wide interval.

| Event Class | Typical Base Rate | Notes |
|---|---|---|
| Major crypto asset 10x in 4 years | 30–45% | BTC has done this 3 of 4 cycles historically |
| Major crypto asset 5x in 2 years | 20–35% | Higher variance in bear market starts |
| US recession within 12 months (yield curve inverted) | 55–70% | Based on post-1970 inversions |
| US recession within 12 months (no inversion) | 10–20% | Base rate from NBER data |
| Incumbent party wins presidential election | 50–60% | Slight incumbency advantage |
| Central bank rate cut within 6 months (hiking cycle ends) | 60–75% | Historical Fed/ECB patterns |
| Tech IPO above listing price after 1 year | 45–55% | Roughly coin-flip historically |
| Country enters armed conflict within 12 months (active border dispute) | 15–30% | Varies significantly by region |
| Regulatory ban on crypto in G20 country within 2 years | 5–15% | Only China has done this |
| AI model achieves stated benchmark within 12 months | 40–60% | Rapid pace of progress |
| Sports team wins championship (top-4 seed) | 20–35% | Depends on format |

### Step 4b — Fermi Chain Decomposition

For any question that is not a simple near-term binary event, decompose into 3–5 prerequisite conditions. Each condition must be independently assessable.

**Template:**
```
P(outcome) = P(condition_1) × P(condition_2) × P(condition_3) × ...
```

**Example — "Will BTC reach $500k before 2030?"**
```
P(macro environment allows risk asset rally by 2030): 65%
P(BTC dominance holds above 35% through cycle): 70%
P(no catastrophic G20 regulatory ban): 82%
P(adoption curve continues at current pace): 55%
P(no catastrophic protocol failure): 95%

Fermi estimate: 0.65 × 0.70 × 0.82 × 0.55 × 0.95 ≈ 19%
```

**Rules:**
- Each condition must be independently estimable
- Do not use more than 6 conditions — compound error grows with each addition
- If the Fermi estimate diverges from the base rate by more than 20 points, revisit the conditions

### Step 4c — Evidence Adjustment Rules

| Evidence Type | Maximum Adjustment | Direction |
|---|---|---|
| Strong recent trend (last 30 days) | ±10 pts | Toward trend — flag recency bias |
| Expert consensus (3+ credible sources) | ±15 pts | Toward consensus |
| Contradictory expert consensus | 0 pts | Move toward 50%; flag uncertainty |
| Recent analogous event resolved | ±20 pts | Toward analogous outcome |
| Structural change (new law, new technology) | ±25 pts | Toward structural implication |
| Single news headline | ±5 pts max | Treat as weak signal only |

**Recency bias check:** If the primary evidence is from the last 30 days, flag: *"Note: estimate influenced by recent events — consider whether this is a structural shift or a temporary signal."*

### Step 4d — Confidence Interval Construction

Express every forecast as a range. Use the following rules to set the interval width:

| Situation | Interval Width |
|---|---|
| Well-evidenced, near-term (< 3 months), strong base rate | ±5 pts |
| Moderate evidence, medium-term (3–12 months) | ±10 pts |
| Limited evidence, long-term (1–3 years) | ±15 pts |
| Speculative, very long-term (> 3 years) | ±20 pts |
| No reliable base rate | ±25 pts |
| Single-model mode (no multi-model consensus) | Add ±5 pts to above |

The central estimate is the midpoint of the interval.

### Step 4e — Time-Decay Confidence Penalty

Apply the mandatory time-decay schedule to cap the maximum confidence level:

| Time Horizon | Maximum Confidence |
|---|---|
| < 1 month | High |
| 1–6 months | Medium–High |
| 6 months – 2 years | Medium |
| 2–5 years | Low–Medium |
| > 5 years | Low (directional only) |

For questions beyond 5 years, append: *"This estimate is speculative and should be treated as directional only."*

### Step 4f — Steel-Man Contradiction Check

Produce the single strongest argument against the current estimate. If the counter-argument would shift the estimate by more than 10 points, revise before outputting.

**Prompts to generate a strong counter-argument:**
- "What would have to be true for the opposite outcome to occur?"
- "What is the most common way forecasters have been wrong about this class of event?"
- "What tail event could make this forecast completely wrong?"

### Step 4g — Black Swan Detection

A black swan is an event that: (1) has low probability (< 10%), (2) would have large impact on the outcome, and (3) is outside the base case narrative.

**Common black swans by question type:**

| Question Type | Typical Black Swan |
|---|---|
| Crypto price | Exchange hack / protocol exploit / government seizure |
| Political outcome | Assassination / health event / scandal |
| Economic forecast | Pandemic / natural disaster / war |
| Technology milestone | Regulatory ban / safety incident / key researcher departure |
| Geopolitical event | Third-party intervention / surprise ceasefire / coup |

Always name one specific black swan for the question at hand.

### Step 4h — Pre-Publication Sanity Check

Run all three checks before outputting. If any check fails, revise the estimate.

1. **Sum check**: YES% + NO% = exactly 100?
2. **Anchoring check**: Is the estimate within 20 points of the historical base rate? If not, is the deviation explicitly justified?
3. **Recency bias check**: Is the estimate driven primarily by events from the last 30 days? If so, flag this and ask whether the long-run base rate has genuinely changed.

---

## Part 5 — Multi-Model Consensus Protocol

### When Multiple Models Are Available

Generate independent probability estimates from at least 3 models. Each model should be prompted with the same validated question independently — do not share outputs between models before aggregating.

**Aggregation:**
- Compute the arithmetic mean of all model estimates
- Compute the standard deviation (σ)
- If σ > 10 pts: set Confidence to Low; widen interval by ±5 pts; flag for deeper analysis
- If σ ≤ 10 pts: use the mean as the central estimate

**Output format:**
```
Model estimates: [Model A: X%] [Model B: X%] [Model C: X%]
Consensus mean: [X%]
Standard deviation: σ = [X pts]
Confidence adjustment: [none / widened by ±5 pts due to high variance]
```

### Single-Model Mode

When only one model is available:
1. Widen the confidence interval by ±5 pts beyond the standard width
2. Cap maximum confidence at Medium–High regardless of time horizon
3. Run the steel-man check twice (once forward, once in reverse) to partially compensate for single-model confirmation bias
4. State in output: *"Single-model estimate — interval widened by ±5 pts. For higher accuracy, use multi-model consensus."*

---

## Part 6 — Brier Score Calibration Tracking

The Brier score measures forecast accuracy over time. A perfect forecaster scores 0. A random forecaster (always 50%) scores 0.25. Minimise the score over time.

**Formula:**
```
Brier contribution = (forecast_probability_as_decimal - outcome)²
where outcome = 1 if YES, 0 if NO
```

**Examples:**
- Forecast 70% YES, outcome YES: (0.70 − 1)² = **0.09** (good)
- Forecast 70% YES, outcome NO: (0.70 − 0)² = **0.49** (poor)
- Forecast 50% YES, outcome YES: (0.50 − 1)² = **0.25** (random baseline)

**Calibration log entry format** (append to `calibration-log.md` after every forecast):
```
---
Date: [ISO date]
Question: [validated question]
YES%: [central estimate as integer]
Range: [LOW%]–[HIGH%]
Confidence: [Low / Medium / High]
Resolves: [resolution date]
Resolution source: [named source]
Outcome: pending
Brier contribution: pending
---
```

On resolution: update `Outcome` to YES or NO and compute the Brier contribution. Periodically compute the running mean Brier score across all resolved forecasts.

**Calibration benchmarks:**

| Mean Brier Score | Calibration Level |
|---|---|
| < 0.10 | Superforecaster grade |
| 0.10 – 0.15 | Expert grade |
| 0.15 – 0.20 | Good |
| 0.20 – 0.25 | Average |
| > 0.25 | Below random — review methodology |

---

## Part 7 — Advanced Accuracy Frameworks (Suggestions 11–20)

### 7a — Longshot Bias Correction Table

Prediction markets consistently overprice low-probability outcomes and underprice high-probability ones. Research across Polymarket, Kalshi, and PredictIt confirms this pattern holds across political, sports, and financial markets. Apply the following correction whenever the estimate falls in the longshot range:

| Estimate Range | Typical Market Overpricing | Correction Direction | Suggested Adjustment |
|---|---|---|---|
| < 5% | +4–8 pts | Downward (market overprices) | −4 to −8 pts |
| 5%–15% | +2–5 pts | Downward | −2 to −5 pts |
| 85%–95% | −2–5 pts | Upward (market underprices) | +2 to +5 pts |
| > 95% | −4–8 pts | Upward | +4 to +8 pts |

Apply the correction after Step 4k and before the final output. Document the adjustment explicitly.

### 7b — Inter-Market Arbitrage Signal Guide

When the same question is priced differently across platforms, the gap is either an arbitrage opportunity or an information signal. Use this guide to interpret spreads:

| Spread Size | Interpretation | Action |
|---|---|---|
| < 3 pts | Normal noise — within transaction cost range | No action |
| 3–5 pts | Marginal signal — monitor | Note in output |
| 5–10 pts | Meaningful signal — one platform likely has better information | Anchor to higher-liquidity platform |
| > 10 pts | Strong signal — potential arbitrage or major information gap | Flag prominently; investigate before finalising |

Polymarket generally leads Kalshi in price discovery for political and macro markets due to higher liquidity. For US regulatory markets, Kalshi may lead.

### 7c — Epistemic Humility Evidence Checklist

Use this checklist to verify whether the evidence meets the required level for estimates far from 50%:

**Strong evidence (required for 65%–80% or 20%–35%):**
- At least 2 independent credible sources agree
- At least one Tier 1–3 source (see Source Quality Weighting below)
- Base rate supports the direction of the estimate

**Very strong evidence (required for 80%–90% or 10%–20%):**
- Multiple Tier 1–3 sources
- Structural or institutional factor (law, regulation, physical constraint)
- Fermi decomposition confirms the estimate

**Exceptional evidence (required for > 90% or < 10%):**
- Near-certain structural evidence (e.g. physical impossibility, legal certainty)
- Multiple Tier 1–2 sources in agreement
- No credible counter-argument exists

### 7d — Source Quality Weighting System

Assign every piece of evidence a tier before applying adjustments in Step 4d. The total adjustment from all evidence combined must not exceed ±30 pts from the base rate anchor.

| Tier | Source Type | Maximum Single Adjustment |
|---|---|---|
| Tier 1 | Official government / regulatory announcement | ±25 pts |
| Tier 2 | Peer-reviewed academic study or official statistics | ±20 pts |
| Tier 3 | Major wire service (Reuters, AP, Bloomberg) | ±15 pts |
| Tier 4 | Established financial/specialist publication | ±10 pts |
| Tier 5 | Expert opinion or analyst note | ±8 pts |
| Tier 6 | Social media, forums, unverified reports | ±3 pts max |

### 7e — Narrative Trap Categories

Flag and correct for the following narrative traps. Each has a documented tendency to inflate LLM probability estimates beyond what base rates support:

| Narrative Trap | Typical Inflation | Correction |
|---|---|---|
| Underdog wins | +5–15 pts toward YES | −5 to −15 pts |
| Incumbent falls / disruption | +5–10 pts toward YES | −5 to −10 pts |
| Technology disrupts legacy | +5–10 pts toward YES | −5 to −10 pts |
| Crisis escalates | +5–10 pts toward YES | −5 to −10 pts |
| Consensus breaks down | +5–10 pts toward YES | −5 to −10 pts |
| Hero / visionary succeeds | +5–15 pts toward YES | −5 to −15 pts |

### 7f — Scope Sensitivity Reference Medians

Use these historical medians to calibrate threshold questions:

| Asset / Event Class | Historical Median Outcome | Notes |
|---|---|---|
| BTC cycle peak (from cycle low) | ~10–15× | Diminishing returns each cycle |
| ETH cycle peak (from cycle low) | ~15–20× | Higher beta than BTC |
| US equity bull market gain | ~150% over 5 years | S&P 500 historical average |
| Startup series A to unicorn | ~5% of series A companies | Very low base rate |
| Country GDP growth (developed) | 2–3% annually | OECD average |
| Country GDP growth (emerging) | 4–6% annually | World Bank average |

### 7g — Reversibility Classification Guide

| Event Type | Classification | Confidence Multiplier |
|---|---|---|
| Price crosses threshold | Reversible | Standard |
| Poll leads before election | Reversible | Standard |
| Country exits treaty | Irreversible | +1 level if momentum strong |
| Company files bankruptcy | Irreversible | +1 level if momentum strong |
| Record broken (sports/science) | Irreversible | +1 level if momentum strong |
| Law passed | Irreversible | +1 level if momentum strong |
| Technology achieves benchmark | Irreversible | +1 level if momentum strong |
| Ceasefire declared | Reversible | Standard (ceasefires break) |

### 7h — Post-Resolution Learning Loop

When updating a resolved forecast in `calibration-log.md`, always complete the retrospective block. Over time, the distribution of error sources reveals which parts of the protocol need the most attention.

**Error source frequency tracking** — after 20+ resolved forecasts, tally the error sources and identify the top 2. Focus improvement efforts on those specific sub-steps.

**Calibration drift detection** — if the running mean Brier score increases over 10 consecutive forecasts, the protocol is degrading. Review the most recent retrospectives to identify the cause.

**Class-specific calibration** — maintain separate Brier score averages for different question classes (crypto price, political, regulatory, sports, technology). If one class consistently underperforms, apply a class-specific confidence downgrade of one level until calibration improves.
