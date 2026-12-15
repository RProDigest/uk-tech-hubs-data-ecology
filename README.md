# UK Tech Hubs: Data Ecology in London and Manchester

A geospatial and strategic analysis of the UK's technology clusters, with a closer look at **London** and **Manchester**. Built in R with `ggplot2`, `sf` and `mapview`, alongside a 12-slide presentation for the DS-7001 Data Ecology module at the University of East London (June 2025).

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![ggplot2](https://img.shields.io/badge/ggplot2-1A162D)
![sf](https://img.shields.io/badge/sf-geospatial-2E8B57)
![mapview](https://img.shields.io/badge/mapview-interactive%20maps-1F78B4)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

![UK Tech Hub Ecosystem: activity and specialisations](Plots/UK_Tech_Hubs_Map.png)

---

## What the analysis shows

| Output | What it is |
|---|---|
| **UK tech hubs map** | Eight hubs plotted by **tech activity score** (1 to 10), coloured by tier (**Primary**, **Secondary**, **Emerging**) and labelled with each hub's specialisations, e.g. FinTech, Life Sciences, AI |
| **London cluster map** | Interactive `mapview` map of eight London hubs, from Level39 in Canary Wharf to Tech City in Shoreditch, each with its type |
| **Manchester cluster map** | Interactive `mapview` map of eight Manchester hubs, including MediaCityUK, The Sharp Project and Manchester Science Park |
| **London vs Manchester table** | Side-by-side comparison on funding access, talent density, informational economy, constraints and entrepreneur appeal, saved as an interactive HTML table |
| **Presentation** | 12 slides on the geography of UK tech clusters, the two city deep dives, startups' role in big data, AI and sustainability, ecosystem infrastructure, and strategy after the pandemic |

---

## Repository structure

```
uk-tech-hubs-data-ecology/
├── README.md
├── Code/
│   └── uk_tech_hubs_maps.R                 # builds the maps and the comparison table
├── Data/
│   └── ManLon.xlsx                         # London vs Manchester comparison criteria
├── Plots/
│   ├── UK_Tech_Hubs_Map.png                # static UK map (10 × 8 in, 900 dpi)
│   └── UK_Tech_Hubs_Table.html             # interactive comparison table
└── Slides/
    └── Data_Ecology_in_UK_Tech_Hubs.pptx   # 12-slide presentation
```

---

## Run it yourself

1. Clone the repository:

   ```bash
   git clone https://github.com/RProDigest/uk-tech-hubs-data-ecology.git
   cd uk-tech-hubs-data-ecology
   ```

2. Open the folder in RStudio (or set it as your working directory) and run:

   ```r
   source("Code/uk_tech_hubs_maps.R")
   ```

   The script installs any missing packages with `pacman`, saves the UK map and the comparison table into `Plots/`, and opens the two interactive cluster maps in the viewer. It also runs from inside `Code/`.

**Packages:** `tidyverse`, `sf`, `rnaturalearth`, `rnaturalearthdata`, `ggrepel`, `scales`, `mapview`, `leafpop`, `htmlwidgets`, `readxl` and `reactablefmtr`.

---

## How it works

1. **Base map:** the UK outline comes from Natural Earth via `rnaturalearth`, as an `sf` object.
2. **Hub data:** each hub's coordinates, specialisations, activity score and tier are held in a data frame, then converted to `sf` points.
3. **Static map:** `ggplot2` draws the hubs sized by activity and coloured by tier, and `ggrepel` keeps the city and specialisation labels from overlapping.
4. **Cluster maps:** `mapview` with `leafpop` pop-ups shows each London and Manchester hub by name and type, over a choice of basemaps.
5. **Comparison table:** `readxl` reads `ManLon.xlsx`, and `reactablefmtr` styles it as an interactive table saved with `htmlwidgets`.

---

## References

- [Tech Nation (2021)](https://technation.io/report2021/)
- [Centre for Cities (2020)](https://www.centreforcities.org)
- [Big Data London (2022)](https://bigdataldn.com)
- [UK Digital Strategy (2021)](https://www.gov.uk/government/publications/uk-digital-strategy)
- Further sources are listed on the final slide of the presentation.

Map data: Natural Earth, ONS and Tech City UK reports.

---

## Author

**Mubanga Nsofu** · MSc Data Science, University of East London · [GitHub](https://github.com/RProDigest) · [X](https://x.com/RProDigest) · [LinkedIn](https://www.linkedin.com/in/mubanga-nsofu/)

---

## License

[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0).

## Acknowledgements

University of East London, DS-7001 Data Ecology module; Natural Earth, ONS and the R open-source community.
