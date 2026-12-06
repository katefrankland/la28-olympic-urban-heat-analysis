
# Los Angeles Olympic Venues Urban Heat Analysis 

![LA28 Summer Olympics](https://images.squarespace-cdn.com/content/v1/65d3c0aefe9b024b40b6fa20/7b90de7e-4322-4459-bf6c-03964085b7ec/visionary-ai-1772300141368.webp)
*Image source: [Elevate](https://elev8.la/blog/how-many-people-will-attend-la-2028-olympics)*

## About 

- The 2028 Summer Olympics will take place in Los Angeles, California. This project examines the planned Olympic venues for the games and analyzes the distribution of land surface temperatures across the Los Angeles urban area, with a focus on how temperatures vary around individual Olympic facilities. In an already densely populated, highly urbanized, and hot environment, understanding these temperature differences can provide insight into the environmental conditions surrounding the venues and the potential challenges of hosting a major outdoor sporting event.

## Repository Structure 

```python
la28-olympic-urban-heat-analysis/
│
├── la-data/
│
├── la28-olympic-urban-heat-analysis.ipynb
│
├── README.md
│
└── .gitignore
```
## Data 

- **Landsat Collection 2 Level-2 surface temperature** : This data was accessed from the Microsoft Planetary Computer STAC catalog . This dataset is used to analyze the surface temperature patterns across Los Angeles. 
- **Los Angeles Urban Area** : Sourced from the U.S. Census Bureau's 2026 TIGER/Line Shapefiles.The urban area boundary polygons were used to see the boundaries of the study area, and to clip surface temperature data to the LA urban area. 
- **LA28 facilities** : This data was accessed in the form of a csv file through the EDS220 course Google Drive. This dataset displays the locations of the LA 2028 Olympic venues, including information such as the name, city, latitude, longitude, and sport that will be hosted.

## References 

[1] U.S. Geological Survey, “Landsat Collection 2 Level-2,” *Microsoft Planetary Computer*, 2026. doi: [10.5066/P9OGBGM6](https://doi.org/10.5066/P9OGBGM6). Available: [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). [Accessed: Nov. 24, 2026].

[2] U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026),” 2026. Available: [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html). [Accessed: Nov. 24, 2026].

[3] LA28, “Venues,” *LA28*, 2026. Available: [https://la28.org/en/games-plan/venues.html](https://la28.org/en/games-plan/venues.html). [Accessed: Nov. 24, 2026].

[4] Elevate, “How Many People Will Actually Attend the LA 2028 Olympics?” Available: [https://elev8.la/blog/how-many-people-will-attend-la-2028-olympics](https://elev8.la/blog/how-many-people-will-attend-la-2028-olympics). [Accessed: Dec. 5, 2026].