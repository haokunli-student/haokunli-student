# Haokun LI — Quantitative Finance Research & Risk Engineering

BSc in **AI, Data & Management Sciences (AIDAMS)** — *CentraleSupélec & ESSEC Business School* (Paris)

> **Interactive Portfolio Showcase Portal:** [`quant-alpha-risk-suite`](https://github.com/haokunli-student/quant-alpha-risk-suite) · Web Frontend (GitHub Pages): `https://haokunli-student.github.io/quant-alpha-risk-suite/`

I build transparent, leak-free quantitative research and portfolio risk systems in Python. Every public project below is **100% reproducible on public market data**, guarded by **automated anti-lookahead unit tests (`pytest` CI)**, and audited honestly for **transaction costs, turnover friction, and model limitations**.

---

## Quantitative Finance Research & Risk Suite

The three flagship repositories form an end-to-end institutional buy-side workflow: **Signal Discovery → Factor Neutralization → Regime & Crisis Risk Management**.

```mermaid
flowchart LR
    A["1. Upstream ML Alpha<br/>cross-sectional-ml-alpha-lab<br/>Purged Walk-Forward CV<br/>Ridge / LGBM / XGBoost + EMA-4"] --> B["2. Factor Neutralization<br/>ff-factor-neutralization-audit<br/>51-Yr Rolling OOS (1975–2026)<br/>FF5 Orthogonal Projection + Cost Audit"]
    B --> C["3. Portfolio & Crisis Risk<br/>multi-asset-risk-studio<br/>Causal 2-State Gaussian HMM<br/>2008 / 2020 / 2022 Stress-Testing"]
```

| Stage | Repository | Plain-English Goal | Key Verified Findings (OOS) | Engineering & Verification |
| :--- | :--- | :--- | :--- | :--- |
| **1. Predict** | [**`cross-sectional-ml-alpha-lab`**](https://github.com/haokunli-student/cross-sectional-ml-alpha-lab) | Rank liquid ETFs with ML without overfitting or getting wiped out by trading fees | Raw ensemble (`+0.0473` RankIC) fell to `-0.17` Sharpe at `10 bps` (`1,970%` turnover); causal **EMA-4 smoothing** halved turnover to `1,007%`, cut `10 bps` MaxDD (`-32.5%` → `-19.9%`), and restored positive net Sharpe (`+0.05`) | Purged & embargoed walk-forward CV (`885` weeks, 2010–2026), `7` `pytest` invariants + GitHub Actions CI |
| **2. Neutralize** | [**`ff-factor-neutralization-audit`**](https://github.com/haokunli-student/ff-factor-neutralization-audit) | Strip out hidden market/style bets and test whether volatility scaling survives real fees | FF5 beta neutralization cut MaxDD from `-29.01%` to `-20.69%` and raised HAC alpha t-stat (`3.69` → `3.88`); naive vol-targeting (`478.3%` turnover) degraded Sharpe from `0.402` to `0.204` at `20 bps` | `54`-fold rolling OOS (`1975–2026`), strict `t-2` lag & embargo tests, drift-adjusted turnover |
| **3. Protect** | [**`multi-asset-risk-studio`**](https://github.com/haokunli-student/multi-asset-risk-studio) | Detect market crashes faster than rolling VaR and stress-test real ETF portfolios | Pure-NumPy causal 2-state HMM improved 95% VaR breach calibration from `6.72%` to `5.05%` (target `5.00%`) and cut 2022 rate-shock warning lag from `28` to `3` days; fixed SLSQP scaling bug (`Min-Var` Sharpe `0.91`, MaxDD `-16.93%`) | `5,028` trading days (2007–2026), interactive Streamlit dashboard, prefix-causality `pytest` CI |

*Additional Live Production Work (Private Repo):* Automated weekly cross-sectional ML pipeline on **Numerai Classic v6.0** (`HAOKUN_LI`, 1,039 features, 5-target LightGBM ensemble, embargoed `NCORR/NBMC` selection, and diagnostics leakage auditing).

---

## Visual Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>1. ML Signal Decay & Turnover-Cost Frontier</strong><br/>
      <img src="https://raw.githubusercontent.com/haokunli-student/cross-sectional-ml-alpha-lab/main/assets/turnover_cost_frontier.png" alt="Turnover and Cost Frontier" />
    </td>
    <td width="50%" valign="top">
      <strong>2. 51-Year FF5 Neutralization & Cost Audit</strong><br/>
      <img src="https://raw.githubusercontent.com/haokunli-student/ff-factor-neutralization-audit/main/assets/oos_audit_summary.png" alt="FF5 OOS Audit Summary" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>3. Causal Gaussian HMM Regime Detection & VaR Breaches (2007–2026)</strong><br/>
      <img src="https://raw.githubusercontent.com/haokunli-student/multi-asset-risk-studio/main/assets/var_breaches_hmm.png" alt="Causal HMM vs Rolling VaR" />
    </td>
  </tr>
</table>

---

## Core Engineering Discipline
- **Zero Lookahead Bias**: Every feature, factor beta, covariance matrix, and HMM state probability is strictly causal and regression-tested via future-data mutation assertions.
- **Cost & Turnover Realism**: Strategies are evaluated across `0 / 5 / 10 / 20 bps` transaction-cost ladders using drift-adjusted turnover, explicitly reporting when friction breaks a naive model.
- **Reproducible Open Source**: Clean modular Python (`numpy`, `pandas`, `scipy`, `scikit-learn`, `lightgbm`, `xgboost`, `plotly`, `streamlit`), MIT licensed, with automated CI checks.
