# Medicine Shipment Risk Prediction System

Late medicine shipments can leave clinics without stock. This project analyses 10,000+ global health shipment records to find **where delays happen, what drives freight cost, and which shipments need attention before they run late**.

## Business questions
1. Which vendors, countries and shipment modes have the highest late delivery rates?
2. What drives freight cost: weight, shipment mode or destination?
3. Can we flag a risky shipment before its scheduled delivery date?

## Key results
| Metric | Result |
|---|---|
| Shipment records analysed | __ |
| Overall late delivery rate | __% |
| Highest-risk shipment mode | __ (__% late) |
| Late shipments caught (recall) | __% |
| Flagged shipments that were late (precision) | __% |

**Main insight:** __

**Recommendation:** __

## Tech stack
- **SQL (PostgreSQL):** cleaning, joins, CTEs, window functions
- **Python (Pandas, Scikit-learn):** EDA, feature engineering, modelling
- **Tableau:** interactive dashboard

## Dataset
[USAID Supply Chain Shipment Pricing Data](ADD_LINK): public records of HIV medicines and test kits shipped to multiple countries. Each row is one shipment line item, with its vendor, destination, shipment mode, weight, value, freight cost and delivery dates.

## How it works
```
Raw CSV → Python cleaning → PostgreSQL → SQL analysis → Risk model → Tableau
```

**1. Cleaning**
- Converted date columns and standardised missing shipment modes
- Handled text in the freight and weight columns, such as "Freight Included in Commodity Cost"
- Marked a shipment as late when its delivery date was after the scheduled date

**2. SQL analysis**
- Ranked vendors and countries by late delivery rate using `RANK()`
- Tracked changes in delays over time using `LAG()`
- Compared freight cost per kg across shipment modes
- Set a minimum shipment count so tiny vendors didn't distort the rankings

**3. Risk model**
- Compared logistic regression with a random forest
- Used only details known before delivery, to avoid data leakage
- Trained on older shipments and tested on newer ones
- Focused on precision and recall, as most shipments arrive on time

**4. Dashboard**
- KPI cards: total shipments, late rate, average delay, freight cost
- Late rate by country and shipment mode
- Vendor risk ranking
- Monthly delay trend

![Dashboard](images/dashboard.png)

[View it on Tableau Public](ADD_LINK)

## Project structure
```
├── data/            raw and cleaned CSVs
├── sql/             schema.sql, analysis.sql
├── notebooks/       cleaning.ipynb, eda.ipynb, model.ipynb
├── outputs/         predictions for Tableau
├── images/          dashboard screenshots
├── requirements.txt
└── README.md
```

## Run it
```bash
git clone https://github.com/pseudomidget/medicine-shipment-risk.git
cd medicine-shipment-risk
pip install -r requirements.txt
```
1. Run `cleaning.ipynb` to create the cleaned CSV.
2. Create the tables with `schema.sql` and load the CSV into PostgreSQL.
3. Run `analysis.sql`, then `eda.ipynb` and `model.ipynb`.

## Limitations
- The data is historical and covers one health programme, so the findings may not apply to every supply chain.
- Some freight and weight values are missing or recorded as text.
- The data doesn't explain why a shipment was late, such as customs or weather.
