# 🏥 Why Do Patients Miss Medical Appointments?

**1 in 5 appointments is missed.** This exploratory analysis of **110K medical appointments in Brazil** looks at which patient factors relate to a no-show, and which don't.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas%20%7C%20seaborn-EDA-150458?logo=pandas&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20Operations-0A7D70)
![No-show rate](https://img.shields.io/badge/No--show%20rate-20.2%25-E07A5F)

<p align="center">
  <img src="assets/attendance-overview.png" width="32%" alt="79.8% showed up, 20.2% missed">
  <img src="assets/noshow-rate-by-age-group.png" width="62%" alt="No-show rate by age group">
</p>

---

## The question

> What do we need to know about a patient to predict whether they will show up for a scheduled appointment?

No-shows waste clinic capacity and delay care for other patients. Knowing which factors matter tells a hospital where reminders, overbooking or outreach will pay off.

## Analysis flow

```mermaid
flowchart LR
    A[110K appointments<br/>Kaggle · Brazil] --> B[Wrangling<br/>types · invalid ages ·<br/>column names]
    B --> C[Split: showed up<br/>vs missed]
    C --> D[One section per factor<br/>age · gender · welfare ·<br/>chronic conditions · SMS ·<br/>neighbourhood]
    D --> E[Correlation check<br/>after encoding]
    E --> F[Outliers<br/>IQR on age]
    F --> G[Findings &<br/>recommendations]
```

## Findings

<p align="center">
  <img src="assets/noshow-rate-by-factor.png" width="85%" alt="No-show rate with and without each factor">
</p>

| Factor | No-show rate | Reading |
|---|---|---|
| **Age** | 26.1 % (13–18) → 14.9 % (61–75) | **The strongest pattern.** Teenagers and young adults miss the most; patients over 60 the least |
| **Welfare (Bolsa Família)** | 23.7 % vs 19.8 % | Enrolled patients miss more, possibly a sign of access barriers |
| **SMS reminder** | 27.6 % vs 16.7 % | Patients who got an SMS miss *more*. SMS was only sent for appointments booked **3+ days ahead** (median lead time 14 days vs 0), so **lead time** is the real driver, not the SMS |
| **Chronic conditions** | 17–18 % vs ~20 % | Hypertension and diabetes patients attend slightly *better* |
| **Gender** | 20.3 % vs 20.0 % | No difference |
| **Alcoholism** | 20.1 % vs 20.2 % | No difference |

**What a clinic could do with this:**
- Target reminders and confirmation calls at **13–30-year-olds**.
- Treat **lead time** as the next variable to study.
- Run a pilot to see whether reminder timing (not just sending one) reduces misses.

No pair of attributes is highly correlated (|r| > 0.8), so each factor adds separate information for a future prediction model.

## Repository

| File | Description |
|---|---|
| `notebooks/no_show_analysis_revised.ipynb` | Revised analysis (2025): one section per question, correlation and outlier checks |
| `notebooks/no_show_analysis_original_2022.ipynb` | Original version (Udacity Data Analysis Nanodegree, 2022) |
| `assets/` | Charts used in this README |

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/patient-appointment-no-show-analysis.git
cd patient-appointment-no-show-analysis
pip install pandas numpy matplotlib seaborn scipy squarify jupyterlab
jupyter lab notebooks/no_show_analysis_revised.ipynb
```

Data: [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) on Kaggle (110,526 appointments, 2016). Update the file path in the loading cell.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
