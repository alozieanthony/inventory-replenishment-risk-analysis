# Inventory Performance & Replenishment Risk Analysis

A Power BI project on the stock records of 25 products (SKU-1000 to SKU-1024), to find which products would run out of stock before a new delivery could arrive. Prepared by me as a data analyst assignment for CareerForge / Supply Chain Intelligence.

**The answer:** 10 of the 25 products would run out of stock before a new delivery could arrive, and 2 of them have no stock at all. The stock records are mostly reliable, with 88% of the days I could check balancing exactly, but they have gaps. So my advice is to check first for orders already on the way, then re-order where there are none.

## The data

The supply_chain_demand table in the database had 1,805 rows and seven columns: date, sku_id, category, units_sold, units_received, closing_stock and lead_time_days. After cleaning, it has 1,800 rows, which is 25 products with 72 records each.

## What I did

**1. Checked the data quality.** I connected Power BI to the table and did all the cleaning in Power Query, in a second query that references the original, so the source data is never changed.

- Five date and product combinations appeared twice. They were exact copies, so removing them lost nothing.
- The category column had ten spellings for only five real categories (Beverages, Flour, Pasta, Snacks and Sugar), so I standardized them.
- The brief says the lead time is 7 days for every row, but the data has 3, 5, 7, 10 and 14 days, one for each product. I used each product's own lead time, and my supervisor confirmed this is the right approach.
- 46 units_sold values and 19 closing_stock values were empty. I handled them in step 2.
- The dates do not follow a normal calendar, and I was told to work with them as they are. I used the Index column, the original row order, to put records in sequence, because that is the only order in which the stock figures reconcile.
- The brief mentions 13 products, but the data holds 25, so I worked from what is in the database.

**2. Reconciled the stock.** A product starts each day with what it ended the day before with, so the closing stock should equal the previous closing stock plus units received minus units sold. I built this check in Power Query and compared it with the reported closing stock. The difference is the variance, and each row is labelled Balanced, Variance found or Cannot reconcile.

- Of 1,692 records I could check, 1,491 balanced (88%) and 201 had a variance.
- 119 of the 201 variances fall on the first record of a run of 12 records, which suggests the data comes in runs with gaps between them and days are missing. This needs the data owner to confirm.
- The other 82 are not next to a gap, so I list them as needing human review and do not guess a cause.
- As my supervisor told me, I filled the blanks using the same stock relationship, in new columns. 62 values (19 closing stocks and 43 sales figures) are inferred, not observed, and three sales figures stay blank.

**3. Analyzed sales and deliveries.**

- 534K units were sold and 526K received, so deliveries replaced about 98% of sales. Deliveries are rare and large: 196 delivery days across 1,800 records, averaging about 2,680 units each.
- Products sell at very different rates, from about 87 units a day (SKU-1008) to about 520 (SKU-1019).
- Of 1,797 records with a sales figure, 54 were unusually high and 21 unusually low compared with each product's own average. The rest were normal. Each is a one-off, and none points to a lasting trend.
- The largest one-day fall in stock was 7,489 units on SKU-1012, where only 706 were sold. It sits at the start of a run of 12 records, so I flagged it for review and did not treat it as a loss.

**4. Measured the replenishment risk.** For each product I calculated its average daily demand, latest closing stock, days of inventory, lead-time demand and coverage gap (days of inventory minus lead time). A negative gap means the stock runs out before a new order could arrive.

| Status | Products |
| --- | --- |
| Out of stock | 2 (SKU-1017 and SKU-1022) |
| At risk | 8 |
| Covered | 15 |

The ten products that cannot cover their lead time:

| SKU | Lead time (days) | Latest stock (units) | Days of stock | Coverage gap (days) | Status |
| --- | --- | --- | --- | --- | --- |
| SKU-1018 | 14 | 2,425 | 8.2 | −5.78 | At risk |
| SKU-1009 | 14 | 3,117 | 8.9 | −5.06 | At risk |
| SKU-1021 | 10 | 2,619 | 6.9 | −3.14 | At risk |
| SKU-1017 | 3 | 0 | 0.0 | −3.00 | Out of stock |
| SKU-1022 | 3 | 0 | 0.0 | −3.00 | Out of stock |
| SKU-1002 | 3 | 159 | 0.6 | −2.36 | At risk |
| SKU-1011 | 14 | 2,207 | 11.7 | −2.30 | At risk |
| SKU-1004 | 7 | 904 | 5.2 | −1.77 | At risk |
| SKU-1010 | 3 | 315 | 1.6 | −1.43 | At risk |
| SKU-1008 | 5 | 366 | 4.2 | −0.77 | At risk |

SKU-1000 and SKU-1015 are covered, but only by about a fifth of a day, so an ordinary busy day would push them below the line.

## What I recommend

1. Check for orders already on the way for the 10 short products. Start with SKU-1017 and SKU-1022, then SKU-1018 and SKU-1009.
2. Where there is no open order, raise one, starting with the largest negative gaps.
3. Ask the data owner to confirm the date format and whether days are missing between the runs of 12 records.
4. Investigate the roughly 82 variances away from the gaps and the largest falls in stock, starting with SKU-1012.
5. Watch SKU-1000 and SKU-1015.

## What this analysis cannot confirm

- **Open orders:** it cannot see deliveries already on the way.
- **A lasting stockout:** it uses one record per product as the starting point.
- **Safety stock:** the brief says not to invent a value, so I did not calculate a reorder point.
- **The cause of the unexplained variances:** they could be unrecorded deliveries, losses or errors.
- **Calendar dates:** the dates are inconsistent, so the trend charts follow record order.
- **Profit, revenue and supplier performance:** the data has no price, cost, order date or supplier fields.

The data is also not enough for machine learning: 72 records per product in runs with gaps, only 196 deliveries across 25 products, and 62 inferred values. A model built on it would learn the gaps as much as the demand.

## Files in this repo

- `Business_Insight_Report_Inventory_Performance_and_Replenishment_Risk.pdf`: the short report for the procurement and operations team
- `Inventory_Performance_and_Replenishment_Risk_Analysis_Analyst_Report.pdf`: the full report, task by task
- `dashboard-page-1.png` and `dashboard-page-2.png`: screenshots of the two dashboard pages

## Tools

Power BI, Power Query

## Dashboard preview

**Page 1: Inventory Performance & Replenishment Risk**

![Dashboard page 1](dashboard-page-1.png)

**Page 2: Events and limits**

![Dashboard page 2](dashboard-page-2.png)

---

Anthony Alozie | [LinkedIn](https://linkedin.com/in/alozieanthony) | [GitHub](https://github.com/alozieanthony)
