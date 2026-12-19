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
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    A[110K appointments<br/>Kaggle · Brazil] --> B[Wrangling<br/>types · invalid ages ·<br/>column names]
    B --> C[Split: showed up<br/>vs missed]
    C --> D[One section per factor<br/>age · gender · welfare ·<br/>chronic conditions · SMS ·<br/>neighbourhood]
    D --> E[Correlation check<br/>after encoding]
    E --> F[Outliers<br/>IQR on age]
    F --> G[Findings &<br/>recommendations]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class B c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class C c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class D c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class E c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class F c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class G c6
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
