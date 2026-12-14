# Coastal Species and Wanderers at Sea

DSA2101 (Data Visualisation) group project, National University of Singapore, November 2026.

**Question:** Can we group seabirds by where they were seen, and how often was each group recorded near land at different wind strengths?

The data comes from ship-based seabird censuses recorded between 1969 and 1990 around Australia, New Zealand and the Southern Ocean ([TidyTuesday, 14 April 2026](https://github.com/rfordatascience/tidytuesday)).

## My contribution

This was a six-person team project. I produced Visualisation 3 (below) and its robustness checks: comparing how often Coastal and Wanderer species were recorded in near-land censuses across wind strengths, and testing whether the result held at 50 km and 25 km cut-offs.

![Share of near-land censuses recording each group, by wind strength](figures/wind_dumbbell_plot.png)

## Approach

1. Cleaned the ships and birds tables and computed each census's distance from the nearest coast on a 0.1° grid.
2. Built two features per species (how spread out its sightings were, and its median distance from land) and used k-means (k = 2) to split species into **Coastal** and **Wanderer** groups.
3. Mapped where each group dominated.
4. For full 10-minute censuses within 100 km of land with wind recorded, compared the share of censuses in which each group appeared at each Beaufort wind class.

## Key finding

In calm or light winds, Coastal species appeared in 85.8% of near-land censuses against 55.6% for Wanderers. The gap closed as wind rose, and Wanderers led at Beaufort 7 and 8+, consistent with wind-assisted soaring in species such as albatrosses.

## Tools

Python, pandas, NumPy, scikit-learn (k-means), matplotlib, cartopy, global-land-mask

## Running the notebook

Open `seabird_analysis.ipynb` in Jupyter. The first code cell installs `global-land-mask` and `cartopy`. The data is read directly from the TidyTuesday repository.

## Team

Chua Qi Yang Ethan, Gabriel Kuan Wen Jie, Leonard Lai Xun Han, Mok Jia Yu, Poon Jung Yun Edson, Wong Ming Jinn
