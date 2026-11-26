# RFM Customer Analytics & Revenue Segmentation

![Dashboard Preview](dashboard/dashboard.png)

## Project Overview
In highly saturated retail markets, retaining high-value customers is vastly more profitable than acquiring new ones. This project is an end-to-end data pipeline and Business Intelligence solution designed to help marketing and sales teams identify churn risks, allocate marketing budgets, and understand customer purchasing behavior.

Raw online-retail transactions are cleaned in **Python**, loaded into **PostgreSQL**, and scored with a custom **RFM (Recency, Frequency, Monetary)** model in SQL. The segmented output is visualized in an interactive **Power BI** dashboard for executive insights and customer targeting.

---

## Tech Stack & Tools
* **Data Prep:** Python, pandas, Jupyter Notebook
* **Database Management:** PostgreSQL, pgAdmin
* **Data Engineering & Transformation:** SQL (CTEs, `NTILE` window functions, `CASE WHEN` segmentation)
* **Data Visualization & Analytics:** Power BI, DAX, Data Modeling
* **Techniques Used:** RFM Analysis, Cross-filtering, Dashboard Design

---

## Methodology: The Data Pipeline
### 1. Data Prep & Cleaning (Python)
Raw transactional data from the UCI Online Retail II dataset is processed in `notebooks/data_prep.ipynb` before database insertion. Cleaning includes:
* Dropping rows with missing `customer_id`
* Removing cancelled/returned lines (`quantity <= 0`) and non-positive prices
* Standardizing column names and casting `customer_id` to a string
* Computing `total_price` (`quantity * price`)

The cleaned file is stored at `data/cleaned_online_retail.csv`. A snapshot date of **2011-12-10** (one day after the last invoice) is used as the recency reference.

### 2. The RFM Model (SQL)
After loading cleaned rows into the `transactions` table (`sql/DDL.sql`), SQL scripts evaluate every customer across three behavioral metrics (`sql/rfm_calculation.sql`):
* **Recency:** Days between the snapshot date and the customer's last purchase
* **Frequency:** Number of transaction line items for that customer
* **Monetary Value:** Total lifetime revenue (`sum(total_price)`)

Each metric is scored 1–5 with `NTILE(5)` window functions (`sql/rfm_scoring.sql`): 5 is best (recent, frequent, high spend) and 1 is worst. Combined RFM codes (e.g. `555`) are stored alongside the individual scores.

`CASE WHEN` logic in `sql/rfm_segment.sql` then maps those scores into actionable cohorts:
* **Champions:** Bought recently, buy often, and spend the most (`R/F/M >= 4`)
* **Loyal:** Consistent buyers who purchased fairly recently (`F >= 3` and `R >= 3`)
* **New Customers:** Most recent shoppers who are not yet frequent (`R = 5`, `F = 1`)
* **Potential Loyalists:** Recent buyers who do not purchase regularly (`R >= 3`, `F <= 3`)
* **Can't Lose Them:** Fairly frequent, higher-spend customers who have not returned recently (`M >= 3`, `F >= 3`, `R <= 2`)
* **Hibernating:** Low recency, frequency, and spend (`R/F/M <= 2`)
* **At Risk:** Lapsed customers with low frequency or spend
* **Other:** Remaining profiles that do not meet the rules above

---

## Key Business Insights
The dashboard moves beyond standard reporting by revealing actionable business realities:

1. **The Pareto Principle in Action (80/20 Rule):**
   While the business has generated **$17.74M** from **5,878** total customers, the Champions segment alone accounts for **$11.90M** (approx. 67%) of total revenue. Retention strategies must fiercely protect this cohort.
2. **Quantifying Churn Risk:**
   The customer-by-segment visual highlights a **Can't Lose Them** cohort (**$1.46M**). These are previously high-LTV customers whose recency has lapsed. A targeted win-back campaign for this group could recapture lost baseline revenue.
3. **Severe Q4 Seasonality:**
   The monthly sales area chart shows a sharp rise beginning in September and peaking in November. Marketing teams should allocate the largest acquisition budgets to late summer to maximize ROAS before the Q4 wave.
4. **Actionable Targeting:**
   The **Top Customers** table lists `customer_id`, historical monetary value, and segment. Cross-filters (year, month, country, or a selected segment such as At Risk) narrow that list for immediate outreach.

---

## Repository Structure
* `/data` — Raw and cleaned datasets (`online_retail_II.xlsx`, `online_retail_II.csv`, `cleaned_online_retail.csv`)
* `/notebooks` — Python Jupyter notebook used for initial data cleaning (`data_prep.ipynb`)
* `/sql` — PostgreSQL scripts (`DDL.sql`, `rfm_calculation.sql`, `rfm_scoring.sql`, `rfm_segment.sql`)
* `/dashboard` — Power BI file (`RFM_customer_analytics.pbix`) and a static dashboard preview (`dashboard.png`)
