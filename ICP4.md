**### ICP4**

**GOAL:**

1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data. 

2.Create Hive Tables and Perform Queries for Use Case based on Olympics Data. 

To accomplish task1, have created a table named petrol and dumped the given file into the created table named petrol by using following commands.

create table petrol (distributer_id STRING, distributer_name STRING, amt_IN STRING, amy_OUT STRING, vol_IN INT, vol_OUT INT, year INT)  row  format delimited fields terminated by "," stored as textfile;

load data local inpath‘/home/cloudera/Desktop/petrol.txt’  into table petrol;

****Query1:****In real life what is the total amount  of petrol in volume  sold by every distributor?

SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name; 

It selects and displays the distributer_name and sum of the vol_out from the petrol table grouping based on distributer's name

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/PETROL%20Q'S/P-Q1.png)

**Query2:**Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?

SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;

It selects and displays the distributer_id and vol_out values from petrol table based on vol_out values, in descending order which are limited to 10;

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/PETROL%20Q'S/P-Q2.png)

**Query3:**Find real life 10 distributor name who sold petrol in the least amount.

SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT limit 10;

It displays the distributer_id and vol_out values from petrol table based on vol_out values, in ascending order which are limited to 10;

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/PETROL%20Q'S/P-Q3.png)

**Query4:**The constraint to this query is the difference between volumeIN and volumeOuTis illegal in real life if greater than 500.List all distributors who have this difference, along with the year and the difference which they have in that year.

SELECT distributer_name, year from petrol where (vol_IN-vol_OUT)>500 ORDER BY distributer_name;

It displays the distributer_name and corresponding year whose volume in and out difference is greater than 500 and ordered by distributers_name. For the given data set there is no data whose volume difference is greater than 500 so it displays nothing.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/PETROL%20Q'S/P-Q4.png)

Below screenshot shows the output for query

SELECT distributer_name, year from petrol where (vol_IN-vol_OUT)=83 & distributer_name="shell" ORDER BY distributer_name;
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/PETROL%20Q'S/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_12_06_2019_23_11_23.png)

To accomplish task2, have created a table named OLYMPICS and dumped the given file into the created table by using following commands.

create table olympic(athelete STRING, age INT, country STRING, year STRING, closing STRING, sport STRING, gold INT, silver INT, bronze INT, total INT) row format delimited fields terminated by "\t" stored as textfile; 

load data local inpath "/home/acadgild/Downloads/olympic_data.csv" into table olympic;

**Query1:**Using the dataset list the total number of medals won by each country in swimming.

select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;

It displays the country and their total sum value from table olympics, for sport swimming.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/OLYMPICS%20Q'S/Query1.png)

**Query2**:Display real life number of medals India won year wise.

select year,SUM(total) from olympic where country = “India” GROUP BY year

It displays the year and sum of total for country India.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/OLYMPICS%20Q'S/Query2.png)

**Query3:**Find the total number of medals each country won display the name along with total medals.

select country,SUM(total) from olympic GROUP BY country;

It displays the country names and their total sum value which are grouped by country from olympics table.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/OLYMPICS%20Q'S/Query3.png)

**Query4**:Find the real life number of gold medals each country won.

select country,SUM(gold) from olympic GROUP BY country;

It displays the countries and their sum of golds which are grouped by country from olympic table.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/OLYMPICS%20Q'S/Query4.png)

**Query5**:Which country got medals for Shooting, year wise classification?

select country, year,'gold','silver','bronze' from olympic where sport = "Shooting" ORDER BY year, country;

It selects and displays the country, year and their medals in sport shooting which are ordered by year and country.

**OUTPUT:**
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/DOCUMENTATION/OLYMPICS%20Q'S/Query5.png)

Bonus:1.Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data. 

2.Use where clause as condition in both Data

We splitted the table by using alter command and renamed it and distributer_id as a primary key we performed the join operation on both tables following command

SELECT n.distributer_id, n.distributer_name, n.year, p.vol_in, p.vol_out, p.amt_in
FROM NEW_try n JOIN petrol p
on(n.distributer_id = p.distributer_id);
 