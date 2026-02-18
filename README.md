
📌 Project Overview
This project demonstrates a robust end-to-end workflow for transforming messy, large-scale regional exploration data (South Australia SARIG) into actionable drilling targets.
By integrating 56,000+ geochemical records with lithological logs, the project identifies a clear North-West mineralized trend and confirms the geological controls of the Kanmantoo Copper deposit.

🛠️ The Technical Challenge: "Geometry Over Volume"
The primary difficulty in regional geochem is the Spatial-Interval Gap. Assays are points or small intervals; lithologies are large spans.

The Solution: Implemented an Interval-Based Matching Algorithm in Python to precisely attribute copper grades to their correct geological host units by calculating sample midpoints and performing non-equi joins.

The Result: Correctly identified that 94.8% of high-grade copper is hosted within Schist units

📊 Geostatistical Workflow
To handle the highly skewed nature of mineral data (Skewness: 11.87), I utilized a 
"Best-Practice" statistical pipeline:Data Cleaning: Handled detection limit data ($<DL$) using $DL/2$ substitution and capped extreme outliers to preserve regional trends.
Log-Transformation: Applied $Log_{10}$ normalization to move from "Nugget-Effect" chaos to a near-normal distribution (Skewness: -0.11).
Spearman Correlation: Identified Silver (Ag) as the primary pathfinder ($0.36$ correlation), while confirming that Gold ($Au$) acts as a separate, independent mineralizing pulse ($0.03$ correlation).

🗺️ Spatial Discovery (QGIS)
Using Kernel Density Estimation (KDE) weighted by $Log_{10}(Cu)$, the project generated a "Discovery Heatmap.
"Validation: The statistical anomalies aligned perfectly with the known Kanmantoo Mine footprint.
Targeting: Revealed a continuous North-West striking corridor that remains open and untested at depth.
