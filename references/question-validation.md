# Prophet Question Validation Criteria

## The Five Pillars of a Resolvable Prediction Market Question

A question is considered market-ready when it satisfies all five pillars. Evaluate every submitted question against this checklist before generating odds.

| Pillar | Criterion | Failure Example | Fixed Example |
|---|---|---|---|
| **Binary** | Resolves YES or NO (or a scalar with defined thresholds) | "What will Bitcoin do in 2025?" | "Will Bitcoin close above $100,000 on Dec 31 2025?" |
| **Bounded** | Has a clear, specific deadline or resolution date | "Will AI replace programmers?" | "Will AI replace >50% of entry-level programming jobs by Jan 1 2030?" |
| **Verifiable** | Outcome can be confirmed by a named, publicly accessible source | "Will the economy improve?" | "Will US GDP growth exceed 3% in 2026 per BEA official release?" |
| **Unambiguous** | No room for definitional dispute at resolution time | "Will Elon Musk leave Tesla?" | "Will Elon Musk resign or be removed as Tesla CEO before Jan 1 2027?" |
| **Independent** | Does not depend on a subjective judge or the question author | "Will this seem like a good deal?" | "Will Tesla's stock price exceed $400 on NYSE close Dec 31 2026?" |

---

## Common Question Archetypes and Rephrasing Patterns

### Price / Financial Threshold
- **Raw input:** "What will the price of Bitcoin be in 2028?"
- **Rephrased:** "Will Bitcoin (BTC) trade above $[X] USD on [exchange] at market close on December 31, 2028?"
- **Resolution source:** CoinGecko, Binance official close price, or CoinMarketCap daily close.

### Election / Political Outcome
- **Raw input:** "Will [candidate] win the election?"
- **Rephrased:** "Will [Candidate Full Name] win the [Office] election held on [Date] in [Jurisdiction], as certified by [official body]?"
- **Resolution source:** Official government electoral commission announcement.

### Technology Milestone
- **Raw input:** "Will AGI be achieved by 2030?"
- **Rephrased:** "Will any AI system pass a pre-specified AGI benchmark (e.g., ARC-AGI score ≥ 85%) before January 1, 2030, as reported by [source]?"
- **Resolution source:** Official benchmark leaderboard or peer-reviewed publication.

### Regulatory / Legal Event
- **Raw input:** "Will crypto be regulated?"
- **Rephrased:** "Will the US Congress pass a comprehensive federal cryptocurrency regulatory framework into law before January 1, 2027?"
- **Resolution source:** congress.gov official bill signing record.

### Sports / Competition
- **Raw input:** "Will [team] win the championship?"
- **Rephrased:** "Will [Team Name] win the [League Name] [Season Year] championship title?"
- **Resolution source:** Official league website final standings.

---

## Probability Generation Framework

When generating odds, apply the following layered reasoning process:

### 1. Base Rate Anchoring
Start from historical frequency. Ask: "How often has this type of event occurred in the past N years?" This is the outside view.

### 2. Current Evidence Adjustment
Adjust the base rate up or down based on:
- Recent news and developments (bullish or bearish signals)
- Expert consensus or institutional forecasts
- Market sentiment and on-chain/financial data where relevant

### 3. Time Horizon Discount
Longer time horizons introduce more uncertainty. Apply a calibration discount:
- < 3 months: minimal discount
- 3–12 months: moderate discount (widen confidence interval)
- 1–5 years: significant discount
- 5+ years: high uncertainty, lean toward 50% unless strong structural evidence exists

### 4. Decomposition Check
Break the question into sub-components. Each sub-component has its own probability. The joint probability of all sub-components occurring is the product of their individual probabilities.

### 5. Final Output Format
```
YES probability: XX%
NO probability: XX%
Confidence: [Low / Medium / High]
Key drivers: [2-3 bullet points]
Resolution source: [named source]
```

---

## Disqualifying Patterns (Auto-Reject)

These question types cannot be turned into valid markets and should be rejected with an explanation:

- **Purely subjective:** "Will [X] be good for society?"
- **Unverifiable:** "Will aliens make contact privately?"
- **Already resolved:** Event has already occurred.
- **Tautological:** "Will the sun rise tomorrow?" (>99.9% certainty, no market value)
- **Circular:** Resolution depends on the question author's judgment.
