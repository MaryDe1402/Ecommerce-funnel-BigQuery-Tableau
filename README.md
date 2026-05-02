# Ecommerce-funnel-BigQuery-Tableau
The goal of the project is to develop an interactive analytical dashboard for the marketing department of an online store. The tool allows you to track the effectiveness of user engagement and identify "bottlenecks" on the path to purchase. The data is based on the public Google Analytics 4 (GA4) dataset processed in BigQuery.

## SQL Query: User Journey & Session Attribution
🛠 Data processing logic
* Session Identification: A unique user_session_id key was created (user_pseudo_id + ga_session_id). 
Session IDs, revenue, and cleaned URLs (REGEXP_EXTRACT) were extracted via UNNEST. 
* Metadata Collection: Marketing (Source/Medium/Campaign) and technical (OS, Country, Language) parameters were extracted. 
Data Resolution: Entry parameters (landing_page) are present only in the first event. To assign them to the entire session (up to the purchase), the MAX(...) OVER (PARTITION BY user_session_id) window function was used. 
* Data types (timestamp) were standardized, and events were assigned sequence numbers. 
* Data was combined into a flat table via an INNER JOIN. Result: A denormalized table that allows segmentation of each funnel stage by any traffic or device parameter.
🔗**View SQL Query in BigQuery https://console.cloud.google.com/bigquery?sq=964175072801:17c983fcbdc44c30932773433b7d99e3

## Tableau Interactive Dashboard 
Сreated KPI, along with a 7-stage hierarchical funnel (from visit to transaction). A tree map was built to analyze segment profitability (Device/OS). An interactive filtering and cross-analysis system was integrated.

📊View Interactive Dashboard on Tableau Public https://public.tableau.com/views/FinalProject_17759296300530/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
