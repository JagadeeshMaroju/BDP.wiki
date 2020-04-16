## Introduction:

This ICP is about Apache Spark Streaming

### Question 1:

Spark Streaming using log file generator.

### Solution steps:

1. Taken a text file called  [lorem.txt](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Source/lorem.txt) to generate log files.

2. Ran the file  [file.py](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Source/file.py) which generated log files.

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Documentation/1-1.png)

3. Simultaneously ran the file [streaming.py](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Source/streaming.py) which takes the generated log files and split the each line with delmiter space then map with each word which got by splitting with space with the key 1.

  Assume if the line is "Hi Hello Hi" the map method will make it (Hi,1) (Hello,1) (Hi,1)

 After mappring, redcuceByKey takes the all keys in the above example(Hi,Hello,Hi) and combines each word with the keys(1,1,1) then sums the keys.

   Hence the output will be (Hi,2),(Hello,1)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Documentation/1-2.png)

### Question 2:

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

### Solution steps:

1. This question is like the first question but the input will be taken from nc socket.

2.  Entered into nc in the port number 8086 with the command nc -l -p 8086

3. Now in the port wrote a text "Hi How are you are"

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Documentation/2-1.png)

4. Now wrote a program in the file [socketProgram](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Source/socketProgram.py) which takes the text 8086 protocal and count the frequency of each word as explained in the question 1 3rd step.

 ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Documentation/2-2.png)

### Bonus question:

Spark Streaming for Character Frequency

### Solution steps:

1. Used the log files generated in the 1st question.
3. Simultaneously ran the file [WordLetterCountFrequency.py](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Source/WordLetterCountFrequency.py) which takes the generated log files and split the each line with delmiter space then map with each word which got by splitting with space with the key length of the word.

 After mapping, reduced with the key which is nothing but length of the word and grouped the corresponding values with , separated.

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_11/Documentation/Bonus.png)
