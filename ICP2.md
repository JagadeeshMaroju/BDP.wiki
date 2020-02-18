                                    ## Exercise 1- Word Count

### Load sample.txt file into hdfs:

hadoop fs cat /home/cloudera/sample.txt 

### Create a directory called "input"

hadoop fs -mkdir input

### put sample txt file into input newly created hdfs directory "input":

hadoop fs -put /home/cloudera/sample.txt input/

### Check if the sample.txt file properly moved into hdfs directory input:

hadoop fs -ls input


### Create a jar file for wordcount program and run it on sample.txt to find the words count:

jar /home/cloudera/WordCount.jar WordCount /home/cloudera/sample.txt output

The above command genarates a file in output directory with the words count.

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_2/Documentation/word%20count%20output.png)

                    ## Exercise 2- Words starting with letter "a"

1.Create a jar file which has class with logic to find the words which starts with "a"

2.## Run the jar file on sample.txt file 

jar /home/cloudera/WordCountA.jar WordCountA /home/cloudera/sample.txt outputA
 
3.The above command genarates an output directory "outputA" with the results

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_2/Documentation/word%20count%20output.png)

