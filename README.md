# DSA 107 Labs: Applied Data Analysis in Python

**Weekly hands-on notebooks from the Data Science & Analytics Laboratory (DSA 107) at Gebze Technical University, Fall 2026.**

Each lab takes a real public dataset through the same workflow: get the data, check it, clean it, analyse it and explain the result in plain language.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-k--NN-F7931E?logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## Overview

This repository holds my weekly lab work for DSA 107, the practical course that goes with the DSA 101 lecture. Every notebook can be run from top to bottom, and every figure has axis labels and a title. Each analysis ends with a written interpretation that says what the numbers mean and what they do **not** show.

The labs cover the core analyst toolkit:

- **Getting data:** reading CSVs, calling a REST API (World Bank) and pulling tables out of a web page (Wikipedia)
- **Cleaning data:** hidden missing values, numbers stored as text, duplicate keys, inconsistent labels and validated joins
- **Analysis:** group comparisons, rates vs. counts, correlation, confounding variables
- **Statistical inference by simulation:** sampling distributions, permutation tests, bootstrap confidence intervals
- **First machine-learning models:** k-nearest neighbours with feature scaling and linear regression, both with a train/test evaluation

## Highlights

- **Found a confounder.** US cars average about 10 mpg less than Japanese cars (20.1 vs 30.5), but among 4-cylinder cars alone the gap shrinks to 3.8 mpg, so engine size explains most of the difference ([Lab 3](#labs)).
- **Found missing values hidden as `"-"`.** In the FiveThirtyEight biopics data I uncovered these hidden missing values, converted box-office text like `$18.3M` into numbers, and showed the data is **not** missing at random: 95% of 1950s films have no box office, against 9% of 1990s films ([Lab 5](#labs)).
- **Showed why scaling matters.** Without z-score scaling, k-NN classifies a new penguin as *Adelie*. With scaling it says *Chinstrap*, which matches the plot. Tuned on a held-out test set, the model reaches **95.1% accuracy** ([Lab 9](#labs)).
- **Wrote results for non-technical readers.** Each hypothesis test ends with a conclusion a restaurant manager could act on, without jargon such as "significant" or "reject" ([Lab 8](#labs)).

## Labs

| # | Topic | Dataset | Skills | Key result | Notebook |
|---|---|---|---|---|---|
| 01 | First look at a dataset | Palmer Penguins | `read_csv`, `info`, `describe`, missing values, filtering, scatter plot | 344 penguins, 7 columns; Gentoo are 36% of the sample; `sex` has the most missing values (11) | [View](Lab01_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab01_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 02 | One variable, then two | Titanic (891 passengers) | `value_counts`, `crosstab`, joint vs. conditional distributions, histograms | 63.0% of first-class passengers survived vs. 24.2% of third class; fare mean ($32.20) is far above the median ($14.45), so the data is right-skewed | [View](Lab02_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab02_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 03 | Groups and two quantitative variables | Auto MPG (398 cars) | boolean masks, `groupby` + `unstack`, correlation, box plots | r(weight, mpg) = −0.83; the USA–Japan mpg gap mostly comes from cylinder count | [View](Lab03_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab03_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 04 | Getting data from the web | World Bank API, Wikipedia HDI table | `requests`, status codes, JSON → `json_normalize`, type fixing, `read_html` | 296 API records → 217 real countries after removing regional aggregates; picked the HDI table out of 14 on the page | [View](Lab04_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab04_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 05 | Cleaning and combining data | FiveThirtyEight Biopics + Bechdel | sentinel values, text → numbers, de-duplication by key, missingness analysis, validated left join | 761 rows → 672 unique films; missing box office depends on decade; 82 films matched in a `one_to_one` join | [View](Lab05_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab05_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 06 | Chance, samples and simulation | NYC Taxi rides (6,433) | NumPy random generators, law of averages, sampling loops, square-root law | SD of the sample mean: 1.65 (n = 50) vs. 0.80 (n = 200), a ratio of 2.05 ≈ √4; 61 heads in 100 flips happens in only 1.7% of fair-coin simulations | [View](Lab06_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab06_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 07 | **Mini analysis, start to finish** (self-planned) | Ramen Ratings (3,180 reviews) | end-to-end workflow: profiling, label cleaning, group comparison, effect size vs. spread, checking a third variable | Japan 3.91★ vs. South Korea 3.81★, but the 0.1★ gap is small next to the spread (SD ≈ 0.9) and is not the same in every packaging style | [View](Lab07_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab07_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 08 | Testing a claim | Restaurant Tips (244 bills) | permutation test, two-sided p-value, bootstrap 95% CI, plain-language reporting | Smoker vs. non-smoker tip gap of 0.39 pp, p = 0.65, consistent with chance; mean tip 16.1%, 95% CI [15.35%, 16.91%] | [View](Lab08_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab08_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 09 | Distances and k-NN | Palmer Penguins | Euclidean distance, z-score scaling, k-NN by hand and with scikit-learn, train/test split, choosing k | Scaling changes the prediction; best test accuracy 0.951, first reached at k = 5 | [View](Lab09_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab09_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| 10 | Lines and loss | Palmer Penguins (342) | `LinearRegression`, MSE/RMSE, constant baseline, `train_test_split`, extrapolation | Test RMSE 352 g for the line vs. 815 g for the constant model | [View](Lab10_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/Lab10_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |
| Make-up | From raw data to advice | Coffee Ratings (1,339 coffees) | cleaning impossible values, `groupby`, permutation test, `LinearRegression` vs. mean baseline, within-country check | Cleaning moved r(altitude, score) from −0.01 to 0.24; high-grown coffees score 1.46 points more, but test RMSE is 2.80 vs. 2.82 for the mean, and the gap disappears inside Mexico | [View](LabMakeup_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) · [Colab](https://colab.research.google.com/github/Deykuz/dsa107-labs/blob/main/LabMakeup_Utku_Zeyd_%C3%87%C4%B1nar.ipynb) |

> New labs are added weekly during the semester.

## Selected figures

<table>
  <tr>
    <td width="50%"><img src="figures/lab04_world_bank_capitals.png" alt="Capital cities from the World Bank API plotted by longitude and latitude, coloured by region"><br><sub><b>Lab 4:</b> Capital cities from the World Bank API. The world map appears from nothing but two columns of coordinates.</sub></td>
    <td width="50%"><img src="figures/lab03_mpg_vs_weight.png" alt="Scatter plot of fuel efficiency against car weight, coloured by origin"><br><sub><b>Lab 3:</b> Heavier cars use more fuel (r = −0.83). US cars sit mostly in the heavy, low-mpg corner.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="figures/lab06_sampling_distribution.png" alt="Histogram of individual taxi fares next to the much narrower histogram of 10,000 sample means"><br><sub><b>Lab 6:</b> The data (one fare per ride) vs. the statistic (one mean per sample of 50). Same population, very different spread.</sub></td>
    <td width="50%"><img src="figures/lab09_knn_accuracy.png" alt="k-NN test accuracy for k from 1 to 150"><br><sub><b>Lab 9:</b> Test accuracy for every k from 1 to 150. Noisy for small k, a stable plateau, then underfitting for large k.</sub></td>
  </tr>
</table>

## Skills demonstrated

| Area | Details |
|---|---|
| Data acquisition | CSV over HTTP, REST API requests with status-code checks, nested JSON flattening, HTML table extraction with an identifying `User-Agent` |
| Data cleaning | sentinel values, `to_numeric(errors="coerce")`, unit conversion, duplicate detection by business key, label standardisation, `merge(..., validate="one_to_one")` with row-count checks |
| Exploratory analysis | distributions, conditional rates, grouped summaries, correlation, recognising confounders and small-sample traps |
| Statistics | sampling distributions, square-root law, permutation tests, bootstrap confidence intervals, correct interpretation of p-values and CIs |
| Machine learning | feature scaling, k-NN classification, train/test split with stratification, hyper-parameter search, overfitting vs. underfitting |
| Communication | labelled figures, every claim backed by a number, limitations stated, conclusions written for non-technical readers |

## Tech stack

Python 3.11 · pandas · NumPy · Matplotlib · seaborn · scikit-learn · requests · Jupyter / Google Colab · Git & GitHub

## How to run

**In the browser (no setup):** click any **Colab** link in the table above, then choose *Runtime → Run all*.

**Locally:**

```bash
git clone https://github.com/Deykuz/dsa107-labs.git
cd dsa107-labs
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

All datasets are loaded from public URLs inside the notebooks, so you don't need to download any data. Labs 4–9 need an internet connection.

## Repository structure

```
dsa107-labs/
├── Lab01_…ipynb … Lab09_…ipynb   # one notebook per weekly lab
├── figures/                      # selected figures used in this README
├── requirements.txt              # Python dependencies
└── README.md
```

## About this repository

- **Course context:** DSA 107 Data Science & Analytics Laboratory, Department of Data Science and Analytics, Gebze Technical University (Fall 2026).
- **Authorship:** The lab handouts, questions and some ready-made cells were written by the course instructors. The code that answers each goal, the outputs and the written interpretations are my own work.
- **Data sources:** Palmer Penguins (Gorman et al.), Titanic, Auto MPG (UCI), NYC Taxi and Restaurant Tips (Bryant & Smith, 1995) via the [seaborn-data](https://github.com/mwaskom/seaborn-data) repository; the [World Bank Country API](https://datahelpdesk.worldbank.org/knowledgebase/articles/898590-country-api-queries); the Wikipedia *List of countries by Human Development Index*; [FiveThirtyEight](https://github.com/fivethirtyeight/data) Biopics and Bechdel data; Ramen Ratings from [TidyTuesday](https://github.com/rfordatascience/tidytuesday) / *The Ramen Rater*.

## Author

**Utku Zeyd Çınar**, Data Science & Analytics student at Gebze Technical University. I'm interested in data analysis, dashboards, web scraping and practical automation.

GitHub: [@Deykuz](https://github.com/Deykuz)
