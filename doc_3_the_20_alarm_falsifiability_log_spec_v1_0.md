
Š¸
†¸2doc_3_the_20_alarm_falsifiability_log_spec_v1_0.md¸>\# Document 3: The 20-Alarm Falsifiability Log Spec (v1.0)  
  
\*\*Project:\*\* Event & Catalyst Intelligence (Part 2 Storm Radar)   
\*\*Parent Documents:\*\* Document 1 (Final Master Charter v1.0) & Document 2 (Catalyst Taxonomy & Verification Rulebook v1.0)   
\*\*Purpose:\*\* Deterministic logging schema, counterfactual benchmark, and hard pass/fail math to prove whether the Event Radar beats doing nothing   
\*\*Date Frozen:\*\* December 7, 2026   
  
\---  
  
\#\# 1. Logging Rules (Anti-Cherry-Picking Protocol)  
  
To prevent hindsight bias, every qualifying alarm must obey three non-negotiable logging rules:  
  
1\. \*\*What Counts Toward the 20 Alarms:\*\* Every event that reaches \*\*Level 2 (Verify)\*\* or \*\*Level 3 (Act)\*\* counts as 1 logged alarmâ€”including \*\*cancelled false positives\*\* and \*\*verified events where low fragility resulted in \`NO\_TRADE\`\*\*. \*(Level 1 \`SOFT\_CHATTER\` and \`ENS \< 50\` echoes are suppressed and do not count.)\*  
2\. \*\*Pre-Outcome Lock:\*\* Columns 1â€“16 (everything through \`action\_taken\` and \`btc\_price\_at\_alert\`) must be written \*\*at the time of the decision\*\*, before the 24h/72h/7d outcome is known.  
3\. \*\*Zero Retroactive Editing:\*\* Once logged, an entry's timestamps, scores, and action cannot be altered. Only outcome columns (17â€“22) are filled in later.  
  
\---  
  
\#\# 2. Exact Log Schema (22 Columns)  
  
Store this log in a single flat table (Google Sheets, CSV, or SQLite).  
  
\#\#\# A. Identification & Latency Hygiene  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 1 | \`alarm\_id\` | \`A01\` through \`A20\` | Sequential trial identifier. |  
| 2 | \`publish\_time\_utc\` | \`YYYY-MM-DD HH:MM\` | Exact timestamp the primary source went live. |  
| 3 | \`collection\_time\_utc\` | \`YYYY-MM-DD HH:MM\` | Exact timestamp the Scout/Verifier caught it. |  
| 4 | \`collection\_time\_myt\` | \`YYYY-MM-DD HH:MM\` | Local MYT (UTC+8) timestamp for execution review. |  
| 5 | \`latency\_mins\` | Integer (\`collection - publish\`) | Measures detection lag. |  
| 6 | \`late\_alarm\_flag\` | \`TRUE\` / \`FALSE\` | \`TRUE\` if \`latency\_mins \> 45\` OR BTC already fell \`\> 5%\` since \`publish\_time\_utc\`. |  
  
\#\#\# B. Classification & Verification (Doc 2)  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 7 | \`category\` | \`CAT-1\` to \`CAT-6\` | Assigned taxonomy branch. |  
| 8 | \`news\_type\` | \`HARD\_ACT\` / \`HARD\_THREAT\` | Distinguishes executed acts from warnings. |  
| 9 | \`ens\_score\` | Integer (\`50\` â€“ \`100\`) | Novelty score (\`100\` = new; \`50â€“99\` = material escalation). |  
| 10 | \`primary\_source\_url\` | Exact URL or \`txid\` | Auditable proof; never a secondary X repost. |  
| 11 | \`verifier\_verdict\` | \`PASS\` / \`FAIL\` / \`UNAVAILABLE\` | Output of the isolated Skeptical Verifier. |  
  
\#\#\# C. Market Context & Execution (Part 1 + BlackRock Meter)  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 12 | \`priced\_in\_score\` | \`-1\` / \`0\` / \`+1\` | \`-1\` Complacent, \`0\` Neutral, \`+1\` Priced In. |  
| 13 | \`part1\_fragility\` | \`HIGH\` / \`MODERATE\` / \`LOW\` | Snapshot of funding, OI, ETF flows, and trend extension. |  
| 14 | \`btc\_price\_at\_alert\` | USD (spot) | Spot BTC/USDT price at \`collection\_time\_utc\`. |  
| 15 | \`action\_taken\` | \`ROTATE\_USDT\` / \`NO\_TRADE\` / \`CANCELLED\` | Actual decision executed. |  
| 16 | \`spot\_pct\_rotated\` | \`0.00\` to \`1.00\` | Fraction ($w$) of spot BTC stack rotated into USDT. |  
  
\#\#\# D. Outcome & Counterfactual Audit  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 17 | \`reentry\_price\` | USD (spot) or \`N/A\` | Actual spot BTC/USDT repurchase price (after Re-Entry Gate). |  
| 18 | \`btc\_price\_24h\` | USD (spot) | Spot price 24 hours after \`collection\_time\_utc\`. |  
| 19 | \`btc\_price\_72h\` | USD (spot) | Spot price 72 hours after \`collection\_time\_utc\`. |  
| 20 | \`btc\_price\_7d\` | USD (spot) | Spot price 7 days after \`collection\_time\_utc\`. |  
| 21 | \`net\_btc\_delta\_pct\` | Percentage (e.g., \`+4.20%\`, \`-1.15%\`) | Net BTC gained or lost vs. "Do Nothing" baseline. |  
| 22 | \`failure\_mode\_tag\` | \`NONE\` / \`FALSE\_ALARM\` / \`LATE\_ALARM\` / \`THIN\_LIQUIDITY\` / \`WHIPSAW\_REENTRY\` | Diagnoses \*why\* an alarm failed or underperformed. |  
  
\---  
  
\#\# 3. Counterfactual Baseline & Pass/Fail Math  
  
The benchmark is \*\*Do Nothing (Hold 100% Spot BTC)\*\*. Every executed rotation is scored in \*\*BTC-denominated terms\*\* (how much more or less BTC you own after the event than if you had simply held).  
  
\#\#\# Single-Alarm Net BTC Delta  
For any alarm where \`action\_taken = ROTATE\_USDT\`:  
  
$$\\text{Net BTC Delta (\\%)} = w \\times \\left( \\frac{P\_{\\text{exit}}(1 - c)}{P\_{\\text{reentry}}(1 + c)} - 1 \\right) \\times 100\\%$$  
  
Where:  
\* $w$ = \`spot\_pct\_rotated\` (e.g., \`0.50\` for 50% of spot stack).  
\* $P\_{\\text{exit}}$ = actual average fill price selling BTC to USDT.  
\* $P\_{\\text{reentry}}$ = actual average fill price buying BTC back with USDT.  
\* $c$ = one-way spot fee + slippage assumption (default \`0.0010\` = \`0.10%\` per side on Binance spot).  
  
\* \*\*Positive (\`+\`)\*\* = True Positive (you avoided drawdown and accumulated more BTC).  
\* \*\*Negative (\`-\`)\*\* = False Alarm or Whipsaw (you sold lower than you bought back).  
\* For \`NO\_TRADE\` or \`CANCELLED\` alarms, \`net\_btc\_delta\_pct = 0.00%\`.  
  
\#\#\# Cumulative Trial Metrics (At $N = 20$ Alarms)  
1\. \*\*Total Net BTC Edge:\*\*  
 $$\\text{Total Edge} = \\sum\_{i=1}^{20} \\text{Net BTC Delta}\_i$$  
2\. \*\*Profit Factor (True Positive Gains vs. False Alarm Costs):\*\*  
 $$\\text{Profit Factor} = \\frac{\\sum (\\text{Positive Deltas})}{\\left| \\sum (\\text{Negative Deltas}) \\right|}$$  
3\. \*\*Late-Alarm Disqualification Rate:\*\*  
 $$\\text{Late Rate} = \\frac{\\text{Count of genuine crashes (\>8\\% drop in 72h) with } \\texttt{late\\\_alarm\\\_flag = TRUE}}{\\text{Total count of genuine crashes (\>8\\% drop in 72h)}}$$  
  
\---  
  
\#\# 4. The 4 Hard Pass/Fail Gates (At $N = 20$)  
  
After 20 logged alarms, evaluate the system against four objective gates. \*\*All four must pass\*\* for the radar to remain an active exit-timing engine:  
  
| Gate | Pass Threshold | What Failure Means |  
| :--- | :--- | :--- |  
| \*\*1. Net Edge Gate\*\* | $\\text{Total Edge} \> +2.0\\%$ BTC | The radar does not meaningfully beat "do nothing" after fees and slippage. |  
| \*\*2. False-Positive Cost Gate\*\* | $\\text{Profit Factor} \> 2.0$ | False alarms and whipsaws eat too much of the capital saved on real crashes. |  
| \*\*3. Latency Viability Gate\*\* | $\\text{Late Rate} \< 50\\%$ | Most actionable moves finish before a primary source existsâ€”meaning the strategy cannot be traded without gambling on rumors. |  
| \*\*4. Discipline Gate\*\* | \`0\` unlogged trades & \`0\` \`SOFT\_CHATTER\` overrides | Execution was not faithful to the rules; results are invalid. |  
  
\* \*\*Verdict if ALL 4 PASS:\*\* Promote Event & Catalyst Intelligence to \*\*v2.0 Production Status\*\*.  
\* \*\*Verdict if ANY GATE FAILS:\*\* Formally demote the radar from an \*\*Exit-Timing Engine\*\* to a \*\*Context & Risk-Awareness Dashboard\*\* (per Document 1, Section 5).  
  
\---  
  
\#\# 5. Copy-Paste CSV Header (Ready for Sheets / SQLite)  
  
\`\`\`csv  
alarm\_id,publish\_time\_utc,collection\_time\_utc,collection\_time\_myt,latency\_mins,late\_alarm\_flag,category,news\_type,ens\_score,primary\_source\_url,verifier\_verdict,priced\_in\_score,part1\_fragility,btc\_price\_at\_alert,action\_taken,spot\_pct\_rotated,reentry\_price,btc\_price\_24h,btc\_price\_72h,btc\_price\_7d,net\_btc\_delta\_pct,failure\_mode\_tag  
\`\`\`"Bhttps://drive.google.com/open?id=17i2IKTBrdifY5ngJy1UsOOI6wZ7duwIj*#
!17i2IKTBrdifY5ngJy1UsOOI6wZ7duwIj2text/markdownr ‚ ²—w¸>\# Document 3: The 20-Alarm Falsifiability Log Spec (v1.0)  
  
\*\*Project:\*\* Event & Catalyst Intelligence (Part 2 Storm Radar)   
\*\*Parent Documents:\*\* Document 1 (Final Master Charter v1.0) & Document 2 (Catalyst Taxonomy & Verification Rulebook v1.0)   
\*\*Purpose:\*\* Deterministic logging schema, counterfactual benchmark, and hard pass/fail math to prove whether the Event Radar beats doing nothing   
\*\*Date Frozen:\*\* December 7, 2026   
  
\---  
  
\#\# 1. Logging Rules (Anti-Cherry-Picking Protocol)  
  
To prevent hindsight bias, every qualifying alarm must obey three non-negotiable logging rules:  
  
1\. \*\*What Counts Toward the 20 Alarms:\*\* Every event that reaches \*\*Level 2 (Verify)\*\* or \*\*Level 3 (Act)\*\* counts as 1 logged alarmâ€”including \*\*cancelled false positives\*\* and \*\*verified events where low fragility resulted in \`NO\_TRADE\`\*\*. \*(Level 1 \`SOFT\_CHATTER\` and \`ENS \< 50\` echoes are suppressed and do not count.)\*  
2\. \*\*Pre-Outcome Lock:\*\* Columns 1â€“16 (everything through \`action\_taken\` and \`btc\_price\_at\_alert\`) must be written \*\*at the time of the decision\*\*, before the 24h/72h/7d outcome is known.  
3\. \*\*Zero Retroactive Editing:\*\* Once logged, an entry's timestamps, scores, and action cannot be altered. Only outcome columns (17â€“22) are filled in later.  
  
\---  
  
\#\# 2. Exact Log Schema (22 Columns)  
  
Store this log in a single flat table (Google Sheets, CSV, or SQLite).  
  
\#\#\# A. Identification & Latency Hygiene  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 1 | \`alarm\_id\` | \`A01\` through \`A20\` | Sequential trial identifier. |  
| 2 | \`publish\_time\_utc\` | \`YYYY-MM-DD HH:MM\` | Exact timestamp the primary source went live. |  
| 3 | \`collection\_time\_utc\` | \`YYYY-MM-DD HH:MM\` | Exact timestamp the Scout/Verifier caught it. |  
| 4 | \`collection\_time\_myt\` | \`YYYY-MM-DD HH:MM\` | Local MYT (UTC+8) timestamp for execution review. |  
| 5 | \`latency\_mins\` | Integer (\`collection - publish\`) | Measures detection lag. |  
| 6 | \`late\_alarm\_flag\` | \`TRUE\` / \`FALSE\` | \`TRUE\` if \`latency\_mins \> 45\` OR BTC already fell \`\> 5%\` since \`publish\_time\_utc\`. |  
  
\#\#\# B. Classification & Verification (Doc 2)  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 7 | \`category\` | \`CAT-1\` to \`CAT-6\` | Assigned taxonomy branch. |  
| 8 | \`news\_type\` | \`HARD\_ACT\` / \`HARD\_THREAT\` | Distinguishes executed acts from warnings. |  
| 9 | \`ens\_score\` | Integer (\`50\` â€“ \`100\`) | Novelty score (\`100\` = new; \`50â€“99\` = material escalation). |  
| 10 | \`primary\_source\_url\` | Exact URL or \`txid\` | Auditable proof; never a secondary X repost. |  
| 11 | \`verifier\_verdict\` | \`PASS\` / \`FAIL\` / \`UNAVAILABLE\` | Output of the isolated Skeptical Verifier. |  
  
\#\#\# C. Market Context & Execution (Part 1 + BlackRock Meter)  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 12 | \`priced\_in\_score\` | \`-1\` / \`0\` / \`+1\` | \`-1\` Complacent, \`0\` Neutral, \`+1\` Priced In. |  
| 13 | \`part1\_fragility\` | \`HIGH\` / \`MODERATE\` / \`LOW\` | Snapshot of funding, OI, ETF flows, and trend extension. |  
| 14 | \`btc\_price\_at\_alert\` | USD (spot) | Spot BTC/USDT price at \`collection\_time\_utc\`. |  
| 15 | \`action\_taken\` | \`ROTATE\_USDT\` / \`NO\_TRADE\` / \`CANCELLED\` | Actual decision executed. |  
| 16 | \`spot\_pct\_rotated\` | \`0.00\` to \`1.00\` | Fraction ($w$) of spot BTC stack rotated into USDT. |  
  
\#\#\# D. Outcome & Counterfactual Audit  
| \# | Column Name | Format / Allowed Values | Purpose |  
| :--- | :--- | :--- | :--- |  
| 17 | \`reentry\_price\` | USD (spot) or \`N/A\` | Actual spot BTC/USDT repurchase price (after Re-Entry Gate). |  
| 18 | \`btc\_price\_24h\` | USD (spot) | Spot price 24 hours after \`collection\_time\_utc\`. |  
| 19 | \`btc\_price\_72h\` | USD (spot) | Spot price 72 hours after \`collection\_time\_utc\`. |  
| 20 | \`btc\_price\_7d\` | USD (spot) | Spot price 7 days after \`collection\_time\_utc\`. |  
| 21 | \`net\_btc\_delta\_pct\` | Percentage (e.g., \`+4.20%\`, \`-1.15%\`) | Net BTC gained or lost vs. "Do Nothing" baseline. |  
| 22 | \`failure\_mode\_tag\` | \`NONE\` / \`FALSE\_ALARM\` / \`LATE\_ALARM\` / \`THIN\_LIQUIDITY\` / \`WHIPSAW\_REENTRY\` | Diagnoses \*why\* an alarm failed or underperformed. |  
  
\---  
  
\#\# 3. Counterfactual Baseline & Pass/Fail Math  
  
The benchmark is \*\*Do Nothing (Hold 100% Spot BTC)\*\*. Every executed rotation is scored in \*\*BTC-denominated terms\*\* (how much more or less BTC you own after the event than if you had simply held).  
  
\#\#\# Single-Alarm Net BTC Delta  
For any alarm where \`action\_taken = ROTATE\_USDT\`:  
  
$$\\text{Net BTC Delta (\\%)} = w \\times \\left( \\frac{P\_{\\text{exit}}(1 - c)}{P\_{\\text{reentry}}(1 + c)} - 1 \\right) \\times 100\\%$$  
  
Where:  
\* $w$ = \`spot\_pct\_rotated\` (e.g., \`0.50\` for 50% of spot stack).  
\* $P\_{\\text{exit}}$ = actual average fill price selling BTC to USDT.  
\* $P\_{\\text{reentry}}$ = actual average fill price buying BTC back with USDT.  
\* $c$ = one-way spot fee + slippage assumption (default \`0.0010\` = \`0.10%\` per side on Binance spot).  
  
\* \*\*Positive (\`+\`)\*\* = True Positive (you avoided drawdown and accumulated more BTC).  
\* \*\*Negative (\`-\`)\*\* = False Alarm or Whipsaw (you sold lower than you bought back).  
\* For \`NO\_TRADE\` or \`CANCELLED\` alarms, \`net\_btc\_delta\_pct = 0.00%\`.  
  
\#\#\# Cumulative Trial Metrics (At $N = 20$ Alarms)  
1\. \*\*Total Net BTC Edge:\*\*  
 $$\\text{Total Edge} = \\sum\_{i=1}^{20} \\text{Net BTC Delta}\_i$$  
2\. \*\*Profit Factor (True Positive Gains vs. False Alarm Costs):\*\*  
 $$\\text{Profit Factor} = \\frac{\\sum (\\text{Positive Deltas})}{\\left| \\sum (\\text{Negative Deltas}) \\right|}$$  
3\. \*\*Late-Alarm Disqualification Rate:\*\*  
 $$\\text{Late Rate} = \\frac{\\text{Count of genuine crashes (\>8\\% drop in 72h) with } \\texttt{late\\\_alarm\\\_flag = TRUE}}{\\text{Total count of genuine crashes (\>8\\% drop in 72h)}}$$  
  
\---  
  
\#\# 4. The 4 Hard Pass/Fail Gates (At $N = 20$)  
  
After 20 logged alarms, evaluate the system against four objective gates. \*\*All four must pass\*\* for the radar to remain an active exit-timing engine:  
  
| Gate | Pass Threshold | What Failure Means |  
| :--- | :--- | :--- |  
| \*\*1. Net Edge Gate\*\* | $\\text{Total Edge} \> +2.0\\%$ BTC | The radar does not meaningfully beat "do nothing" after fees and slippage. |  
| \*\*2. False-Positive Cost Gate\*\* | $\\text{Profit Factor} \> 2.0$ | False alarms and whipsaws eat too much of the capital saved on real crashes. |  
| \*\*3. Latency Viability Gate\*\* | $\\text{Late Rate} \< 50\\%$ | Most actionable moves finish before a primary source existsâ€”meaning the strategy cannot be traded without gambling on rumors. |  
| \*\*4. Discipline Gate\*\* | \`0\` unlogged trades & \`0\` \`SOFT\_CHATTER\` overrides | Execution was not faithful to the rules; results are invalid. |  
  
\* \*\*Verdict if ALL 4 PASS:\*\* Promote Event & Catalyst Intelligence to \*\*v2.0 Production Status\*\*.  
\* \*\*Verdict if ANY GATE FAILS:\*\* Formally demote the radar from an \*\*Exit-Timing Engine\*\* to a \*\*Context & Risk-Awareness Dashboard\*\* (per Document 1, Section 5).  
  
\---  
  
\#\# 5. Copy-Paste CSV Header (Ready for Sheets / SQLite)  
  
\`\`\`csv  
alarm\_id,publish\_time\_utc,collection\_time\_utc,collection\_time\_myt,latency\_mins,late\_alarm\_flag,category,news\_type,ens\_score,primary\_source\_url,verifier\_verdict,priced\_in\_score,part1\_fragility,btc\_price\_at\_alert,action\_taken,spot\_pct\_rotated,reentry\_price,btc\_price\_24h,btc\_price\_72h,btc\_price\_7d,net\_btc\_delta\_pct,failure\_mode\_tag  
\`\`\`ÒØ8
Õ8Ò8# Document 3: The 20-Alarm Falsifiability Log Spec (v1.0)

**Project:** Event & Catalyst Intelligence (Part 2 Storm Radar) 
**Parent Documents:** Document 1 (Final Master Charter v1.0) & Document 2 (Catalyst Taxonomy & Verification Rulebook v1.0) 
**Purpose:** Deterministic logging schema, counterfactual benchmark, and hard pass/fail math to prove whether the Event Radar beats doing nothing 
**Date Frozen:** December 7, 2026 

---

## 1. Logging Rules (Anti-Cherry-Picking Protocol)

To prevent hindsight bias, every qualifying alarm must obey three non-negotiable logging rules:

1. **What Counts Toward the 20 Alarms:** Every event that reaches **Level 2 (Verify)** or **Level 3 (Act)** counts as 1 logged alarmâ€”including **cancelled false positives** and **verified events where low fragility resulted in `NO_TRADE`**. *(Level 1 `SOFT_CHATTER` and `ENS < 50` echoes are suppressed and do not count.)*
2. **Pre-Outcome Lock:** Columns 1â€“16 (everything through `action_taken` and `btc_price_at_alert`) must be written **at the time of the decision**, before the 24h/72h/7d outcome is known.
3. **Zero Retroactive Editing:** Once logged, an entry's timestamps, scores, and action cannot be altered. Only outcome columns (17â€“22) are filled in later.

---

## 2. Exact Log Schema (22 Columns)

Store this log in a single flat table (Google Sheets, CSV, or SQLite).

### A. Identification & Latency Hygiene
| # | Column Name | Format / Allowed Values | Purpose |
| :--- | :--- | :--- | :--- |
| 1 | `alarm_id` | `A01` through `A20` | Sequential trial identifier. |
| 2 | `publish_time_utc` | `YYYY-MM-DD HH:MM` | Exact timestamp the primary source went live. |
| 3 | `collection_time_utc` | `YYYY-MM-DD HH:MM` | Exact timestamp the Scout/Verifier caught it. |
| 4 | `collection_time_myt` | `YYYY-MM-DD HH:MM` | Local MYT (UTC+8) timestamp for execution review. |
| 5 | `latency_mins` | Integer (`collection - publish`) | Measures detection lag. |
| 6 | `late_alarm_flag` | `TRUE` / `FALSE` | `TRUE` if `latency_mins > 45` OR BTC already fell `> 5%` since `publish_time_utc`. |

### B. Classification & Verification (Doc 2)
| # | Column Name | Format / Allowed Values | Purpose |
| :--- | :--- | :--- | :--- |
| 7 | `category` | `CAT-1` to `CAT-6` | Assigned taxonomy branch. |
| 8 | `news_type` | `HARD_ACT` / `HARD_THREAT` | Distinguishes executed acts from warnings. |
| 9 | `ens_score` | Integer (`50` â€“ `100`) | Novelty score (`100` = new; `50â€“99` = material escalation). |
| 10 | `primary_source_url` | Exact URL or `txid` | Auditable proof; never a secondary X repost. |
| 11 | `verifier_verdict` | `PASS` / `FAIL` / `UNAVAILABLE` | Output of the isolated Skeptical Verifier. |

### C. Market Context & Execution (Part 1 + BlackRock Meter)
| # | Column Name | Format / Allowed Values | Purpose |
| :--- | :--- | :--- | :--- |
| 12 | `priced_in_score` | `-1` / `0` / `+1` | `-1` Complacent, `0` Neutral, `+1` Priced In. |
| 13 | `part1_fragility` | `HIGH` / `MODERATE` / `LOW` | Snapshot of funding, OI, ETF flows, and trend extension. |
| 14 | `btc_price_at_alert` | USD (spot) | Spot BTC/USDT price at `collection_time_utc`. |
| 15 | `action_taken` | `ROTATE_USDT` / `NO_TRADE` / `CANCELLED` | Actual decision executed. |
| 16 | `spot_pct_rotated` | `0.00` to `1.00` | Fraction ($w$) of spot BTC stack rotated into USDT. |

### D. Outcome & Counterfactual Audit
| # | Column Name | Format / Allowed Values | Purpose |
| :--- | :--- | :--- | :--- |
| 17 | `reentry_price` | USD (spot) or `N/A` | Actual spot BTC/USDT repurchase price (after Re-Entry Gate). |
| 18 | `btc_price_24h` | USD (spot) | Spot price 24 hours after `collection_time_utc`. |
| 19 | `btc_price_72h` | USD (spot) | Spot price 72 hours after `collection_time_utc`. |
| 20 | `btc_price_7d` | USD (spot) | Spot price 7 days after `collection_time_utc`. |
| 21 | `net_btc_delta_pct` | Percentage (e.g., `+4.20%`, `-1.15%`) | Net BTC gained or lost vs. "Do Nothing" baseline. |
| 22 | `failure_mode_tag` | `NONE` / `FALSE_ALARM` / `LATE_ALARM` / `THIN_LIQUIDITY` / `WHIPSAW_REENTRY` | Diagnoses *why* an alarm failed or underperformed. |

---

## 3. Counterfactual Baseline & Pass/Fail Math

The benchmark is **Do Nothing (Hold 100% Spot BTC)**. Every executed rotation is scored in **BTC-denominated terms** (how much more or less BTC you own after the event than if you had simply held).

### Single-Alarm Net BTC Delta
For any alarm where `action_taken = ROTATE_USDT`:

$$\text{Net BTC Delta (\%)} = w \times \left( \frac{P_{\text{exit}}(1 - c)}{P_{\text{reentry}}(1 + c)} - 1 \right) \times 100\%$$

Where:
* $w$ = `spot_pct_rotated` (e.g., `0.50` for 50% of spot stack).
* $P_{\text{exit}}$ = actual average fill price selling BTC to USDT.
* $P_{\text{reentry}}$ = actual average fill price buying BTC back with USDT.
* $c$ = one-way spot fee + slippage assumption (default `0.0010` = `0.10%` per side on Binance spot).

* **Positive (`+`)** = True Positive (you avoided drawdown and accumulated more BTC).
* **Negative (`-`)** = False Alarm or Whipsaw (you sold lower than you bought back).
* For `NO_TRADE` or `CANCELLED` alarms, `net_btc_delta_pct = 0.00%`.

### Cumulative Trial Metrics (At $N = 20$ Alarms)
1. **Total Net BTC Edge:**
 $$\text{Total Edge} = \sum_{i=1}^{20} \text{Net BTC Delta}_i$$
2. **Profit Factor (True Positive Gains vs. False Alarm Costs):**
 $$\text{Profit Factor} = \frac{\sum (\text{Positive Deltas})}{\left| \sum (\text{Negative Deltas}) \right|}$$
3. **Late-Alarm Disqualification Rate:**
 $$\text{Late Rate} = \frac{\text{Count of genuine crashes (>8\% drop in 72h) with } \texttt{late\_alarm\_flag = TRUE}}{\text{Total count of genuine crashes (>8\% drop in 72h)}}$$

---

## 4. The 4 Hard Pass/Fail Gates (At $N = 20$)

After 20 logged alarms, evaluate the system against four objective gates. **All four must pass** for the radar to remain an active exit-timing engine:

| Gate | Pass Threshold | What Failure Means |
| :--- | :--- | :--- |
| **1. Net Edge Gate** | $\text{Total Edge} > +2.0\%$ BTC | The radar does not meaningfully beat "do nothing" after fees and slippage. |
| **2. False-Positive Cost Gate** | $\text{Profit Factor} > 2.0$ | False alarms and whipsaws eat too much of the capital saved on real crashes. |
| **3. Latency Viability Gate** | $\text{Late Rate} < 50\%$ | Most actionable moves finish before a primary source existsâ€”meaning the strategy cannot be traded without gambling on rumors. |
| **4. Discipline Gate** | `0` unlogged trades & `0` `SOFT_CHATTER` overrides | Execution was not faithful to the rules; results are invalid. |

* **Verdict if ALL 4 PASS:** Promote Event & Catalyst Intelligence to **v2.0 Production Status**.
* **Verdict if ANY GATE FAILS:** Formally demote the radar from an **Exit-Timing Engine** to a **Context & Risk-Awareness Dashboard** (per Document 1, Section 5).

---

## 5. Copy-Paste CSV Header (Ready for Sheets / SQLite)

```csv
alarm_id,publish_time_utc,collection_time_utc,collection_time_myt,latency_mins,late_alarm_flag,category,news_type,ens_score,primary_source_url,verifier_verdict,priced_in_score,part1_fragility,btc_price_at_alert,action_taken,spot_pct_rotated,reentry_price,btc_price_24h,btc_price_72h,btc_price_7d,net_btc_delta_pct,failure_mode_tag
```¸ÂtŠñp
!17i2IKTBrdifY5ngJy1UsOOI6wZ7duwIj 
"DEgsI2Kjb2AYQ4LyWJhohMTdpMklLVEJyZGlmWTVuZ0p5MVVzT09JNndaN2R1d0lqIAE=ò"8
6"2
!17i2IKTBrdifY5ngJy1UsOOI6wZ7duwIjtext/markdown0