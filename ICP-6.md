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

 