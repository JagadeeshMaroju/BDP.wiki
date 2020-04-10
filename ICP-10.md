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

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Question%202.png)

3. Check for Duplicate records in the dataset.

  print(df.dropDuplicates().count())


df.createOrReplaceTempView("Survey")
df.groupBy(df.columns)\
    .count()\
    .where(f.col('count') > 1)\
    .select(f.sum('count'))\
    .show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Question%203.png)

4. Apply Union operation on the dataset and order the output by CountryName alphabetically. 
   spark.sql("select * from Survey where Gender = 'Male' or Gender = 'M' or Gender='male'").createTempView("Table_Male")
spark.sql("select * from Survey where Gender = 'Female' or Gender = 'female'").createTempView("Table_Female")
spark.sql("select * from Table_Male union select * from Table_Female order by Country").show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Question%204.png)


5. Use Groupby Query based ontreatment.

  spark.sql("select treatment,count(*) as count from Survey group by treatment").show()

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Question%205.png)


Part 2:

1. Apply the basic queries related to Joins and aggregate functions(at least 2)

   spark.sql("select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m join Table_Female f on m.Country = f.Country").show()

  spark.sql("select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m left join Table_Female f on m.State = f.State").show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Part%202%20-%20Question%201-%20Join%201.png)

 ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Part%202%20-%20Question%201-%20Join%202.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Part%202%20-%20Question%201-%20Agg.png)

2. Write a query to fetch 13th Row in the dataset. 

 spark.sql("select * from Survey ORDER BY Timestamp limit 13").createTempView("Test")
spark.sql("select * from Test order by Timestamp desc limit 1").show()

 ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_10/Documentation/Part%202%20-%20Question%202.png)
