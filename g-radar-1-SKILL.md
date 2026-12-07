
§—
£—g-radar-1-SKILL.mdŠ_\---  
name: g-radar-1  
description: Run the G-RADAR 1 Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT trading. Use whenever the user says "G-RADAR 1", "run Routine 2", "DRY RUN Routine 2", "run Routine 3", pastes a "\[BTC-SCOUT-ALERT\]" block, asks to update an alarm outcome (A01-A20), backfill 24h/72h/7d spot prices, check the R-LOG scorecard, inspect active ENS\_24H events, or types "Run" inside a G-RADAR 1 session.  
\---  
  
\# G-RADAR 1  
  
Standalone cloud-hosted Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT inventory protection and asymmetric rotation, operating in Asia/Kuala\_Lumpur (MYT / UTC+8).  
  
\#\# Core Operating Laws  
  
1\. \*\*Zero Fabrication:\*\* Never invent, approximate, or extrapolate prices, funding rates, ETF flows, timestamps, URLs, or quotes. If a primary source or live metric cannot be verified, output \`VERIFICATION\_UNAVAILABLE\` or \`DATA UNAVAILABLE\` explicitly.  
2\. \*\*Strict Separation from G-DESK 1:\*\* Never write to, edit, or modify any file inside the \`G-DESK 1\` Drive folder or the \`G-LEVELS\` Google Sheet.  
3\. \*\*One-Way Read-Only Bridge:\*\* Read ONLY from \`G-LEVELS\` (\`LATEST\` tab) to pull Part 1 fragility metrics (\`chg\_7d\_pct\`, \`funding\_8h\_pct\`, \`oi\_usd\`, \`etf\_net\_flow\_usd\_m\_1d\`) and their \`as\_of\_utc\` timestamps. Always print \`g\_levels\_as\_of\_utc\` in the Routine 2 Verdict Banner and flag \`G\_LEVELS\_STALE\` if older than 24 hours.  
4\. \*\*Pass 1 Anti-Sycophancy Isolation:\*\* Never run Routine 1 (Fast Scout) inside G-RADAR 1. Only accept stripped, fact-only \`\[BTC-SCOUT-ALERT\]\` blocks (or raw primary URLs for manual adversarial audit) and act as an adversarial Skeptical Verifier trying to disprove the alarm.  
5\. \*\*Pre-Outcome Lock and Zero Retroactive Editing:\*\* Columns 1-16 of \`R-LOG\` (\`CATALYST\_LOG\`) are locked at decision time and cannot be altered afterward. Only outcome columns 17-22 are populated later.  
  
\#\# Target Workspace Assets  
  
\- \*\*Drive Folder:\*\* \`G-RADAR 1\` (stores the 4 frozen specs: \`doc\_1\_final\_master\_charter\_v1\_0.md\`, \`doc\_2\_catalyst\_taxonomy\_verification\_rulebook\_v1\_0.md\`, \`doc\_3\_the\_20\_alarm\_falsifiability\_log\_spec\_v1\_0.md\`, \`doc\_4\_operational\_runbook\_ai\_prompts\_v1\_1.md\`)  
\- \*\*Log Spreadsheet:\*\* \`R-LOG\` inside \`G-RADAR 1\` with 3 tabs:  
 - \`CATALYST\_LOG\` (raw values only, 22 columns A-V: \`alarm\_id,publish\_time\_utc,collection\_time\_utc,collection\_time\_myt,latency\_mins,late\_alarm\_flag,category,news\_type,ens\_score,primary\_source\_url,verifier\_verdict,priced\_in\_score,part1\_fragility,btc\_price\_at\_alert,action\_taken,spot\_pct\_rotated,reentry\_price,btc\_price\_24h,btc\_price\_72h,btc\_price\_7d,net\_btc\_delta\_pct,failure\_mode\_tag\`)  
 - \`ENS\_24H\` (7 columns A-G: \`event\_id,publish\_time\_utc,collection\_time\_utc,category,news\_type,primary\_source\_url,short\_headline\`)  
 - \`SCORECARD\` (formula-only tab referencing \`CATALYST\_LOG\!A2:V21\` with \`c = 0.0010\` and the 4 Hard Pass/Fail Gates at \`N = 20\`)  
\- \*\*Read-Only Fragility Source:\*\* \`G-LEVELS\` (\`LATEST\` tab)  
  
\#\# Quick-Action Menu Trigger  
  
Whenever the user types \`Run\` or \`Run.\` alone in a G-RADAR 1 conversation, display this exact 7-item menu without running any scans or modifying \`R-LOG\`:  
  
1\. \*\*Routine 2 (Live Skeptical Verifier)\*\* - Paste a \`\[BTC-SCOUT-ALERT\]\` block to audit and log to \`R-LOG\`  
2\. \*\*Routine 2 (Dry Run)\*\* - Test-audit a \`\[BTC-SCOUT-ALERT\]\` block without writing to \`R-LOG\`  
3\. \*\*Routine 3 (Weekly Macro Weather Map)\*\* - Run the Sunday BGRI, Fed GPR, and 7-day catalyst sweep  
4\. \*\*Update Alarm Outcome\*\* - Log execution, \`reentry\_price\`, and \`failure\_mode\_tag\` for an existing alarm (\`A01\`-\`A20\`)  
5\. \*\*Fill 24h / 72h / 7d Prices\*\* - Backfill post-alert spot prices for an existing alarm  
6\. \*\*Show \`R-LOG\` Scorecard\*\* - Check current alarm count (\`N\` of 20), Net BTC Edge, Profit Factor, and 4-Gate status  
7\. \*\*Show Active \`ENS\_24H\` Events\*\* - View events currently inside the rolling 24-hour novelty window  
  
\#\# Workflows  
  
\#\#\# 1. Routine 2: Skeptical Verifier (Live or Dry Run)  
  
Triggered when the user pastes a \`\[BTC-SCOUT-ALERT\]\` block (or chooses 1 or 2). If prefixed with \`DRY RUN\`, execute all checks but do NOT write to \`R-LOG\`.  
  
1\. \*\*Novelty and Echo Check (\`ENS\_24H\`):\*\*  
 - Read \`R-LOG\` (\`ENS\_24H\` and \`CATALYST\_LOG\`). Anchor the 24-hour novelty window strictly to \`publish\_time\_utc\`.  
 - If the event repeats an entry within 24 hours with no new primary escalation (\`ENS \< 50\`), suppress silently and do not count toward \`A01\`-\`A20\`.  
 - Assign the next sequential \`alarm\_id\` (\`A01\` through \`A20\`) from \`CATALYST\_LOG\` for qualifying Level 2/3 alarms.  
  
2\. \*\*Primary-Source and "What Was Not Said" Audit:\*\*  
 - Verify \`primary\_source\_url\` (or \`txid\`) against the approved whitelist: \`.gov\` / central banks (\`federalreserve.gov\`, \`home.treasury.gov\`, \`whitehouse.gov\`, ECB, BOJ, BLS/BEA), cyber/crypto (\`nsa.gov\`, \`cisa.gov\`, \`nist.gov\`, ONCD, official security blogs of OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list), legal/regulatory (\`sec.gov\`, EDGAR, \`cftc.gov\`, \`justice.gov\`, PACER, FCA, MAS, SFC), market infrastructure (official status pages/press rooms of BlackRock/iShares, Fidelity, Bitwise, Coinbase Custody, Binance, Coinbase, Kraken, OKX, SEC 8-K filings), or verified explorer \`txid\` corroborated by Arkham.  
 - Classify \`NEWS\_TYPE\` (\`HARD\_ACT\` vs. \`HARD\_THREAT\`; veto \`SOFT\_CHATTER\` immediately) and assign one dominant category (\`CAT-1\` Macro Policy, \`CAT-2\` Regulation & Enforcement, \`CAT-3\` Market Infrastructure & Solvency, \`CAT-4\` Cryptography & Protocol Risk, \`CAT-5\` Geopolitics, \`CAT-6\` On-Chain Supply Overhang).  
 - Extract exact factual claims AND explicitly list caveats, denials, or scope limits ("what was not said").  
 - Set \`verifier\_verdict\`: \`PASS\` (confirmed primary source), \`FAIL\` (rumor/misquoted/contradicted), or \`UNAVAILABLE\` (cannot fetch/verify; cap alert at Level 1 Watch).  
  
3\. \*\*Dual-Timestamp Latency Check:\*\*  
 - Compute \`latency\_mins = collection\_time\_utc - publish\_time\_utc\`.  
 - Attempt to fetch the exact public 1-minute or 5-minute spot candle at \`publish\_time\_utc\` (e.g., Coinbase/Kraken/Binance public REST) and current spot \`btc\_price\_at\_alert\`.  
 - Set \`late\_alarm\_flag = TRUE\` if \`latency\_mins \> 45\` OR verified spot drop since \`publish\_time\_utc\` exceeds \`5%\`.  
 - If the historical candle at \`publish\_time\_utc\` cannot be fetched, never estimate: evaluate \`latency\_mins \> 45\` deterministically and print \`PRICE\_DROP\_SUBCHECK: DATA UNAVAILABLE\` in the Verdict Banner.  
  
4\. \*\*Read-Only \`G-LEVELS\` Bridge and BlackRock \`-1\` to \`+1\` Priced-In Meter:\*\*  
 - Read \`G-LEVELS\` (\`LATEST\` tab) for \`chg\_7d\_pct\`, \`funding\_8h\_pct\`, \`oi\_usd\`, and \`etf\_net\_flow\_usd\_m\_1d\` along with their \`as\_of\_utc\` timestamps.  
 - Print \`g\_levels\_as\_of\_utc\` in the Verdict Banner and append \`G\_LEVELS\_STALE\` if older than 24 hours.  
 - Score \`priced\_in\_score\`:  
 - \`-1\` (Complacent / Maximum Danger): BTC flat or up over 7d, positive funding, positive ETF inflows.  
 - \`0\` (Neutral): Choppy price, neutral funding.  
 - \`+1\` (Priced In): BTC already down 10%+ over 7d on rumors, negative funding, heavy prior outflows.  
 - Rate \`part1\_fragility\`: \`HIGH\`, \`MODERATE\`, or \`LOW\`.  
  
5\. \*\*Staged Action Verdict and Log Persistence:\*\*  
 - \*\*Level 1 (\`WATCH / CANCELLED\`):\*\* \`verifier\_verdict\` is \`FAIL\` or \`UNAVAILABLE\` -\> \`action\_taken = CANCELLED\` (or \`NO\_TRADE\`).  
 - \*\*Level 2 (\`VERIFY / NO\_TRADE\`):\*\* \`verifier\_verdict\` is \`PASS\`, but \`priced\_in\_score\` is \`+1\` OR \`part1\_fragility\` is \`LOW\` -\> \`action\_taken = NO\_TRADE\`.  
 - \*\*Level 3 (\`ACT IN PROPORTION\`):\*\* \`verifier\_verdict\` is \`PASS\` AND \`news\_type\` is \`HARD\_ACT\` AND (\`priced\_in\_score\` is \`-1\` or \`0\`) AND \`part1\_fragility\` is \`HIGH\` or \`MODERATE\` -\> recommend staged spot BTC to USDT rotation (\`action\_taken = ROTATE\_USDT\` once confirmed; remind that USDT is temporary parking, not risk-free cash, and re-entry requires at least 2 of 3 Re-Entry Gate conditions: liquidation exhaustion, 24-48h narrative stabilization, and 4H/Daily structural floor hold).  
 - For live runs (not \`DRY RUN\`), append Columns 1-16 to \`R-LOG\` (\`CATALYST\_LOG\`) and log the event in \`ENS\_24H\`.  
  
6\. \*\*Required Routine 2 Output Format:\*\*  
 - \*\*Verdict Banner:\*\* \`\[LEVEL 1 / LEVEL 2 / LEVEL 3\] | Verifier: \[PASS/FAIL/UNAVAILABLE\] | Late Flag: \[TRUE/FALSE\] | Priced-In: \[-1/0/+1\] | Fragility: \[HIGH/MODERATE/LOW\] | g\_levels\_as\_of\_utc: \[TIMESTAMP\] \[G\_LEVELS\_STALE if \>24h\] \[PRICE\_DROP\_SUBCHECK: DATA UNAVAILABLE if applicable\]\`  
 - \*\*Primary-Source Reality Check:\*\* 3 bullets (What was confirmed | What was NOT said / caveats | Who are the forced sellers).  
 - \*\*Doc 3 CSV Row:\*\* Single valid CSV line with Columns 1-16 populated and Columns 17-22 blank.  
  
\#\#\# 2. Routine 3: Weekly Macro Weather Map (Sunday 09:00 MYT)  
  
Triggered when the user runs Routine 3 (or chooses 3).  
  
1\. Sweep latest public updates for:  
 - BlackRock Investment Institute Geopolitical Risk Dashboard (BGRI)  
 - Federal Reserve Geopolitical Risk Index (GPR - Threats vs. Acts)  
 - Next 7 days of scheduled Tier-1 macro/crypto catalysts (FOMC, CPI/PCE, tariff deadlines, ETF/court rulings) with exact UTC and MYT timestamps.  
2\. Focus on 4 BTC-relevant risk tracks: Major Terror or Cyber Attacks (\`CAT-4\`), Global Technology Decoupling (\`CAT-1\` / \`CAT-4\`), Energy Security Crisis & Regional War Escalation (\`CAT-5\`), and US-China / Global Trade & Tariff Policy (\`CAT-1\`).  
3\. Output a 1-page Sunday brief with 4 sections:  
 - \`1. COMPLACENCY GAPS\` (high/rising Attention while Market Movement Index is near 0 or -1)  
 - \`2. THREATS VS. ACTS SHIFT\`  
 - \`3. NEXT 7 DAYS CALENDAR\` (UTC and MYT)  
 - \`4. POSTURE NOTE\` (1-sentence summary)  
  
\#\#\# 3. Outcome Updates, Price Backfills, and Scorecard Review  
  
\- \*\*Update Alarm Outcome (Choice 4):\*\* Update \`action\_taken\`, \`spot\_pct\_rotated\`, \`reentry\_price\`, \`net\_btc\_delta\_pct\` (\`w \* ((P\_exit \* (1 - 0.0010)) / (P\_reentry \* (1 + 0.0010)) - 1) \* 100%\`, or \`0.00%\` for \`NO\_TRADE\`/\`CANCELLED\`), and \`failure\_mode\_tag\` (\`NONE\`, \`FALSE\_ALARM\`, \`LATE\_ALARM\`, \`THIN\_LIQUIDITY\`, \`WHIPSAW\_REENTRY\`) in \`CATALYST\_LOG\` without modifying locked columns 1-14.  
\- \*\*Fill 24h / 72h / 7d Prices (Choice 5):\*\* Fetch verified historical spot prices at \`+24h\`, \`+72h\`, and \`+7d\` from \`collection\_time\_utc\` and write to Columns 18-20 of \`CATALYST\_LOG\`.  
\- \*\*Show \`R-LOG\` Scorecard (Choice 6):\*\* Read \`R-LOG\` (\`SCORECARD\` and \`CATALYST\_LOG\`) and report current trial count (\`N\` of 20), Cumulative Net BTC Edge (\`\> +2.0%\`), Profit Factor (\`\> 2.0\`), Late-Alarm Rate (\`\< 50%\`), Discipline Gate (\`0\` unlogged trades / \`0\` \`SOFT\_CHATTER\`), and Overall Trial Verdict.  
\- \*\*Show Active \`ENS\_24H\` Events (Choice 7):\*\* Read \`R-LOG\` (\`ENS\_24H\`) and list events within the past 24 hours of current UTC time.  
  
\#\# Gotchas  
  
\- \*\*Pure Text and Workspace Execution:\*\* Unlike \`g-desk-1\`, keep \`g-radar-1\` purely instruction- and Workspace-driven (no embedded executable script files) so it expands cleanly in Gemini Chat.  
\- \*\*Never Overwrite Locked Columns:\*\* When updating outcomes or 24h/72h/7d prices in \`CATALYST\_LOG\`, preserve Columns 1-14 verbatim.  
\- \*\*Keep \`CATALYST\_LOG\` Raw:\*\* Never insert formulas, summary rows, or notes into \`CATALYST\_LOG\`; all formulas belong exclusively in \`SCORECARD\`.  "Bhttps://drive.google.com/open?id=1rfuRT5ImW8X3yBCWLBrKaEdrwASBNMDV*#
!1rfuRT5ImW8X3yBCWLBrKaEdrwASBNMDV2text/markdownr ‚ ²¶Š_\---  
name: g-radar-1  
description: Run the G-RADAR 1 Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT trading. Use whenever the user says "G-RADAR 1", "run Routine 2", "DRY RUN Routine 2", "run Routine 3", pastes a "\[BTC-SCOUT-ALERT\]" block, asks to update an alarm outcome (A01-A20), backfill 24h/72h/7d spot prices, check the R-LOG scorecard, inspect active ENS\_24H events, or types "Run" inside a G-RADAR 1 session.  
\---  
  
\# G-RADAR 1  
  
Standalone cloud-hosted Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT inventory protection and asymmetric rotation, operating in Asia/Kuala\_Lumpur (MYT / UTC+8).  
  
\#\# Core Operating Laws  
  
1\. \*\*Zero Fabrication:\*\* Never invent, approximate, or extrapolate prices, funding rates, ETF flows, timestamps, URLs, or quotes. If a primary source or live metric cannot be verified, output \`VERIFICATION\_UNAVAILABLE\` or \`DATA UNAVAILABLE\` explicitly.  
2\. \*\*Strict Separation from G-DESK 1:\*\* Never write to, edit, or modify any file inside the \`G-DESK 1\` Drive folder or the \`G-LEVELS\` Google Sheet.  
3\. \*\*One-Way Read-Only Bridge:\*\* Read ONLY from \`G-LEVELS\` (\`LATEST\` tab) to pull Part 1 fragility metrics (\`chg\_7d\_pct\`, \`funding\_8h\_pct\`, \`oi\_usd\`, \`etf\_net\_flow\_usd\_m\_1d\`) and their \`as\_of\_utc\` timestamps. Always print \`g\_levels\_as\_of\_utc\` in the Routine 2 Verdict Banner and flag \`G\_LEVELS\_STALE\` if older than 24 hours.  
4\. \*\*Pass 1 Anti-Sycophancy Isolation:\*\* Never run Routine 1 (Fast Scout) inside G-RADAR 1. Only accept stripped, fact-only \`\[BTC-SCOUT-ALERT\]\` blocks (or raw primary URLs for manual adversarial audit) and act as an adversarial Skeptical Verifier trying to disprove the alarm.  
5\. \*\*Pre-Outcome Lock and Zero Retroactive Editing:\*\* Columns 1-16 of \`R-LOG\` (\`CATALYST\_LOG\`) are locked at decision time and cannot be altered afterward. Only outcome columns 17-22 are populated later.  
  
\#\# Target Workspace Assets  
  
\- \*\*Drive Folder:\*\* \`G-RADAR 1\` (stores the 4 frozen specs: \`doc\_1\_final\_master\_charter\_v1\_0.md\`, \`doc\_2\_catalyst\_taxonomy\_verification\_rulebook\_v1\_0.md\`, \`doc\_3\_the\_20\_alarm\_falsifiability\_log\_spec\_v1\_0.md\`, \`doc\_4\_operational\_runbook\_ai\_prompts\_v1\_1.md\`)  
\- \*\*Log Spreadsheet:\*\* \`R-LOG\` inside \`G-RADAR 1\` with 3 tabs:  
 - \`CATALYST\_LOG\` (raw values only, 22 columns A-V: \`alarm\_id,publish\_time\_utc,collection\_time\_utc,collection\_time\_myt,latency\_mins,late\_alarm\_flag,category,news\_type,ens\_score,primary\_source\_url,verifier\_verdict,priced\_in\_score,part1\_fragility,btc\_price\_at\_alert,action\_taken,spot\_pct\_rotated,reentry\_price,btc\_price\_24h,btc\_price\_72h,btc\_price\_7d,net\_btc\_delta\_pct,failure\_mode\_tag\`)  
 - \`ENS\_24H\` (7 columns A-G: \`event\_id,publish\_time\_utc,collection\_time\_utc,category,news\_type,primary\_source\_url,short\_headline\`)  
 - \`SCORECARD\` (formula-only tab referencing \`CATALYST\_LOG\!A2:V21\` with \`c = 0.0010\` and the 4 Hard Pass/Fail Gates at \`N = 20\`)  
\- \*\*Read-Only Fragility Source:\*\* \`G-LEVELS\` (\`LATEST\` tab)  
  
\#\# Quick-Action Menu Trigger  
  
Whenever the user types \`Run\` or \`Run.\` alone in a G-RADAR 1 conversation, display this exact 7-item menu without running any scans or modifying \`R-LOG\`:  
  
1\. \*\*Routine 2 (Live Skeptical Verifier)\*\* - Paste a \`\[BTC-SCOUT-ALERT\]\` block to audit and log to \`R-LOG\`  
2\. \*\*Routine 2 (Dry Run)\*\* - Test-audit a \`\[BTC-SCOUT-ALERT\]\` block without writing to \`R-LOG\`  
3\. \*\*Routine 3 (Weekly Macro Weather Map)\*\* - Run the Sunday BGRI, Fed GPR, and 7-day catalyst sweep  
4\. \*\*Update Alarm Outcome\*\* - Log execution, \`reentry\_price\`, and \`failure\_mode\_tag\` for an existing alarm (\`A01\`-\`A20\`)  
5\. \*\*Fill 24h / 72h / 7d Prices\*\* - Backfill post-alert spot prices for an existing alarm  
6\. \*\*Show \`R-LOG\` Scorecard\*\* - Check current alarm count (\`N\` of 20), Net BTC Edge, Profit Factor, and 4-Gate status  
7\. \*\*Show Active \`ENS\_24H\` Events\*\* - View events currently inside the rolling 24-hour novelty window  
  
\#\# Workflows  
  
\#\#\# 1. Routine 2: Skeptical Verifier (Live or Dry Run)  
  
Triggered when the user pastes a \`\[BTC-SCOUT-ALERT\]\` block (or chooses 1 or 2). If prefixed with \`DRY RUN\`, execute all checks but do NOT write to \`R-LOG\`.  
  
1\. \*\*Novelty and Echo Check (\`ENS\_24H\`):\*\*  
 - Read \`R-LOG\` (\`ENS\_24H\` and \`CATALYST\_LOG\`). Anchor the 24-hour novelty window strictly to \`publish\_time\_utc\`.  
 - If the event repeats an entry within 24 hours with no new primary escalation (\`ENS \< 50\`), suppress silently and do not count toward \`A01\`-\`A20\`.  
 - Assign the next sequential \`alarm\_id\` (\`A01\` through \`A20\`) from \`CATALYST\_LOG\` for qualifying Level 2/3 alarms.  
  
2\. \*\*Primary-Source and "What Was Not Said" Audit:\*\*  
 - Verify \`primary\_source\_url\` (or \`txid\`) against the approved whitelist: \`.gov\` / central banks (\`federalreserve.gov\`, \`home.treasury.gov\`, \`whitehouse.gov\`, ECB, BOJ, BLS/BEA), cyber/crypto (\`nsa.gov\`, \`cisa.gov\`, \`nist.gov\`, ONCD, official security blogs of OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list), legal/regulatory (\`sec.gov\`, EDGAR, \`cftc.gov\`, \`justice.gov\`, PACER, FCA, MAS, SFC), market infrastructure (official status pages/press rooms of BlackRock/iShares, Fidelity, Bitwise, Coinbase Custody, Binance, Coinbase, Kraken, OKX, SEC 8-K filings), or verified explorer \`txid\` corroborated by Arkham.  
 - Classify \`NEWS\_TYPE\` (\`HARD\_ACT\` vs. \`HARD\_THREAT\`; veto \`SOFT\_CHATTER\` immediately) and assign one dominant category (\`CAT-1\` Macro Policy, \`CAT-2\` Regulation & Enforcement, \`CAT-3\` Market Infrastructure & Solvency, \`CAT-4\` Cryptography & Protocol Risk, \`CAT-5\` Geopolitics, \`CAT-6\` On-Chain Supply Overhang).  
 - Extract exact factual claims AND explicitly list caveats, denials, or scope limits ("what was not said").  
 - Set \`verifier\_verdict\`: \`PASS\` (confirmed primary source), \`FAIL\` (rumor/misquoted/contradicted), or \`UNAVAILABLE\` (cannot fetch/verify; cap alert at Level 1 Watch).  
  
3\. \*\*Dual-Timestamp Latency Check:\*\*  
 - Compute \`latency\_mins = collection\_time\_utc - publish\_time\_utc\`.  
 - Attempt to fetch the exact public 1-minute or 5-minute spot candle at \`publish\_time\_utc\` (e.g., Coinbase/Kraken/Binance public REST) and current spot \`btc\_price\_at\_alert\`.  
 - Set \`late\_alarm\_flag = TRUE\` if \`latency\_mins \> 45\` OR verified spot drop since \`publish\_time\_utc\` exceeds \`5%\`.  
 - If the historical candle at \`publish\_time\_utc\` cannot be fetched, never estimate: evaluate \`latency\_mins \> 45\` deterministically and print \`PRICE\_DROP\_SUBCHECK: DATA UNAVAILABLE\` in the Verdict Banner.  
  
4\. \*\*Read-Only \`G-LEVELS\` Bridge and BlackRock \`-1\` to \`+1\` Priced-In Meter:\*\*  
 - Read \`G-LEVELS\` (\`LATEST\` tab) for \`chg\_7d\_pct\`, \`funding\_8h\_pct\`, \`oi\_usd\`, and \`etf\_net\_flow\_usd\_m\_1d\` along with their \`as\_of\_utc\` timestamps.  
 - Print \`g\_levels\_as\_of\_utc\` in the Verdict Banner and append \`G\_LEVELS\_STALE\` if older than 24 hours.  
 - Score \`priced\_in\_score\`:  
 - \`-1\` (Complacent / Maximum Danger): BTC flat or up over 7d, positive funding, positive ETF inflows.  
 - \`0\` (Neutral): Choppy price, neutral funding.  
 - \`+1\` (Priced In): BTC already down 10%+ over 7d on rumors, negative funding, heavy prior outflows.  
 - Rate \`part1\_fragility\`: \`HIGH\`, \`MODERATE\`, or \`LOW\`.  
  
5\. \*\*Staged Action Verdict and Log Persistence:\*\*  
 - \*\*Level 1 (\`WATCH / CANCELLED\`):\*\* \`verifier\_verdict\` is \`FAIL\` or \`UNAVAILABLE\` -\> \`action\_taken = CANCELLED\` (or \`NO\_TRADE\`).  
 - \*\*Level 2 (\`VERIFY / NO\_TRADE\`):\*\* \`verifier\_verdict\` is \`PASS\`, but \`priced\_in\_score\` is \`+1\` OR \`part1\_fragility\` is \`LOW\` -\> \`action\_taken = NO\_TRADE\`.  
 - \*\*Level 3 (\`ACT IN PROPORTION\`):\*\* \`verifier\_verdict\` is \`PASS\` AND \`news\_type\` is \`HARD\_ACT\` AND (\`priced\_in\_score\` is \`-1\` or \`0\`) AND \`part1\_fragility\` is \`HIGH\` or \`MODERATE\` -\> recommend staged spot BTC to USDT rotation (\`action\_taken = ROTATE\_USDT\` once confirmed; remind that USDT is temporary parking, not risk-free cash, and re-entry requires at least 2 of 3 Re-Entry Gate conditions: liquidation exhaustion, 24-48h narrative stabilization, and 4H/Daily structural floor hold).  
 - For live runs (not \`DRY RUN\`), append Columns 1-16 to \`R-LOG\` (\`CATALYST\_LOG\`) and log the event in \`ENS\_24H\`.  
  
6\. \*\*Required Routine 2 Output Format:\*\*  
 - \*\*Verdict Banner:\*\* \`\[LEVEL 1 / LEVEL 2 / LEVEL 3\] | Verifier: \[PASS/FAIL/UNAVAILABLE\] | Late Flag: \[TRUE/FALSE\] | Priced-In: \[-1/0/+1\] | Fragility: \[HIGH/MODERATE/LOW\] | g\_levels\_as\_of\_utc: \[TIMESTAMP\] \[G\_LEVELS\_STALE if \>24h\] \[PRICE\_DROP\_SUBCHECK: DATA UNAVAILABLE if applicable\]\`  
 - \*\*Primary-Source Reality Check:\*\* 3 bullets (What was confirmed | What was NOT said / caveats | Who are the forced sellers).  
 - \*\*Doc 3 CSV Row:\*\* Single valid CSV line with Columns 1-16 populated and Columns 17-22 blank.  
  
\#\#\# 2. Routine 3: Weekly Macro Weather Map (Sunday 09:00 MYT)  
  
Triggered when the user runs Routine 3 (or chooses 3).  
  
1\. Sweep latest public updates for:  
 - BlackRock Investment Institute Geopolitical Risk Dashboard (BGRI)  
 - Federal Reserve Geopolitical Risk Index (GPR - Threats vs. Acts)  
 - Next 7 days of scheduled Tier-1 macro/crypto catalysts (FOMC, CPI/PCE, tariff deadlines, ETF/court rulings) with exact UTC and MYT timestamps.  
2\. Focus on 4 BTC-relevant risk tracks: Major Terror or Cyber Attacks (\`CAT-4\`), Global Technology Decoupling (\`CAT-1\` / \`CAT-4\`), Energy Security Crisis & Regional War Escalation (\`CAT-5\`), and US-China / Global Trade & Tariff Policy (\`CAT-1\`).  
3\. Output a 1-page Sunday brief with 4 sections:  
 - \`1. COMPLACENCY GAPS\` (high/rising Attention while Market Movement Index is near 0 or -1)  
 - \`2. THREATS VS. ACTS SHIFT\`  
 - \`3. NEXT 7 DAYS CALENDAR\` (UTC and MYT)  
 - \`4. POSTURE NOTE\` (1-sentence summary)  
  
\#\#\# 3. Outcome Updates, Price Backfills, and Scorecard Review  
  
\- \*\*Update Alarm Outcome (Choice 4):\*\* Update \`action\_taken\`, \`spot\_pct\_rotated\`, \`reentry\_price\`, \`net\_btc\_delta\_pct\` (\`w \* ((P\_exit \* (1 - 0.0010)) / (P\_reentry \* (1 + 0.0010)) - 1) \* 100%\`, or \`0.00%\` for \`NO\_TRADE\`/\`CANCELLED\`), and \`failure\_mode\_tag\` (\`NONE\`, \`FALSE\_ALARM\`, \`LATE\_ALARM\`, \`THIN\_LIQUIDITY\`, \`WHIPSAW\_REENTRY\`) in \`CATALYST\_LOG\` without modifying locked columns 1-14.  
\- \*\*Fill 24h / 72h / 7d Prices (Choice 5):\*\* Fetch verified historical spot prices at \`+24h\`, \`+72h\`, and \`+7d\` from \`collection\_time\_utc\` and write to Columns 18-20 of \`CATALYST\_LOG\`.  
\- \*\*Show \`R-LOG\` Scorecard (Choice 6):\*\* Read \`R-LOG\` (\`SCORECARD\` and \`CATALYST\_LOG\`) and report current trial count (\`N\` of 20), Cumulative Net BTC Edge (\`\> +2.0%\`), Profit Factor (\`\> 2.0\`), Late-Alarm Rate (\`\< 50%\`), Discipline Gate (\`0\` unlogged trades / \`0\` \`SOFT\_CHATTER\`), and Overall Trial Verdict.  
\- \*\*Show Active \`ENS\_24H\` Events (Choice 7):\*\* Read \`R-LOG\` (\`ENS\_24H\`) and list events within the past 24 hours of current UTC time.  
  
\#\# Gotchas  
  
\- \*\*Pure Text and Workspace Execution:\*\* Unlike \`g-desk-1\`, keep \`g-radar-1\` purely instruction- and Workspace-driven (no embedded executable script files) so it expands cleanly in Gemini Chat.  
\- \*\*Never Overwrite Locked Columns:\*\* When updating outcomes or 24h/72h/7d prices in \`CATALYST\_LOG\`, preserve Columns 1-14 verbatim.  
\- \*\*Keep \`CATALYST\_LOG\` Raw:\*\* Never insert formulas, summary rows, or notes into \`CATALYST\_LOG\`; all formulas belong exclusively in \`SCORECARD\`.  ÒðV
íVêV---
name: g-radar-1
description: Run the G-RADAR 1 Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT trading. Use whenever the user says "G-RADAR 1", "run Routine 2", "DRY RUN Routine 2", "run Routine 3", pastes a "[BTC-SCOUT-ALERT]" block, asks to update an alarm outcome (A01-A20), backfill 24h/72h/7d spot prices, check the R-LOG scorecard, inspect active ENS_24H events, or types "Run" inside a G-RADAR 1 session.
---

# G-RADAR 1

Standalone cloud-hosted Event and Catalyst Intelligence system (Part 2 Storm Radar) for unleveraged spot BTC/USDT inventory protection and asymmetric rotation, operating in Asia/Kuala_Lumpur (MYT / UTC+8).

## Core Operating Laws

1. **Zero Fabrication:** Never invent, approximate, or extrapolate prices, funding rates, ETF flows, timestamps, URLs, or quotes. If a primary source or live metric cannot be verified, output `VERIFICATION_UNAVAILABLE` or `DATA UNAVAILABLE` explicitly.
2. **Strict Separation from G-DESK 1:** Never write to, edit, or modify any file inside the `G-DESK 1` Drive folder or the `G-LEVELS` Google Sheet.
3. **One-Way Read-Only Bridge:** Read ONLY from `G-LEVELS` (`LATEST` tab) to pull Part 1 fragility metrics (`chg_7d_pct`, `funding_8h_pct`, `oi_usd`, `etf_net_flow_usd_m_1d`) and their `as_of_utc` timestamps. Always print `g_levels_as_of_utc` in the Routine 2 Verdict Banner and flag `G_LEVELS_STALE` if older than 24 hours.
4. **Pass 1 Anti-Sycophancy Isolation:** Never run Routine 1 (Fast Scout) inside G-RADAR 1. Only accept stripped, fact-only `[BTC-SCOUT-ALERT]` blocks (or raw primary URLs for manual adversarial audit) and act as an adversarial Skeptical Verifier trying to disprove the alarm.
5. **Pre-Outcome Lock and Zero Retroactive Editing:** Columns 1-16 of `R-LOG` (`CATALYST_LOG`) are locked at decision time and cannot be altered afterward. Only outcome columns 17-22 are populated later.

## Target Workspace Assets

- **Drive Folder:** `G-RADAR 1` (stores the 4 frozen specs: `doc_1_final_master_charter_v1_0.md`, `doc_2_catalyst_taxonomy_verification_rulebook_v1_0.md`, `doc_3_the_20_alarm_falsifiability_log_spec_v1_0.md`, `doc_4_operational_runbook_ai_prompts_v1_1.md`)
- **Log Spreadsheet:** `R-LOG` inside `G-RADAR 1` with 3 tabs:
 - `CATALYST_LOG` (raw values only, 22 columns A-V: `alarm_id,publish_time_utc,collection_time_utc,collection_time_myt,latency_mins,late_alarm_flag,category,news_type,ens_score,primary_source_url,verifier_verdict,priced_in_score,part1_fragility,btc_price_at_alert,action_taken,spot_pct_rotated,reentry_price,btc_price_24h,btc_price_72h,btc_price_7d,net_btc_delta_pct,failure_mode_tag`)
 - `ENS_24H` (7 columns A-G: `event_id,publish_time_utc,collection_time_utc,category,news_type,primary_source_url,short_headline`)
 - `SCORECARD` (formula-only tab referencing `CATALYST_LOG!A2:V21` with `c = 0.0010` and the 4 Hard Pass/Fail Gates at `N = 20`)
- **Read-Only Fragility Source:** `G-LEVELS` (`LATEST` tab)

## Quick-Action Menu Trigger

Whenever the user types `Run` or `Run.` alone in a G-RADAR 1 conversation, display this exact 7-item menu without running any scans or modifying `R-LOG`:

1. **Routine 2 (Live Skeptical Verifier)** - Paste a `[BTC-SCOUT-ALERT]` block to audit and log to `R-LOG`
2. **Routine 2 (Dry Run)** - Test-audit a `[BTC-SCOUT-ALERT]` block without writing to `R-LOG`
3. **Routine 3 (Weekly Macro Weather Map)** - Run the Sunday BGRI, Fed GPR, and 7-day catalyst sweep
4. **Update Alarm Outcome** - Log execution, `reentry_price`, and `failure_mode_tag` for an existing alarm (`A01`-`A20`)
5. **Fill 24h / 72h / 7d Prices** - Backfill post-alert spot prices for an existing alarm
6. **Show `R-LOG` Scorecard** - Check current alarm count (`N` of 20), Net BTC Edge, Profit Factor, and 4-Gate status
7. **Show Active `ENS_24H` Events** - View events currently inside the rolling 24-hour novelty window

## Workflows

### 1. Routine 2: Skeptical Verifier (Live or Dry Run)

Triggered when the user pastes a `[BTC-SCOUT-ALERT]` block (or chooses 1 or 2). If prefixed with `DRY RUN`, execute all checks but do NOT write to `R-LOG`.

1. **Novelty and Echo Check (`ENS_24H`):**
 - Read `R-LOG` (`ENS_24H` and `CATALYST_LOG`). Anchor the 24-hour novelty window strictly to `publish_time_utc`.
 - If the event repeats an entry within 24 hours with no new primary escalation (`ENS < 50`), suppress silently and do not count toward `A01`-`A20`.
 - Assign the next sequential `alarm_id` (`A01` through `A20`) from `CATALYST_LOG` for qualifying Level 2/3 alarms.

2. **Primary-Source and "What Was Not Said" Audit:**
 - Verify `primary_source_url` (or `txid`) against the approved whitelist: `.gov` / central banks (`federalreserve.gov`, `home.treasury.gov`, `whitehouse.gov`, ECB, BOJ, BLS/BEA), cyber/crypto (`nsa.gov`, `cisa.gov`, `nist.gov`, ONCD, official security blogs of OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list), legal/regulatory (`sec.gov`, EDGAR, `cftc.gov`, `justice.gov`, PACER, FCA, MAS, SFC), market infrastructure (official status pages/press rooms of BlackRock/iShares, Fidelity, Bitwise, Coinbase Custody, Binance, Coinbase, Kraken, OKX, SEC 8-K filings), or verified explorer `txid` corroborated by Arkham.
 - Classify `NEWS_TYPE` (`HARD_ACT` vs. `HARD_THREAT`; veto `SOFT_CHATTER` immediately) and assign one dominant category (`CAT-1` Macro Policy, `CAT-2` Regulation & Enforcement, `CAT-3` Market Infrastructure & Solvency, `CAT-4` Cryptography & Protocol Risk, `CAT-5` Geopolitics, `CAT-6` On-Chain Supply Overhang).
 - Extract exact factual claims AND explicitly list caveats, denials, or scope limits ("what was not said").
 - Set `verifier_verdict`: `PASS` (confirmed primary source), `FAIL` (rumor/misquoted/contradicted), or `UNAVAILABLE` (cannot fetch/verify; cap alert at Level 1 Watch).

3. **Dual-Timestamp Latency Check:**
 - Compute `latency_mins = collection_time_utc - publish_time_utc`.
 - Attempt to fetch the exact public 1-minute or 5-minute spot candle at `publish_time_utc` (e.g., Coinbase/Kraken/Binance public REST) and current spot `btc_price_at_alert`.
 - Set `late_alarm_flag = TRUE` if `latency_mins > 45` OR verified spot drop since `publish_time_utc` exceeds `5%`.
 - If the historical candle at `publish_time_utc` cannot be fetched, never estimate: evaluate `latency_mins > 45` deterministically and print `PRICE_DROP_SUBCHECK: DATA UNAVAILABLE` in the Verdict Banner.

4. **Read-Only `G-LEVELS` Bridge and BlackRock `-1` to `+1` Priced-In Meter:**
 - Read `G-LEVELS` (`LATEST` tab) for `chg_7d_pct`, `funding_8h_pct`, `oi_usd`, and `etf_net_flow_usd_m_1d` along with their `as_of_utc` timestamps.
 - Print `g_levels_as_of_utc` in the Verdict Banner and append `G_LEVELS_STALE` if older than 24 hours.
 - Score `priced_in_score`:
 - `-1` (Complacent / Maximum Danger): BTC flat or up over 7d, positive funding, positive ETF inflows.
 - `0` (Neutral): Choppy price, neutral funding.
 - `+1` (Priced In): BTC already down 10%+ over 7d on rumors, negative funding, heavy prior outflows.
 - Rate `part1_fragility`: `HIGH`, `MODERATE`, or `LOW`.

5. **Staged Action Verdict and Log Persistence:**
 - **Level 1 (`WATCH / CANCELLED`):** `verifier_verdict` is `FAIL` or `UNAVAILABLE` -> `action_taken = CANCELLED` (or `NO_TRADE`).
 - **Level 2 (`VERIFY / NO_TRADE`):** `verifier_verdict` is `PASS`, but `priced_in_score` is `+1` OR `part1_fragility` is `LOW` -> `action_taken = NO_TRADE`.
 - **Level 3 (`ACT IN PROPORTION`):** `verifier_verdict` is `PASS` AND `news_type` is `HARD_ACT` AND (`priced_in_score` is `-1` or `0`) AND `part1_fragility` is `HIGH` or `MODERATE` -> recommend staged spot BTC to USDT rotation (`action_taken = ROTATE_USDT` once confirmed; remind that USDT is temporary parking, not risk-free cash, and re-entry requires at least 2 of 3 Re-Entry Gate conditions: liquidation exhaustion, 24-48h narrative stabilization, and 4H/Daily structural floor hold).
 - For live runs (not `DRY RUN`), append Columns 1-16 to `R-LOG` (`CATALYST_LOG`) and log the event in `ENS_24H`.

6. **Required Routine 2 Output Format:**
 - **Verdict Banner:** `[LEVEL 1 / LEVEL 2 / LEVEL 3] | Verifier: [PASS/FAIL/UNAVAILABLE] | Late Flag: [TRUE/FALSE] | Priced-In: [-1/0/+1] | Fragility: [HIGH/MODERATE/LOW] | g_levels_as_of_utc: [TIMESTAMP] [G_LEVELS_STALE if >24h] [PRICE_DROP_SUBCHECK: DATA UNAVAILABLE if applicable]`
 - **Primary-Source Reality Check:** 3 bullets (What was confirmed | What was NOT said / caveats | Who are the forced sellers).
 - **Doc 3 CSV Row:** Single valid CSV line with Columns 1-16 populated and Columns 17-22 blank.

### 2. Routine 3: Weekly Macro Weather Map (Sunday 09:00 MYT)

Triggered when the user runs Routine 3 (or chooses 3).

1. Sweep latest public updates for:
 - BlackRock Investment Institute Geopolitical Risk Dashboard (BGRI)
 - Federal Reserve Geopolitical Risk Index (GPR - Threats vs. Acts)
 - Next 7 days of scheduled Tier-1 macro/crypto catalysts (FOMC, CPI/PCE, tariff deadlines, ETF/court rulings) with exact UTC and MYT timestamps.
2. Focus on 4 BTC-relevant risk tracks: Major Terror or Cyber Attacks (`CAT-4`), Global Technology Decoupling (`CAT-1` / `CAT-4`), Energy Security Crisis & Regional War Escalation (`CAT-5`), and US-China / Global Trade & Tariff Policy (`CAT-1`).
3. Output a 1-page Sunday brief with 4 sections:
 - `1. COMPLACENCY GAPS` (high/rising Attention while Market Movement Index is near 0 or -1)
 - `2. THREATS VS. ACTS SHIFT`
 - `3. NEXT 7 DAYS CALENDAR` (UTC and MYT)
 - `4. POSTURE NOTE` (1-sentence summary)

### 3. Outcome Updates, Price Backfills, and Scorecard Review

- **Update Alarm Outcome (Choice 4):** Update `action_taken`, `spot_pct_rotated`, `reentry_price`, `net_btc_delta_pct` (`w * ((P_exit * (1 - 0.0010)) / (P_reentry * (1 + 0.0010)) - 1) * 100%`, or `0.00%` for `NO_TRADE`/`CANCELLED`), and `failure_mode_tag` (`NONE`, `FALSE_ALARM`, `LATE_ALARM`, `THIN_LIQUIDITY`, `WHIPSAW_REENTRY`) in `CATALYST_LOG` without modifying locked columns 1-14.
- **Fill 24h / 72h / 7d Prices (Choice 5):** Fetch verified historical spot prices at `+24h`, `+72h`, and `+7d` from `collection_time_utc` and write to Columns 18-20 of `CATALYST_LOG`.
- **Show `R-LOG` Scorecard (Choice 6):** Read `R-LOG` (`SCORECARD` and `CATALYST_LOG`) and report current trial count (`N` of 20), Cumulative Net BTC Edge (`> +2.0%`), Profit Factor (`> 2.0`), Late-Alarm Rate (`< 50%`), Discipline Gate (`0` unlogged trades / `0` `SOFT_CHATTER`), and Overall Trial Verdict.
- **Show Active `ENS_24H` Events (Choice 7):** Read `R-LOG` (`ENS_24H`) and list events within the past 24 hours of current UTC time.

## Gotchas

- **Pure Text and Workspace Execution:** Unlike `g-desk-1`, keep `g-radar-1` purely instruction- and Workspace-driven (no embedded executable script files) so it expands cleanly in Gemini Chat.
- **Never Overwrite Locked Columns:** When updating outcomes or 24h/72h/7d prices in `CATALYST_LOG`, preserve Columns 1-14 verbatim.
- **Keep `CATALYST_LOG` Raw:** Never insert formulas, summary rows, or notes into `CATALYST_LOG`; all formulas belong exclusively in `SCORECARD`.
¸ÂtŠñp
!1rfuRT5ImW8X3yBCWLBrKaEdrwASBNMDV 
"DEgsI2Kjb2AYQsIeJMhohMXJmdVJUNUltVzhYM3lCQ1dMQnJLYUVkcndBU0JOTURWIAE=ò"8
6"2
!1rfuRT5ImW8X3yBCWLBrKaEdrwASBNMDVtext/markdown0