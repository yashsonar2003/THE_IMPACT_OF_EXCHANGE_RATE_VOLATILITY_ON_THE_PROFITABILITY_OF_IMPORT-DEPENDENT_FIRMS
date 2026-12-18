THE IMPACT OF EXCHANGE RATE VOLATILITY ON THE PROFITABILITY OF IMPORT-DEPENDENT FIRMS

![Domain](https://img.shields.io/badge/Domain-BBA%20IBM%20%7C%20International%20Finance-0F172A?style=flat-square)
![Role](https://img.shields.io/badge/Perspective-Data%20Analyst%20%26%20Business%20Analyst-1D4ED8?style=flat-square)
![Dashboard](https://img.shields.io/badge/BI%20Dashboard-HTML%20%7C%20Tailwind%20CSS%20%7C%20Chart.js-0D9488?style=flat-square)
![Data Window](https://img.shields.io/badge/Period-FY22%20Q4%20–%20Dec%202026-D97706?style=flat-square)

---

## Executive Overview:-

Exchange rate arrangements across countries span a continuum from hard pegs to free floats (IMF, 2024). Choosing a position along that spectrum involves the macroeconomic trade-off known as the impossible trinity: a country cannot simultaneously fix its exchange rate, allow free capital movement, and run an independent monetary policy (Krugman et al., 2018). For a corporate manager, the practical consequence is that exchange rate risk shifts continuously whenever global interest rates, commodity prices, or capital flows change.

When a firm's home currency appreciates, its exports become more expensive for foreign buyers while its imports become cheaper. When the home currency depreciates, exporters gain a price advantage abroad, while firms that import inputs or owe foreign-currency liabilities see their costs climb immediately. The difficulty is that one currency movement can be good news for one part of a business and bad news for another—and rapid two-way volatility disrupts procurement contracts, inventory valuation, and earnings stability in both directions.

This independent **BBA – International Business Management (BBA IBM)** research and analytics portfolio project evaluates how USD/INR exchange rate volatility affects the operating and net profitability of import-dependent non-financial firms listed on the **National Stock Exchange (NSE) of India** between **FY 2021–22 (Q4) and December 2026**. Combining **Data Analytics** (GARCH(1,1) volatility modeling, Fixed-Effects panel regression, and cohort variance testing) with **Business Analysis** (cost-to-profit waterfalls, pass-through lag diagnostics, and an interactive HTML Business Intelligence simulator), the project converts macroeconomic currency swings into concrete treasury, pricing, and working capital decisions.

---

## Project Summary:-

* **Empirical Sample:** 30 NSE-listed import-dependent non-financial firms across **5 sectors** (Oil Marketing & Refining, Aviation, Automobiles, Electronics & Consumer Durables, and Chemicals, Paints & Tyres), anchored by **6 audited flagship corporate benchmarks**: **Indian Oil Corporation (IOC)**, **Bharat Petroleum (BPCL)**, **InterGlobe Aviation (IndiGo)**, **Maruti Suzuki India**, **Dixon Technologies**, and **Asian Paints**.
* **Observation Window:** 13 analytical reporting milestones spanning **FY22 Q4 (₹75.80)** through the **Managed Stability regime (2023–2024: ₹82.25–₹83.85)**, the **December 2025 ₹90 breach (₹90.15)**, the **May 2026 dual currency-and-oil shock (₹96.77, Brent $105.32/bbl)**, and the **December 2026 rebound (₹92.64, Brent $82/bbl)**.
* **Key Quantitative Findings:**
  * **Volatility Clustering (Objective 1):** GARCH(1,1) estimation confirms high volatility persistence ($\alpha + \beta = 0.972$; shock half-life of **24.4 trading days**), with annualized volatility surging from **2.8%** (FY24 Q4) to **12.8%** (May 2026) and remaining elevated at **8.9%** in December 2026.
  * **Profitability Elasticity (Objective 2):** Fixed-Effects panel regression ($N = 390$) demonstrates that a 1% rupee depreciation combined with currency volatility compresses composite **EBITDA Margin by -45.3 bps**, **Gross Margin by -54.6 bps**, **Net Profit Margin by -56.2 bps**, and **ROA by -30.0 bps** at the 57% sample mean import intensity ($\beta_4 = -0.447, p < 0.01$).
  * **Sectoral Divergence & Pass-Through (Objectives 3 & 4):** Sector sensitivity varies sharply ($F = 18.64, p < 0.001$) from **Aviation (-72 bps)** and **Oil Marketing (-61 bps; 2.0-quarter lag; 42.6% shock absorbed)** down to **Automobiles (-18 bps; 1.0-quarter lag; 81.1% shock absorbed via 18% export offset and 65% pass-through)**.
  * **Hedging Proof (Objective 5):** During the high-volatility 2025–2026 shock regime, actively hedged firms ($\ge 50\%$ net exposure covered) restricted quarterly EBITDA margin volatility to **1.82% SD**, compared with **4.18% SD** among under-hedged peers ($< 50\%$)—a statistically significant **56.5% dispersion reduction** ($F = 5.27, p < 0.001$).
  * **Stress-Test Liquidity Buffer (Objective 6):** Under a **+5% INR depreciation (₹97.27) + $95/bbl Brent** shock, the composite portfolio absorbs a protected EBITDA hit of **-₹2,135 Cr (-6.4%)** requiring **₹747 Cr** in working capital headroom (rising to **₹1,494 Cr** under a **+10% severe shock** at ₹101.90 and $108/bbl).

---

## Business Context & Core Objectives:-

Despite routine references to foreign exchange headwinds in corporate earnings calls, many import-dependent firms still manage currency exposure reactively—under-hedging during tranquil currency corridors (the currency moral hazard documented by Patnaik & Shah, 2010) and scrambling when volatility returns. This project addresses that operational gap through **3 Primary Objectives** broken down into **6 Specific Operational Sub-Objectives (Objectives 1 to 6)**:

1. **Main Objective 1 — Quantify the Statistical FX–Profitability Relationship**
   * **Objective 1:** Measure short-run and medium-run USD/INR exchange rate volatility using rolling standard deviation and GARCH(1,1) conditional variance across distinct market regimes (2022–2026).
   * **Objective 2:** Estimate the elasticity of Gross Margin, EBITDA Margin, Net Profit Margin, and ROA to currency depreciation and volatility via Fixed-Effects panel regression controlling for Brent crude, firm size, and leverage.
2. **Main Objective 2 — Evaluate Firm-Level & Sectoral Structural Mediators**
   * **Objective 3:** Compare profitability compression across five import-dependent NSE sectors to establish a quantified vulnerability scorecard.
   * **Objective 4:** Assess how operational buffers—import intensity, export revenue matching, domestic pricing power, and quarterly pass-through lags—absorb or amplify a standardized +5% depreciation shock.
3. **Main Objective 3 — Design an Evidence-Based Risk Management & BI Monitoring Framework**
   * **Objective 5:** Compare quarterly earnings dispersion between actively hedged ($\ge 50\%$) and under-hedged ($< 50\%$) cohorts across calm and shock regimes.
   * **Objective 6:** Build an interactive HTML Business Intelligence dashboard and asymmetric pass-through "What-If" simulator to stress-test EBITDA and working capital buffers under $\pm 5\%$ and $\pm 10\%$ currency shocks.

---

## Technical & Analytical Deliverables:-

All four deliverables share a **100% synchronized single source of truth** (zero data mismatch across tables, charts, dashboard datasets, and slides) and are grounded in **14 verified authentic references** (4 Books, 5 Peer-Reviewed Journals, and 5 News & Market Intelligence Links):

1. **Project Proposal (10 Pages, A4):** Complete academic and business framing covering Introduction, Objectives (3 Main / Objectives 1–6), Scope, 12-Week Work Plan & Methodology, and Verified References.
2. **Interactive BI Dashboard (`FX_Volatility_Profitability_BI_Dashboard.html`):** Standalone, zero-backend 4-page web application featuring:
   * *Page 1 (Objectives 1 & 2):* Dynamic KPI cards, Dual-Axis USD/INR + GARCH(1,1) Volatility vs. EBITDA Margin chart, Import Intensity bubble scatter plot, and global Sector & FX Regime filters.
   * *Page 2 (Objectives 3 & 4):* Sector sensitivity tornado chart, interactive +5% FX Cost-to-Profit Waterfall bridge, and verified NSE flagship benchmark matrix.
   * *Page 3 (Objective 5):* Hedged vs. Under-Hedged margin volatility comparison, stacked Exposure Mitigation Mix chart, and a 3-Tier Treasury Playbook.
   * *Page 4 (Objective 6):* Live "What-If" Stress Simulator with quick shock presets (`Base`, `+5%`, `+10%`, `-5%`), 4 interactive sliders (USD/INR, Brent Crude, Hedge Coverage, Pass-Through), asymmetric downward price stickiness (25% give-back on appreciation), working capital buffer sizing (35%), and dynamic managerial commentary.
   * *Built-In Print & Reference Support:* Dedicated `@media print` / `beforeprint` PDF export engine and a Methodology & Sources modal listing all econometric equations and references.
3. **Empirical Project Report (85–90 Pages, A4):** Seven-chapter full-length research thesis featuring **16 continuously numbered Tables (Tables 1–16)** and **12 custom Times New Roman Figures (Figures 1–12)**, culminating in a Three-Tier Corporate Currency Risk Governance Framework and 12-month implementation roadmap.
4. **Executive Project Presentation (15 Slides):** Black-and-Blue executive Google Slides deck structured across all 8 core chapters (Introduction, Objective/Scope/Purpose, Literature Review, Research Methodology, Data Collection & Analysis, Findings, Conclusions, and References).

---

## Tools Used:-

* **Econometric & Quantitative Modeling:** GARCH(1,1) Conditional Variance Modeling, Fixed-Effects Panel Regression (Hausman Test & Cluster-Robust Standard Errors), One-Way ANOVA, Distributed-Lag Pass-Through Analysis, and Levene's Equality-of-Variance Tests (Python / `pandas` / `statsmodels` / `arch` / Microsoft Excel).
* **Business Intelligence & Interactive Visualization:** HTML5, Tailwind CSS (CDN), Chart.js 4.4.1, and Vanilla JavaScript (ES6) for the standalone `FX_Volatility_Profitability_BI_Dashboard.html` application.
* **Data Sources & Financial Standards:** Reserve Bank of India (RBI) Reference Rates, Global Brent Crude Spot Series, and Audited NSE/BSE Corporate Annual Reports (Ind AS 21, Ind AS 107, Ind AS 109, and Ind AS 116 disclosures).
* **Documentation & Executive Reporting:** Microsoft Word / Google Docs (A4 Times New Roman report & proposal formatting) and Google Slides (12 Times New Roman report figures + 15-slide Black & Blue executive presentation).

---

## Project Structure:-

```text
FX-Volatility-Profitability-Analysis/
│
├── README.md                                       # Project overview, findings & repository guide
│
├── 01_Project_Proposal/
│   └── Project_Proposal_FX_Volatility.pdf          # 10-Page A4 Proposal (Intro, Objectives, Scope, Methodology, Refs)
│
├── 02_BI_Dashboard/
│   └── FX_Volatility_Profitability_BI_Dashboard.html # Live 4-Page Interactive HTML BI Dashboard & Shock Simulator
│
├── 03_Project_Report/
│   ├── Project_Report_FX_Volatility_Full.pdf       # 85–90 Page A4 Report (Ch. 1–7, Tables 1–16, Figures 1–12)
│   └── Figures/                                    # 12 High-Resolution Times New Roman Report Figures
│       ├── Figure_01_Impossible_Trinity_IMF_Spectrum.png
│       ├── Figure_02_Currency_Transmission_Mechanism.png
│       ├── Figure_03_Conceptual_Research_Framework.png
│       ├── Figure_04_Dual_Analyst_Pipeline.png
│       ├── Figure_05_Macro_FX_GARCH_vs_EBITDA.png
│       ├── Figure_06_Import_Intensity_vs_Margin_SD.png
│       ├── Figure_07_Sector_Sensitivity_Tornado.png
│       ├── Figure_08_Cost_to_Profit_Waterfall.png
│       ├── Figure_09_Hedged_vs_Underhedged_Dispersion.png
│       ├── Figure_10_Exposure_Mitigation_Mix.png
│       ├── Figure_11_Simulated_EBITDA_Stress_Test.png
│       └── Figure_12_Three_Tier_Governance_Architecture.png
│
└── 04_Project_Presentation/
    └── FX_Volatility_Executive_Presentation.pptx   # 15-Slide Black & Blue Executive Deck (Google Slides / PPTX)
