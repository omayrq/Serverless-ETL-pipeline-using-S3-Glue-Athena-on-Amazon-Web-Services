# Serverless-ETL-pipeline-using-S3-Glue-Athena-on-Amazon-Web-Services
Raw files land in S3. A Glue crawler infers schema and stores metadata in Data Catalog. A Glue Spark job reads raw data, transforms it, and writes optimized parquet files back to S3. Another crawler catalogs processed data, and Athena queries both datasets using SQL without managing infrastructure.

<img width="1414" height="982" alt="image" src="https://github.com/user-attachments/assets/46c903fe-48ff-4b9e-adfc-12b6b7c839ea" />


Here’s a step-by-step beginner → production-style guide to build a Serverless ETL pipeline using S3 + Glue + Athena on Amazon Web Services.

# 🧱 Architecture Overview

Flow you’ll build:

CSV → S3 (/raw)
      ↓
Glue Crawler → Data Catalog (raw table)
      ↓
Glue ETL Job (Spark transform)
      ↓
S3 (/processed Parquet)
      ↓
Glue Crawler → Catalog (processed table)
      ↓
Athena Query

Services used:

Amazon S3 → storage

AWS Glue → catalog + ETL

Amazon Athena → SQL querying

# ✅ Step 1 — Create S3 Buckets & Folders

Go to S3 Console → Create bucket

Example bucket name:

etl-demo-<yourname>

Inside bucket create folders:

/raw
/processed
/athena-results

Upload a sample CSV file into:

raw/sales.csv

# ✅ Step 2 — Create Glue Database

Open Glue Console

Data Catalog → Databases → Add database

Name:

demodb

# ✅ Step 3 — Create Glue Crawler (Raw Data)

Go → Crawlers → Create crawler

Data source → S3

Path:

s3://etl-demo/raw/

IAM Role → create new (Glue service role)

Output → Database = demodb

Table name prefix:

raw_

Run crawler

👉 Result: Table created automatically from CSV schema.

# ✅ Step 4 — Verify Raw Table

Open:

Glue → Tables → raw_sales

Confirm columns detected correctly.

If schema wrong → edit columns manually.

# ✅ Step 5 — Create Glue ETL Job (Transformation)

Go:

Glue → ETL Jobs → Create Job

Settings:

Type: Spark
Language: Python
IAM Role: same Glue role

Script example (Add GST column):

import sys
from awsglue.context import GlueContext
from pyspark.context import SparkContext
from awsglue.dynamicframe import DynamicFrame

sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

# Read raw data
df = spark.read.csv("s3://etl-demo/raw/", header=True, inferSchema=True)

# Transform
df2 = df.withColumn("amount_with_gst", df.amount * 1.18)

# Write as parquet
df2.write.mode("overwrite").parquet("s3://etl-demo/processed/")

Save job → Run job.

# ✅ Step 6 — Create Processed Data Crawler

Repeat crawler creation:

Path:

s3://etl-demo/processed/

Database:

demodb

Prefix:

transform_

Run crawler.

👉 Result → new table:

transform_sales

# ✅ Step 7 — Configure Athena

Open Athena → Settings → Query result location:

s3://etl-demo/athena-results/

# ✅ Step 8 — Query Data in Athena

Run SQL:

SELECT * FROM demodb.raw_sales;

Then:

SELECT amount, amount_with_gst
FROM demodb.transform_sales;

If results appear → 🎉 Pipeline working.

# 🏗 Production Best Practices

Use these when scaling:

Area	Best Practice
Storage	Partition by date
Format	Use Parquet (already done)
Cost	Compress data
Security	Enable bucket encryption
Governance	Glue Schema Registry
Monitoring	CloudWatch logs

# 🧠 Interview-Ready Explanation

If asked to explain architecture:

“Raw files land in S3. A Glue crawler infers schema and stores metadata in Data Catalog. A Glue Spark job reads raw data, transforms it, and writes optimized parquet files back to S3. Another crawler catalogs processed data, and Athena queries both datasets using SQL without managing infrastructure.”
