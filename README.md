# Datasets used in my Medium articles

Each file is here so the code in the articles can load it directly. The data belongs to its original sources, listed below. Please keep the credit if you reuse a file.

| File | What it is | Source | License |
|---|---|---|---|
| `online-retail.xlsx` | UK online gift retailer, invoice lines from Dec 2010 to Dec 2011, 541,909 rows, in British pounds | Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `bread-basket.csv` | The Bread Basket bakery in Edinburgh, one row per item on a receipt, Oct 2016 to Apr 2017, 20,507 rows | [OpenML 43422](https://www.openml.org/d/43422). First shared on Kaggle as [Transactions from a bakery](https://www.kaggle.com/datasets/sulmansarwar/transactions-from-a-bakery) | CC0 on OpenML. The first Kaggle upload does not state a license |
| `tourism.csv` | Australian domestic overnight trips by region, state and purpose, quarterly from 1998 to 2016, 23,408 rows | `tourism` in the R package [tsibble](https://tsibble.tidyverts.org/reference/tourism.html). Original data: Tourism Research Australia | GPL-3 (the package's license) |
| `austourists.csv` | International tourist visitor nights in Australia, quarterly from 1999 | `austourists` in the R package [fpp2](https://cran.r-project.org/package=fpp2). Original data: Tourism Research Australia | GPL-3 (the package's license) |

## Loading a file in Python

```python
import pandas as pd

url = "https://raw.githubusercontent.com/c-marq/datasets/main/bread-basket.csv"
df = pd.read_csv(url)
```
