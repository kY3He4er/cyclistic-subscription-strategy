# Bike Subscription Strategy

**Cyclistic II — Customer Behaviour & Subscription Strategy.** Continuation of [Cyclistic Bike-Share Analysis](https://github.com/kY3He4er/cyclistic_bike_share_analysis).

> **Synthetic data.** All customers, trips and payments in Part II will be simulated. Label both dashboards and all findings “Synthetic data”.

**Status:** in progress, started December 2026. No results yet.

## Business question

Which active pay-per-ride customers should receive an annual subscription offer, and when will the campaign earn more than doing nothing? It can reach up to **10% of all active casual riders**.

The baseline offer is a **$150 annual subscription**. Both the price and the reach limit are assumptions. Stop adding offers when the next contact has no positive expected margin gain. Sending none is an option.

## Why a second part

Part I used real Divvy trip records. They carry no rider identifier, so one regular customer cannot be told apart from many one-off riders, and they carry no pricing. Questions about retention, spend and subscription value cannot be answered from that data.

Part II will simulate five years of customer history (2021–2025) to study the decision itself. The idea comes from hotels that give airline crews a fixed rate: the hotel may accept a lower price in exchange for predictable demand. The trade-off here is similar. A subscription secures a payment up front, but it also replaces whatever the customer would have spent on single rides.

## What this project can and cannot show

- **Can:** compare targeting strategies under stated assumptions, and show where the preferred strategy changes.
- **Cannot:** prove how real customers behave. A pattern built into the generator will show up in the analysis.

Targeting rules may use only the history available at the end of year T, never the generator's parameters.

## Hypotheses

| # | Hypothesis | Comparison |
|---|---|---|
| 1 | After a spike in spend, some customers sharply reduce activity | Compare growing and stable high spenders on next-year inactivity and median net spend. Keep observed zeros and report missing outcomes separately |
| 2 | Regular use helps predict renewal | Compare renewal rates by active months at similar spend, using only terms with a fully observed renewal window |
| 3 | A different offer may suit low spenders | Compare a ride pack or seasonal pass with the annual offer by usage pattern. Study new riders separately |
| 4 | A cheaper plan attracts existing subscribers | Margin gained from new buyers vs margin lost when current subscribers downgrade |

## Segmentation rules (working version 0.2)

Take a snapshot on 31 December of year T. An **active casual** has at least one completed trip in T and is on pay-per-ride at the cutoff. Count only customers with known status and verified coverage since the later of registration and 1 January T. This population sets the reach limit, including recent sign-ups.

Keep a customer-year row even when there are no events. With complete coverage, no trips means zero trips and no payments means zero spend. A refund or subscription payment can occur without a trip. Incomplete coverage means an unknown measure (`NULL`). Time before registration is outside observation. Track coverage independently of event counts.

The **3 × 3 matrix** uses a narrower group. Require two complete calendar years (T−1 and T) on pay-per-ride, activity in T, at least one trip in T−1 and positive net spend in T−1. Compute change as `(spend_T - spend_previous) / spend_previous` before rounding. Spend is the sum of signed payments in the year, with discounts already applied and refunds negative.

| Axis | Levels |
|---|---|
| Spend in year T | Low: under $75 · Medium: $75 to $150 inclusive · High: over $150 |
| Change vs year T−1 | Decline: more than 20% down · Stable: within ±20% · Growth: more than 20% up |
| Outside the matrix | New or short history, back after a year without trips, non-positive prior spend, inactive, subscription or plan change, incomplete data |

Test ±10% and ±30% as alternatives. Track transitions from each segment into the next year, including inactivity and subscription uptake. Report absolute changes alongside percentages. A rise from $2 to $4 is 100% growth on a $2 increase. For fixed-price subscribers, track trips and active months. Reasons for inactivity require follow-up research.

## First prototype

Use eight illustrative pay-per-ride customers to test the rules before generating the full history. Hide the last column until the end-of-2024 classification is fixed.

| Customer | 2023 (USD) | 2024 (USD) | 2025 (USD) |
|---|---:|---:|---:|
| A | 300 | 650 | 15 |
| B | 620 | 650 | 680 |
| C | 90 | 130 | 170 |
| D | 140 | 135 | 0 |
| E | 220 | 110 | 90 |
| F | 20 | 40 | 0 |
| G | — | 130 | 140 |
| H | 160 | 0 | 95 |

In this exercise only, positive spend indicates rides and zero means a fully observed year without rides or payments. G registered during 2024. The dash is time before registration. Expected checks for 2024 are seven active customers and six in the matrix. H returns in 2025. A and B tie on 2024 spend but have different trajectories. This small set tests classification only.

## Data model

| Table | One row per | Main fields |
|---|---|---|
| `users` | customer | `user_id`, `registered_at` |
| `trips` | trip | `trip_id`, `user_id`, `started_at`, `ended_at`, `bike_type`, `station_id`, `variable_cost` |
| `subscriptions` | subscription term | `subscription_id`, `user_id`, `plan`, `starts_at`, `expires_at` |
| `payments` | payment or refund | `payment_id`, `user_id`, `paid_at`, `amount`, `payment_type` |
| `user_year` | customer per year | `year`, `user_id`, `trips`, `active_months`, `spend`, `plan_at_year_end`, `coverage_complete`, `segment` |

## Method

1. Generate customer history in Python with a fixed random seed. Record parameters for both persistent demand and temporary spikes.
2. Load events into PostgreSQL. Build `user_year` from the customer calendar, joining trips and payments only after aggregating each to one row per customer and year. Check key uniqueness, reject trips before registration and reconcile payment totals with the source.
3. Choose rules on earlier years. Freeze them at the end of 2024 and evaluate behaviour in 2025. Outcomes for the end-of-2025 segments are unobserved.
4. Rank the same eligible pool by random selection, past spend and expected incremental margin. Compare each at the same number of contacts up to `floor(0.10 × active casuals)`. Use only the matrix population for the first comparison and cap reach at its size. Report the preferred reach separately.
5. For each eligible customer, simulate the next 12 months with and without the offer. Allow for refusal and purchases that would happen anyway. Reserve simulated outcomes for evaluation. Vary price, acceptance, trip costs and contact costs to locate break-even.

**Incremental margin** = (net payments − variable trip costs) with the offer − the same quantity without it − campaign cost. Count the campaign cost once, including contacts who decline. For a cheaper plan, also include the margin change among existing subscribers who switch. Keep those subscribers outside the casual campaign pool.

## Planned dashboards

- **Customer Behaviour** — the nine segments, cohort retention, transitions, inactivity and renewal. Show the denominator and missing outcomes for each rate.
- **Subscription Strategy** — compare the three targeting rules at equal reach. Vary the price and downgrade rate to show how revenue, incremental margin and break-even change.

## Validation on real customers

Randomly assign customers within each segment to the offer or usual conditions. Predefine the smallest useful effect and sample size. Compare 12-month mean margin across all assigned customers, including those who ignore the offer. Test downgrades separately if current subscribers can access a cheaper plan. Explore three-year renewals only after validating the first year.

## Roadmap

- [x] Draft the active customer and zero vs missing rules
- [ ] Check the segmentation by hand on 8 test customers, then reproduce it in SQL
- [ ] Data generator and quality checks
- [ ] Dashboard 1 — who changes behaviour?
- [ ] Dashboard 2 — when does the offer pay off?
- [ ] Cheaper plan and downgrade scenario
- [ ] Recommendation, and the conditions that would change it
- [ ] Appendix: design of a randomised test on real customers

## Tools

PostgreSQL and DBeaver for SQL, Python (pandas) for simulation, Jupyter and Plotly for prototypes. Choose the BI platform after the first screen.
