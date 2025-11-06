# Mapping Vegetation Across Bangladesh: A Spatial Exploration

Bangladesh, with its lush landscapes, fertile plains, and dense river networks, offers a unique opportunity to study vegetation patterns at a fine spatial scale. Using publicly available administrative boundary shapefiles and simulated vegetation indices, we created a detailed visualization of vegetation distribution across all 64 districts of the country.

## Data and Methodology

To capture the spatial variation, we used two main sources of geospatial data:

1. **Administrative boundaries**: We used shapefiles from the Bangladesh Bureau of Statistics, containing the country outline and boundaries for all 64 districts. These polygons allowed us to precisely locate each district for spatial analysis.

2. **Vegetation index**: Since actual satellite-derived vegetation data (e.g., NDVI from MODIS) was not integrated for this demonstration, we simulated vegetation indices. Each district was assigned a random mean vegetation value ranging from 0.3 (sparser vegetation) to 0.9 (dense vegetation). Within each district, multiple points (~500–800 per district) were generated to reflect variation in vegetation levels, enabling a more realistic spread rather than a uniform value.

The spatial points were generated inside each district polygon using **R’s `sf` package**, ensuring they lie within district boundaries. The point-level vegetation values were simulated using normal distributions around each district’s mean, clipped to a plausible range of 0 to 1.

### R Code for Data Generation

```r
library(sf)
library(dplyr)
library(ggplot2)
library(viridis)
library(ggspatial)

# Load shapefiles
study_area <- st_read("C:/R/LABSTAT/bgd_adm_bbs_20201113_SHP", 
                      layer = "bgd_admbnda_adm0_bbs_20201113")
districts <- st_read("C:/R/LABSTAT/bgd_adm_bbs_20201113_SHP", 
                     layer = "bgd_admbnda_adm2_bbs_20201113")

# Assign random vegetation index per district
set.seed(123)
districts <- districts %>% mutate(mean_veg_index = runif(n(), 0.3, 0.9))

# Generate points inside each district
points_list <- lapply(1:nrow(districts), function(i){
  n <- 800
  poly <- districts[i, ]
  pts <- st_sample(poly, size = n, type = "random")
  veg_values <- rnorm(n, mean = poly$mean_veg_index[1], sd = 0.1) %>% pmin(1) %>% pmax(0)
  
  data.frame(
    district_id = poly$ADM2_PCODE[1],
    lon = st_coordinates(pts)[,1],
    lat = st_coordinates(pts)[,2],
    veg_index = veg_values
  )
})

veg_points <- do.call(rbind, points_list)
veg_sf <- st_as_sf(veg_points, coords = c("lon","lat"), crs = 4326)
