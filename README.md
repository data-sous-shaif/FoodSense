# FoodSense

**Personal Health Analytics Platform | Python · Pandas · Streamlit**

*Turning food logs into clear, actionable insights.*

![FoodSense app preview](app_preview.jpg)

🔗 **[Try the live app](https://data-sous-shaif-foodsense-appstreamlit-app-liml0a.streamlit.app/)**

## Problem

Food and symptom logs are difficult to interpret. Individual entries rarely reveal patterns between food choices, daily habits, and symptoms.

I built **FoodSense** to organize this data and make those patterns easier to explore.

## What I Built

An interactive analytics app that lets users:

- Log meals, portions, and symptoms.
- Track sleep, stress, and coffee intake.
- Compare symptom rates across foods and lifestyle factors.
- Explore results through summaries and charts.

## How It Works

1. **Collect:** Users enter meals, symptoms, and lifestyle details.
2. **Store:** Entries are saved in a CSV file.
3. **Process:** Python and Pandas clean and aggregate the data.
4. **Analyze:** Meals are grouped by food, portion size, sleep, and stress.
5. **Visualize:** Results appear as summaries and charts.

## Data Source & Design

The project uses **232 synthetic meal records** generated with a rule-based Python script.

The data simulates different food categories, portions, meal timings, sleep quality, stress levels, and symptoms.

This provides a controlled dataset for testing the analytics workflow without using personal health data.

## Methodology

**Symptom rate** is the percentage of meals followed by at least one recorded symptom.

`Symptom rate = (Meals with symptoms / Total meals) × 100`

Rates are calculated by grouping meals by food category, individual food, portion size, sleep quality, and stress level.

Mixed dishes are categorized by their primary ingredient. **Paneer curry is categorized as Protein.**

Rates are rounded to one decimal place. The analysis uses descriptive statistics, not statistical significance testing.

## Key Insights

The following patterns emerged from the synthetic dataset.

| Variable | Group | Symptom rate | Meals (n) |
|---|---|---:|---:|
| Food category | Dairy | 60.0% | 15 |
| | Protein | 48.0% | 25 |
| | Gluten | 41.7% | 24 |
| | Carbs | 40.0% | 10 |
| | Other | 37.3% | 158 |
| Sleep quality | Poor | 52.2% | 69 |
| | Good | 37.0% | 81 |
| | Okay | 34.1% | 82 |
| Portion size | Medium | 43.0% | 79 |
| | Large | 42.5% | 80 |
| | Small | 35.6% | 73 |
| Stress level | Medium | 45.1% | 82 |
| | High | 38.5% | 65 |
| | Low | 37.6% | 85 |

**What stood out**

- **Food:** Dairy had the highest category-level symptom rate (60.0%).
- **Sleep:** Poor sleep had a higher rate (52.2%) than good sleep (37.0%).
- **Portions:** Medium and large portions had slightly higher rates than small portions.
- **Stress:** Medium stress had the highest rate (45.1%), with no consistent increase across stress levels.
- **Individual foods:** Milk (85.7%, n=7), overnight oats (75.0%, n=4), and paneer curry (75.0%, n=12) had the highest observed rates.
- **Coffee:** Logged but not yet included in the analysis.

*These findings reflect patterns built into synthetic data. They do not establish causation or represent clinical evidence.*

## Technical Highlights

- **Python & Pandas:** Data cleaning, transformation, and aggregation.
- **EDA:** Compared symptom rates across food and lifestyle variables.
- **Streamlit:** Built an interactive meal-logging and analytics interface.
- **CSV storage:** Persisted meal records.
- **Session state:** Managed application state across interactions.
- **Visualization:** Presented findings through charts and summary metrics.

## Project Impact

FoodSense brings meal logging and exploratory analysis into one application.

Users can record meals, compare symptom rates, explore lifestyle patterns, and investigate individual foods without manually reviewing every entry.

The project demonstrates an end-to-end analytics workflow, from data collection to visualization.

## Limitations

- **Synthetic data:** Results reflect generation rules, not real clinical observations.
- **Small samples:** Some food-level rates are based on very few meals.
- **Broad category:** "Other" contains 158 of 232 meals (68%), limiting detailed comparisons.
- **No causation:** Observed patterns do not prove cause and effect.
- **CSV storage:** Suitable for a demo, but not designed for concurrent users or large-scale storage.

## Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/data-sous-shaif/FoodSense.git
cd FoodSense
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the application**

```bash
streamlit run app/streamlit_app.py
```

## Repository Structure

```text
FoodSense/
├── app/
│   └── streamlit_app.py
├── data/
│   └── foodsense_meals_symptoms.csv
├── analysis/
│   └── eda.ipynb
├── app_preview.jpg
├── requirements.txt
└── README.md
```