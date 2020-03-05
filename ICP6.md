Introduction:

This ICP is about explore Solr and querying in solr UI.


Solution steps:

Question 1:

1. Genarate an instance directory using below command:

  solrctl instancedir --generate /tmp/files

2. Create instance directory in /tmp/films

  solrctl instancedir --create films /tmp/films


3. Create collection called "films" 

 solrctl collection --create films

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Create_Movies_Collection.png)

4. Now open solr and see for the newly created collection.

5. Now click on document and copy movies dataset data and click on submit document.

![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Document_Upload.png)

6. Execute below queries in the field q 

  i.name:Dirty

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query1.png)
  
  ii.name:"Black" AND directed_by:"Sanjay Leela Bhansali"

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query2.png)

  iii. name:Dirty*

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query3.png)

  iv.name:"Dirty"~9

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query4.png)    

  v. (name:Dirty OR name:Deed)^1.5 (genre:Black OR genre:Drama)

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query5.png)

  vi. name:"Dirty Deeds"

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Movies_Query6.png)


Question 2:

1. Genarate an instance directory using below command:

  solrctl instancedir --generate /books/book_dir

2. Create instance directory in /tmp/films

  solrctl instancedir --create books_collection /tmp/films


3. Create collection called "books_collection" 

 solrctl collection --create books_collection


4. Execute below queries


  i. To restrict number of records put the 2 value in rows field
   In row field 2

   ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Books_Query1.png)

  ii. In q field 
   
   genre_s:scifi

   In fl field

  cat,price_c,author_s
  
  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Books_Query2.png)

  iii. In q field put  *:*
 
   In rows field put 0

   Tick on facet
  
  In facet_field put author

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Books_Query3.png)


   iv. In q field put author:"George R.R. Martin" AND inStock:"true"

  In wt field change dropdown to csv

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Books_Query4.png)

   v. In q field put price:[5.99 TO 6.99] 

  ![](https://github.com/JagadeeshMaroju/BDP/blob/master/ICP_6/Documentation/Books_Query5.png)
 