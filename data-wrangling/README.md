# Data files for Data Wrangling with Python

Load any file straight into a notebook:

```python
import pandas as pd

base = "https://raw.githubusercontent.com/c-marq/datasets/main/data-wrangling/"
df = pd.read_csv(base + "ramen-reviews.csv")
```

Please keep the credit line with any file you reuse.

## Practice data made for teaching

The rows do not describe real people, prices, products or events.

| File | What it is | Credit |
|---|---|---|
| `avocado-sales.csv` | Weekly avocado prices and sales by market | Made from scratch. Market names are real places, every number is invented |
| `ramen-reviews.csv` | Instant noodle reviews | Made from scratch. Brands are invented |
| `basketball-shots.json`, `basketball-shots.csv`, `basketball-shots-cleaned.csv`, `basketball-player-points.csv`, `basketball-games.csv` | One season of an invented team | Made from scratch. League, teams and players are invented |
| `laptop-listings.csv` | Laptops for sale in an invented marketplace | Made from scratch. Brands, models and prices are invented |
| `student-exams-lookalike.csv` | Student scores and background | See credit 1 |
| `cars-lookalike.csv`, `cars-lookalike-cleaned.csv` | Car specifications and prices | See credit 2 |
| `heart-study-lookalike.csv`, `heart-study-lookalike.dta` | Heart patient study. Not for medical conclusions | See credit 3 |
| `work-survey-lookalike.csv`, `work-survey-lookalike.dta`, `work-survey-lookalike-stata.zip` | Jobs, schooling, hours and ratings | See credit 4 |

