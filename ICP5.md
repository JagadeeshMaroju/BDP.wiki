Introduction:

This ICP is about working on sqoop import and export between HDFS and RDBMS.


Question 1:

Use Sqoop to import and export mySQL Tables to HDFS.

Solution steps:

1. Start the MySQL service with the below command

      sudo service mysqlId start

2. Enter MySQL shell by using following command

      mysql -u root - pcloudera

3. Create a new databasename icp5 in mysql using the below command

    create database icp5;

4. Now to create a table in icp5 database we need to use the same database with the below command

      use icp5;

5. Now create a table called "sample" with two columns "st_id" and "st_name" and st_id as primary key using below command

     create table sample(st_id INT NOT NULL AUTO_INCREMENT, st_name varchar(10), primary key(st_id));

6. Now insert values in the newly created table sample using below commands

    insert into sample values(1, 'Jagadheesh');

    insert into sample values(2, 'Sai Prasad');

7. To check whether values have been inserted properly use select command as follows

   select * from sample;

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/create_table_sample_mysql.png)

8. exit from mysql using below command 

     exit;

9. Now to import sample table data to HDFS, use the below command

   sqoop import --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table sample;

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/import_sample_table_query.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/import_sample_table_output.png)

10. Now to export data from HDFS(we will use the same data which has been imported to hdfs in the previous step) to RDBMS,
       create a new table called "student" in enter into mysql using the steps 1 and 2 then run the below command

      create table student(id int, name varchar(10));

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/create_table_student.png)

11. Now export data from hdfs to the mysql table "student" using below command

      sqoop export --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table student --export-dir /user/cloudera/sample/part-m-00000

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/export_student.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/export_student_table_output.png)

Question 2:

Solution steps:

1. Create a table called moviesnew using below command:

      create table moviesnew(id int, title string,genre string) >
        row format delimited > 
        fields terminated by ',' >
        stored as textfile;

2. Load the movies.csv file data into moviesnew table:

      load data local inpath '/home/cloudera/Downloads/movies.csv' into table moviesnew

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_4/Documentation/ICP_3_1_image.png)   

3. Enter into mysql and create table called "moviesnew" using below command

     create table moviesnew(id int, title varchar(100), genre varchar(100))

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/create_moviesnew_table_mysql.png)

4. Now export movies data from hdfs to rdbms using below command

    sqoop export --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table moviesnew --export-dir /user/hive/warehouse/hivedb.db/moviesnew/movies.csv

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/export_moviesnew_mysql_output.png)

Question 3:

word count on moviesnew table in hive

Solution steps:

1. To run word count on moviesnew table in hive,

  concat columns with ',' separated then so the word count by splitting the file with ',' separated. see the below command

  
     CREATE TABLE word_count_movies_updated AS
      > SELECT word, count(1) AS count FROM
      > (SELECT explode(split(concat_ws(',',cast(id as string),title,genre),',')) AS word FROM moviesnew) w
      > GROUP BY word
      > ORDER BY word;

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/hive_word_count_query.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/hive_wordcount_output.png)

2. To get the statistics of a hive table, run the below command in hive

   analyze table moviesnew compute statistics;

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/hive_statistics.png)

3. For identifying pattern run the below query in hive

   select title from moviesnew where title like '%1995%'

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_5/Documentation/pattern_hive.png)
     
