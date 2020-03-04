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

 