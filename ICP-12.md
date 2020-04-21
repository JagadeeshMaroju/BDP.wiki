Introduction:

This ICP is about spark graphframes:

Question1:

Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

Solution:

Created the dataframe by importing the given datasets station_data and trips data using below code

station_data_df= sqlcontext.read.format("csv").option("header", "true").csv(r'C:\Users\jagad\Downloads\201508_station_data.csv')
trips_df= sqlcontext.read.format("csv").option("header", "true").csv(r'C:\Users\jagad\Downloads\201508_trip_data.csv')
station_data_df.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%201.png)


Question 2:

Concatenate chunks into list & convert to DataFrame

Solution:

Concatenated lat and lang columns of station data using lit function which is basically for interacting with the columns.

concat = station_data_df.select(f.concat("lat",f.lit("=>"),"long"))
concat.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%202.png)

Question 3:
Remove duplicates

Solution:

Used drop duplicants method to remove duplicates also used distinct.

station_data_df_dropduplicates =  station_data_df.dropDuplicates()
station_data_df_dropduplicates.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%203.png)


Question 4:Name Columns and Question 5:Output DataFrame

Solution:
Renamed the statio_id column to id and then created dataframe based out of it. Also used distinct to remove duplicates.

station_data_df_renamecolumns=station_data_df.withColumnRenamed("station_id","id").select("id").distinct()
station_data_df_renamecolumns.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%204%20%26%205.png)


Question 6:
Create vertices

Solution:
Created vertices from the dataframe station_df as below.

station_vertices = station_data_df.withColumnRenamed("name","id").select("id").distinct()
station_vertices.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%206.png)


Question 7:
Show some vertices

Solution:

First created graph as shown in below code

g=GraphFrame(station_vertices,trip_edges)

Then shown vertices with the below code

g.vertices.show(20)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%207.png)


Question 8:
Show some edges

Solution:
Code to show edges is 
g.edges.show(20)

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%208.png)

Question 9:
Vertex in-Degree

Solution:
Code to show vertex indegrees:   g.inDegrees.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%209.png)


Question 10:
Vertex out-Degree

Solution:
Code to show vertex indegrees:   g.outDegrees.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%2010.png)

Question 11:
Apply the motif findings.

Solution:
Code for motif: g.find("(a)-[b]->(e)").show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Question%2011.png)


Bonus:

Question 1:
Vertex degree

Solution:
Code for vertex degree: g.degrees.show()

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_12/Documentation/Bonus%20-1.png) 