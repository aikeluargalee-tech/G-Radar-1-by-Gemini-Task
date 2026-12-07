
��
��5doc_2_catalyst_taxonomy_verification_rulebook_v1_0.md�F\# Document 2: Catalyst Taxonomy & Verification Rulebook (v1.0)  
  
\*\*Project:\*\* Event & Catalyst Intelligence (Part 2 Storm Radar)   
\*\*Parent Charter:\*\* Document 1 — Final Master Charter (v1.0)   
\*\*Purpose:\*\* Deterministic classification, primary-source verification, and noise suppression rules for AI agents (Grok Bot Scout & Gemini Task Verifier)   
\*\*Date Frozen:\*\* December 7, 2026   
  
\---  
  
\#\# 1. Stage 1 Filter: Hard News vs. Soft News (\`NEWS\_TYPE\`)  
  
Every incoming item must be tagged with a strict \`NEWS\_TYPE\` before any scoring occurs. This combines RavenPack’s Hard/Soft split with the Federal Reserve GPR Index’s \*\*Threats vs. Acts\*\* framework.  
  
| \`NEWS\_TYPE\` Tag | Definition | Maximum Allowed Alert Level | Operational Rule |  
| :--- | :--- | :--- | :--- |  
| \*\*\`HARD\_ACT\`\*\* | Concrete, verifiable institutional action: enacted policy, official \`.gov\` directive, signed corporate filing, confirmed exchange halt, or verified on-chain transfer. | \*\*RED (Action)\*\* | Passes immediately to Stage 2 & Stage 3. |  
| \*\*\`HARD\_THREAT\`\*\* | Verifiable official warning, proposed tariff, theoretical research paper from a Tier-1 lab, or unexecuted policy threat from a head of state/agency. | \*\*YELLOW (Watch)\*\* | Log and monitor. \*\*Cannot\*\* trigger a full spot exit alone unless upgraded to \`HARD\_ACT\` or paired with extreme \`-1\` complacency. |  
| \*\*\`SOFT\_CHATTER\`\*\* | Influencer threads, analyst price targets, anonymous X accounts, unverified screenshots, podcast clips, or recycled summaries. | \*\*GREEN (Silent)\*\* | \*\*HARD VETO.\*\* Pipeline terminates immediately; no alert sent. |  
  
\---  
  
\#\# 2. Stage 2 Filter: Entity Resolution & Primary-Source Whitelist  
  
Do not trigger alerts on keyword matching (e.g., \`"Bitcoin" + "crash"\`). The AI must resolve \*\*who\*\* is acting (\`ACTOR\`) and verify the claim against the \*\*Primary-Source Whitelist\*\*.  
  
\#\#\# Actor Authority Tiers  
\* \*\*Tier 1 — Primary Authority (Credibility 8–10):\*\* Direct sovereign, regulatory, central bank, cybersecurity, or corporate primary sources.  
\* \*\*Tier 2 — Corroborated Wire / On-Chain (Credibility 5–7):\*\* At least two independent major financial wires (e.g., Reuters, Bloomberg, WSJ, FT) citing a named official, OR a verifiable public blockchain transaction hash / Arkham entity alert.  
\* \*\*Tier 3 — Unverified / Blocked (Credibility 0–4):\*\* Single anonymous X account, "sources say" crypto blogs without primary links, or sensationalist engagement-farming accounts. \*\*Hard Veto applies.\*\*  
  
\#\#\# Primary-Source Whitelist (By Domain)  
  
| Domain | Approved Primary Sources |  
| :--- | :--- |  
| \*\*Central Banks & Macro\*\* | Federal Reserve (\`federalreserve.gov\`), US Treasury (\`home.treasury.gov\`), White House (\`whitehouse.gov\`), ECB, Bank of Japan, BLS / BEA official releases. |  
| \*\*Cyber & Cryptography\*\* | NSA (\`nsa.gov\`), CISA (\`cisa.gov\`), NIST (\`nist.gov\`), Office of the National Cyber Director (ONCD), official security blogs/statements from OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list. |  
| \*\*Regulation & Legal\*\* | SEC (\`sec.gov\`, EDGAR filings), CFTC (\`cftc.gov\`), DOJ (\`justice.gov\`), federal court dockets (PACER), major sovereign financial regulators (FCA, MAS, SFC). |  
| \*\*Market Infrastructure\*\* | Official status pages and corporate press rooms of major spot ETF issuers (BlackRock/iShares, Fidelity, Bitwise), custodians (Coinbase Custody), and top-tier exchanges (Binance, Coinbase, Kraken, OKX), plus SEC 8-K filings for corporate BTC treasuries. |  
| \*\*On-Chain Supply\*\* | Verifiable Bitcoin block explorer transaction hashes (\`txid\`) corroborated by labeled entity trackers (e.g., Arkham Intelligence) for sovereign or Satoshi-era wallets. |  
  
\---  
  
\#\# 3. Stage 3 Filter: The 6-Category Bitcoin Event Taxonomy  
  
Every \`HARD\_ACT\` or \`HARD\_THREAT\` must be assigned to exactly one primary category. Anything outside these six categories is ignored.  
  
| ID | Category | Real "Spark" (\`HARD\_ACT\` Examples) | "Smoke" (Ignore / \`SOFT\_CHATTER\`) | Primary Forced Sellers | Typical Impact Horizon |  
| :--- | :--- | :--- | :--- | :--- | :--- |  
| \*\*CAT-1\*\* | \*\*Macro Policy\*\* | Enacted tariffs (e.g., Oct 2025 100% China tariff), emergency Fed rate hike/cut, sudden sovereign capital controls, major sanctions. | Fed speakers giving routine speeches; pundits debating future inflation. | Multi-asset macro funds, leveraged perp longs, risk-parity portfolios. | 1 – 14 days |  
| \*\*CAT-2\*\* | \*\*Regulation & Enforcement\*\* | SEC/DOJ lawsuit against a top-3 exchange, court ruling blocking spot ETFs, emergency sovereign ban on crypto banking rails. | Politicians making campaign comments; draft bills with no committee vote. | US/regional retail, institutional compliance desks, spot ETF redemptions. | 3 – 30 days |  
| \*\*CAT-3\*\* | \*\*Market Infrastructure & Solvency\*\* | Top-tier exchange withdrawal halt/hack, custodian insolvency, major stablecoin depeg (\>2%), corporate BTC treasury 8-K announcing forced BTC sales or margin call. | Routine scheduled exchange maintenance; unverified "exchange is insolvent" X rumors. | Trapped exchange users, corporate treasury hedgers, cascading margin calls. | 2 – 21 days |  
| \*\*CAT-4\*\* | \*\*Cryptography & Protocol Risk\*\* | Official NSA/CISA advisory on encryption threats backed by major AI/tech labs; confirmed Bitcoin Core consensus/inflation bug (CVE). | Academic papers with no practical exploit; sci-fi quantum threads on X. | Institutional custodians, ETF holders, long-term cold-storage holders. | 2 – 14 days \*(longer if unpatched)\* |  
| \*\*CAT-5\*\* | \*\*Geopolitics\*\* | Direct military escalation between major powers, state-level seizure of mining/exchange infrastructure, sudden war-driven energy shock. | Routine diplomatic tensions; unconfirmed battlefield rumors on social media. | Global risk-off funds, leveraged weekend futures traders. | 1 – 7 days |  
| \*\*CAT-6\*\* | \*\*On-Chain Supply Overhang\*\* | Confirmed \`txid\` moving thousands of BTC from US/sovereign government wallets or dormant 2009–2010 Satoshi-era wallets directly to exchange deposit addresses. | Routine exchange internal wallet reshuffling; small whale transfers under $100M. | Spot front-runners, momentum algos, leveraged longs. | 12 hours – 5 days |  
  
\---  
  
\#\# 4. Stage 4 Filter: Novelty & Echo Suppression (\`ENS\` 0–100)  
  
During a crisis, hundreds of X accounts and news outlets repost the same headline with different wording. Every event is assigned an \*\*Event Novelty Score (\`ENS\`)\*\* against all events logged in the past \*\*24 hours\*\*:  
  
\* \*\*\`ENS = 100\` (New Catalyst):\*\* First verified occurrence of a distinct event. \*\*Process normally.\*\*  
\* \*\*\`ENS = 50–99\` (Material Escalation):\*\* A previously logged event receives a \*new, concrete escalation\*—for example, a \`HARD\_THREAT\` upgrades to a \`HARD\_ACT\`, a second Tier-1 agency/company joins the statement, or a major clarification reverses the narrative (e.g., the Dec 7, 2026 Anthropic/OpenAI reassurance). \*\*Process as an Update.\*\*  
\* \*\*\`ENS = 0–49\` (Syndicated Echo):\*\* Commentary, quote-tweets, summaries, or secondary articles repeating an event already logged within 24 hours with no new primary facts. \*\*SUPPRESS SILENTLY.\*\*  
  
\---  
  
\#\# 5. The Skeptical Verifier Gate & Latency Hygiene  
  
When the Fast Scout (Grok Bot) flags a \`YELLOW\` or \`RED\` candidate, the \*\*Skeptical Verifier (Gemini Task)\*\* executes this mandatory 4-point audit before any human spot decision is made:  
  
1\. \*\*Strict Isolation (Anti-Sycophancy):\*\* The Verifier receives \*only\* the raw headline, primary URL, and timestamps—never the Scout's emotional commentary. Its explicit mandate is to \*\*try to disprove the alarm\*\* as a fakeout or overreaction.  
2\. \*\*"What Was \*Not\* Said" Audit:\*\* Read the exact primary-source text and explicitly extract caveats, denials, or scope limits (e.g., \*"no immediate public threat"\*, \*"does not affect post-quantum standards"\*, \*"theoretical only"\*).  
3\. \*\*Dual-Timestamp Latency Check:\*\* Record both \`publish\_time\` (when the primary source went live) and \`collection\_time\` (when the radar caught it) in \*\*UTC and MYT (UTC+8)\*\*.  
 \* If \`collection\_time - publish\_time \> 45 minutes\`, tag the brief \*\*\`LATE\_ALARM\_RISK\`\*\*.  
 \* If BTC has already dropped \*\*more than 5%\*\* since \`publish\_time\`, force a fresh \*\*Priced-In (\`-1\` to \`+1\`)\*\* check to avoid panic-selling the bottom of the first wave.  
4\. \*\*Zero-Fabrication Rule:\*\* If the primary URL cannot be fetched or verified, output \`VERIFICATION\_UNAVAILABLE\` and cap the alert at \*\*Level 1 (Watch)\*\*. Never guess or fill in missing facts."Bhttps://drive.google.com/open?id=1tKe-AnhmDCPaIZ3EEEHs4JqpYdX-hZXL*#
!1tKe-AnhmDCPaIZ3EEEHs4JqpYdX-hZXL2text/markdownr � ���F\# Document 2: Catalyst Taxonomy & Verification Rulebook (v1.0)  
  
\*\*Project:\*\* Event & Catalyst Intelligence (Part 2 Storm Radar)   
\*\*Parent Charter:\*\* Document 1 — Final Master Charter (v1.0)   
\*\*Purpose:\*\* Deterministic classification, primary-source verification, and noise suppression rules for AI agents (Grok Bot Scout & Gemini Task Verifier)   
\*\*Date Frozen:\*\* December 7, 2026   
  
\---  
  
\#\# 1. Stage 1 Filter: Hard News vs. Soft News (\`NEWS\_TYPE\`)  
  
Every incoming item must be tagged with a strict \`NEWS\_TYPE\` before any scoring occurs. This combines RavenPack’s Hard/Soft split with the Federal Reserve GPR Index’s \*\*Threats vs. Acts\*\* framework.  
  
| \`NEWS\_TYPE\` Tag | Definition | Maximum Allowed Alert Level | Operational Rule |  
| :--- | :--- | :--- | :--- |  
| \*\*\`HARD\_ACT\`\*\* | Concrete, verifiable institutional action: enacted policy, official \`.gov\` directive, signed corporate filing, confirmed exchange halt, or verified on-chain transfer. | \*\*RED (Action)\*\* | Passes immediately to Stage 2 & Stage 3. |  
| \*\*\`HARD\_THREAT\`\*\* | Verifiable official warning, proposed tariff, theoretical research paper from a Tier-1 lab, or unexecuted policy threat from a head of state/agency. | \*\*YELLOW (Watch)\*\* | Log and monitor. \*\*Cannot\*\* trigger a full spot exit alone unless upgraded to \`HARD\_ACT\` or paired with extreme \`-1\` complacency. |  
| \*\*\`SOFT\_CHATTER\`\*\* | Influencer threads, analyst price targets, anonymous X accounts, unverified screenshots, podcast clips, or recycled summaries. | \*\*GREEN (Silent)\*\* | \*\*HARD VETO.\*\* Pipeline terminates immediately; no alert sent. |  
  
\---  
  
\#\# 2. Stage 2 Filter: Entity Resolution & Primary-Source Whitelist  
  
Do not trigger alerts on keyword matching (e.g., \`"Bitcoin" + "crash"\`). The AI must resolve \*\*who\*\* is acting (\`ACTOR\`) and verify the claim against the \*\*Primary-Source Whitelist\*\*.  
  
\#\#\# Actor Authority Tiers  
\* \*\*Tier 1 — Primary Authority (Credibility 8–10):\*\* Direct sovereign, regulatory, central bank, cybersecurity, or corporate primary sources.  
\* \*\*Tier 2 — Corroborated Wire / On-Chain (Credibility 5–7):\*\* At least two independent major financial wires (e.g., Reuters, Bloomberg, WSJ, FT) citing a named official, OR a verifiable public blockchain transaction hash / Arkham entity alert.  
\* \*\*Tier 3 — Unverified / Blocked (Credibility 0–4):\*\* Single anonymous X account, "sources say" crypto blogs without primary links, or sensationalist engagement-farming accounts. \*\*Hard Veto applies.\*\*  
  
\#\#\# Primary-Source Whitelist (By Domain)  
  
| Domain | Approved Primary Sources |  
| :--- | :--- |  
| \*\*Central Banks & Macro\*\* | Federal Reserve (\`federalreserve.gov\`), US Treasury (\`home.treasury.gov\`), White House (\`whitehouse.gov\`), ECB, Bank of Japan, BLS / BEA official releases. |  
| \*\*Cyber & Cryptography\*\* | NSA (\`nsa.gov\`), CISA (\`cisa.gov\`), NIST (\`nist.gov\`), Office of the National Cyber Director (ONCD), official security blogs/statements from OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list. |  
| \*\*Regulation & Legal\*\* | SEC (\`sec.gov\`, EDGAR filings), CFTC (\`cftc.gov\`), DOJ (\`justice.gov\`), federal court dockets (PACER), major sovereign financial regulators (FCA, MAS, SFC). |  
| \*\*Market Infrastructure\*\* | Official status pages and corporate press rooms of major spot ETF issuers (BlackRock/iShares, Fidelity, Bitwise), custodians (Coinbase Custody), and top-tier exchanges (Binance, Coinbase, Kraken, OKX), plus SEC 8-K filings for corporate BTC treasuries. |  
| \*\*On-Chain Supply\*\* | Verifiable Bitcoin block explorer transaction hashes (\`txid\`) corroborated by labeled entity trackers (e.g., Arkham Intelligence) for sovereign or Satoshi-era wallets. |  
  
\---  
  
\#\# 3. Stage 3 Filter: The 6-Category Bitcoin Event Taxonomy  
  
Every \`HARD\_ACT\` or \`HARD\_THREAT\` must be assigned to exactly one primary category. Anything outside these six categories is ignored.  
  
| ID | Category | Real "Spark" (\`HARD\_ACT\` Examples) | "Smoke" (Ignore / \`SOFT\_CHATTER\`) | Primary Forced Sellers | Typical Impact Horizon |  
| :--- | :--- | :--- | :--- | :--- | :--- |  
| \*\*CAT-1\*\* | \*\*Macro Policy\*\* | Enacted tariffs (e.g., Oct 2025 100% China tariff), emergency Fed rate hike/cut, sudden sovereign capital controls, major sanctions. | Fed speakers giving routine speeches; pundits debating future inflation. | Multi-asset macro funds, leveraged perp longs, risk-parity portfolios. | 1 – 14 days |  
| \*\*CAT-2\*\* | \*\*Regulation & Enforcement\*\* | SEC/DOJ lawsuit against a top-3 exchange, court ruling blocking spot ETFs, emergency sovereign ban on crypto banking rails. | Politicians making campaign comments; draft bills with no committee vote. | US/regional retail, institutional compliance desks, spot ETF redemptions. | 3 – 30 days |  
| \*\*CAT-3\*\* | \*\*Market Infrastructure & Solvency\*\* | Top-tier exchange withdrawal halt/hack, custodian insolvency, major stablecoin depeg (\>2%), corporate BTC treasury 8-K announcing forced BTC sales or margin call. | Routine scheduled exchange maintenance; unverified "exchange is insolvent" X rumors. | Trapped exchange users, corporate treasury hedgers, cascading margin calls. | 2 – 21 days |  
| \*\*CAT-4\*\* | \*\*Cryptography & Protocol Risk\*\* | Official NSA/CISA advisory on encryption threats backed by major AI/tech labs; confirmed Bitcoin Core consensus/inflation bug (CVE). | Academic papers with no practical exploit; sci-fi quantum threads on X. | Institutional custodians, ETF holders, long-term cold-storage holders. | 2 – 14 days \*(longer if unpatched)\* |  
| \*\*CAT-5\*\* | \*\*Geopolitics\*\* | Direct military escalation between major powers, state-level seizure of mining/exchange infrastructure, sudden war-driven energy shock. | Routine diplomatic tensions; unconfirmed battlefield rumors on social media. | Global risk-off funds, leveraged weekend futures traders. | 1 – 7 days |  
| \*\*CAT-6\*\* | \*\*On-Chain Supply Overhang\*\* | Confirmed \`txid\` moving thousands of BTC from US/sovereign government wallets or dormant 2009–2010 Satoshi-era wallets directly to exchange deposit addresses. | Routine exchange internal wallet reshuffling; small whale transfers under $100M. | Spot front-runners, momentum algos, leveraged longs. | 12 hours – 5 days |  
  
\---  
  
\#\# 4. Stage 4 Filter: Novelty & Echo Suppression (\`ENS\` 0–100)  
  
During a crisis, hundreds of X accounts and news outlets repost the same headline with different wording. Every event is assigned an \*\*Event Novelty Score (\`ENS\`)\*\* against all events logged in the past \*\*24 hours\*\*:  
  
\* \*\*\`ENS = 100\` (New Catalyst):\*\* First verified occurrence of a distinct event. \*\*Process normally.\*\*  
\* \*\*\`ENS = 50–99\` (Material Escalation):\*\* A previously logged event receives a \*new, concrete escalation\*—for example, a \`HARD\_THREAT\` upgrades to a \`HARD\_ACT\`, a second Tier-1 agency/company joins the statement, or a major clarification reverses the narrative (e.g., the Dec 7, 2026 Anthropic/OpenAI reassurance). \*\*Process as an Update.\*\*  
\* \*\*\`ENS = 0–49\` (Syndicated Echo):\*\* Commentary, quote-tweets, summaries, or secondary articles repeating an event already logged within 24 hours with no new primary facts. \*\*SUPPRESS SILENTLY.\*\*  
  
\---  
  
\#\# 5. The Skeptical Verifier Gate & Latency Hygiene  
  
When the Fast Scout (Grok Bot) flags a \`YELLOW\` or \`RED\` candidate, the \*\*Skeptical Verifier (Gemini Task)\*\* executes this mandatory 4-point audit before any human spot decision is made:  
  
1\. \*\*Strict Isolation (Anti-Sycophancy):\*\* The Verifier receives \*only\* the raw headline, primary URL, and timestamps—never the Scout's emotional commentary. Its explicit mandate is to \*\*try to disprove the alarm\*\* as a fakeout or overreaction.  
2\. \*\*"What Was \*Not\* Said" Audit:\*\* Read the exact primary-source text and explicitly extract caveats, denials, or scope limits (e.g., \*"no immediate public threat"\*, \*"does not affect post-quantum standards"\*, \*"theoretical only"\*).  
3\. \*\*Dual-Timestamp Latency Check:\*\* Record both \`publish\_time\` (when the primary source went live) and \`collection\_time\` (when the radar caught it) in \*\*UTC and MYT (UTC+8)\*\*.  
 \* If \`collection\_time - publish\_time \> 45 minutes\`, tag the brief \*\*\`LATE\_ALARM\_RISK\`\*\*.  
 \* If BTC has already dropped \*\*more than 5%\*\* since \`publish\_time\`, force a fresh \*\*Priced-In (\`-1\` to \`+1\`)\*\* check to avoid panic-selling the bottom of the first wave.  
4\. \*\*Zero-Fabrication Rule:\*\* If the primary URL cannot be fetched or verified, output \`VERIFICATION\_UNAVAILABLE\` and cap the alert at \*\*Level 1 (Watch)\*\*. Never guess or fill in missing facts.��B
�B�B# Document 2: Catalyst Taxonomy & Verification Rulebook (v1.0)

**Project:** Event & Catalyst Intelligence (Part 2 Storm Radar) 
**Parent Charter:** Document 1 — Final Master Charter (v1.0) 
**Purpose:** Deterministic classification, primary-source verification, and noise suppression rules for AI agents (Grok Bot Scout & Gemini Task Verifier) 
**Date Frozen:** December 7, 2026 

---

## 1. Stage 1 Filter: Hard News vs. Soft News (`NEWS_TYPE`)

Every incoming item must be tagged with a strict `NEWS_TYPE` before any scoring occurs. This combines RavenPack’s Hard/Soft split with the Federal Reserve GPR Index’s **Threats vs. Acts** framework.

| `NEWS_TYPE` Tag | Definition | Maximum Allowed Alert Level | Operational Rule |
| :--- | :--- | :--- | :--- |
| **`HARD_ACT`** | Concrete, verifiable institutional action: enacted policy, official `.gov` directive, signed corporate filing, confirmed exchange halt, or verified on-chain transfer. | **RED (Action)** | Passes immediately to Stage 2 & Stage 3. |
| **`HARD_THREAT`** | Verifiable official warning, proposed tariff, theoretical research paper from a Tier-1 lab, or unexecuted policy threat from a head of state/agency. | **YELLOW (Watch)** | Log and monitor. **Cannot** trigger a full spot exit alone unless upgraded to `HARD_ACT` or paired with extreme `-1` complacency. |
| **`SOFT_CHATTER`** | Influencer threads, analyst price targets, anonymous X accounts, unverified screenshots, podcast clips, or recycled summaries. | **GREEN (Silent)** | **HARD VETO.** Pipeline terminates immediately; no alert sent. |

---

## 2. Stage 2 Filter: Entity Resolution & Primary-Source Whitelist

Do not trigger alerts on keyword matching (e.g., `"Bitcoin" + "crash"`). The AI must resolve **who** is acting (`ACTOR`) and verify the claim against the **Primary-Source Whitelist**.

### Actor Authority Tiers
* **Tier 1 — Primary Authority (Credibility 8–10):** Direct sovereign, regulatory, central bank, cybersecurity, or corporate primary sources.
* **Tier 2 — Corroborated Wire / On-Chain (Credibility 5–7):** At least two independent major financial wires (e.g., Reuters, Bloomberg, WSJ, FT) citing a named official, OR a verifiable public blockchain transaction hash / Arkham entity alert.
* **Tier 3 — Unverified / Blocked (Credibility 0–4):** Single anonymous X account, "sources say" crypto blogs without primary links, or sensationalist engagement-farming accounts. **Hard Veto applies.**

### Primary-Source Whitelist (By Domain)

| Domain | Approved Primary Sources |
| :--- | :--- |
| **Central Banks & Macro** | Federal Reserve (`federalreserve.gov`), US Treasury (`home.treasury.gov`), White House (`whitehouse.gov`), ECB, Bank of Japan, BLS / BEA official releases. |
| **Cyber & Cryptography** | NSA (`nsa.gov`), CISA (`cisa.gov`), NIST (`nist.gov`), Office of the National Cyber Director (ONCD), official security blogs/statements from OpenAI, Anthropic, Google, Apple, Microsoft, Cloudflare, Bitcoin Core mailing list. |
| **Regulation & Legal** | SEC (`sec.gov`, EDGAR filings), CFTC (`cftc.gov`), DOJ (`justice.gov`), federal court dockets (PACER), major sovereign financial regulators (FCA, MAS, SFC). |
| **Market Infrastructure** | Official status pages and corporate press rooms of major spot ETF issuers (BlackRock/iShares, Fidelity, Bitwise), custodians (Coinbase Custody), and top-tier exchanges (Binance, Coinbase, Kraken, OKX), plus SEC 8-K filings for corporate BTC treasuries. |
| **On-Chain Supply** | Verifiable Bitcoin block explorer transaction hashes (`txid`) corroborated by labeled entity trackers (e.g., Arkham Intelligence) for sovereign or Satoshi-era wallets. |

---

## 3. Stage 3 Filter: The 6-Category Bitcoin Event Taxonomy

Every `HARD_ACT` or `HARD_THREAT` must be assigned to exactly one primary category. Anything outside these six categories is ignored.

| ID | Category | Real "Spark" (`HARD_ACT` Examples) | "Smoke" (Ignore / `SOFT_CHATTER`) | Primary Forced Sellers | Typical Impact Horizon |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CAT-1** | **Macro Policy** | Enacted tariffs (e.g., Oct 2025 100% China tariff), emergency Fed rate hike/cut, sudden sovereign capital controls, major sanctions. | Fed speakers giving routine speeches; pundits debating future inflation. | Multi-asset macro funds, leveraged perp longs, risk-parity portfolios. | 1 – 14 days |
| **CAT-2** | **Regulation & Enforcement** | SEC/DOJ lawsuit against a top-3 exchange, court ruling blocking spot ETFs, emergency sovereign ban on crypto banking rails. | Politicians making campaign comments; draft bills with no committee vote. | US/regional retail, institutional compliance desks, spot ETF redemptions. | 3 – 30 days |
| **CAT-3** | **Market Infrastructure & Solvency** | Top-tier exchange withdrawal halt/hack, custodian insolvency, major stablecoin depeg (>2%), corporate BTC treasury 8-K announcing forced BTC sales or margin call. | Routine scheduled exchange maintenance; unverified "exchange is insolvent" X rumors. | Trapped exchange users, corporate treasury hedgers, cascading margin calls. | 2 – 21 days |
| **CAT-4** | **Cryptography & Protocol Risk** | Official NSA/CISA advisory on encryption threats backed by major AI/tech labs; confirmed Bitcoin Core consensus/inflation bug (CVE). | Academic papers with no practical exploit; sci-fi quantum threads on X. | Institutional custodians, ETF holders, long-term cold-storage holders. | 2 – 14 days *(longer if unpatched)* |
| **CAT-5** | **Geopolitics** | Direct military escalation between major powers, state-level seizure of mining/exchange infrastructure, sudden war-driven energy shock. | Routine diplomatic tensions; unconfirmed battlefield rumors on social media. | Global risk-off funds, leveraged weekend futures traders. | 1 – 7 days |
| **CAT-6** | **On-Chain Supply Overhang** | Confirmed `txid` moving thousands of BTC from US/sovereign government wallets or dormant 2009–2010 Satoshi-era wallets directly to exchange deposit addresses. | Routine exchange internal wallet reshuffling; small whale transfers under $100M. | Spot front-runners, momentum algos, leveraged longs. | 12 hours – 5 days |

---

## 4. Stage 4 Filter: Novelty & Echo Suppression (`ENS` 0–100)

During a crisis, hundreds of X accounts and news outlets repost the same headline with different wording. Every event is assigned an **Event Novelty Score (`ENS`)** against all events logged in the past **24 hours**:

* **`ENS = 100` (New Catalyst):** First verified occurrence of a distinct event. **Process normally.**
* **`ENS = 50–99` (Material Escalation):** A previously logged event receives a *new, concrete escalation*—for example, a `HARD_THREAT` upgrades to a `HARD_ACT`, a second Tier-1 agency/company joins the statement, or a major clarification reverses the narrative (e.g., the Dec 7, 2026 Anthropic/OpenAI reassurance). **Process as an Update.**
* **`ENS = 0–49` (Syndicated Echo):** Commentary, quote-tweets, summaries, or secondary articles repeating an event already logged within 24 hours with no new primary facts. **SUPPRESS SILENTLY.**

---

## 5. The Skeptical Verifier Gate & Latency Hygiene

When the Fast Scout (Grok Bot) flags a `YELLOW` or `RED` candidate, the **Skeptical Verifier (Gemini Task)** executes this mandatory 4-point audit before any human spot decision is made:

1. **Strict Isolation (Anti-Sycophancy):** The Verifier receives *only* the raw headline, primary URL, and timestamps—never the Scout's emotional commentary. Its explicit mandate is to **try to disprove the alarm** as a fakeout or overreaction.
2. **"What Was *Not* Said" Audit:** Read the exact primary-source text and explicitly extract caveats, denials, or scope limits (e.g., *"no immediate public threat"*, *"does not affect post-quantum standards"*, *"theoretical only"*).
3. **Dual-Timestamp Latency Check:** Record both `publish_time` (when the primary source went live) and `collection_time` (when the radar caught it) in **UTC and MYT (UTC+8)**.
 * If `collection_time - publish_time > 45 minutes`, tag the brief **`LATE_ALARM_RISK`**.
 * If BTC has already dropped **more than 5%** since `publish_time`, force a fresh **Priced-In (`-1` to `+1`)** check to avoid panic-selling the bottom of the first wave.
4. **Zero-Fabrication Rule:** If the primary URL cannot be fetched or verified, output `VERIFICATION_UNAVAILABLE` and cap the alert at **Level 1 (Watch)**. Never guess or fill in missing facts.��t��p
!1tKe-AnhmDCPaIZ3EEEHs4JqpYdX-hZXL 
"DEgsI2Kjb2AYQ0LenNBohMXRLZS1BbmhtRENQYUlaM0VFRUhzNEpxcFlkWC1oWlhMIAE=�"8
6"2
!1tKe-AnhmDCPaIZ3EEEHs4JqpYdX-hZXLtext/markdown0