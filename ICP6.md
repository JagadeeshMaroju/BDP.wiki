Introduction:

This ICP is about explore Solr and querying in solr UI.


Solution steps:

Question 1:

1. Genarate an instance directory using below command:

  solrctl instancedir--generate /tmp/files

2. Create instance directory in /tmp/films

  solrctl instancedir--create films /tmp/films


3. Create collection called "films" 

 solrctl collection --create films

4. Now open solr and see for the newly created collection as shown below.


5. Now click on document and copy movies dataset data and click on submit document.

6. Execute below queries in the field q 

  i.name:Dirty

  ii.name:"Black" AND directed_by:"Sanjay Leela Bhansali"

  iii. name:Dirty*

  iv.name:"Dirty"~9

  v. (name:Dirty OR name:Deed)^1.5 (genre:Black OR genre:Drama)

  vi. name:"Dirty Deeds"


Question 2:

1. Genarate an instance directory using below command:

  solrctl instancedir--generate /books/book_dir

2. Create instance directory in /tmp/films

  solrctl instancedir--create books /books/book_dir


3. Create collection called "films" 

 solrctl collection --create books_collection


4. Execute below queries


  i. To restrict number of records put the 2 value in rows field
   In row field 2

  ii. In q field 
   
   genre_s:scifi

   In fl field

  cat,price_c,author_s


  iii. In q field put  *:*
 
   In rows field put 0

   Tick on facet
  
  In facet_field put author


   iv. In q field put author:"George R.R. Martin" AND inStock:"true"

  In wt field change dropdown to csv

   v. In q field put price:[5.99 TO 6.99] 

 