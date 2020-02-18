## Introduction:

This icp is running hadoop map reduce program on matrix multiplication.

## Procedure : 

1. Take two input files M.txt(matrix of order 2,2) and N.txt(matrix of order 2,2).
2. Create a java project called "MatrixProgram" and add required hadoop jars.
3. Create a class 'Map.java' and add the code of Map.java which is in code ICP3 folder.
4. Create a class 'Reduce.java' and add the code of Reduce.java which is in code ICP3 folder.
5. Create a class 'MatrixMultiply.java' and add the code of MatrixMultiply.java which is in code ICP3 folder.
6. Create jar file called MatrixMultiplication.jar of the MatrixPorgram.

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_3/Documentation/Java_Program.png)

7. Create a new directory in hdfs using below command:

   hadoop fs -mkdir inputMatrix

8. Move the M.txt and N.txt into hdfs directory inputMatrix using following commands :

   hadoop fs -put /home/cloudera/Desktop/M.txt inputMatrix/
   hadoop fs -put /home/cloudera/Desktop/N.txt inputMatrix/

9. Run MatrixMultiplication.jar file on the two input files using the below command:

  hadoop jar /home/cloudera/MatrixMultiplication.jar MatrixMultiply inputMatrix outputMatrix


![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_3/Documentation/matrix%20log.png)


Input and Output files in hue:

Input Matrix M:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_3/Documentation/input%20M.png)

Input Matrix N:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_3/Documentation/input%20N.png)

Output:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_3/Documentation/Output.png)