# PhonePe-Style Payment Success Rate (SR) Analysis | MySQL

**Important:** All data in this project is **simulated** for learning and portfolio purposes. It is **not** real PhonePe data. Merchants, banks and customers are fictional, and customers have only an ID code, city, age group and signup date (no personal details). The findings below describe this simulated dataset only. This is a personal project and is not affiliated with PhonePe.

## Problem Statement -

A payment can fail because of a slow bank, a weak checkout channel, a merchant integration issue or a customer mistake such as a wrong UPI PIN. Without measuring the success rate by merchant, platform, bank and customer, a payments team cannot tell where to act first.

**Goal:** Build a SQL analysis that finds where the success rate is low, explains the likely cause and recommends what to fix.

**Success Rate (SR) % = successful transactions / total transactions x 100**

## Objectives -

- Find which merchants and categories fall below the overall SR
- Find which platforms and banks have the lowest SR
- Identify what causes most failures and when incidents happened
- Check whether new customers fail more and whether retries recover payments

## Dataset (Simulated) -

- 6,492 transactions from 1 Oct 2026 to 29 Nov 2026 (60 days), including customer retries after failures
- 900 customers (876 of them transacted)
- 21 merchants in 6 categories
- 6 banks, 4 platforms (Android, iOS, Web, Third-Party App) and 3 payment methods (UPI, Card, Wallet)
- 6 failure reasons, each tagged as user-side, system-side or limit-related

## Database Design -

A star schema with 9 tables and 1 view:

- Fact table: `fact_transactions` (one row per payment attempt)
- Dimension tables: `dim_customer`, `dim_merchant`, `dim_category`, `dim_bank`, `dim_platform`, `dim_payment_method`, `dim_failure_reason`, `dim_date`
- View: `v_txn_enriched` joins all tables into one wide table for analysis

## Files -

- `01_schema_and_data.sql` creates the database, tables, simulated data and the view
- `02_analysis_queries.sql` contains the 12 analysis queries

## How to Run (MySQL 8.0 or newer) -

1. Open `01_schema_and_data.sql` in MySQL Workbench and run it.
2. Open `02_analysis_queries.sql` and run the queries one at a time (Q1 to Q12).

## The 12 Queries -

1. **Overall KPIs:** total payments, successes, failures, SR and failed value (conditional aggregation)
2. **Weekly SR trend:** week-over-week change (CTE, LAG)
3. **Merchant SR vs benchmark:** flags merchants well below the overall SR (CTE, CROSS JOIN, RANK)
4. **Category-wise SR:** SR and failed value by business type (GROUP BY, view)
5. **Platform-wise SR:** Android, iOS, Web and Third-Party App (GROUP BY)
6. **Bank-wise SR:** which banks have lower success rates (GROUP BY, joins)
7. **Failure reason Pareto:** share and cumulative percentage of each failure reason (window SUM)
8. **Root cause analysis of bank-day SR drops:** finds incidents and the top failure reason (ROW_NUMBER, joins)
9. **Merchant root cause analysis:** failure reason mix for flagged merchants (CTE, PARTITION BY)
10. **New vs established customers:** SR by customer segment (GROUP BY, COUNT DISTINCT)
11. **Retry recovery:** share of failed payments followed by a success from the same customer at the same merchant that day (CTE, correlated EXISTS)
12. **Impact sizing:** extra successful payments if weak platforms matched the overall SR (CTE, CROSS JOIN)

## Key Findings (from the simulated data) -

- Overall SR is **90.94%** (5,904 of 6,492 payments). Failed payments carried about Rs 23.8 lakh in value.
- SR dipped to **87.89% in week 7**, down from 90.34% the week before, then recovered to 92.71%.
- **Web (85.40%)** and **Third-Party App (88.59%)** trail Android (91.53%) and iOS (92.83%). Bringing them up to the overall SR would recover about 54 more successful payments.
- **Bank Gamma had an incident on 10 and 11 Nov.** Its SR fell to 50.00% and 54.84%, mainly from "Bank Server Down" errors. Bank Delta has the lowest overall bank SR (87.97%).
- Flagged merchants: **LearnLoop** (82.20% SR, with Technical Error the top reason at about 41% of its failures), **SkyWays Travel** (82.80%) and **TastyDash** (85.57%).
- Travel has a lower-than-average category SR (88.23%) and about 56% of all failed value, because its payments are larger. Subscriptions & OTT has the lowest category SR (88.06%).
- Failures are split almost evenly between user-side causes (about 47%: low balance, wrong UPI PIN) and system-side causes (about 46%: timeout, bank server down, technical error).
- New customers have a lower SR (86.25%) than established customers (91.23%).
- Between about 41% and 50% of failed payments were followed by a success from the same customer at the same merchant on the same day. Timeouts recover least.

## Recommendations -

1. Prioritise Web and Third-Party App checkout reliability, starting with timeout handling.
2. Set up alerts when a bank's daily SR falls sharply below its own average, so incidents are caught within hours.
3. Add clearer PIN and balance guidance during onboarding for new customers.
4. Review the technical integration of flagged merchants such as LearnLoop.
5. Make retry easy after a failure, since many customers recover on their own.

## Limitations -

- The data is simulated, so patterns reflect how the data was built, not real customer behaviour.
- Small merchants and small bank-days have few transactions, so their SR figures are noisy.
- A "recovered" payment means a later success by the same customer at the same merchant that day. It does not prove it was a retry of the same order.
- The data covers 60 days only, with no real network, device or app-version data.

## Skills Demonstrated -

SQL (MySQL), star-schema design, CTEs, window functions (LAG, RANK, ROW_NUMBER), correlated subqueries, conditional aggregation, customer segmentation, root cause analysis, KPI benchmarking and business recommendations.

## Project Created by -

Payal Rajput
GitHub: https://github.com/payalr2606-cyber
LinkedIn: https://www.linkedin.com/in/payalrajput02
