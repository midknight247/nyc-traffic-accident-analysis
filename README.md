# NYC Traffic Accident Analysis (2018–2022)

## Project Overview
This project analyzes traffic accidents in New York City using publicly available datasets. The focus is on temporal patterns, spatial hotspots, and key insights into accident distribution across the city.

## Dataset
- Source: This project uses the US Accidents (2016–2023) dataset.
- Due to GitHub file size limitations, the raw dataset is not included in this repository.
- You can download the dataset from: https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents
- Filtered for NYC
- Time window: 2018–2022
- Notes: Large dataset excluded from GitHub; see `.gitignore`


## Key Analyses
1. **Temporal Analysis**
   - Accidents by hour of day
   - Accidents by day of week
   - Year-wise accident counts
2. **Spatial Analysis**
   - Static hotspot scatter plots by latitude and longitude
   - Optional interactive map using Folium with clustered accident points
   - DBSCAN clustering to identify dense accident regions


## Key Insights

- Accidents peak during weekday commuting hours: Analysis by hour shows that NYC traffic accidents are concentrated around typical morning and evening commute times, indicating congestion as a primary contributing factor.

- Accidents cluster in high-density urban regions: Spatial analysis reveals that accidents are not uniformly distributed but are concentrated in central boroughs, suggesting localized risk zones.

- Yearly accident counts show post-pandemic rebound: Accident counts rise steadily from 2021 to 2022, consistent with the normalization of traffic activity following pandemic restrictions.

- No COVID-related dip observed in this dataset: Contrary to expectations, 2020 does not show a reduction in accidents, highlighting the importance of validating assumptions with actual data.

- Dense clusters coexist with isolated accidents: Both static and interactive maps show concentrated hotspots alongside scattered, low-density incidents, supporting a nuanced understanding of accident risk.

## Tools Used
- Python 3.x
- Pandas, NumPy
- Matplotlib, Seaborn
- Folium (for interactive maps)
- Scikit-learn (DBSCAN clustering)

## Next Steps
- Integrate weather or traffic flow data
- Severity-level analysis
- Intersection-level hotspot analysis
- Explore variable-density clustering (e.g., HDBSCAN)
