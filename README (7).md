# Visualizing Inequalities in Life Expectancy

An R notebook that explores inequalities in life expectancy at birth around the world, using `dplyr`, `tidyr` and `ggplot2`. It builds two scatter plots from United Nations data, one comparing men and women across countries and one showing how life expectancy changed over time.

## Dataset

Data comes from the [United Nations Statistics Division (GenderStat)](http://data.un.org/Data.aspx?d=GenderStat&f=inID:37&c=1,2,3,4,5,6&s=crEngName:asc,sgvEngName:asc,timeEngName:desc&v=1). The notebook reads it from `datasets/UNdata.csv`.

| Column | Description |
|--------|-------------|
| `Country.or.Area` | Country or area name |
| `Subgroup` | `Female` or `Male` |
| `Year` | Five-year period, e.g. `2000-2005`, `1985-1990` |
| `Source` | UN source of the estimate |
| `Unit` | Unit of measure (years) |
| `Value` | Average life expectancy at birth |

## Project Structure

```
.
├── Project_Visualizing_Inequalities_in_Life_Expectancy.ipynb
├── datasets/
│   └── UNdata.csv
└── README.md
```

## Requirements

- R 3.5+ with the IRkernel (the notebook uses the `ir` kernel)
- R packages: `dplyr`, `tidyr`, `ggplot2`
- Jupyter

```r
install.packages(c("dplyr", "tidyr", "ggplot2", "IRkernel"))
IRkernel::installspec()
```

## What the Notebook Covers

| # | Section | What it does |
|---|---------|--------------|
| 1 | UN life expectancy data | Introduces the data and loads it with `read.csv` |
| 2 | Men vs. women by country | Filters to 2000-2005 and reshapes with `spread` into one row per country with `Female` and `Male` columns |
| 3 | Visualize I | Basic scatter plot of male (x) vs. female (y) life expectancy |
| 4 | Reference lines I | Equal axis limits (35 to 85) and a dashed diagonal (`geom_abline`); points above the line are countries where women live longer |
| 5 | Titles and labels | Adds title, subtitle, caption (data source) and axis labels; semi-transparent green points |
| 6 | Highlighting countries I | Labels the 3 countries with the largest gap in each direction, using `theme_bw()` |
| 7 | Evolution by gender | Builds `subdata2`: the change in life expectancy between 1985-1990 and 2000-2005, per gender |
| 8 | Visualize II | Scatter plot of male vs. female change |
| 9 | Reference lines II | Adds horizontal and vertical lines at 0 to show which countries gained or lost life expectancy |
| 10 | Highlighting countries II | Labels the 3 countries with the largest decrease and the 3 with the largest increase in combined life expectancy |

## Usage

```bash
jupyter notebook Project_Visualizing_Inequalities_in_Life_Expectancy.ipynb
```

Place `UNdata.csv` in a `datasets/` folder next to the notebook and run the cells in order.

## Notes

- `spread()` still works but has been superseded by `pivot_wider()` in current `tidyr`.
- In the final cell, the objects are named `top` (the three countries with the biggest combined decrease) and `bottom` (the three with the biggest increase), which is the reverse of what the names suggest.
- The `guide=FALSE` argument inside `ggplot()` in the last cell has no effect.
