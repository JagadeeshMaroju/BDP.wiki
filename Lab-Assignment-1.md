### Introduction:

This Lab assignment is about finding the mutual friends of a persons in facebook using map reduce.

### Solution:

1 . The given data set is in the format 
A:B,C,D
B:A,C,D,E
C:A,B,D,E 
D:A,B,C,E
E:B,C,D


In mapper, first split with tab to get the friends of A then the first one will be (A:B,C,D), now split the each array with ':' then store the person(A) in a key string and his/her friends into an array. Now split the second array(B,C,D) with ',' and store them into the output. This procedure goes till the last set of data set using for loop to generate the key,value pairs. 

 The above procedure will keep on continue till the last person of the dataset.
 
  After splitting the data with tab, then the array 0th index will contain A:B,C,D so in mapper this 0th index will check with all the other values of the array to get the key,value pairs.

So mapper will generate key,value pairs as follows:
A-B     B,C,D,A,C,D,E
A-C     B,C,D,A,B,D,E
A-D     B,C,D,A,B,C,E
A-E     B,C,D,B,C,D
B-C     A,C,D,E,A,B,D,E
B-D     A,C,D,E,A,B,C,E
B-E     A,C,D,E,B,C,D
C-D     A,B,D,E,A,B,C,E
C-E     A,B,D,E,B,C,D
D-E     A,B,C,E,B,C,D


Now in reducer it takes the each key,value pair and splits the values by ',' and checks if any value in that array repeats. If any values repeats, it will get stored into output and appends with ,. This will be continued for all the key,value pairs and generates the output as follows:

A-B     C,D
A-C     B,D
A-D     B,C
A-E     B,C,D
B-C     A,D,E
B-D     A,C,E
B-E     C,D
C-D     A,B,E
C-E     B,D
D-E     B,C