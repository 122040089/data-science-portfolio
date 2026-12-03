# Ying Linglin (MC659070) — Data Science Portfolio

Welcome to my GitHub Pages Data Science Portfolio for **CISC7204 Data Science and Data Visualization** (University of Macau, 2026–2027 Semester 1, Class E – Team 03).

## Featured Project
**Urban Traffic Spatiotemporal Feature Extraction and Visualization Based on Taxi GPS Data (Jinan, 12–18 Sept 2013)**

- **Research Question:** Which temporal and spatial regularities shape Jinan taxi travel between 12 and 18 September 2013, and how can we present them clearly and honestly to non-technical audiences?
- **Dataset Sources & Permissions:**
  1. De-identified Jinan Taxi GPS records (7 days, 243M raw rows, ~7,400 taxis; aggregate reporting only).
  2. OpenStreetMap urban Jinan road network via Overpass API / Geofabrik (ODbL).
  3. Hourly weather cross-checked with Open-Meteo ERA5 historical reanalysis (CC BY 4.0).
- **Methods & Tools:** Python (`numpy`, `pandas`, `scipy`, `matplotlib`), DBSCAN spatial gridding, KD-tree geometric map matching, diurnal residual analysis, Django + ECharts/MapV web platform, and a standalone offline ECharts prototype.
- **Key Findings:**
  - Cleaning & deduplication narrowed 243M raw records to **1.40M valid OD trips** (100% within Jinan).
  - The sharp **17:00 weekday dip** is a supply-side driver shift change rather than weaker rider demand.
  - Geometric map matching onto 107,334 OSM segments achieved **97.7% match rate** and **4.4 m median offset**; length-normalized intensity ranked **Chezhan Street (79,587 events/km)** first.
  - Removing the 24-hour daily cycle flipped the hourly humidity correlation from **−0.547 to +0.370**; ERA5 confirmed only 1.8 mm trace rain, making rainfall effects untestable.
- **Limitations:** Single dry week in September 2013; approximate spatial matching/clustering; batch tables rather than live streaming; 13–18 Sept dynamic heatmap animation documented as future work.

## Links
- **Individual Technical Demo Video (≤ 5 min):** https://youtu.be/Tvy2kr31WI4
- **Team Project Code Repository:** https://github.com/Zengzr659221/data-science-project

## Responsible Sharing Check
No passwords, API keys, personal identifiers, or restricted multi-gigabyte raw files are published in this repository.

## Peer Feedback Revision Log
- Clarified chart units, log-scale legends, and non-zero vertical axis disclosure (Figure 8) following Class E – Team 03 peer review.
