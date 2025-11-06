
<img width="3000" height="2400" alt="11Bangladesh_vegetation_index_map" src="https://github.com/user-attachments/assets/8719eff8-7557-44ec-8217-4db2375bd666" />



Bangladesh, with its lush landscapes, fertile plains, and dense river networks, offers a unique opportunity to study vegetation patterns at a fine spatial scale. Using publicly available administrative boundary shapefiles and simulated vegetation indices, we created a detailed visualization of vegetation distribution across all 64 districts of the country.

## Data and Methodology

To capture the spatial variation, we used two main sources of geospatial data:

1. **Administrative boundaries**: We used shapefiles from the Bangladesh Bureau of Statistics, containing the country outline and boundaries for all 64 districts. These polygons allowed us to precisely locate each district for spatial analysis.

2. **Vegetation index**: Since actual satellite-derived vegetation data (e.g., NDVI from MODIS) was not integrated for this demonstration, we simulated vegetation indices. Each district was assigned a random mean vegetation value ranging from 0.3 (sparser vegetation) to 0.9 (dense vegetation). Within each district, multiple points (~500–800 per district) were generated to reflect variation in vegetation levels, enabling a more realistic spread rather than a uniform value.

The spatial points were generated inside each district polygon using **R’s `sf` package**, ensuring they lie within district boundaries. The point-level vegetation values were simulated using normal distributions around each district’s mean, clipped to a plausible range of 0 to 1.
<img width="3000" height="2400" alt="Bangladesh_vegetation_index_map" src="https://github.com/user-attachments/assets/c4387026-44b5-47ca-b3c9-6115c6d4825d" />
<img width="3000" height="2400" alt="852511Bangladesh_vegetation_index_map" src="https://github.com/user-attachments/assets/5a8196d6-6469-417c-96ac-1e7572bc03da" />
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

B <- ggplot() +
  geom_sf(data = study_area, fill = "gray95", color = "black") +        # country border
  geom_sf(data = districts, fill = NA, color = "black", size = 0.3) +   # district boundaries
  geom_sf(data = veg_sf, aes(color = veg_index), size = 0.5, alpha = 0.6) +  # points
  scale_color_viridis(name = "Vegetation Index") +
  labs(title = "Vegetation Index Map of Bangladesh") +
  annotation_scale(location = "bl", width_hint = 0.3, unit_category = "metric") +
  annotation_north_arrow(location = "tr", which_north = "true",
                         style = north_arrow_nautical()) +
  theme_minimal(base_size = 13)

# Save the map
ggsave(
  filename = "J:/Bangladesh_vegetation_index_map.png",
  plot = B,
  width = 10,
  height = 8,
  dpi = 300
)


<img width="3000" height="2400" alt="6511Bangladesh_vegetation_index_map" src="https://github.com/user-attachments/assets/2f7583c6-9d99-421a-ab4a-3a075153aeb4" />
