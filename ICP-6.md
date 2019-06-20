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

**TASK1:**

DISPLAYS THE WHOLE CONTENT:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/T1-display%20all.png)

**QUERY1: **RANGE QUERY

field:[* TO *] matches all documents with the field

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/T1-all%20price%20.png)

**QUERY2:**Displays the content whose price range is in between 6.99-7.99 and has a foundation novels series

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/t1-q4-PRICE%20AND%20SERIES.png)

**QUERY3:** USING BOOLEAN OPERATOR- It displays the content whose name starts with 'A'; 

The + symbol (also known as the "required" operator) requires that the term after the + symbol exist somewhere in a field in at least one document in order for the query to return a match.


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/T1-USING%20BOOLEAN.png)

**QUERY4:**(BONUS)A fuzzy search is done by means of a fuzzy matching program, which returns a list of results based on likely relevance even though search argument words and spellings may not exactly match.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/T1-Q5-Fuzzy%20search(bonus).png)

**QUERY5:**(BONUS)This query is a pattern recognition logic where I used to find a word "Game" in the name column.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/BOOKS/pattern%20recog(bonus).png)

**TASK2:**

**QUERY1:**(BONUS)A proximity search looks for terms that are within a specific distance from one another.


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/FILMS/T2-Q1-PROXIMITY.png)

**QUERY2:** This results in films which are directed by bob kelly ; whose name is 100 girls.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/FILMS/T2-Q2.png)

**QUERY3:** Solr’s standard query parser supports fuzzy searches based on the Damerau-Levenshtein Distance or Edit Distance algorithm. Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, use the tilde ~ symbol at the end of a single-word term. For example, to search for a term similar in spelling to "hari," use the fuzzy search as follows


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/FILMS/T2-Q3.png)

**QUERY:4** It results the content whose name is 100 Girls.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/FILMS/T2-Q4.png)

**QUERY:5** It shows the data which are directed by zack synder

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/FILMS/T2-Q5.png)