# Stack Overflow 2024 Developer Survey: Exploratory Data Analysis & BI Dashboard

## Project Overview
An end-to-end data analytics case study examining the **2024 Stack Overflow Developer Survey** (**18,845 respondents** across **114 variables**). Using **Python (Pandas, NumPy)** for data wrangling, statistical profiling, and multi-select data normalization, and **IBM Cognos Analytics** for interactive visual storytelling, this project uncovers global technology adoption, future developer demand, AI integration trends, compensation benchmarks, and workplace frustrations.

---

## Repository Contents
* **[`StackOverflow_2024_EDA.ipynb`](StackOverflow_2024_EDA.ipynb)** — Complete Python notebook covering missing-value auditing, context-aware imputation, feature engineering, cross-tabulations, and normalized CSV exports for BI visualization.
* **[`Cognos_Developer_Survey_Dashboard.pdf`](Cognos_Developer_Survey_Dashboard.pdf)** — Full 4-page exported PDF of the interactive IBM Cognos Analytics dashboard.
* **Dashboard Previews:** [`Current Technologies.png`](Current%20Technologies.png), [`Future Technology Trends.png`](Future%20Technology%20Trends.png), [`Demographics.png`](Demographics.png), [`Compensation & Job Satisfaction.png`](Compensation%20%26%20Job%20Satisfaction.png).

---

## Methodology & Data Engineering
1. **Context-Aware Missing-Value Strategy:**
   * Dropped zero-variance bot-check and survey UX metadata columns (`Check`, `SurveyLength`, `SurveyEase`).
   * Applied mode imputation strictly to single-choice, low-missingness (`< 2%`) categorical variables (`RemoteWork`, `DevType`, `AISelect`, etc.) while keeping semicolon-delimited multi-select columns distinct (`'None'`) to avoid distorting frequency counts.
   * Preserved survey skip-logic branches (`'Not Applicable'`) and intentionally left high-missingness numerical columns (`ConvertedCompYearly`, `JobSat`) un-imputed to prevent artificial median spikes.
2. **Outlier & Sample-Size Controls:**
   * Standardized experience strings (`YearsCode`, `YearsCodePro`) into numeric values and engineered career tiers (`Junior`, `Mid-Level`, `Senior`, `Lead/Principal`).
   * Capped annual compensation (`ConvertedCompYearly`) between **$1,000 and $500,000 USD**, evaluated pay using **medians**, and enforced a minimum threshold of **$n \ge 30$ respondents** per role/country.
3. **Multi-Select Normalization for BI Visualization:**
   * Exploded 10 semicolon-delimited multi-select columns (languages, databases, platforms, and web frameworks across *Used* and *Desired*, plus *Frustrations* and *Top Earning Roles*) into standalone single-item-per-row CSV files, keeping the main respondent dataset (`survey_main_cleaned.csv`) at 1 row per respondent (`18,845` rows).
   * Connected each IBM Cognos Analytics visual directly to its dedicated normalized table to prevent row multiplication and duplicate counting across demographic, salary, and tech-stack charts.

---

## Key Analytical Insights

| Theme | Key Findings |
| :--- | :--- |
| **Current vs. Future Tech Stack** | **JavaScript** (`79.29%`) and **SQL** (`66.87%`) lead current usage, while **PostgreSQL** (`61.10%` used, `64.70%` desired) dominates both current adoption and future demand. Despite not appearing in the top 10 currently used languages, **Go** (`5,661`) and **Rust** (`5,597`) emerge in the top 10 desired languages at ranks **#6** and **#7**. |
| **Cloud & Web Frameworks** | **AWS** (`57.69%`) leads **Microsoft Azure** (`35.45%`) and **Google Cloud** (`29.38%`), while **Cloudflare** (`20.56%` $\rightarrow$ `22.39%`) shows net positive growth. **Node.js** (`48.98%`) and **React** (`47.75%`) anchor web development. |
| **AI Adoption & Sentiment** | **82.15%** of respondents actively use AI tools (`69.29%`) or plan to soon (`12.86%`). Adoption is highest among **Junior developers** (`78.46%` vs. `62.40%` for Lead/Principal), while **71.03%** do not view AI as a job threat. |
| **Compensation & Work Models** | Leadership and infrastructure roles command the highest median pay (**Engineering Manager:** `$118,147`; **Senior Executive:** `$112,654`; **Cloud Infrastructure Engineer:** `$98,986`). **Remote** (`$76,373` median pay, `7.27/10` avg satisfaction) and **Hybrid** (`$67,666`, `7.16/10`) outperform **In-person** roles (`$42,162`, `6.75/10`). |
| **Workplace Frustrations** | **Amount of technical debt** is the #1 developer pain point (`7,522` respondents; `63.79%` of answered responses), nearly double deployment (`4,006`) and build (`3,818`) stack complexity. |

---

## Interactive Dashboard Previews (IBM Cognos Analytics)

### 1. Current Technologies
![Current Technologies](Current%20Technologies.png)

### 2. Future Technology Trends
![Future Technology Trends](Future%20Technology%20Trends.png)

### 3. Respondent Demographics
![Demographics](Demographics.png)

### 4. Compensation & Job Satisfaction
![Compensation & Job Satisfaction](Compensation%20%26%20Job%20Satisfaction.png)

> [!NOTE]
> **AI Adoption & Sentiment Deep Dive:** While the dashboard focuses on core tech stacks, demographics, compensation, and workplace frustrations, the full statistical breakdown of AI tool adoption (`82.15%` current/planned usage), generational gaps (`78.46%` Junior vs. `62.40%` Lead/Principal), accuracy trust, and perceived job threat (`71.03%` seeing no threat) is documented in **Sections 17–21** of [`StackOverflow_2024_EDA.ipynb`](StackOverflow_2024_EDA.ipynb).
