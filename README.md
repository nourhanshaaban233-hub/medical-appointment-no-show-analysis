# 🏥 Why Do Patients Miss Medical Appointments?

Exploratory analysis of **100K+ medical appointments in Brazil**. Which patient factors relate to a no-show, and which don't?

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas%20%7C%20seaborn-EDA-150458?logo=pandas&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20Operations-0A7D70)

<p align="center">
  <img src="assets/no_show_analysis_revised_c043.png" width="80%" alt="Distributions of patient attributes">
</p>

---

## The question

> What do we need to know about a patient to predict whether they will show up for a scheduled appointment?

No-shows waste clinic capacity and delay care for other patients. Knowing which factors matter tells a hospital where reminders, overbooking or outreach will pay off.

## Questions explored

| Factor | Question |
|---|---|
| Age | Do younger or older patients miss more? |
| Gender | Does it make a difference? |
| Scholarship | Does enrolment in the *Bolsa Família* welfare programme matter? |
| Diabetes · Hypertension · Alcoholism · Handicap | Do chronic conditions change attendance? |
| SMS reminder | Do patients who received an SMS show up more? |
| Neighbourhood | Does the clinic's location matter? |

## Analysis flow

```mermaid
flowchart LR
    A[Appointments<br/>100K+ rows] --> B[Data wrangling<br/>& cleaning]
    B --> C[Split: showed up vs<br/>no-show]
    C --> D[One chart per factor<br/>histograms & pies]
    D --> E[Correlation heatmap<br/>after encoding]
    E --> F[Outlier check<br/>IQR on Age]
    F --> G[Findings &<br/>limitations]
```

## Findings

- **No clear link** between chronic conditions (diabetes, hypertension, handicap, alcoholism) and attendance.
- **No clear link** between welfare enrolment (scholarship) and attendance.
- **Gender does not affect** whether a patient shows up.
- Appointment and scheduling dates were excluded as irrelevant to this question.
- No pair of attributes is highly correlated (|r| > 0.8), so each factor adds separate information for a future prediction model.

<p align="center">
  <img src="assets/no_show_analysis_revised_c058.png" width="45%" alt="Age distribution, showed up vs no-show">
  <img src="assets/no_show_analysis_revised_c088.png" width="45%" alt="SMS received, showed up vs no-show">
</p>
<p align="center"><sub>Age and SMS reminders, split by attendance</sub></p>

## Repository

| File | Description |
|---|---|
| `notebooks/no_show_analysis_revised.ipynb` | Revised analysis (2025): one section per question, correlation and outlier checks |
| `_project 2 Data Analysis .ipynb` | Original version (Udacity Data Analysis Nanodegree, 2022) |

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/medical-appointment-no-show-analysis.git
cd medical-appointment-no-show-analysis
pip install pandas numpy matplotlib seaborn scipy squarify jupyterlab
jupyter lab notebooks/no_show_analysis_revised.ipynb
```

Data: [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) on Kaggle. Update the file path in the loading cell.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
