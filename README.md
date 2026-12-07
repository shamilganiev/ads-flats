# Apartment Listings Research · Исследование объявлений о продаже квартир

Exploratory data analysis of apartment-for-sale listings in Saint Petersburg and nearby localities, based on several years of archived data from the Yandex Realty service. The goal is to find out which parameters drive the market price of an apartment, as groundwork for an automated system that flags anomalous and fraudulent listings.

**Stack:** Python, pandas, NumPy, Matplotlib, seaborn, Jupyter

| Version | Notebook |
|---|---|
| 🇬🇧 English | [en/real_estate_analysis.ipynb](en/real_estate_analysis.ipynb) |
| 🇷🇺 Русский | [ru/real_estate_analysis.ipynb](ru/real_estate_analysis.ipynb) |

## What the analysis covers

- **Data cleaning:** missing values and anomalies in 15 columns (ceiling height, room count, distances to parks, ponds and the airport, and more), data type fixes, duplicate check.
- **Feature engineering:** price per square meter; listing day of week, month and year; floor category (first / last / other); living-to-total and kitchen-to-total area ratios.
- **Time to sell:** median of 95 days and a much longer mean, driven by listings that stayed up for years.
- **Price drivers:** price correlates strongly with total area (0.79), less with the number of rooms (0.5), and falls with distance from the center (−0.29). First-floor apartments are slightly cheaper; the listing date has no effect on price.
- **Localities:** the top 10 localities by number of listings, with average price per square meter (highest in Saint Petersburg, lowest in Vyborg).
- **City center:** the price-by-distance curve puts the edge of central Saint Petersburg at about 8 km.

## Data

The dataset (`real_estate_data.csv`, 23,699 listings, 22 columns, tab-separated) was provided by Yandex Practicum and is not included in this repository. To re-run a notebook, put the file into a `datasets/` folder next to it (`en/datasets/` or `ru/datasets/`).

In the source data, locality names are in Russian. The English notebook translates settlement types and transliterates place names. Because of that, two spellings of the same settlement type in the source (with and without the letter "ё") merge into one, so a few locality counts differ slightly from the Russian version (for example, Murino: 554 listings instead of 520). The conclusions are the same.

## Running

```bash
pip install -r requirements.txt
jupyter notebook
```

The notebooks were run with Python 3.9.

---

## 🇷🇺 Кратко по-русски

Исследовательский анализ архива объявлений Яндекс Недвижимости о продаже квартир в Санкт-Петербурге и окрестностях: предобработка данных, поиск аномалий, выявление факторов, влияющих на цену, и определение границы центра города. Проект выполнен в рамках обучения в Яндекс Практикуме.

- Русская версия: [ru/real_estate_analysis.ipynb](ru/real_estate_analysis.ipynb)
- Английская версия: [en/real_estate_analysis.ipynb](en/real_estate_analysis.ipynb)

Датасет в репозиторий не входит. Для запуска положите `real_estate_data.csv` в папку `datasets/` рядом с ноутбуком.
