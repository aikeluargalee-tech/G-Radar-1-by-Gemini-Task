# G-Radar-1-by-Gemini-Task

**Event & Catalyst Intelligence (Part 2 Storm Radar)** — Standalone, cloud-hosted exogenous shock radar and adversarial verification system for unleveraged spot BTC/USDT inventory protection and asymmetric rotation (`Asia/Kuala_Lumpur`, MYT / UTC+8).

---

## 1. Architecture & System Boundaries

- **Core Role:** Part 2 exogenous shock radar ("Storm Radar") paired with a one-way read-only bridge to `G-DESK 1` (`G-LEVELS` `LATEST` tab) for Part 1 fragility checks (`chg_7d_pct`, `funding_8h_pct`, `oi_usd`, `etf_net_flow_usd_m_1d`).
- **Strict Separation:** Never writes to `G-DESK 1` or `G-LEVELS`. All trial telemetry lives exclusively in `R-LOG` (`CATALYST_LOG`, `ENS_24H`, `SCORECARD`).
- **Anti-Sycophancy Isolation:** Layer 1 Fast Scout (Grok Bot / OpenBot / standalone Topic Monitor) runs externally and passes only stripped, fact-only `[BTC-SCOUT-ALERT]` blocks to Layer 2 Skeptical Verifier (`g-radar-1`).
- **Zero Fabrication:** Never estimates, interpolates, or approximates prices, funding rates, ETF flows, timestamps, or URLs.

---

## 2. Repository Contents

| File | Purpose |
| :--- | :--- |
| `README.md` | Repository overview, operational laws, and quick-start restore guide. |
| `README_RESTORE_G_RADAR_1.md` | Full disaster-recovery runbook for rebuilding `G-RADAR 1` Drive folder, `R-LOG` sheet, and Gemini skill. |
| `manifest.json` | Machine-readable snapshot metadata (`v1.0`, `2026-12-07`), workspace links, and locked-in operational decisions. |
| `g-radar-1-SKILL.md` | Complete Gemini Chat skill definition (`g-radar-1`) including the 7-item `Run` quick-action menu. |
| `doc_1_final_master_charter_v1_0.md` | Document 1: Core thesis, staged action protocol, failure modes, and 20-alarm falsifiability rule. |
| `doc_2_catalyst_taxonomy_verification_rulebook_v1_0.md` | Document 2: `NEWS_TYPE`, primary-source whitelist, 6 categories (`CAT-1`–`CAT-6`), `ENS` novelty, Skeptical Verifier gate. |
| `doc_3_the_20_alarm_falsifiability_log_spec_v1_0.md` | Document 3: 22-column CSV schema, counterfactual BTC delta math (`c = 0.0010`), and 4 Hard Pass/Fail Gates. |
| `doc_4_operational_runbook_ai_prompts_v1_1.md` | Document 4: Copy-paste prompts for Routine 1 (Fast Scout), Routine 2 (Skeptical Verifier), Routine 3 (Weekly Macro Weather Map), and human execution checklist. |
| `R-LOG_CATALYST_LOG.csv` | Raw 22-column header snapshot for `R-LOG` -> `CATALYST_LOG`. |
| `R-LOG_ENS_24H.csv` | Raw 7-column header snapshot for `R-LOG` -> `ENS_24H`. |
| `R-LOG_SCORECARD_SPEC.json` | Formula specification and 4-Gate thresholds (`N = 20`) for `R-LOG` -> `SCORECARD`. |

---

## 3. Quick-Action Commands (`g-radar-1`)

Type **`Run`** inside a `G-RADAR 1` session to open the 7-item menu:
1. **Routine 2 (Live Skeptical Verifier)** — Audit a `[BTC-SCOUT-ALERT]` block and append pre-locked Columns 1–16 to `R-LOG`.
2. **Routine 2 (Dry Run)** — Run the full adversarial audit without writing to `R-LOG`.
3. **Routine 3 (Weekly Macro Weather Map)** — Sunday 09:00 MYT sweep of BlackRock BGRI, Fed GPR, and next-7-days Tier-1 catalysts.
4. **Update Alarm Outcome** — Record execution, `reentry_price`, and `failure_mode_tag` (`A01`–`A20`).
5. **Fill 24h / 72h / 7d Prices** — Backfill post-alert spot prices.
6. **Show `R-LOG` Scorecard** — Check current trial progress (`N` of 20), Cumulative Net BTC Edge, Profit Factor, and 4-Gate standings.
7. **Show Active `ENS_24H` Events** — Inspect events within the rolling 24-hour novelty window.

---

## 4. Disaster Restore

See [`README_RESTORE_G_RADAR_1.md`](README_RESTORE_G_RADAR_1.md) for step-by-step instructions to recreate the Google Drive folder, `R-LOG` 3-tab spreadsheet, and `g-radar-1` Gemini skill from these files.
