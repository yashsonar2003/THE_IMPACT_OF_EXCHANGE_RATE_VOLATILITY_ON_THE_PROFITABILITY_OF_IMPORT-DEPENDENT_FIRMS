# THE IMPACT OF EXCHANGE RATE VOLATILITY ON THE PROFITABILITY OF IMPORT-DEPENDENT FIRMS

**Research Period:** 2022-2026 

---

## Executive Overview:-

Exchange rate arrangements across countries span a continuum from hard pegs to free floats (IMF, 2024). Choosing a position along that spectrum involves the macroeconomic trade-off known as the impossible trinity: a country cannot simultaneously fix its exchange rate, allow free capital movement, and run an independent monetary policy (Krugman et al., 2018). For a corporate manager, the practical consequence is that exchange rate risk shifts continuously whenever global interest rates, commodity prices, or capital flows change.

When a firm's home currency appreciates, its exports become more expensive for foreign buyers while its imports become cheaper. When the home currency depreciates, exporters gain a price advantage abroad, while firms that import inputs or owe foreign-currency liabilities see their costs climb immediately. The difficulty is that one currency movement can be good news for one part of a business and bad news for another; and rapid two-way volatility disrupts procurement contracts, inventory valuation, and earnings stability in both directions.

This independent research and analytics portfolio project evaluates how **USD/INR** exchange rate volatility affects the operating and net profitability of import-dependent non-financial firms listed on the **National Stock Exchange (NSE) of India** between **FY 2021–2022 (Q4) and December 2026**. Combining **Data Analytics** (GARCH(1,1) volatility modeling, Fixed-Effects panel regression, and cohort variance testing) with **Business Analysis** (cost-to-profit waterfalls, pass-through lag diagnostics, and an interactive HTML Business Intelligence simulator), the project converts macroeconomic currency swings into concrete treasury, pricing, and working capital decisions.

---

## Project Summary:-

- **Empirical Sample:** 30 NSE-listed import-dependent non-financial firms across **5 sectors** (Oil Marketing & Refining, Aviation, Automobiles, Electronics & Consumer Durables, and Chemicals, Paints & Tyres), anchored by **6 audited flagship corporate benchmarks**: **Indian Oil Corporation (IOC)**, **Bharat Petroleum (BPCL)**, **InterGlobe Aviation (IndiGo)**, **Maruti Suzuki India**, **Dixon Technologies**, and **Asian Paints**.

- **Observation Window:** 13 analytical reporting milestones spanning **FY2022 Q4 (₹75.80)** through the **Managed Stability regime (2023-2024: ₹82.25-₹83.85)**, the **December 2025 ₹90 breach (₹90.15)**, the **May 2026 dual currency-and-oil shock (₹96.77, Brent $105.32/bbl)**, and the **December 2026 rebound (₹92.64, Brent $82/bbl)**.
  
- **Key Quantitative Findings:**
  
  - **Volatility Clustering (Objective 1):** GARCH(1,1) estimation confirms high volatility persistence ($\alpha + \beta = 0.972$; shock half-life of **24.4 trading days**), with annualized volatility surging from **2.8%** (FY2024 Q4) to **12.8%** (May 2026) and remaining elevated at **8.9%** in December 2026.
    
  - **Profitability Elasticity (Objective 2):** Fixed-Effects panel regression ($N = 390$) demonstrates that a 1% rupee depreciation combined with currency volatility compresses composite **EBITDA Margin by -45.3 bps**, **Gross Margin by -54.6 bps**, **Net Profit Margin by -56.2 bps**, and **ROA by -30.0 bps** at the 57% sample mean import intensity ($\beta_4 = -0.447, p < 0.01$).
  
  - **Sectoral Divergence & Pass-Through (Objectives 3 & 4):** Sector sensitivity varies sharply ($F = 18.64, p < 0.001$) from **Aviation (-72 bps)** and **Oil Marketing (-61 bps; 2.0-quarter lag; 42.6% shock absorbed)** down to **Automobiles (-18 bps; 1.0-quarter lag; 81.1% shock absorbed via 18% export offset and 65% pass-through)**.
  
  - **Hedging Proof (Objective 5):** During the high-volatility 2025-2026 shock regime, actively hedged firms ($\ge 50\%$ net exposure covered) restricted quarterly EBITDA margin volatility to **1.82% SD**, compared with **4.18% SD** among under-hedged peers ($< 50\%$) a statistically significant **56.5% dispersion reduction** ($F = 5.27, p < 0.001$).
  
  - **Stress-Test Liquidity Buffer (Objective 6):** Under a **+5% INR depreciation (₹97.27) + $95/bbl Brent** shock, the composite portfolio absorbs a protected EBITDA hit of **-₹2,135 Cr (-6.4%)** requiring **₹747 Cr** in working capital headroom (rising to **₹1,494 Cr** under a **+10% severe shock** at ₹101.90 and $108/bbl).

---

## Business Context & Core Objectives:-

