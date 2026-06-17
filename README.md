# ChurnGuard Pro Enterprise: Telecom Retention

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Ensemble-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
![ROI](https://img.shields.io/badge/ROI-286%25-gold)

> **[CLICK HERE TO VIEW (ChurnGuard Pro Enterprise Proposal - Executive Slides)](./ChurnGuard_Pro_Proposal.pdf)**

## 📌 Executive Summary
**ChurnGuard Pro Enterprise** is a strategic machine learning framework designed to transition telecommunications customer retention from a generic cost center into a highly targeted, profit-generating engine. 

By deploying a **Dual-AI Architecture** (Classification for churn prediction + Regression for Customer Lifetime Value), this project proves that intelligent targeting can generate massive financial returns without increasing baseline marketing budgets.

### The Business Challenge
* **Market Saturation:** External World Bank data confirms that mobile cellular penetration has exceeded 100%. Acquiring net-new users is no longer mathematically viable; retention is survival.
* **The Financial Bleeding:** Baseline analysis revealed the company is losing **$34.4 Million annually** to churn, representing a catastrophic ~49% of total potential revenue.

### Key Financial Impact
* **286% Return on Investment (ROI):** Generated **$1.43 Million** in Net Extra Profit using a fixed $500K baseline budget.
* **Value-Driven Targeting (Pareto Principle):** Identified that the Top 20% of churning customers (VIPs) control **42.2%** of the threatened Lifetime Value ($21.6M).
* **Operational Efficiency:** Prevented ~4,600 wasted contacts (False Positives), directly saving **$69.5K** in operational costs using a mathematically optimized 65% Precision threshold.

---

## 💡 Key Behavioral Insights (EDA)
Before modeling, exploratory data analysis uncovered the exact non-linear triggers driving customer defection:
1. **The "One-Year Itch" (Hardware Decay):** Churn rates spike to **53.8%** exactly when a customer's handset device crosses the 1-year mark, aligning with contract expirations.
2. **The "Bill Shock" Threshold:** While moderate overages are tolerated, customers experiencing billing shocks (>$30 in overage revenue) defect at a highly accelerated rate of **52.6%**.
3. **The ASL Paradox:** Customers with enforced Account Spending Limits (ASL) actually churn *less* (40.9%) than unrestricted users (51.0%), as limits protect them from unexpected bill shocks.

---

## 🧠 Dual-ML Architecture

Unlike traditional models that only predict *who* will leave, ChurnGuard Pro evaluates both **Risk** and **Value**.

* **Overview of the Dual-ML Architecture:**

![Overview of the Machine](https://res.cloudinary.com/doeupyomx/image/upload/v1781724824/Flutter_Firebase_Travel_App-2026-06-02-004612_ipb4pt.png)

1.  **Phase 1: Risk Classification (Who will churn?)**
    * **Ensemble Engine:** 5-Fold Stratified Stacking utilizing `XGBoost`, `LightGBM`, and `CatBoost`.
    * **Optimization:** Out-of-Fold (OOF) blending optimized via the **Nelder-Mead** algorithm to maximize AUC.
    * **Calibration:** Decision threshold strictly calibrated using **Youden's J Statistic** to ensure mathematical fairness.
2.  **Phase 2: Value Regression (How much are they worth?)**
    * Predicts the exact Customer Lifetime Value (LTV) to distinguish between losing a high-value VIP and a low-value user.
    * Handled heavy right-skewed monetary data securely using Logarithmic Transformation (`np.log1p`).

---

## 📊 The "Level Playing Field" Financial Simulation

To isolate the model's pure mathematical value from biased marketing assumptions, we simulated a strict **Level Playing Field**:
* **Constraints:** Both the Traditional (Blind) strategy and the AI-Driven strategy were given the exact same **$500K budget** and a flat **15% save rate**.
* **Cost Assumption:** Historic industry benchmark of $15 Blended Cost Per Action (CPA).
* **Result:** The AI model out-performed the traditional strategy by targeting *True-Positive, High-LTV VIPs*, proving the financial viability of the system under worst-case scenarios.

---

## 🛡️ Risk Management & Sensitivity Analysis (Stress Testing)

Professional business intelligence requires acknowledging statistical uncertainty. We subjected our model to a rigorous stress test:
* **The Error Margin:** Our Regression model yielded a Mean Absolute Error (MAE) of **$\pm\$15.83/month** per user.
* **The Risk Envelope:** Extrapolating this variance creates an annual revenue leakage range of **$25M to $44M** around our baseline.
* **The VIP Shield:** Because we exclusively target high-value VIPs, the **$1.43M ROI is mathematically insulated** against this statistical variance. The high margin of VIPs absorbs the model's error entirely.

---

## 📂 Repository Structure

```text
ChurnGuard-Pro-Telecom-Retention/
├── 📁 data/
│   ├── 📊 Client.csv                         # Raw demographic and equipment data
│   ├── 📊 Record.rar                         # Raw usage and billing data (Compressed due to size)
│   └── 📊 API_IT.CEL.SETS...csv              # External World Bank market saturation data
├── 📄 ChurnGuard_Pro.ipynb                   # Main pipeline: EDA, Modeling, and ROI Simulation
├── 📄 ChurnGuard_Pro_Proposal.pdf            # Executive slides delivered to Matsuo Lab
└── 📄 README.md                              # Project documentation
```

---

## ⚙️ Core Technical Methodologies

* **Target Leakage Prevention**: Strict dropping of future-dependent variables (e.g., total revenue) prior to predictive modeling.
* **Robust Preprocessing**: Utilized `TargetEncoder` (applied exclusively within CV folds to prevent data leakage) instead of basic Label Encoding.
* **Domain-Specific Feature Engineering**: Created business-centric ratios such as `hardware_age_ratio`, `dropped_call_ratio`, and `overage_revenue_ratio`.

---

## 💻 How to Run
1. **Clone the repository:**
   
   ```bash
   git clone [https://github.com/mazenwahed0/ChurnGuard-Pro-Telecom-Retention.git](https://github.com/your-username/ChurnGuard-Pro-Telecom-Retention.git)
   cd ChurnGuard-Pro-Telecom-Retention
   ```

3. **Extract the Data:**
   
   ```bash
   Navigate to the `data/` folder (or `input/` folder) and extract `Record.rar` so that `Record.csv ` is available for the notebook.
   ```

5. **Launch Jupyter Notebook to explore the engine:**
   
   ```bash
   Open the Jupyter Notebook to explore the code, models, and financial simulation:
   jupyter notebook `ChurnGuard_Pro.ipynb`
   ```

7. **Install Required Libraries:**
   
   ```bash
   Inside the Notebook (`1. Setup`), you can install all the required libraries via pip.
   ```

---

## 🎓 Academic Context
This project was developed as the Capstone Business Proposal (Final Project Assignment) for the **GCI World Spring 2026 Program** under the **Matsuo-Iwasawa Laboratory** (**The University of Tokyo**).<br>
*Disclaimer: The dataset provided by "Company A" is anonymized. All financial simulations are grounded in robust industry benchmarks and strict statistical boundaries.*

---

## 📚 References & Literature

* **Company A Dataset:** Anonymous "Company A" historical customer dataset, provided exclusively for the **GCI World Spring 2026 Program** (Matsuo-Iwasawa Lab, UTokyo).

* **Telecommunications Industry & Business Strategy:**
    * [**The World Bank (2025).** *Mobile cellular subscriptions (per 100 people) - Middle East & North Africa*.](https://data.worldbank.org/indicator/IT.CEL.SETS.P2) Used to establish the market saturation baseline.
    * [**PwC (2025-2029):** *Perspectives from the Global Telecom Outlook.*](https://www.pwc.com/gx/en/industries/tmt/assets/pwc-global-telecom-outlook-2026.pdf)
    * [**McKinsey & Company (2023):** *Winning in Telecom CX.*](https://www.mckinsey.com/~/media/mckinsey/industries/technology%20media%20and%20telecommunications/high%20tech/our%20insights/winning%20in%20telecom%20cx/winning-in-telecom-cx.pdf) Utilized to frame hardware decay and bill shocks as severe CX failures.
    * [**Strategy& / PwC (2025):** *The Personalization Imperative:*](https://www.strategyand.pwc.com/m1/en/strategic-foresight/sector-strategies/telecommunications/personalization-imperative/the-personalization-imperative.pdf) Driving telecom growth with AI-powered marketing.
    * [**NetSuite / Oracle (2025):** *Top Telecommunications Industry Challenges & Trends.*](https://www.netsuite.com/portal/resource/articles/erp/telecom-industry-challenges.shtml)
    * [**Genesys Growth (2026):** *Customer Acquisition Cost (CAC) Benchmarks for Marketing Leaders.*](https://genesysgrowth.com/blog/customer-acquisition-cost-benchmarks-for-marketing-leaders)

* **Machine Learning Architecture & Uplift Modeling:**
    * [**Abdelgawad, N. N., et al. (2024).** *A Smart Model to Enhance Customer Retention.*](https://journals.ekb.eg/article_345246_db9a29ec128017526d468c3ee92b9b4b.pdf) Validating XGBoost superiority in telecom churn.
    * [**Fareniuk, Y., et al. (2022).** *Customer Churn Prediction Model: A Case of the Telecommunication Market.*](https://reference-global.com/download/article/10.2478/eoik-2022-0021.pdf)
    * [**Mustafa, N., et al. (2021).** *Customer churn prediction for telecommunication industry: A Malaysian Case Study.*](https://pmc.ncbi.nlm.nih.gov/articles/PMC9051585/)
    * [**Devriendt, F., et al. (2018):** *Why you should stop predicting customer churn and start using uplift models.*](https://doi.org/10.1016/j.ins.2019.12.075) (Information Sciences, 480). Mathematical justification for targeted ROI interventions.

* **Mathematical Optimization:**
    * **Nelder, J. A., & Mead, R. (1965):** *A simplex method for function minimization.* Applied for dynamic Out-Of-Fold (OOF) ensemble weight optimization.
    * **Youden, W. J. (1950):** *Index for rating diagnostic tests.* The mathematical basis for extracting the optimal probability threshold.

* **Strategic Frameworks:**
    * **Pareto Principle (80/20 Rule)** *applied to Customer Lifetime Value (LTV) concentration.*
    * **Cost-Benefit Analysis (CBA) and Level Playing Field** *mathematical simulation for ROI validation.*



