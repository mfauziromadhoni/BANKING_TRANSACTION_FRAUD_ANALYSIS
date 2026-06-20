# 🔍 Banking Fraud Detection — End-to-End Analysis Portfolio

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Financial%20Fraud%20Analysis-FF0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-7%2C000%20Transactions-blue?style=for-the-badge)

> **A comprehensive end-to-end fraud analysis project simulating real-world banking fraud detection workflows — covering data quality assessment, exploratory data analysis, Benford's Law forensic testing, fraud pattern analysis, customer segmentation, and rule-based risk scoring.**

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Context](#-business-context)
- [Dataset Description](#-dataset-description)
- [Methodology & Workflow](#-methodology--workflow)
- [Key Findings](#-key-findings)
- [Benford's Law Analysis](#-benfords-law-analysis)
- [Risk Scoring Model](#-risk-scoring-model)
- [Model Evaluation](#-model-evaluation)
- [Banking Terminology Used](#-banking-terminology-used)
- [Tools & Techniques](#-tools--techniques)
- [Project Structure](#-project-structure)

---

## 🎯 Project Overview

This project simulates the workflow of a **Fraud Analyst** at a retail banking institution. Starting from raw transactional data, the analysis progresses through industry-standard stages: data quality audit, exploratory analysis, forensic testing using Benford's Law, multi-dimensional fraud pattern discovery, customer segmentation, and the construction of a rule-based **Transaction Scoring Engine** — the same foundational approach used in bank **Transaction Monitoring Systems (TMS)**.

The project demonstrates not only technical proficiency in data analysis but also **domain knowledge in banking fraud** — including CNP fraud, velocity abuse, account takeover, geo-anomaly detection, and AML-related structuring behavior.

---

## 💼 Business Context

Financial fraud costs the global banking industry over **$485 billion annually** (LexisNexis, 2023). Banks deploy multi-layered detection systems to combat this — from rule-based engines to machine learning models. However, even before sophisticated ML systems, **rule-based scoring** remains the first line of defense due to its interpretability, auditability, and real-time processing capability.

This project answers the core business question:

> *"Given a set of transaction attributes, how can we systematically identify high-risk transactions and quantify the effectiveness of our detection rules?"*

The findings are directly actionable for:
- **Fraud Risk Management teams** setting transaction monitoring rules
- **Compliance Officers** preparing AML/KYC documentation
- **Data Science teams** building baseline models before advancing to ML

---

## 📊 Dataset Description

| Attribute | Detail |
|---|---|
| **Total Records** | 7,000 transactions |
| **Features** | 13 variables |
| **Target Variable** | `is_fraud` (0 = Legitimate, 1 = Fraud) |
| **Fraud Rate** | 10.3% (721 fraud / 6,279 legitimate) |
| **Imbalance Ratio** | 8.7 : 1 (Legitimate : Fraud) |

### Variable Dictionary

| Variable | Type | Banking Interpretation |
|---|---|---|
| `transaction_amount` | Continuous | Transaction nominal. Min value of 1.0 flags potential **card testing** activity |
| `hour_of_day` | Categorical (1/2/3) | Transaction hour encoding. Off-hours (code 1 = early morning) indicates **reduced monitoring risk** |
| `is_weekend` | Boolean | Weekend transactions carry different risk profiles due to minimal bank monitoring |
| `num_items` | Discrete | Bulk purchases may indicate **card testing** or **authorized push payment fraud** |
| `customer_age` | Continuous | Age demographics inform **social engineering vulnerability** profiles |
| `prev_transactions` | Continuous | Historical transaction count — the foundation of **behavioral baseline** modeling |
| `distance_from_home` | Continuous | Distance (km) from customer domicile — core variable in **geo-anomaly detection** |
| `device_type` | Categorical (0/1/2) | 0=Web, 1=Mobile, 2=POS. Device switching is a red flag in **device fingerprinting** systems |
| `network_quality` | Continuous (0–100) | Low scores may indicate **VPN/proxy usage** — common in fraud concealment |
| `is_first_transaction` | Boolean | No behavioral baseline available — triggers **Enhanced Due Diligence (EDD)** |
| `store_type` | Boolean | 0=Offline, 1=Online. Online = **Card-Not-Present (CNP)** channel, inherently higher risk |
| `velocity_score` | Continuous | Transaction speed metric. Extreme values indicate **velocity abuse** or **dormant account takeover** |
| `is_fraud` | Boolean | Target label |

### Data Quality Summary

| Issue | Finding |
|---|---|
| Missing Values (highest) | `velocity_score`: 15%, `customer_age`: 12% |
| Imputation Strategy | Median for continuous, Mode for categorical |
| Outlier Detection | IQR method applied — `transaction_amount` min=1.0 flagged |
| Class Imbalance | 8.7:1 ratio — standard precision-recall metrics applied over accuracy |

---

## 🔬 Methodology & Workflow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    ┌──────────────────┐
│  RAW DATA   │───▶│DATA QUALITY │───▶│      EDA        │───▶│ BENFORD ANALYSIS │
│  (7,000 tx) │    │   AUDIT     │    │  (Univariate &  │    │ (Forensic Testing│
└─────────────┘    └─────────────┘    │   Comparative)  │    │  of Digit Dist.) │
                                      └─────────────────┘    └──────────────────┘
                                                                       │
                   ┌─────────────┐    ┌─────────────────┐             │
                   │RISK SCORING │◀───│    SEGMENT      │◀────────────┘
                   │(Rule-Based  │    │    ANALYSIS     │
                   │  Scorecard) │    │ (Multi-variate) │
                   └─────────────┘    └─────────────────┘
```

Each stage produces **PivotTables** and charts that document findings across the full analytical pipeline.

---

## 📈 Key Findings

### 1. Transaction Amount — Not a Primary Discriminator

| Amount Tier | Range | Fraud Rate |
|---|---|---|
| Low | ≤ $50 | 9.1% |
| Medium | $51–$100 | 10.6% |
| High | $101–$200 | 10.5% |
| Very High | > $200 | 10.1% |

**Business Insight:** Fraud rate is **remarkably stable across all tiers** — fraudsters are not exclusively targeting high-value transactions. This invalidates the common assumption that high-value transaction monitoring alone is sufficient. Banks must deploy **behavioral-based detection** rather than amount-based thresholding.

The minimum transaction of **$1.00** warrants special attention — a hallmark of **card testing**, where stolen card details are validated with micro-transactions before being used for larger fraudulent purchases.

---

### 2. Geographic Distance — Strongest Single Signal

| Distance from Home | Fraud Rate |
|---|---|
| Near (0–20 km) | 9.21% |
| Medium (21–50 km) | 11.57% |
| Far (51–100 km) | 12.04% |
| **Very Far (> 100 km)** | **17.70%** |

**Business Insight:** This is the **most statistically significant finding** in the entire analysis. Fraud rate nearly **doubles** at distances exceeding 100 km compared to nearby transactions. Fraudulent transactions average **27.3 km** from customer domicile vs **23.7 km** for legitimate ones (+15.1% difference).

This validates the deployment of **Geo-Velocity Rules** — transactions occurring far from a customer's registered address should trigger step-up authentication. This is a standard practice in tier-1 banks using location-based risk scoring.

---

### 3. Transaction Channel — CNP Fraud Pattern Confirmed

| Channel | Fraud Rate |
|---|---|
| Web Browser | **11.23%** |
| Mobile App | 9.58% |
| POS Terminal | 8.86% |
| Online Store | **10.88%** |
| Offline Store | 10.07% |

**Business Insight:** Web browser channel consistently shows the highest fraud rate — consistent with **Card-Not-Present (CNP) Fraud** theory. Without physical card verification, authentication relies solely on digital credentials that can be compromised. POS terminals remain the safest channel due to mandatory physical card + PIN verification.

**Recommendation:** Implement **3D Secure (3DS2)** and **Device Fingerprinting** on web channel. Consider mandatory biometric step-up for web transactions above a defined threshold.

---

### 4. Off-Hours Transactions — Early Morning Risk

| Hour Code | Period | Fraud Rate |
|---|---|---|
| Hour 1 | Early Morning | **11.77%** |
| Hour 2 | Daytime | 10.04% |
| Hour 3 | Night | 10.09% |

**Business Insight:** Early morning transactions carry the highest fraud rate — a period when bank monitoring teams are at minimal capacity and customers are unlikely to be conducting legitimate transactions. This supports the implementation of **Time-Based Authentication Rules** in the TMS — requiring additional verification for off-hours transactions.

---

### 5. First-Time Transactions — New Customer Risk

| Customer Type | Fraud Rate |
|---|---|
| First-Time Transaction | **11.52%** |
| Repeat Customer | 10.17% |

**Business Insight:** First-time transactions are **13.3% more likely to be fraudulent** than repeat transactions. Without behavioral history, anomaly detection systems have no baseline to compare against. This is why banks implement **Enhanced Due Diligence (EDD)** protocols during customer onboarding — enforcing lower transaction limits and mandatory verification in the first 30–90 days.

---

### 6. Velocity Score — U-Shaped Risk Pattern

**Business Insight:** Fraud rate is elevated at both **very low velocity** (13.9%) and **very high velocity** (11.9%), forming a U-shaped distribution:
- **Very high velocity** → classic **Velocity Abuse** — multiple rapid transactions from a compromised account
- **Very low velocity** → **Dormant Account Takeover (ATO)** — inactive accounts suddenly reactivated by fraudsters

This nuanced pattern would be missed by a simple linear velocity rule — highlighting the need for **non-linear model approaches**.

---

## 📐 Benford's Law Analysis

> **What is Benford's Law?** A mathematical phenomenon stating that in naturally occurring datasets, digit **1** appears as the leading digit ~30.1% of the time, digit 2 ~17.6%, and so on in a logarithmic decline. Forensic accountants and auditors use deviations from this distribution as a signal of **data manipulation or artificial construction**.

### Results

| First Digit | Benford Expected | Observed | Deviation | Assessment |
|---|---|---|---|---|
| 1 | 30.10% | **47.20%** | +17.10% | 🔴 Significant |
| 2 | 17.61% | 5.04% | -12.57% | 🔴 Significant |
| 3 | 12.49% | 3.30% | -9.19% | 🔴 Significant |
| 4 | 9.69% | 4.20% | -5.49% | 🔴 Significant |
| 5 | 7.92% | 5.37% | -2.55% | ⚠️ Moderate |
| 6 | 6.69% | 5.79% | -0.91% | ✅ Normal |
| 7 | 5.80% | 6.39% | +0.59% | ✅ Normal |
| 8 | 5.12% | 7.13% | +2.01% | ⚠️ Moderate |
| 9 | 4.58% | **15.59%** | +11.01% | 🔴 Significant |

### Conformity Test

| Test | Value | Benchmark | Result |
|---|---|---|---|
| MAD (Mean Absolute Deviation) | **6.82%** | < 2% (Close Conformity) | 🔴 Non-Conforming |
| Chi-Square Statistic | **3,978.84** | < 15.507 (df=8, α=0.05) | 🔴 Deviates |

### Business Interpretation

**Finding 1 — Digit 1 Overrepresentation (47.2% vs 30.1%):**
The dataset's amount range ($1–$296) naturally concentrates values starting with "1" (i.e., $100–$199 range is substantial). This is a **range artifact**, not necessarily a manipulation signal. This distinction is critical — Benford's Law is most effective on datasets spanning multiple orders of magnitude.

**Finding 2 — Digit 9 Anomaly (15.59% vs 4.58%):** ⚠️
The severe overrepresentation of digit 9 is the most forensically significant finding. In AML investigation, this pattern is associated with **"Just Below Threshold" Structuring** — a technique where fraudsters deliberately set transaction amounts just below round numbers (e.g., $99 instead of $100) to avoid triggering monitoring rules based on round-number thresholds.

Critically, **fraudulent transactions show even higher digit-9 concentration (16.78%)** compared to legitimate ones (15.45%) — providing statistical evidence supporting the structuring hypothesis.

**Conclusion:** While full dataset deviation from Benford's Law is partially explained by range constraints, the **digit-9 anomaly warrants further investigation** as a potential structuring signal — consistent with patterns flagged in real-world **AML Transaction Monitoring**.

---

## ⚖️ Risk Scoring Model

A **Rule-Based Transaction Scoring Engine** was constructed, simulating the core logic of bank TMS systems.

### Scorecard Rules

| Rule ID | Variable | Condition | Points | Fraud Type Targeted |
|---|---|---|---|---|
| R01 | `distance_from_home` | > 30 km | 4 | Geo-Anomaly Fraud |
| R02 | `velocity_score` | < 3.7 | 2 | Dormant Account Takeover |
| R03 | `store_type` | = 1 (Online) | 1 | Card-Not-Present Fraud |
| R04 | `hour_of_day` | = 1 (Early Morning) | 2 | Off-Hours Fraud |
| R05 | `is_first_transaction` | = 1 | 2 | New Account / First-Party Fraud |

**Maximum Possible Score: 11 points**

### Risk Tier Classification

| Risk Level | Score Range | Action (Banking Context) |
|---|---|---|
| 🟢 Low | 0–2 | Auto-approve — no intervention |
| 🟡 Medium | 3–4 | Soft alert — log for review |
| 🟠 High | 5–7 | Step-up authentication (OTP/biometric) |
| 🔴 Critical | 8–11 | Hold for manual review or auto-decline |

### Scoring Formula (Excel)
```excel
=IF(G2>30,4,0)+IF(L2<3.7,2,0)+IF(K2=1,1,0)+IF(B2=1,2,0)+IF(J2=1,2,0)
```

---

## 📊 Model Evaluation

### Scorecard Validation

| Risk Level | Total Transactions | Fraud Count | Actual Fraud Rate | Expected Range | Status |
|---|---|---|---|---|---|
| 🟢 Low | 4,302 | 398 | 9.25% | < 8% | ❌ Review |
| 🟡 Medium | 1,564 | 171 | 10.93% | 8–15% | ✅ Valid |
| 🟠 High | 1,031 | 136 | 13.19% | 15–25% | ❌ Review |
| 🔴 Critical | 103 | 16 | 15.53% | > 25% | ❌ Review |

**Positive signal:** Fraud rate increases monotonically across tiers (9.25% → 10.93% → 13.19% → 15.53%), confirming **directional discriminative power** — the model correctly ranks risk tiers in the right order.

### False Positive Analysis

| Metric | Value | Interpretation |
|---|---|---|
| Total Fraud Cases | 721 | — |
| **Fraud Captured** (High + Critical) | **152** | Transactions correctly flagged |
| **Fraud Missed** (Low + Medium) | **569** | Transactions that evaded detection |
| **Recall / Capture Rate** | **21.08%** | 1 in 5 fraud cases detected |
| **False Positive Count** | **982** | Legitimate transactions incorrectly flagged |
| **False Positive Rate** | **15.64%** | 1 in 6 legitimate customers disrupted |

### Critical Assessment

The model demonstrates **low recall (21.08%)** and **high false positive rate (15.64%)** — a suboptimal but expected outcome for a 5-rule baseline model on a dataset with low inter-class separability.

**Root cause analysis:**
1. **Dataset characteristic:** Nearly all numeric variables show < 5% mean difference between fraud and legitimate transactions — inherently difficult to separate with simple threshold rules
2. **Rule coverage gap:** 5 binary rules cannot capture complex multi-variate fraud patterns
3. **Threshold sensitivity:** Rules calibrated on population averages, not optimized per-rule using statistical methods

### Recommended Next Steps

This baseline model establishes the foundation for iterative improvement:

| Phase | Approach | Expected Improvement |
|---|---|---|
| Phase 2 | **Weight of Evidence (WoE) Calibration** — statistically optimize rule weights using Information Value (IV) | Recall +15–25% |
| Phase 3 | **Ensemble Rule Engine** — add merchant category, transaction frequency, and peer group comparison rules | False Positive Rate -20–30% |
| Phase 4 | **Supervised ML (XGBoost/Random Forest)** — capture non-linear interactions between variables | Recall > 70%, AUROC > 0.85 |

> *"The inability of a simple rule-based model to fully discriminate fraud in this dataset is itself a critical finding — it quantitatively justifies investment in advanced analytics infrastructure, a business case that data-mature banks actively pursue."*

---

## 🏦 Banking Terminology Used

| Term | Definition |
|---|---|
| **CNP (Card-Not-Present) Fraud** | Fraud occurring in online/digital channels where the physical card is not required |
| **ATO (Account Takeover)** | Unauthorized access to a legitimate customer's account by a fraudster |
| **Velocity Abuse** | Exploiting a system by executing many transactions in a short time window |
| **Structuring / Smurfing** | Breaking large suspicious amounts into smaller transactions to avoid detection thresholds |
| **KYC (Know Your Customer)** | Regulatory process for verifying customer identity during onboarding |
| **EDD (Enhanced Due Diligence)** | Intensified monitoring applied to high-risk customers or transactions |
| **TMS (Transaction Monitoring System)** | Automated system that screens transactions against fraud rules in real-time |
| **AML (Anti-Money Laundering)** | Regulatory framework to detect and prevent money laundering activities |
| **False Positive** | A legitimate transaction incorrectly flagged as fraudulent |
| **Recall / Capture Rate** | Proportion of actual fraud cases successfully detected by the model |
| **WoE (Weight of Evidence)** | Statistical technique to measure each variable's predictive power for binary outcomes |
| **3D Secure (3DS)** | Additional authentication layer for online card transactions |
| **Geo-Velocity Fraud** | Fraud detected when a card is used in geographically impossible locations within short timeframes |
| **Behavioral Baseline** | Historical transaction patterns used to define "normal" behavior for anomaly detection |

---

## 🛠 Tools & Techniques

| Category | Detail |
|---|---|
| **Primary Tool** | Microsoft Excel (PivotTables, COUNTIFS, AVERAGEIF, Conditional Formatting, Named Ranges) |
| **Statistical Methods** | Descriptive Statistics, IQR Outlier Detection, Benford's Law (MAD + Chi-Square Test) |
| **Fraud Techniques** | Rule-Based Scoring, Behavioral Segmentation, Channel Risk Matrix, Geographic Risk Analysis |
| **Visualization** | Bar Charts, Line Charts, Donut Charts, Heatmaps, Color-Scale Heatmaps |
| **Domain Knowledge** | AML, KYC, CNP Fraud, TMS, Velocity Rules, Geo-Anomaly Detection |

---

## 📁 Project Structure

```
banking-fraud-analysis/
│
├── 📊 fraud_analysis_portfolio.xlsx
│   ├── RAW_DATA          — Original dataset (protected, read-only)
│   ├── CLEAN_DATA        — Imputed data + feature engineering columns
│   ├── DATA_QUALITY      — Missing value audit + class imbalance analysis
│   ├── EDA               — Exploratory analysis + PivotTables #1–4
│   ├── BENFORD_ANALYSIS  — First/second digit distribution + conformity tests
│   ├── FRAUD_ANALYSIS    — Univariate fraud pattern analysis + PivotTables #6–10
│   ├── SEGMENT_ANALYSIS  — Multi-variate segmentation + PivotTables #11–14
│   └── RISK_SCORING      — Rule scorecard + validation + false positive analysis
│
└── README.md             — This document
```

---

## 👤 About

**Project by:** Muhammad Fauzi Romadhoni
**Background:** D4 Industrial Electrical Engineering | Aspiring Data & Fraud Analyst
**Focus Areas:** Indsutrial Electrical Engineering · Data Analytics · Statistical Analysis · Financial Fraud Detection

*This project is part of an ongoing portfolio development initiative to bridge electrical engineering fundamentals with applied data analytics in financial services — demonstrating cross-disciplinary capability valued in modern banking and technology industries.*

---

<div align="center">

**⭐ If this project was helpful, consider giving it a star!**

![Made with Excel](https://img.shields.io/badge/Made%20with-Microsoft%20Excel-217346?style=flat&logo=microsoft-excel)
![Domain](https://img.shields.io/badge/Domain-Banking%20%26%20Finance-003087?style=flat)
![Analysis](https://img.shields.io/badge/Type-Fraud%20Analysis-red?style=flat)

</div>
