# Fraud analytics lakehouse on Databricks

Two PySpark pipelines that take raw files to analysis-ready tables using bronze, silver and gold layers. One is a batch pipeline over 13.3 million card transactions, the other processes daily stock data incrementally.

**Stack:** Databricks, PySpark, Spark SQL, Delta Lake, Delta Live Tables, Auto Loader, Unity Catalog, Azure Data Lake Storage

![Architecture](architecture.png)

## 1. Card fraud (batch)

| Layer | What happens | Size |
|---|---|---|
| [Bronze](fraud_batch/01_bronze_ingestion.ipynb) | Loads CSV and nested JSON from Azure, and records the source and load time of every row | 13,305,915 transactions, 8,914,963 fraud labels |
| [Silver](fraud_batch/02_silver_transform.ipynb) | Fixes types, parses dates and amounts, joins merchant categories and fraud labels | 13,305,915 transactions, no missing amounts or dates |
| [Gold](fraud_batch/03_gold_aggregates.ipynb) | Fraud rate by hour, day, month, merchant, category and customer, plus weekly spend against each customer's average | 9 tables |

**What the data shows:** 13,332 of the 8.9 million labelled transactions are fraud, a rate of 0.15%. A fraud model on this data would need precision and recall, since accuracy would look near perfect without catching anything.

**A decision worth explaining:** a third of the transactions have no fraud label. They stay in silver with an `is_labeled` flag, and gold tables use labelled rows only. Counting unlabelled rows as "not fraud" would understate the fraud rate.

## 2. Stock market data (incremental)

- [Ingestion](market_data_streaming/01_ingest_alpha_vantage.ipynb) calls the Alpha Vantage API for four tickers. It handles rate limits and retries, reads the API key from Databricks secrets, and can be rerun on the same day without duplicating files.
- [Delta Live Tables pipeline](market_data_streaming/02_dlt_pipeline.ipynb) picks up new files with Auto Loader and builds bronze, silver and gold tables.
  - Quality rules drop rows with no symbol or date, or with a price that is not positive.
  - Daily prices are upserted, so overlapping API windows still give one row per trading day.
  - Company details keep their history (SCD type 2), so a change of sector or name can be traced.
  - Gold tables hold price and volume trends over 7, 30 and 90 trading days.

## Run it

1. Replace `<storage-account>` and `<catalog>` in the notebooks with your own.
2. For the fraud pipeline, upload the dataset files to the `landing` container and run the three notebooks in order.
3. For the market pipeline, store an Alpha Vantage key as the secret `stock-api/alphavantage-key` and run the ingestion notebook. Then attach the second notebook to a Delta Live Tables pipeline, since it does not run on a normal cluster.

## Limitations

- The dataset includes card numbers and CVV codes, and silver keeps them. With real customer data they should be dropped or tokenized at bronze.
- The notebooks are run by hand. A scheduled Databricks job would be the next step.
- The dashboard in the diagram is the intended use of the gold tables and is not part of this repo.

## Background

I built this during data engineering training at Jarvis Consulting Group. The transactions come from the public [Financial Transactions Dataset](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets) on Kaggle and are not included here.

Mahmoud Elboghdady · [LinkedIn](https://www.linkedin.com/in/mahmoudelboghdady) · [GitHub](https://github.com/MahmoudBoghdadi)
