ICP7

To perform set of queries on given data set in cassandra.

created a key space using a command 

create keyspace ks  with replication={'class’:'SimpleStrategy’, 'replication_factor':1};

and created a table employee1 in that key space with command

create table employee1(column1 data type, column2 data type, column3 data type......)

insert values into that table using following command

INSERT INTO ks.employee (coulm1, colum2, column3,...) VALUES (value1, value2, value3.....)

now perform the required queries as follows

QUERY1:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q1.png)

QUERY12:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q2.png)

QUERY3:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q3.png)

QUERY4:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q4.png)
QUERY5:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q5.png)
QUERY6:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q6.png)