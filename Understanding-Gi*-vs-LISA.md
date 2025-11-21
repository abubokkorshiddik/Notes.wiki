Spatial data often contains hidden patterns such as clusters, hotspots, and outliers. Two commonly used methods to detect these patterns are **Getis–Ord Gi*** and **Local Indicators of Spatial Association (LISA)**. Both are spatial statistics, but they answer slightly different questions. This guide explains both in a natural, human-friendly way, with examples, tables, R & Python code, interpretation, and suggestions for visualization.

---

## Quick Overview

| Method | Key Question | Best Use |
|--------|-------------|----------|
| **Gi\*** | "Is this area part of a hotspot or coldspot?" | Heatmaps, intensity-based risk mapping |
| **LISA** | "How does this area behave compared to its neighbors?" | Detecting clusters and outliers |

---

## Conceptual Differences

**Gi***  
- Focuses on the intensity of values in a local neighborhood  
- Compares each location to the global mean  
- Detects hotspots and coldspots  
- Does not detect outliers  
- Useful for heatmaps and risk mapping  

**LISA**  
- Focuses on local spatial relationships  
- Compares each location with its neighbors  
- Detects:
  - High-High clusters (hot area surrounded by hot areas)  
  - Low-Low clusters (cold area surrounded by cold areas)  
  - High-Low outliers (hot area surrounded by cold areas)  
  - Low-High outliers (cold area surrounded by hot areas)  
- Provides detailed neighborhood-level context  

---

## Detailed Comparison

| Feature | Gi* | LISA |
|--------|------|------|
| Detect Hotspots |  Yes |  Only High-High clusters |
| Detect Coldspots |  Yes |  Only Low-Low clusters |
| Detect Outliers |  No |  Yes (High-Low / Low-High) |
| Uses Global Mean | Yes |  No |
| Considers Neighbors |  No |  Yes |
| Complexity | Simple | Detailed |
| Best Use | Risk maps / heatmaps | Neighborhood-level cluster analysis |

---

## Example Dataset

| District | Cases | Population | Rate (per 100k) |
|---------|-------|------------|----------------|
| A | 50 | 120000 | 41.6 |
| B | 80 | 150000 | 53.3 |
| C | 10 | 100000 | 10 |
| D | 90 | 160000 | 56.25 |
| E | 15 | 140000 | 10.7 |

---

## Gi* Results Example

| District | Gi* Score | Interpretation |
|---------|------------|----------------|
| B | +2.5 | Hotspot |
| D | +2.8 | Hotspot |
| A | +0.3 | Not significant |
| C | -1.8 | Coldspot |
| E | -2.1 | Coldspot |

---

## LISA Results Example

| District | Local Moran's I | Cluster Type |
|---------|-----------------|--------------|
| B | High-High | Cluster |
| D | High-High | Cluster |
| A | High-Low | Outlier |
| C | Low-Low | Cluster |
| E | Low-Low | Cluster |

---

## R Code Examples

**Gi* in R**  
```r
library(sf)
library(spdep)
df <- st_read("districts.shp")
coords <- st_centroid(df)
nb <- knn2nb(knearneigh(st_coordinates(coords), k=4))
lw <- nb2listw(nb, style="W")
gi_star <- localG(df$rate, lw)
df$gi_star <- gi_star
plot(df["gi_star"], main="Getis-Ord Gi* Hotspot Map")
```



## LISA in R
```r
library(sf)
library(spdep)
df <- st_read("districts.shp")
nb <- poly2nb(df)
lw <- nb2listw(nb, style="W")
lisa <- localmoran(df$rate, lw)
df$Ii <- lisa[,1]
df$pvalue <- lisa[,5]
df$cluster <- NA
df$cluster[df$Ii > 0 & df$rate > mean(df$rate)] <- "High-High"
df$cluster[df$Ii > 0 & df$rate < mean(df$rate)] <- "Low-Low"
df$cluster[df$Ii < 0 & df$rate > mean(df$rate)] <- "High-Low"
df$cluster[df$Ii < 0 & df$rate < mean(df$rate)] <- "Low-High"
plot(df["cluster"], main="LISA Cluster Map")
```

## Gi* in Python
```python
import libpysal
import esda
import geopandas as gpd

# Read shapefile
gdf = gpd.read_file("districts.shp")

# Create KNN weights
w = libpysal.weights.KNN.from_dataframe(gdf, k=4)
w.transform = "R"

# Calculate Gi* statistic
gi = esda.getisord.G_Local(gdf["rate"], w)
gdf["gi_star"] = gi.Zs

# Plot hotspot map
gdf.plot(column="gi_star", cmap="coolwarm", legend=True)
```
## LISA  in python
```python
import libpysal
import esda
import geopandas as gpd
gdf = gpd.read_file("districts.shp")
w = libpysal.weights.Queen.from_dataframe(gdf)
w.transform = "R"
lisa = esda.Moran_Local(gdf["rate"], w)
gdf["Ii"] = lisa.Is
gdf["p"] = lisa.p_sim
gdf["cluster"] = lisa.q
gdf["cluster"] = gdf["cluster"].replace({1:"High-High", 2:"Low-Low", 3:"Low-High", 4:"High-Low"})
gdf.plot(column="cluster", legend=True)
```
Gi*:

![17636812988128520235302720290079](https://github.com/user-attachments/assets/be71fc95-1c62-4702-93e4-0b44d6a603d2)

LISA:

<img width="174" height="139" alt="17636813657661484984634189005679" src="https://github.com/user-attachments/assets/01cc6e54-d829-41b6-a7c8-697db91b6771" />