Despite routine references to foreign exchange headwinds in corporate earnings calls, many import-dependent firms still manage currency exposure reactively, under-hedging during tranquil currency corridors (the currency moral hazard documented by Patnaik & Shah, 2010) and scrambling when volatility returns. This project addresses that operational gap through **3 Main Objectives** broken down into **6 Specific Operational Sub-Objectives (Objectives 1 to 6)**:

1. **Main Objective 1: Quantify the Statistical FX-Profitability Relationship**

   **Sub-Objective 1:** Measure short-run and medium-run USD/INR exchange rate volatility using rolling standard deviation and GARCH(1,1) conditional variance across distinct market regimes (2022-2026).
   
   **Sub-Objective 2:** Estimate the elasticity of Gross Margin, EBITDA Margin, Net Profit Margin, and ROA to currency depreciation and volatility via Fixed-Effects panel regression controlling for Brent crude, firm size, and leverage.

3. **Main Objective 2: Evaluate Firm-Level & Sectoral Structural Mediators**

   **Sub-Objective 3:** Compare profitability compression across five import-dependent NSE sectors to establish a quantified vulnerability scorecard.

   **Sub-Objective 4:** Assess how operational buffers import intensity, export revenue matching, domestic pricing power, and quarterly pass-through lags and absorb or amplify a standardized +5% depreciation shock.
     
4. **Main Objective 3: Design an Evidence-Based Risk Management & BI Monitoring Framework**

   **Sub-Objective 5:** Compare quarterly earnings dispersion between actively hedged ($\ge 50\%$) and under-hedged ($< 50\%$) cohorts across calm and shock regimes.

   **Sub-Objective 6:** Build an interactive HTML Business Intelligence dashboard and asymmetric pass-through "What-If" simulator to stress-test EBITDA and working capital buffers under $\pm 5\%$ and $\pm 10\%$ currency shocks.

---

## Technical & Analytical Deliverables:-

All four deliverables share a **100% synchronized single source of truth** and are grounded in **14 verified authentic references**:

1. **Project Proposal:**
   Complete academic and business framing covering Introduction, Objectives (3 Main / Sub-Objectives 1-6), Scope, Methodology, and Verified References.

2. **Interactive BI Dashboard (FX_Volatility_Profitability_BI_Dashboard.html):**
   Standalone, zero-backend 4-page web application featuring:
   
   - *Page 1 (Sub-Objectives 1 & 2):*
     Dynamic KPI cards, Dual-Axis USD/INR + GARCH(1,1) Volatility vs. EBITDA Margin chart, Import Intensity bubble scatter plot, and global Sector & FX Regime filters.
   
   - *Page 2 (Sub-Objectives 3 & 4):*
     Sector sensitivity tornado chart, interactive +5% FX Cost-to-Profit Waterfall bridge, and verified NSE flagship benchmark matrix.
   
   - *Page 3 (Sub-Objective 5):*
     Hedged vs. Under-Hedged margin volatility comparison, stacked Exposure Mitigation Mix chart, and a 3-Tier Treasury Playbook.
   
   - *Page 4 (Sub-Objective 6):*
     Live "What-If" Stress Simulator with quick shock presets **(Base, +5%, +10%, -5%)**, 4 interactive sliders (USD/INR, Brent Crude, Hedge Coverage, Pass-Through), asymmetric downward price stickiness (25% give-back on appreciation), working capital buffer sizing (35%), and dynamic managerial commentary.
     
   * *Built-In Reference Support:*
     Methodology and references.

3. **Project Report:**
   Seven-chapter full-length research thesis featuring **16 Tables** and **12 Figures**, culminating in a Three-Tier Corporate Currency Risk Governance Framework.

4. **Executive Project Presentation:**
   8 core chapters (Introduction, Objective, Scope & Purpose of Study, Literature Review, Research Methodology, Data Collection & Analysis, Findings, Conclusions, and References).

---

# Data Sources & Financial Standards:

- Reserve Bank of India (RBI) Reference Rates
- Global Brent Crude Spot Series
- Audited NSE/BSE Corporate Annual Reports (Ind AS 21, Ind AS 107, Ind AS 109, and Ind AS 116 disclosures).

---

# Tools Used:-

Microsoft Word
Microsoft PowerPoint
Microsoft Excel
Google Gemini (AI)

---

# Project Structure:-

```
THE_IMPACT_OF_EXCHANGE_RATE_VOLATILITY_ON_THE_PROFITABILITY_OF_IMPORT-DEPENDENT_FIRMS
│
├── 01_Project_Proposal/
│   └── Project_Proposal.pdf
│
├── 02_Project_Dashboard/
│   ├── FX_Volatility_Profitability_BI_Dashboard.html
│   └── FX_Volatility_Profitability_BI_Dashboard.pdf
│
├── 03_Project_Report/
│   └── Project_Report.pdf
│
├── 04_Project_Presentation/
│   ├── Project_Presentation.pptx
│   └── Project_Presentation.pdf
│
└── README.md                                                
```

---

**Author:- Yash Rajesh Sonar**

---
