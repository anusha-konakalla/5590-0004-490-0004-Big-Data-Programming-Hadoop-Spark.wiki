### **ICP_5**

**GOAL:**

1.To Use Sqoop to import and export mySQL Tables to HDFS.

2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases

**TASK-1:**

To import data from mysql to hadoop, firstly create a database let it be db1 then we've to create table in  database db1 and insert values in it with following commands

create table student(id int, name varchar(50), grade varchar(20));
insert into student values(column1value,column2value,column3value),...;

Then to import the created table to hadoop use command

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table student --m 1

By using above command data is loaded from mysql to hadoop with name student, to check the output list the files in hadoop by below command

hdfs dfs -ls

hdfs dfs -cat student/*  ------------>displays the content in student

**OUTPUT:**

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/sql%20table%20emp.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/import%20to%20hdfs.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/moving%20to%20target%20directory.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/display%20result%20in%20hadoop.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/display%20hadoop%20.png)


To export data from hadoop to mysql, it is necessary to manually create the destination table in mysql database and to load the data from hadoop to mysql use below command

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/creating%20destination%20table%20in%20sql%20for%20export.png)

sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table tablename(CREATED IN SQL) --export -dir tablename(hadoop in this case it is student) 

To check the output, go to mysql and 

use db1;

show tables;

select * from tablename;

**OUTPUT:**

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/export%20to%20hadoop.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-1/sql%20table%20emp.png)

**TASK-2:** To export data from hive to mysql, at first create table in hive and load the data into that table by commands



create table petrol (distributer_id STRING, distributer_name STRING, amt_IN STRING, amy_OUT STRING, vol_ININT, vol_OUT INT, year INT)  row  format delimited fields terminated by "," stored as textfile; 


load data local inpath "/home/cloudera/Desktop/petrol.txt"  into table petrol; 

Then create a destination table in mysql let the table be petrol1 and use below command to export

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/table%20tempo%20in%20sql.jpeg)

sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table petrol1 --export-dir/user/hive/warehouse/petrol 

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/importing%20hive-sql.jpeg)

To check the output go to mysql terminal and check by command

select *from petrol1;

**OUTPUT:**

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/hive-sql%20output.jpeg)

To import data drom mqsql to hive, create table in mysql let it be student1 and insert values in it and import it below command

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/inserting%20data%20to%20sql.jpeg)

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table student1 --m1 --hive-import --create-hive-table --hive-table studenthive

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/importing%20sql%20to%20hive.jpeg)

To check the output, go to hive shell and check the tables by

show tables; -------->check for desired table which we've imported from mysql

select *from tablename --------->displays the table content

**OUTPUT:**

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/task2/output%20from%20sql%20toi%20hive.jpeg)

**TASK3:** We've created a sql table and imported it to hive and performed the 3 queries in hive'ql

create table shakesphere(CONTENT VARCHAR(1000))

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/sql%20table.png)

load data local infile '/home/cloudera/Desktop/shakesphere.txt' into table shakesphere;

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/load%20data%20into%20sql.png)

then import it to hive by using command

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table shakesphere --m1 --hive-import --create-hive-table --hive-table shakespherehive


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/import%20to%20hive%20.png)

Query1: To perform a word count using hiveql

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/q1-wordcount.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/wordcount%20output1.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/wordcount%20output2.png)

Query2: To compute statistics: The below query shows the statistics of this query that is the time taken to execute the query.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/q2-statistics.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/q2-op.png)

Query3: To perform pattern recognisation : The below query replaces the word farewel with the word king 

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/DOCUMENTATION/TASK-3/q3.PNG)