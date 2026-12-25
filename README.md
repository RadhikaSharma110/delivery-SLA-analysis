# delivery-SLA-analysis
Why are 15-minute deliveries late? Quick-commerce case study with SQL, Excel, BRD, process maps and dashboard (simulated data).
Quick-Commerce Delivery SLA Analysis
Company type it mirrors: Blinkit / Zepto / Swiggy Instamart style quick commerce
This is a self-directed case study. The company is fictional and the data is synthetic (generated for practice).
Business question
Why are deliveries missing the 15-minute promise, and what should operations change?
Key findings
26.6% of 8,000 orders missed the 15-minute promise; peak (7-10 PM) breach is 47.5% vs 15.0% off-peak.
Late orders are cancelled at 9.4% vs 1.9% for on-time orders.
Average rider wait is 6.9 min on late orders vs 1.5 min on on-time orders.
Highest-breach stores: Udyog Vihar, New Palam Vihar, Sohna Road.
Scenario: halving rider wait would bring the breach rate to about 14.5%.
Folder guide
01_BRD.docx: requirements, user stories, UAT cases, risks
02_Analysis_Report.docx: findings, charts, recommendations
03_Model.xlsx: data, formula-driven KPI summary, scenario model (yellow cells are editable)
data/: CSV files
sql/analysis_queries.sql: queries used for analysis
diagrams/: process maps
charts/: chart images
powerbi/Dashboard.pbip: Power BI dashboard (see powerbi/HOW_TO_OPEN.txt)
