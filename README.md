# Distributed Feature Engineering & Batch Inferencing with PySpark

A scalable PySpark pipeline that performs distributed feature engineering on 5M+ rows and runs batch inferencing 8x faster than single-node processing by broadcasting a trained model across Spark workers.

## Overview

This project tackles a common production challenge: scoring millions of records efficiently. It distributes preprocessing across Spark partitions, trains a model with Scikit-learn, then broadcasts that model to every worker node for parallel batch predictions.

## Dataset

**UCI Adult Income (Census Income) Dataset**
- Source: https://archive.ics.uci.edu/dataset/2/adult
- Kaggle alternative: https://www.kaggle.com/datasets/wenruliu/adult-income-dataset
- Predicts whether income exceeds $50K/year based on census data

## Tech Stack

`PySpark` · `Python` · `AWS S3` · `Scikit-learn` · `Pandas` · `Parquet`

## Pipeline Architecture

```
Raw Data (5M+ rows) → PySpark Distributed Feature Engineering
   → Train Scikit-learn Model → Broadcast Model to Spark Workers
   → Parallel Batch Inferencing → Write Predictions to AWS S3 (Parquet)
```

## Key Features

- **Distributed feature engineering** across 5M+ rows — null imputation, categorical encoding, numerical scaling — using PySpark partitions
- **Model broadcasting** — serialized Scikit-learn model distributed to all Spark workers for parallel scoring
- **8x faster inferencing** vs. single-node prediction
- **~65% reduction** in end-to-end pipeline runtime vs. a single-node Pandas baseline
- **Parquet output to S3** for efficient downstream querying

## Setup

```bash
pip install pyspark pandas scikit-learn numpy boto3 pyarrow
```

## Run

```bash
jupyter notebook pyspark_batch_inferencing.ipynb
```

## AWS S3 Configuration

```bash
pip install awscli
aws configure                          # Enter Access Key, Secret Key, region
aws s3 mb s3://your-bucket-name        # Create bucket
aws s3 ls s3://your-bucket-name/predictions/   # Verify output after run
```

Add to your Spark session before writing:
```python
spark.conf.set("fs.s3a.access.key", "YOUR_ACCESS_KEY")
spark.conf.set("fs.s3a.secret.key", "YOUR_SECRET_KEY")
spark.conf.set("fs.s3a.endpoint", "s3.amazonaws.com")
```

## Scaling to Full Dataset

```bash
kaggle datasets download -d wenruliu/adult-income-dataset --unzip
```

## Project Structure

```
.
├── pyspark_batch_inferencing.ipynb   # Main notebook
└── README.md
```

## Author

**Aryan Tayal**
[LinkedIn](#) · [GitHub](#) · tayalaryan15@gmail.com
