M2-ICP3

TASK1:

To import the dataset and create data frames directly on import. 2.Save data to file. 3.Check for Duplicate records in the dataset. 4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 5.Use Groupby Query based on treatment. Part –2: 1.Apply the basic queries related to Joins and aggregate functions (at least 2)2.Write a query to fetch 13th Row in the dataset.

(bonus)1. 

To Write a parseLine method to split the comma-delimited row and create a Data frame2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames

A **DataFrame** is a Dataset organized into named columns. It is conceptually equivalent to a table in a relational database or a data frame in R/Python, but with richer optimizations under the hood. DataFrames can be constructed from a wide array of sources such as: structured data files, tables in Hive, external databases, or existing RDDs. The DataFrame API is available in Scala, Java, Python, and R. In Scala and Java, a DataFrame is represented by a Dataset of Rows.

The entry point into all functionality in Spark is the SparkSession class. To create a basic SparkSession, just use SparkSession.builder():

import org.apache.spark.sql.SparkSession

val spark = SparkSession
  
            .builder()

            .appName("Spark SQL basic example")
  
            .config("spark.some.config.option", "some-value")
  
            .getOrCreate()

// For implicit conversions like converting RDDs to DataFrames

import spark.implicits._

With a SparkSession, applications can create DataFrames from an existing RDD, from a Hive table, or from Spark data sources.

As an example, the following creates a DataFrame based on the content of a JSON file:

val df = spark.read.json("examples/src/main/resources/people.json")

// Displays the content of the DataFrame to stdout

df.show()

// Print the schema in a tree format

df.printSchema()

df.collect.foreach(println)//prints the loaded data

// Register the DataFrame as a SQL temporary view
    
df.createOrReplaceTempView("people")

OUTPUT:

SCHEMA:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/schema.png)

LOADING DATA:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/loading%20data.png)

SAVING DATA:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/saving.png)

UNION:

splitted the dataframe into two and performed the union operation


![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/union%20q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/union.png)

CHECKING DUPLICATES:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/duplicate%20q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/Duplicates.png)

AVERAGE:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/max%20and%20avg.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/avg.png)

MAXIMUM:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/max.png)

GROUPING:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/groupby.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/group%20and%20order.png)

ROW-13:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/13throw.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/r-13.png)

JOIN:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/filter%20and%20join.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/join.png)


BONUS:

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/bonus.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP3/DOC/parsing.png)
