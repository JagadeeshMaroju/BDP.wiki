Introduction:

This ICP is continuation of spark with implementation of merge sort and depth first sort.

QUesion 1:

Merge sort:

Code explanation:

1.  Wrote a method called mergeSort with a list input parameter(List(7,1,90,3,5,8)).
2. The mergeSort method takes the middle index number by dividing the input list length with 2.
3. If the middle number is zero then it returns the same input list.
4. If the middle number is not zero, it splits the the input list exactly at the middle number.
5. After split, the input list will become two lists namely left,right and the mergeSort method will be again called with the two split lists and this this process goes on till the elements in array becomes one(recursive function).

6. After that, a method with the name "merge" will be called where it checks for the each number with the greater or lesser with other number and then merge into a single list.

Output:

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_9/Documentation/Merge%20sort.png)


Question 2:

Depth First search:

The depth-first search algorithm allows us to determine whether two nodes, node x and node y, have a path between them. The DFS algorithm does this by looking at all of the children of the starting node, node x, until it reaches node y. It does this by recursively taking the same steps, again and again, in order to determine if such a path between two nodes even exists.


Code explanation:

Input taken

1 -> List(7,9), 7 -> List(1,8),8 -> List(7,9), 9 -> List(1,8)

The above input as a graph is

   1-----7
   |     |
   9-----8       

 That means 1 has a path with 7 and 9, 7 has a path with 1 and 8, 8 has path with 7 and 9 also 9 has path with 1 and 8.





