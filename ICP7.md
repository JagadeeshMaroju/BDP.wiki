Introduction:

This ICP is about exploring cassandra.

Solution steps:

1. In cassandra, first create a key space with the name "test" using below command:

  CREATE KEYSPACE test WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3}

2. Then execute the below command to enter into the test key space using below command:

   use test;

3. Now create a table called "emp1" using below command:

   create table emp1(employee_id int primary key,department text,lastname text,years_with_company int,hiredate date,jobtitle text,salary int,managerid int);  

4. Verify if the table is created properly.

  select * from emp1; 

5. Now load the csv file data into the emp1 table using below command:

  copy emp1 (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'C:\Users\jagad\Downloads\employee_entries (1).csv' with delimiter='|' and HEADER=true; 

6. Verify if the data from csv has been loaded to the table properly by checking the records.

  select * from emp1; 

Question 1:

Execute the below query:

 select * from emp1; 

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/query%201.png)  

Question 2:

Execute the below query:

 select lastname,salary from emp1 where jobtitle='manager' allow filtering;  

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/query%202.png)

Question 3:

Run below query:

select name,jobtitle,salary from emp1 where hiredate='1999-06-11';   

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/query%203.png)

Question 4:

Run below query:

select lastname,salary from emp1; 

 ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/query%204.png)

Question 5:

select lastname,salary,managerid from emp1 where salary=45000 allow filtering; 

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/query%205.png)


Bonus question:

Firstly create a custom index for the column lastname in the table emp1 using below command:

CREATE CUSTOM INDEX lastname_idx ON emp1 (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'CONTAINS', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

Now change the value of enable_user_defined_function value to true in casandra.yaml file

After changing the value, create a user defined function called len using below command:

CREATE FUNCTION IF NOT EXISTS len (input text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return input.length();';


Now run the below query:


select len(lastname) from emp1 where lastname like 'G%';

 ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_7/Documentation/bonus.png)



 