1. Data: synthetic rows modeled on Cortez, P. (2008). Student Performance [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: new rows were sampled with SDV from a model of the original; nine columns were kept and renamed; some categories were merged; grades were multiplied by 5. This data does not describe real people.
2. Synthetic look-alike built from: Schlimmer, J. (1985). Automobile [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B01C. Licensed under CC BY 4.0. Changes: values resampled with SDV, model names invented, spelling errors added.
3. Synthetic data modeled on: Heart Failure Clinical Records [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5Z89R. CC BY 4.0. Introductory paper: Chicco, D. and Jurman, G., BMC Medical Informatics and Decision Making 20, 16, https://doi.org/10.1186/s12911-020-1023-5. Changes: sex column removed, two columns renamed, new synthetic records sampled with SDV.
4. Synthetic look-alike built from: Becker, B. & Kohavi, R. (1996). Adult [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5XW20. Licensed under CC BY 4.0. Changes: columns removed and renamed, labels reworded, rows with unknown jobs and three very small groups dropped, new rows sampled from the original's patterns, and three made-up rating columns added.

## Public data

| File | What it is | Terms and credit |
|---|---|---|
| `childhood-mortality.csv`, `childhood-mortality-prepared.csv`, `childhood-mortality-wide.csv`, `childhood-mortality-missing.csv` | U.S. childhood death rates, 1900 to 2018 | Public domain, U.S. government. National Center for Health Statistics. NCHS - Childhood Mortality Rates. Data accessed January 1, 2027. Available from: https://data.cdc.gov/d/v6ab-adf5. Changes: column names as in the CDC export. Prepared: columns renamed to AgeGroup and DeathRate, age labels padded (01-04 Years). Wide: one row for each year and one column for each padded age label. Missing: the prepared file with seven values removed on purpose for teaching |
| `penguins.csv` | Penguin measurements | CC0 1.0. Horst AM, Hill AP, Gorman KB (2020). palmerpenguins: Palmer Archipelago (Antarctica) penguin data. R package version 0.1.0. https://allisonhorst.github.io/palmerpenguins/. doi: 10.5281/zenodo.3960218 |
| `us-president-results-1976-2024.csv` | U.S. presidential election results by state, 1976 to 2024 | CC0 1.0. MIT Election Data and Science Lab, "U.S. President 1976-2024," Harvard Dataverse, https://doi.org/10.7910/DVN/42MVDX (version 10.1). File renamed, contents unchanged |
| `florida-wildfires.sqlite` | Florida fires, 1992 to 2015, and yearly totals for every state | Free to use. Short, Karen C. 2017. Spatial wildfire occurrence data for the United States, 1992-2015 [FPA_FOD_20170508]. 4th Edition. Fort Collins, CO: Forest Service Research Data Archive. https://doi.org/10.2737/RDS-2013-0009.4. Changes: Florida records only, 12 columns kept and renamed, dates rewritten as YYYY-MM-DD, yearly state totals added |
| `us-wildfires.sqlite`, `us-wildfires-cleaned.csv`, `us-wildfires-prepared.csv`, `us-wildfires-by-month.csv` | U.S. fires of 10 acres or more, 1992 to 2015 | Free to use. Short, Karen C. 2017. Spatial wildfire occurrence data for the United States, 1992-2015 [FPA_FOD_20170508]. 4th Edition. Fort Collins, CO: Forest Service Research Data Archive. https://doi.org/10.2737/RDS-2013-0009.4. Changes: fires under 10 acres removed. SQLite file: 10 columns kept. Cleaned file: repeated records removed, 6 columns kept and renamed, dates as YYYY-MM-DD. In the cleaned file 23,316 rows still match an earlier row in all six columns. They are separate fires at different places, not repeats. Prepared file: the cleaned file with fire names given capital first letters and two columns added, month and days burning (8 columns). Monthly file: totals of acres, days burning and fire count by state, year and month. Days burning counts only fires with a known containment date, so a month with none shows 0 |
| `florida-wages-2018.xlsx`, `florida-wages-2018.zip` | Wages by occupation, May 2018 | Public domain, U.S. government. Source: U.S. Bureau of Labor Statistics, Occupational Employment Statistics, May 2018. Changes: Florida areas and national cross-industry rows only, first sheet renamed |
| `president-polls-2016.csv` | 2016 U.S. presidential election polls | 2016 election forecast polls by FiveThirtyEight, from the Internet Archive copy of its original address. FiveThirtyEight says its data is CC BY 4.0 unless noted (https://github.com/fivethirtyeight/data). That this covers the file is an inference. File renamed, contents unchanged |
| `thanksgiving-2015-poll-data.csv` | Thanksgiving 2015 survey | "Thanksgiving 2015 poll data" by FiveThirtyEight, https://github.com/fivethirtyeight/data/tree/master/thanksgiving-2015, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Unchanged |
| `airport-claims-2002-2006.xlsx`, `airport-claims-2007-2009.xlsx`, `airport-claims-2007-2009-complete.csv` | Passenger claims | Source: U.S. Department of Homeland Security, TSA Claims Data, https://www.dhs.gov/tsa-claims-data, accessed January 1, 2027. The page states no license. The two Excel files are renamed, contents unchanged. `airport-claims-2007-2009-complete.csv` keeps the complete rows from 2007 to 2009, with dates rewritten as YYYY-MM-DD |
| `insurance-charges.csv` | 1,338 rows of yearly medical charges, no names. The records may be simulated, so don't draw conclusions about real people | Lantz, Brett. Machine Learning with R, Third Edition. Packt Publishing. insurance.csv from the publisher's code repository, https://github.com/PacktPublishing/Machine-Learning-with-R-Third-Edition, MIT License, Copyright (c) 2019 Packt. See `insurance-charges-LICENSE.txt`. File renamed, contents unchanged |
| `GlobalAirportDatabase.txt` | 9,300 airports | The Global Airport Database, version 0.0.2, by Arash Partow, https://www.partow.net/miscellaneous/airportdatabase/, MIT License. See `GlobalAirportDatabase-LICENSE.txt` and `GlobalAirportDatabase-readme.txt` |
| `cb_2024_us_state_20m.zip` | Map of U.S. states | Source: U.S. Census Bureau, 2024 Cartographic Boundary Files. Free to use with credit |
