**### **ICP7****

To perform set of queries on given data set in cassandra.

created a key space using a command 

create keyspace ks  with replication={'class’:'SimpleStrategy’, 'replication_factor':1};

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/creating%20keyspace.png)

and created a table employee1 in that key space with command

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/creating%20employee1.png)

create table employee1(column1 data type, column2 data type, column3 data type......)

insert values into that table using following command

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/inserting%20to%20table.png)

INSERT INTO ks.employee (coulm1, colum2, column3,...) VALUES (value1, value2, value3.....)

now perform the required queries as follows

QUERY1: Displays employee_id,first and last name, job title and hire date.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q1.png)

QUERY2:Displays data based on particular hire date

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q2.png)

QUERY3:Displays firstname, lastname and salary from table 

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q3.png)

QUERY4: Displays data when their department number is greater than 5

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q4.png)

QUERY5: Displays data when job title matches to manager and salary greater than 5000

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q5.png)

QUERY6: Displays data when job title matches to reg_emp

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/documentation/q6.png)

BONUS:
1.To write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.

2.Import any data from the given data set and apply the commands given.

For second task created a table and loaded the given data using the command


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/bonus/creating%20table%20employee.png)

copy employee(column1,column2,....) from 'usr/downloads/data/employee.csv' WITH DELIMITER '|' AND HEADER=TRUE;

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/bonus/copying%20to%20employee.png)