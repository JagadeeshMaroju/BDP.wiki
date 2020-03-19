### Introduction:

This icp is about spark with word count and secondary programs written in scala.

Solution steps:
Question 1:

Word count program with implementation of two actions and two transformations.

1 . Source folder of ICP 8 contains the file called "WordCount.scala" which has the code for word count as shown in below.

2. The code consists two actions named "map" and "flatMap" as shown in below.

3. This code also consists of two transformations namely count() and top().

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/Word%20count%20program.png)


Following are the outputs of the word count program:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/WordCount%20output.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/Word%20count%20action%201%20output.png)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/Word%20count%20action%202%20output.png)


Question 2:

Secondary sort:

1. Code for the secondary sort can be seen in ICP 8 folder file "secondarysort.scala"

2. First split the input dataset with ',' and frame it as a required format using map function.

3. Now using groupByKey and map values with the temperature and convert it into array then sort it as shown in the code line #25.

4. Used hash HashPartitioner and made 2 partitions (code line #31)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/Secondary%20sort%20code.png)

Output:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_8/Documentation/Secondary%20sort%20output.png)