📊 Market Share Analysis — SQL Project

A complete SQL-based analytical project focused on understanding market performance, competitive share, and city-wise product dominance for pharmaceutical SKUs.
This project uses advanced SQL techniques such as CTEs, window functions, text parsing, mg-based calculations, unit conversions, aggregation, and partitioned share metrics.

⭐ Project Objective

To calculate market share across cities for top-performing drug salts and manufacturers using multiple KPIs:

🟦 Total units sold

🟩 GMV contribution

🟨 mg-based market share

🟧 City-wise competitive share

🟥 Strength-level contribution

🟪 Tablets sold (units × pack size)

The goal is to identify which salt, strength, or manufacturer leads in each city.

SQL query: 
WITH top_salts AS (
    SELECT 
        ds.salt_name,
        dp.strength,
        dp.units_in_pack
    FROM fact_order_sku fos
    JOIN dim_product dp 
        ON fos.d_product_id = dp.id
    LEFT JOIN dim_salt ds 
        ON dp.drugs_id = ds.drug_id
    WHERE fos.status = 'delivered'
        AND fos.order_date BETWEEN '2024-10-01' AND '2025-03-30'
        AND ds.salt_name IS NOT NULL
    GROUP BY 
        ds.salt_name, 
        dp.strength, 
        dp.units_in_pack
    ORDER BY units_sold DESC
    LIMIT 5
),

salts_city AS (
    SELECT
        fos.order_city AS order_city,
        ds.salt_name,
        dp.manufacturer_name,
        dp.strength,
        
        SUM(ABS(fos.units_sold)) AS units_sold,
        ROUND(SUM(fos.gmv), 0) AS gmv,
        dp.units_in_pack,

        SUM(
            aggregate(
                transform(
                    split(
                        regexp_replace(lower(dp.strength), '\\s*mg\\s*', ''), 
                        '\\s*\\+\\s*'
                    ),
                    x -> try_cast(trim(x) AS double)
                ),
                0D,
                (acc, v) -> acc + coalesce(v, 0D)
            ) 
            * dp.units_in_pack 
            * ABS(fos.units_sold)
        ) AS total_mg

    FROM fact_order_sku fos
    JOIN dim_product dp 
        ON fos.d_product_id = dp.id
    LEFT JOIN dim_salt ds 
        ON dp.drugs_id = ds.drug_id
    WHERE ds.salt_name IN (SELECT salt_name FROM top_salts)
        AND dp.strength IS NOT NULL
        AND fos.order_city IN (
            'delhi','new delhi','mumbai','banglore','gurgaon','noida',
            'kolkata','hyderabad','chennai','pune','jaipur'
        )
    GROUP BY 
        ds.salt_name,
        dp.manufacturer_name,
        dp.strength,
        fos.order_city,
        dp.units_in_pack
)

SELECT
    order_city AS city,
    salt_name,
    manufacturer_name,
    strength,
    units_sold,
    units_in_pack,

    CAST(SUM(units_sold * units_in_pack) AS INT) AS tablets_sold,
    CAST(ROUND(SUM(total_mg)) AS BIGINT) AS mg_sold,

    CONCAT(
        ROUND(
            100 * SUM(total_mg) 
            / SUM(SUM(total_mg)) OVER (PARTITION BY order_city, salt_name), 
        4),
        '%'
    ) AS share_in_city,

    CONCAT(
        ROUND(
            100 * SUM(gmv) 
            / SUM(SUM(gmv)) OVER (PARTITION BY order_city, salt_name), 
        4),
        '%'
    ) AS share_mrp,

    CONCAT(
        ROUND(
            100 * SUM(units_sold) 
            / SUM(SUM(units_sold)) OVER (PARTITION BY order_city, salt_name), 
        4),
        '%'
    ) AS share_units

FROM salts_city
GROUP BY 
    order_city, 
    salt_name, 
    manufacturer_name, 
    strength,
    units_sold,
    units_in_pack
ORDER BY 
    order_city, 
    salt_name, 
    mg_sold DESC;


🧱 Dataset Used

The project works on the following tables (schema can vary depending on your system):

Table Name	Description
fact_order_sku	Transaction-level SKU sales including units, GMV, status, order city
dim_product	Master product details: manufacturer, strength, pack size
dim_salt	Salt definitions mapping to products
🧠 Key Logic & Metrics
🔹 1. Selecting Top Salts

Identify top N salts by demand to focus the analysis.

🔹 2. MG Calculation From Strength

The project parses drug strength like:

500mg
250mg + 50mg


Converts to:

Extract numeric components

Sum all mg values

Multiply by units sold × pack size

🔹 3. Share Calculation (City Level)

For each salt × city:

Share in City = (mg contribution / total mg in city)

Share MRP = (gmv / total gmv in city)

Share Units = (units sold / total units in city)

Uses Window Functions:

SUM(mg) OVER (PARTITION BY city, salt_name)
SUM(gmv) OVER (PARTITION BY city, salt_name)
SUM(units_sold) OVER (PARTITION BY city, salt_name)

🗂️ Project Structure
📁 market-share-analysis-sql
 ├── sql/
 │   ├── top_salts.sql
 │   ├── market_share_city.sql
 │   ├── mg_calculation_logic.sql
 │   └── final_market_share_output.sql
 ├── docs/
 │   ├── data_flow_diagram.png
 │   └── logic_explanation.md
 ├── README.md

📈 Workflow Diagram

Here is a clean text-based architecture that you can convert into an image later:

          ┌────────────────┐
          │ fact_order_sku │
          └───────┬────────┘
                  │ JOIN
          ┌────────────────────┐
          │    dim_product     │
          └───────┬────────────┘
                  │ LEFT JOIN
          ┌────────────────────┐
          │      dim_salt      │
          └────────┬───────────┘
                   ▼
        ┌──────────────────────┐
        │   top_salts CTE      │
        └─────────┬────────────┘
                   ▼
        ┌──────────────────────┐
        │    salts_city CTE    │
        │ mg, gmv, units calc  │
        └─────────┬────────────┘
                   ▼
        ┌──────────────────────┐
        │  Window Function     │
        │  Market Share Output │
        └──────────────────────┘


If you want, I can also generate a PNG diagram.

🧩 Example SQL Components (No proprietary code)
✔ Example: Parsing Strength Values
split(regexp_replace(lower(strength), '\\s*mg\\s*', ''), '\\s*\\+\\s*')

✔ Example: Calculating mg Contribution
SUM((parsed_mg_value * units_in_pack * units_sold)) AS total_mg

✔ Example: GMV Share
ROUND(100 * SUM(gmv) / SUM(SUM(gmv)) OVER (PARTITION BY order_city, salt_name), 4)

📌 Insights Produced

Which manufacturer dominates each city

Which salt performs best based on mg sold

Which strength is most demanded

How GMV share vs Unit share varies

City-wise top-performing brands

📦 Useful For

Business Analysts

Pharma Analytics

Commercial Sales Teams

Competitive Intelligence

City/Region Head Dashboards
Optional: Integration with Power BI / Excel (if applicable)

🎯 Outcome

This repository helps analysts and teams quickly understand the position of different brands or products in a competitive landscape. It provides reusable SQL scripts that can be adapted for any industry or dataset.
