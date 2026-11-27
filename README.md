# Product Demand Analysis & Forecasting

For this Humber College team project, we examined how historical manufacturing demand could support inventory planning. I wanted to see where demand was concentrated and how closely a simple forecasting model could follow actual monthly demand for one product.

## My contribution

I led the analysis. I cleaned the data, explored demand across products and warehouses, fitted and evaluated the forecasting model, and wrote most of the report.

## Exploring demand

I compared recorded demand across four warehouses and reviewed demand by product category. The input contained 1,048,575 records. After applying the notebook’s cleaning rules, including excluding 5,997 negative-demand records and 12,990 undated records, 1,029,588 records remained. The source did not explain what negative entries represented. If they represent returns or adjustments, including them would change the analysis to one of net demand.

![Total recorded product demand across four warehouses](demand-by-warehouse.png)

## Forecasting monthly demand

I aggregated demand for Product_1359 by month and fitted a Simple Exponential Smoothing model on January 2015 through December 2018. I compared its forecasts with actual demand over the 12 months of 2019. The model estimates a demand level, so its forecast stays flat while actual demand varies from month to month.

The notebook selected the product using 2019 demand. As a result, this is a retrospective example for one product. A prospective evaluation would select the product using only information available before 2019.

![Actual monthly demand and Simple Exponential Smoothing forecast for Product_1359 in 2019](forecast-validation-2019.png)

## Forecast results

The rerun produced the following errors across the 12 months of 2019.

| Metric | Result |
|---|---:|
| Mean absolute error (MAE) | 1,256,039.86 units |
| Root mean squared error (RMSE) | 1,570,238.22 units |
| Mean absolute percentage error (MAPE) | 21.40% |

The chart and metrics are from the same run. The submitted report and the previously saved notebook show slightly different scores.

## Reproducing the analysis

The [notebook](product-demand-forecasting.ipynb) expects `Product Demand.csv` in the same folder. The coursework copy was named `Product Demand.xls`, but its contents are CSV text. To reproduce these results, copy that file into the project folder as `Product Demand.csv`.

The coursework copy resembles Kaggle’s [Forecasts for Product Demand](https://www.kaggle.com/datasets/felixzhao/productdemandforecasting) dataset, with different warehouse labels. Its exact provenance is unconfirmed. The coursework data file is omitted from this repository.

Install the dependencies with `python -m pip install -r requirements.txt`, then open the notebook in Jupyter and run all cells from the project folder.
