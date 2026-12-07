# Data Analysis with Pandas and Python

![Python](https://img.shields.io/badge/Python-3-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Hands-on Jupyter notebooks, study notes, and 21 sample CSV/Excel datasets covering tabular data analysis in Python with Pandas. The repository progresses from `Series` and `DataFrame` fundamentals to multi-indexing, relational joins, `groupby` aggregations, time-series analysis, file I/O, and Matplotlib visualizations.

> Course study notes and reference materials from the Udemy course *Data Analysis with Pandas and Python* (Dec 2021 – Jan 2022). Personal notes under `Seccion_1/`–`Seccion_3/` are written in Spanish; the 13 curriculum notebooks under `Recursos/Documentos/Notebooks/` are in English.

![BlackBerry closing stock price chart rendered in Visualization.ipynb](docs/assets/bb-close-price.png)

## Overview

This repository organizes coursework and practice datasets into two parts:

- **Personal study notes (`Seccion_1/`–`Seccion_3/`)**: Environment setup with Anaconda/Conda and Jupyter shortcuts, a Python syntax refresher, and annotated `Series` exercises written while working through the initial modules.
- **Course reference notebooks and datasets (`Recursos/Documentos/`)**: 13 Jupyter notebooks paired with 19 CSV files and 2 Excel workbooks covering real-world data wrangling tasks—handling nulls and duplicates, filtering and mutating tables, reshaping with pivot tables and `melt`, merging multi-table restaurant sales, grouping Fortune 1000 records, manipulating dates, and plotting financial series.

It serves as a practical reference for data analysts moving from spreadsheet workflows (VLOOKUP, pivot tables) to programmatic analysis in Python and Pandas.

## Features

### Personal study notes

| Note / Notebook | Topics covered |
|---|---|
| [Seccion_1/Installation_Setup.md](Seccion_1/Installation_Setup.md) | Anaconda/Conda environment lifecycle, installing `bottleneck` and `numexpr`, `pip` vs `conda`, Jupyter shortcuts, and disabling Jedi autocomplete (`%config Completer.use_jedi = False`). |
| [Seccion_2/BONUS_Python_Course.ipynb](Seccion_2/BONUS_Python_Course.ipynb) | Python refresher: floor division (`//`), built-in casting, string methods (`.upper()`, `.lower()`, `.swapcase()`, `.title()`, `.capitalize()`, `.strip()`, `.replace()`, `.startswith()`), lists (`.pop()`, `.remove()`), and dictionaries. |
| [Seccion_3/Series.ipynb](Seccion_3/Series.ipynb) | Annotated exercises creating `pd.Series` from lists and dictionaries, mutability, summary methods (`.sum()`, `.product()`, `.mean()`), and attributes (`.size`, `.is_unique`, `.values`, `.index`, `.dtype`). |

### Course reference notebooks

| Notebook | Topics covered | Datasets |
|---|---|---|
| [Series.ipynb](Recursos/Documentos/Notebooks/Series.ipynb) | Creating `Series` from Python objects and CSVs, `.head()`/`.tail()`, sorting, `inplace`, indexing by position/label, `.get()`, math methods, `.idxmax()`/`.idxmin()`, `.value_counts()`, `.apply()`, `.map()`. | `pokemon.csv`, `google_stock_price.csv` |
| [DataFrames 1.ipynb](Recursos/Documentos/Notebooks/DataFrames%201.ipynb) | Shared attributes/methods, column selection and creation, broadcasting, `.value_counts()`, `.dropna()`, `.fillna()`, `.astype()`, `.sort_values()`, `.sort_index()`, `.rank()`. | `nba.csv`, `revenue.csv` |
| [DataFrames 2.ipynb](Recursos/Documentos/Notebooks/DataFrames%202.ipynb) | Conditional filtering, compound `AND`/`OR` masks, `.isin()`, `.isnull()`/`.notnull()`, `.between()`, `.duplicated()`, `.drop_duplicates()`, `.unique()`/`.nunique()`. | `employees.csv` |
| [DataFrames 3.ipynb](Recursos/Documentos/Notebooks/DataFrames%203.ipynb) | `.set_index()`/`.reset_index()`, `.loc[]`, `.iloc[]`, `.ix[]`, mutating cells/rows, renaming labels, dropping rows/columns, `.sample()`, `.nsmallest()`/`.nlargest()`, `.where()`, `.query()`, `.apply()`, `.copy()`. | `jamesbond.csv` |
| [Working with Text Data.ipynb](Recursos/Documentos/Notebooks/Working%20with%20Text%20Data.ipynb) | Starter notebook loading municipal payroll records, casting `Department` to `category`, and inspecting `.info()`, `.nunique()`, and `.count()` (remaining cells are blank practice prompts). | `chicago.csv` |
| [MultiIndex.ipynb](Recursos/Documentos/Notebooks/MultiIndex.ipynb) | Multi-level indexes (`.set_index()`, `.get_level_values()`, `.set_names()`, `.swaplevel()`, `.sort_index()`), `.transpose()`, `.pivot()`, `.stack()`/`.unstack()`, `.pivot_table()`, `pd.melt()`. | `bigmac.csv`, `worldstats.csv`, `salesmen.csv`, `foods.csv`, `quarters.csv` |
| [Groupby.ipynb](Recursos/Documentos/Notebooks/Groupby.ipynb) | Split-apply-combine with `.groupby()`, `.get_group()`, aggregations across single and multiple columns, `.agg()`, and iterating over groups. | `fortune1000.csv` |
| [Merging, Joining and Concatenating.ipynb](Recursos/Documentos/Notebooks/Merging,%20Joining%20and%20Concatenating.ipynb) | `pd.concat()`, `.append()`, inner/outer/left `pd.merge()`, joining on mismatched column names (`left_on`/`right_on`) or indexes (`left_index`/`right_index`), and `.join()`. | `Restaurant - *.csv` (5 files) |
| [Working with Dates and Times.ipynb](Recursos/Documentos/Notebooks/Working%20with%20Dates%20and%20Times.ipynb) | Python `datetime`, `Timestamp`, `DatetimeIndex`, `pd.to_datetime()`, `pd.date_range()`, `.dt` accessor, financial feeds via `pandas_datareader`, `.truncate()`, `DateOffset`, and `Timedelta`. | `ecommerce.csv`, online stock data |
| [Panels.ipynb](Recursos/Documentos/Notebooks/Panels.ipynb) | Legacy 3D `Panel` structure: axes, bracket/label/position slicing, `.major_xs()`/`.minor_xs()`, `.transpose()`, `.swapaxes()`, and conversion to/from MultiIndex `DataFrame`. | Online stock data (`pandas_datareader`) |
| [Input and Output.ipynb](Recursos/Documentos/Notebooks/Input%20and%20Output.ipynb) | Reading CSVs from public URLs, exporting with `.to_csv()`, importing single- and multi-sheet workbooks with `pd.read_excel()`, and writing Excel files via `pd.ExcelWriter`. | `Data - Single/Multiple Worksheet(s).xlsx`, public CSV URLs |
| [Visualization.ipynb](Recursos/Documentos/Notebooks/Visualization.ipynb) | Line charts via `.plot()`, Matplotlib style templates (`fivethirtyeight`, `dark_background`, `ggplot`), horizontal bar charts (`barh`), and pie charts for proportion breakdowns. | BlackBerry (`BB`) stock data (`pandas_datareader`) |
| [Options and Settings.ipynb](Recursos/Documentos/Notebooks/Options%20and%20Settings.ipynb) | Configuring display behavior with `pd.options.display`, `get_option()`, `set_option()`, `reset_option()`, `describe_option()`, `precision`, and `chop_threshold`. | Synthetic `numpy.random` DataFrames |

## Architecture

The notebooks follow both a progressive learning path (environment setup and Python basics into core Pandas data structures) and the standard tabular analysis pipeline practiced across the datasets:

```mermaid
flowchart LR
    subgraph FOUND["Foundations"]
        F1["Setup & Python Basics<br/>Seccion_1 & Seccion_2"] --> F2["Series & DataFrames<br/>Seccion_3, Series, DataFrames 1-3"]
    end

    subgraph PIPE["Data Analysis Workflow"]
        L["1. Load<br/>read_csv, read_excel,<br/>pandas_datareader"] --> C["2. Clean<br/>dropna, fillna, astype,<br/>drop_duplicates, to_datetime"]
        C --> T["3. Transform & Reshape<br/>loc/iloc, query, apply,<br/>MultiIndex, pivot, melt"]
        T --> A["4. Combine & Aggregate<br/>concat, merge, join,<br/>groupby, agg, pivot_table"]
        A --> V["5. Visualize & Export<br/>plot (line/barh/pie),<br/>to_csv, ExcelWriter"]
    end

    F2 --> L
```

| Stage | Core Pandas APIs | Primary notebooks |
|---|---|---|
| **Load** | `pd.read_csv()`, `pd.read_excel()`, `pandas_datareader` | `Series`, `Input and Output`, `Working with Dates and Times` |
| **Clean** | `.dropna()`, `.fillna()`, `.astype()`, `.drop_duplicates()`, `pd.to_datetime()` | `DataFrames 1`, `DataFrames 2`, `Working with Text Data`, `Working with Dates and Times` |
| **Transform & Reshape** | `.loc[]`, `.iloc[]`, `.query()`, `.apply()`, `.map()`, `.stack()`/`.unstack()`, `pd.melt()` | `DataFrames 3`, `MultiIndex`, `Options and Settings` |
| **Combine & Aggregate** | `pd.concat()`, `pd.merge()`, `.join()`, `.groupby()`, `.agg()`, `.pivot_table()` | `Groupby`, `Merging, Joining and Concatenating`, `MultiIndex` |
| **Visualize & Export** | `.plot()`, `plt.style.use()`, `.to_csv()`, `pd.ExcelWriter` | `Visualization`, `Input and Output` |

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Tabular data & arrays | [Pandas](https://pandas.pydata.org/docs/), [NumPy](https://numpy.org/doc/) |
| Visualization | [Matplotlib](https://matplotlib.org/) (`%matplotlib inline`, built-in style sheets) |
| External data & spreadsheets | `pandas-datareader`, CSV and Excel (`.xlsx`) datasets |
| Interactive notebooks | [Jupyter Notebook](https://jupyter.org/documentation) |
| Environment & acceleration | Anaconda / Conda (`bottleneck`, `numexpr` documented in `Seccion_1`) |

## Getting started

### Browse without installing

All `.ipynb` notebooks include saved cell outputs—including rendered tables and Matplotlib charts in `Visualization.ipynb`—so you can read them directly on GitHub without setting up a local Python environment.

### Run notebooks locally

**Prerequisites:** Python 3 (or Anaconda/Miniconda) and Jupyter Notebook.

```bash
git clone https://github.com/benedetto597/Data_Analysis_Pandas.git
cd Data_Analysis_Pandas

python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install pandas numpy matplotlib jupyter openpyxl pandas-datareader

jupyter notebook
```

Alternatively, using Conda (as documented in [Seccion_1/Installation_Setup.md](Seccion_1/Installation_Setup.md)):

```bash
conda create --name pandas-course python=3.11 pandas numpy matplotlib jupyter openpyxl bottleneck numexpr
conda activate pandas-course
jupyter notebook
```

### Path and compatibility notes

- **Dataset paths:** The reference notebooks under `Recursos/Documentos/Notebooks/` load files by bare filename (for example, `pd.read_csv("nba.csv")`). Before re-executing cells, point the path to `../Pandas/<filename>` or copy the datasets from `Recursos/Documentos/Pandas/` into the notebook folder.
- **Legacy Pandas APIs:** The course reference notebooks were originally authored on a pre-1.0 Pandas release. When running on Pandas 2.x, a few cells require updates or are read-only reference: `pandas.Panel` (`Panels.ipynb`), `.ix[]` (`DataFrames 3.ipynb`), `DataFrame.append()` (`Merging, Joining and Concatenating.ipynb`), `sheetname=` and `ExcelWriter.save()` (`Input and Output.ipynb`), and retired Yahoo/Google Finance endpoints in `pandas_datareader` (`Visualization.ipynb`, `Working with Dates and Times.ipynb`, `Panels.ipynb`).

## Project structure

```text
Data_Analysis_Pandas/
├── Seccion_1/
│   └── Installation_Setup.md        # Conda setup, package install, Jupyter shortcuts
├── Seccion_2/
│   └── BONUS_Python_Course.ipynb    # Python crash course notes and exercises
├── Seccion_3/
│   └── Series.ipynb                 # Personal study notes and exercises on pd.Series
├── Recursos/
│   └── Documentos/
│       ├── Notebooks/               # 13 course reference notebooks (Series through Options)
│       └── Pandas/                  # 21 sample datasets (19 CSV files, 2 Excel workbooks)
├── docs/
│   └── assets/
│       └── bb-close-price.png       # Sample Matplotlib chart extracted from Visualization.ipynb
└── LICENSE                          # MIT License
```

## License

[MIT](LICENSE) © 2021 Edgar Benedetto
