# Data Analyst Interview Preparation

## Part 1: Technical Questions

### 1. Explain a `LEFT JOIN` vs. an `INNER JOIN`.
An `INNER JOIN` returns only the rows where there is a match in both tables based on the join key. A `LEFT JOIN` returns all rows from the left table and the matched rows from the right table; if there is no match in the right table, the result contains `NULL` values for the right table's columns. In my capstone, a `LEFT JOIN` from `bookings` to `guest_profiles` ensures no booking records are accidentally dropped even if a guest profile record is missing.

### 2. How do you handle missing data in a dataset?
First, I investigate *why* the data is missing (e.g., whether it is missing at random or represents a valid business state like "no agent assigned"). Depending on the impact:
* **Drop rows/columns:** Only if the missingness is negligible (<5%) and random, or if an entire column lacks usable signal.
* **Impute values:** Use the **median** for skewed numerical data, the **mean** for normally distributed data, or a placeholder category like `"Unknown"` or `0` for categorical/ID fields (such as missing `agent` or `company` IDs in hotel bookings).
* **Document:** Log every imputation step in my cleaning script so downstream stakeholders understand any assumptions made.

### 3. When should you use the mean versus the median?
The **mean** is best for symmetrical, normally distributed data without extreme outliers, as it incorporates every value. The **median** (the 50th percentile) is preferred for skewed distributions or datasets with extreme outliers—such as hotel Average Daily Rates (ADR) or income—because a few unusually high or low values will distort the mean while the median still reflects the typical observation.

### 4. What does a p-value mean in simple terms?
A p-value measures the probability of observing results at least as extreme as your sample data, assuming the null hypothesis (that there is no real effect or difference) is true. A low p-value (typically **< 0.05**) indicates that the observed pattern is unlikely to have occurred by random chance alone, giving us statistical evidence to reject the null hypothesis.

### 5. How would you investigate a sudden drop in sales?
I use a structured, top-down diagnostic approach:
1. **Verify Data Integrity:** Check for broken ETL pipelines, missing data loads, or tracking bugs before assuming a real business drop.
2. **Scope the Timeline:** Determine if the drop was sudden (e.g., a single day) or gradual, and compare against historical seasonality (week-over-week and year-over-year).
3. **Segment the Data:** Break down sales by channel, region, product category, customer type, and device to isolate where the drop is concentrated.
4. **Check Funnel & External Factors:** Look at conversion rates at each funnel step (traffic -> cart -> checkout), pricing changes, stockouts, or competitor promotions, then summarize findings with actionable next steps.

---

## Part 2: Behavioral Questions (STAR Method)

### 1. Tell me about a time you cleaned a messy dataset and uncovered an important insight.
* **Situation:** While working on my Hospitality Revenue Capstone using 119,208 raw hotel booking records, I noticed invalid records (bookings with zero total guests) and extreme ADR outliers that could distort revenue reporting.
* **Task:** My goal was to build a reproducible cleaning pipeline in Python that audited anomalies without losing valid business transactions, then quantify revenue loss across booking channels.
* **Action:** I wrote a modular `cleaning.py` script using `pandas` to filter out zero-guest rows, standardize data types, log every transformation, and split the flat CSV into normalized `bookings` and `guest_profiles` tables in SQLite. I then queried the cleaned database using SQL to calculate realized revenue versus lost revenue by market segment.
* **Result:** The pipeline preserved 119,208 valid bookings and revealed a **37.08% cancellation rate**, translating to **$16.72M in lost revenue**—giving hotel managers clear evidence to tighten deposit policies on high-risk channels.

### 2. Describe a time you had to explain complex data findings to a non-technical audience.
* **Situation:** After running SQL queries and Python exploratory analysis on hotel cancellations, I needed to present my findings to stakeholders who cared about revenue and occupancy rather than code or statistical formulas.
* **Task:** I needed to translate raw metrics like lead time, ADR, and cancellation percentages into an intuitive visual story and concrete business recommendations.
* **Action:** I built a clean, interactive Looker Studio dashboard featuring high-level KPI scorecards, trend lines, and dropdown filters for hotel type and market segment, keeping each chart focused on one decision (such as which lead-time window drives the most cancellations).
* **Result:** Stakeholders could filter by their specific property in seconds and immediately see how targeting long-lead OTA bookings could recover millions in lost revenue, resulting in an actionable three-step roadmap.
