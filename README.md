# NYC Traffic Accident Analysis (2018–2022)

## Project Description
Analyzed traffic accident data for New York City from 2018–2022. Focused on temporal and spatial patterns, identifying peak hours, high-risk days, yearly trends, and spatial accident hotspots.

## Dataset

This project uses the **US Accidents (2016–2023)** dataset.

Due to GitHub file size limitations, the raw dataset is not included in this repository.

You can download the dataset from:
https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents

After downloading, place the CSV file inside a `data/` directory at the project root.

Columns used: Start_Time, Start_Lat, Start_Lng, etc.

## Key Analyses
- Temporal Analysis: Accidents by hour, day of week, and year
- Spatial Analysis: Static scatter plots and Folium interactive maps
- Clustering: DBSCAN to identify dense accident clusters

## Tools Used
- Python (Pandas, NumPy, Matplotlib, Seaborn, scikit-learn)
- JupyterLab
- Folium for interactive geospatial visualization

## Highlights
- Interactive Folium map showing accident hotspots
- DBSCAN clustering separates dense accident zones from isolated occurrences
- Key insights highlight temporal peaks and localized spatial risks
