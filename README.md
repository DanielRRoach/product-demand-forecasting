# Product Demand Analysis & Forecasting

For this Humber College team project, we examined how historical manufacturing demand could support inventory planning. I wanted to see where demand was concentrated and how closely a simple forecasting model could follow actual monthly demand for one product.

The December 2018 baseline scored **12.82% MAPE** on 2019 demand, compared with **21.40%** for Simple Exponential Smoothing. Both forecasts were built using data available by the end of 2018.

## My contribution

I led the analysis. I cleaned the data, explored demand across products and warehouses, fitted and evaluated the forecasting model, and wrote most of the report.

## Exploring demand

I compared recorded demand across four warehouses and reviewed demand by product category. The input contained 1,048,575 records. After applying the notebook’s cleaning rules, including excluding 5,997 negative-demand records and 12,990 undated records, 1,029,588 records remained. The source did not explain what negative entries represented. If they represent returns or adjustments, including them would change the analysis to one of net demand.

![Total recorded product demand across four warehouses](demand-by-warehouse.png)

## Forecasting monthly demand

I selected the category with the highest total demand from 2015 through 2018, then chose the highest-demand product within that category. This selected Product_1359. I fitted Simple Exponential Smoothing on the 48 monthly totals from that period. As a baseline, I carried the December 2018 demand value forward for all 12 months of 2019. Both forecasts used the same cutoff and were scored against the same 2019 actuals.

| Forecast | MAE (units) | RMSE (units) | MAPE |
|---|---:|---:|---:|
| December 2018 baseline | 796,666.67 | 1,099,605.99 | 12.82% |
| Simple Exponential Smoothing | 1,256,039.86 | 1,570,238.22 | 21.40% |

For this product and period, the baseline had lower error on all three measures. Its mean absolute error was 36.6% lower. Both methods produced a flat forecast, so neither could anticipate changes from one month to the next. I would use the baseline as the benchmark before replacing it with a more complex model for inventory planning. This comparison covers one product and one year.

![Actual monthly demand and two fixed-origin forecasts for Product_1359 in 2019](forecast-validation-2019.png)

## Reproducing the analysis

The [notebook](product-demand-forecasting.ipynb) expects `Product Demand.csv` in the same folder. The coursework copy was named `Product Demand.xls`, but its contents are CSV text. To reproduce these results, copy that file into the project folder as `Product Demand.csv`.

The coursework copy resembles Kaggle’s [Forecasts for Product Demand](https://www.kaggle.com/datasets/felixzhao/productdemandforecasting) dataset, with different warehouse labels. Its exact provenance is unconfirmed. The coursework data file is omitted from this repository.

Install the dependencies with `python -m pip install -r requirements.txt`, then open the notebook in Jupyter and run all cells from the project folder.
