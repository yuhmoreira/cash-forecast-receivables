<p align="center"><img src="images/header.png" alt="" width="100%"></p>

# Cash forecast from open invoices

Forecasts **how much cash will arrive on each day of the next 4 weeks**, using only the invoices that are open today. It also shows which invoices the collection team should call first.

The notebook is also a **short class**: it explains accounts receivable, survival analysis, backtesting and forecast ranges, step by step.

![Cash received on each day, forecast and real](images/forecast_by_day.png)

## Result

The test simulates 16 Mondays between September 2019 and February 2020. The error is the sum of the misses divided by the money that arrived (WAPE).

| Forecast | Error by day | Error by week |
|---|---|---|
| Everybody pays on the due date | 73% | 24% |
| Due date + usual delay of the customer | 66% | 23% |
| Collection curve (a table of averages) | 28% | 9% |
| Model, first version | 27% | 5% |
| **Final model, with the business calendar** | **13%** | **4%** |

- **The first big gain comes from the idea, not from the machine learning.** Using a chance for each day, and not one single date, already reduces the weekly error to 9%.
- **Good columns matter more than a bigger model.** Four calendar columns (holidays and business days) cut the daily error by half.
- **The range is honest:** the real value was inside the 90% range in 92% of the weeks. Considering the invoices as independent, it would be only 75%.
- **Collection:** calling 10% of the invoices, in the order of the model, finds 60% of the money that is more than 5 days late. In the order of the amount, it finds 30%.

![Error of each forecast](images/error_by_forecast.png)

## How it works

1. **Cut-off date:** goes back to a Monday and hides everything that happened after it.
2. **Customer history:** summary of the last 20 payments, only with what was known before each invoice.
3. **Survival analysis:** each invoice becomes one row per day. The question is "if it is still open today, what is the chance of being paid today?". Open invoices also teach the model, because "not paid until now" is information.
4. **Model:** gradient boosting estimates the chance of each day, and the amount is spread over the days.
5. **Week:** the same forecast, added by 7 days.
6. **Range:** uses the size of the mistakes in past rounds (conformal prediction).

**No information from the future:** the columns and the size of the model were chosen with rounds from June to September 2019, before the test period.

## Project structure

```text
├── data/
│   └── raw/                     place for the Kaggle file
├── notebooks/
│   └── cash_forecast.ipynb      full analysis and class
├── images/                      charts created by the notebook
├── requirements.txt
└── LICENSE
```

## Run it

```bash
git clone https://github.com/yuhmoreira/cash-forecast-receivables.git
cd cash-forecast-receivables
pip install -r requirements.txt
```

Download `dataset.csv` from [Kaggle](https://www.kaggle.com/datasets/rajattomar132/payment-date-dataset), save it in `data/raw` and open `notebooks/cash_forecast.ipynb`. The complete run takes about 15 minutes. The notebook is also on [Kaggle](https://www.kaggle.com/code/moreirarogerson/cash-forecast-when-will-invoices-be-paid).

## Limitations

- The forecast has only the invoices that already exist. Future sales and payments to suppliers are not included.
- The file has only invoices that were paid, so the project does not measure credit loss.
- Most invoices of 2019 that were paid in 2020 are missing from the dataset. The end of the year is not in the test.
- Week 4 is still difficult, with an error of 18%.
- The calendar has only US holidays, and the Canadian amounts use one fixed exchange rate.
- The author of the dataset does not explain where the data comes from.

---

Data: [Payment Date Dataset](https://www.kaggle.com/datasets/rajattomar132/payment-date-dataset), CC0.

Made by [Rogerson Moreira](https://github.com/yuhmoreira). MIT License for the code.
