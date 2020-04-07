Introduction:
This ICP is on Data Frames and SQL in spark.

Solutions:

Part 1:

1. Import the dataset and create data framesdirectly on import. 

     import csv
from pyspark.sql import SparkSession
import pyspark.sql.functions as f

spark = SparkSession \
    .builder \
    .appName("Python Spark SQL basic example") \
    .getOrCreate()


df = spark.read.csv(r"C:\Users\jagad\Downloads\survey.csv",header=True)

2. Save data to file.

 df.write.option("header", "true").csv("spark_survey3.csv")

