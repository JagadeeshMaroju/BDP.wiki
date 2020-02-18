### Command to load the file from local file system to hadoop file system:

hadoop fs -put /home/cloudera/shakespeare.txt /user/hadoop

### Append file wordlist to shakespeare file:

hdfs dfs -appendToFile word_list.txt /user/hadoop/shakespeare

### read bottom lines using tail command:

hadoop fs -tail user/hadoop/shakespeare 

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_1/tail%20command.png)

### ## **read top lines using head command:**

hadoop fs -cat user/hadoop/shakespeare | head

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_1/head%20command.png)


Hive visualization:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_1/Hue%20visualization.png)