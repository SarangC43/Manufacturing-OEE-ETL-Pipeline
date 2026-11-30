# Manufacturing OEE Dashboard & ETL Pipeline

**Project Overview:**
Developed an end-to-end Overall Equipment Effectiveness (OEE) tracking system for a manufacturing environment. This project focuses on heavy data transformation (ETL) and advanced DAX calculations to expose hidden factory losses across Availability, Performance, and Quality.

**Technical Skills Demonstrated:**
* **ETL & Power Query:** Extracted dirty ERP logs and built an automated cleaning pipeline. Executed text standardization, delimiter splitting (separating Machine/Operator IDs), and null removal. 
* **Business Logic Injection:** Engineered Conditional Columns in Power Query to map Engineering Standards (Ideal Cycle Time) directly into the data model.
* **Advanced DAX (Row Context):** Utilized iterator functions (`SUMX`) to calculate dynamic Performance percentages, and `DIVIDE` for safe zero-handling in Quality and Availability metrics.

**Key Analytical Finding (Data Anomaly Detection):**
The dashboard successfully exposed a major discrepancy in the company's master data. The visualizations revealed an OEE and Performance rate exceeding 100%. Mathematically, true OEE cannot exceed 100%. This data anomaly proved that the Engineering department's 'Ideal Cycle Times' programmed into the ERP system are severely outdated. Operators are running the machines significantly faster than the baseline expects. This finding justifies an immediate physical time-study audit on the shop floor to correct the company's master data.

**Business Impact:**
Calculates the definitive OEE percentage, allowing Plant Managers to instantly identify whether production bottlenecks are driven by mechanical downtime (Maintenance), machine speed (Engineering), or scrap generation (Operations).
