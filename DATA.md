# Data Description

**Dataset:** Palmer Archipelago (Antarctica) Penguin Data, raw version (`penguins_lter.csv`)

**Source:** https://www.kaggle.com/datasets/parulpandey/palmer-archipelago-antarctica-penguin-data

**Original collectors:** Dr. Kristen Gorman and the Palmer Station Long Term Ecological Research (LTER) Program

**Time period:** 2007–2009

**License:** CC0 (public domain)

**Each row** represents one adult penguin. The raw file has 344 rows and 17 columns.

## Columns I use

| Column | Type | Description |
|---|---|---|
| Species | Categorical | Adelie, Chinstrap, or Gentoo |
| Island | Categorical | Biscoe, Dream, or Torgersen |
| Culmen Length (mm) | Numeric | Bill length in millimeters |
| Culmen Depth (mm) | Numeric | Bill depth in millimeters |
| Flipper Length (mm) | Numeric | Flipper length in millimeters |
| Body Mass (g) | Numeric | Body mass in grams |
| Sex | Categorical | MALE or FEMALE (some missing or invalid) |

## Known issues

2 penguins are missing all body measurements, 10 are missing sex, and 1 has an invalid sex value ("."). All penguins come from one region and a three-year window.
