### **ICP-6**

TASK-1: Execute any 5 queries on the BOOKS dataset

TASK-2: Execute any 5 queries on the FILM dataset 

BONUS: Perform partial match, fuzzy search and proximity search

**Apache Lucene Highlights:**
Fast, high performance,  scalable  search/IR  library, Open source, indexing  and Searching, Inverted  Index  of documents, Provides  advanced  Search options like synonyms, stopwords,  based  on similarity, proximity

**Apache Solr**
Enterprise Search platform for Apache Lucene, Open source, Highly reliable, scalable, fault tolerant, Support distributed Indexing (SolrCloud), Replication, and load balanced querying

To start a new collection use the following commands:

solrctl config --create logs_config predefinedTemplate -p immutable=false

solrctl instancedir --generate  $HOME/logs_config

solrctl collection --create logNew2 -c logs_config

TASK1:
