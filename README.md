# Eaton and Palisades Fires: False Color Imagery and Land Cover Analysis

## About

This repository contains a geospatial analysis of the January 2025 Eaton and Palisades fires in Los Angeles County, completed for EDS 220: Working with Environmental Datasets at the UCSB Bren School of Environmental Science & Management. It includes two Jupyter notebooks:

- **False color imagery:** Uses Landsat 8 imagery from February 2025 to create true color and false color (SWIR, NIR, red) images, and maps the false color image with both fire perimeters. False color imagery makes burned areas stand out because burned land reflects strongly in shortwave infrared and weakly in near-infrared, while healthy vegetation does the opposite.
- **Land cover statistics:** Combines the fire perimeters with a 2023 land cover map from the Microsoft Planetary Computer to calculate the area and percentage of each land cover class (such as rangeland, trees, and built area) within each perimeter, and compares the two fires.

## Repository Structure

```
eaton-palisades-fires-analysis
│   README.md                        # Overview of the repository
│   .gitignore
│
├── notebooks
│   ├── false-color-image.ipynb      # False color imagery of the fire scars
│   └── land-cover-stats.ipynb       # Land cover statistics within the fire perimeters
│
└── data                             # Not tracked by git; see Data section
```

## Data

The data is not stored in this repository. To run the notebooks, download the files below and place them in a `data/` folder at the root of this repository.

- **Landsat 8 imagery** (`landsat8-2025-02-23-palisades-eaton.nc`): A clipped subset of Landsat 8 Collection 2 Level-2 surface reflectance data from February 23, 2025, containing the red, green, blue, near-infrared, and shortwave infrared bands. Originally accessed through the Microsoft Planetary Computer and available through the EDS 220 course Google Drive. For visualization and educational purposes only.
- **Fire perimeters:** Dissolved perimeters of the Eaton and Palisades fires as of January 21, 2025, from the [Palisades and Eaton Dissolved Fire Perimeters (2025)](https://egis-lacounty.hub.arcgis.com/datasets/ad51845ea5fb4eb483bc2a7c38b2370c) dataset on the LA County Enterprise GIS hub (source: CAL FIRE). The false color notebook uses the GeoJSON files (`Eaton_Perimeter_20250121.geojson`, `Palisades_Perimieter_20250121.geojson`) and the land cover notebook uses the shapefiles (`Eaton_Perimeter_20250121/`, `Palisades_Perimeter_20250121/`). All are available through the EDS 220 course Google Drive.
- **Land cover class labels** (`io-lulc-9-class-labels.csv`): A table with the code, name, and official color of each land cover class, available through the EDS 220 course Google Drive.
- **Land cover:** The [10m Annual Land Use Land Cover (9-class) V2](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02) maps from Impact Observatory, Microsoft, and Esri. Accessed directly in the land cover notebook through the Microsoft Planetary Computer STAC catalog, so there is nothing to download.

## Author

Kailani Latimer ([GitHub](https://github.com/kailani-boop))

## References

- EDS 220: Working with Environmental Datasets. Assignment 4 instructions: [https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/assignment4-palisades-eaton-fires.html](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/assignment4-palisades-eaton-fires.html)
- EDS 220: Working with Environmental Datasets. Land cover statistics lesson: [LESSON URL]
- U.S. Geological Survey. (2020). *Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* [Dataset]. Accessed via Microsoft Planetary Computer. [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2)
- Impact Observatory, Microsoft, & Esri. (2023). *10m Annual Land Use Land Cover (9-class) V2* [Dataset]. Microsoft Planetary Computer. [https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)
- Microsoft Open Source, McFarland, M., Emanuele, R., Morris, D., & Augspurger, T. (2022). *microsoft/PlanetaryComputer: October 2022* (2022.10.28). Zenodo. [https://doi.org/10.5281/zenodo.7261897](https://doi.org/10.5281/zenodo.7261897)
- Los Angeles County Enterprise GIS. (2025). *Palisades and Eaton dissolved fire perimeters (2025)* [Dataset]. Data source: CAL FIRE. Retrieved December 2, 2026, from [https://egis-lacounty.hub.arcgis.com/datasets/ad51845ea5fb4eb483bc2a7c38b2370c](https://egis-lacounty.hub.arcgis.com/datasets/ad51845ea5fb4eb483bc2a7c38b2370c)
- Riebeek, H. (2014). *Why is that forest red and that cloud blue? How to interpret a false-color satellite image.* NASA Earth Observatory. [https://earthobservatory.nasa.gov/features/FalseColor](https://earthobservatory.nasa.gov/features/FalseColor)
- U.S. Geological Survey. *What are the band designations for the Landsat satellites?* [https://www.usgs.gov/faqs/what-are-band-designations-landsat-satellites](https://www.usgs.gov/faqs/what-are-band-designations-landsat-satellites)
- U.S. Geological Survey. *Common Landsat band combinations.* [https://www.usgs.gov/media/images/common-landsat-band-combinations](https://www.usgs.gov/media/images/common-landsat-band-combinations)