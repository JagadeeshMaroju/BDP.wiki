## Introduction:

This ICP is all about querying data using hive.

Question 1:

Create a table called petrol using given dataset and List all distributors who have this difference, along with the year and the difference which they have in that year.

Procedure to solve:

1. Enter into hive by using command "hive".
2. Create database called hivedb in hive using below command:

   create database hivedb;

3. After creating the database we need to use the same for creating the table by using below command:

   use hivedb;

4. Now create a table called petrol using the below command:

  create table petrol (distributer_idSTRING,distributer_nameSTRING,amt_INSTRING,amy_OUTSTRING,vol_ININT,vol_OUTINT,yearINT)  row  format delimited fields terminated by ‘,’ stored as textfile;

5. Load the petrol.txt into the newly created table petrol using following command:

load data local inpath‘/home/cloudera/Downloads/petrol.txt’  into table petrol;

6. Confirm whether the data has been loaded into table using below command:

 select * from petrol;

7. To find out distributors who have this difference, along with the year and the difference greater than 300 which they have in that year,  
   execute below query:

 select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>300;

   