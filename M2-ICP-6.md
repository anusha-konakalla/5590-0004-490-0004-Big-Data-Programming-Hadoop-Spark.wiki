## M2-ICP-6

**TASK:** 

To import the dataset as a csv file and create data frames and to create graph out of the data frame created and to apply Triangle Count, Find Shortest Paths w.r.t. Landmarks, Apply Page Rank algorithm on the dataset and to Save graphs generated to a file.

**GraphFrames **support general graph processing, similar to Apache Spark’s GraphX library. However, GraphFrames are built on top of Spark DataFrames

In GraphFrames, vertices and edges are represented as DataFrames, allowing us to store arbitrary data with each vertex and edge.

To get started you first need to import Spark and GraphX into your project, as follows:

import org.apache.spark._

import org.apache.spark.graphx._

The entry point into all functionality in Spark is the SparkSession class. To create a basic SparkSession, just use SparkSession.builder():

import org.apache.spark.sql.SparkSession

val spark = SparkSession

  .builder()

  .appName("ICP")

  .config("spark.master", "local")

  .getOrCreate()
With a SparkSession, applications can create DataFrames from an existing RDD, from a Hive table, or from Spark data sources.

val df1 = spark.read

  .format("csv")

  .option("header", "true") //reading the headers

  .option("mode", "DROPMALFORMED")

  .load("/Users/anushakonakalla/Downloads/201508_trip_data.csv")
// Displays the content of the DataFrame to stdout

df1.show()

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/LOADING%20DATA.png)



// Print the schema in a tree format

df.printSchema()

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/SCHEMA.png)


// Register the DataFrame as a SQL temporary view

df1.createOrReplaceTempView("trip")

Now that you’ve imported your data, you’re going to need to build your graph. To do so you’re going to do two things. You are going to build the structure of the vertices (or nodes) and you’re going to build the structure of the edges. What’s awesome about GraphFrames is that this process is incredibly simple. All that you need to do is rename your name column to id in the vertices table and the start and end stations to src and dst respectively for the edges table.

val stationVertices = bikeStations

.withColumnRenamed("name", "id")

.distinct()

stationVertices.show(80)

val tripEdges = tripData

.withColumnRenamed("Start Station", "src")

.withColumnRenamed("End Station", "dst")

tripEdges.show()


Now we can build the graph.

val stationGraph = GraphFrame(stationVertices, tripEdges)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/VERTICES%20AND%20EDGES.png)

Next step is to find the triangle count

**Triangle counting** is an important problem in graph mining. Two frequently used metrics in complex network analysis that require the count of triangles are the clustering coefficients and the transitivity ratio of the graph. Triangles have been used successfully in several real-world applications, such as detection of spamming activity, uncovering the hidden thematic structure of the web and link recommendation in online social networks. Furthermore, the count of triangles is a frequently used network statistic in exponential random graph models. 

To Compute the number of triangles passing through each vertex, by displaying id and its count

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/TRIANGLE%20Q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/TRIANGLE%20COUNT.png)

**SHORTEST PATH**:


The shortest path algorithm is useful in many applications. For example, map software can use shortest path algorithms to compute the optimal route to a destination.

GraphFrames also has a built-in function on the graph object for computing shortest path.

Computes shortest paths to the given set of landmark vertices, where landmarks specify by vertex ID.

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/SHORTEST%20PATH%20Q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/SHORTEST%20PATH.png)

**PAGERANK:**

PageRank (PR) is an algorithm used by Google Search to rank websites in their search engine results.PageRank is a way of measuring the importance of website pages.PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important the website is. The underlying assumption is that more important websites are likely to receive more links from other websites.

The PageRank algorithm outputs a probability distribution used to represent the likelihood that a person randomly clicking on links will arrive at any particular page. PageRank can be calculated for collections of documents of any size. It is assumed in several research papers that the distribution is evenly divided among all documents in the collection at the beginning of the computational process. The PageRank computations require several passes, called “iterations”, through the collection to adjust approximate PageRank values to more closely reflect the theoretical true value.

PageRank until convergence to tolerance "tol".

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/PAGE%20RANK%20Q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/PAGE%20RANK.png)

Run PageRank personalized for vertex "a"

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/PAGERANK%20WITH%20ID.png)

**BFS:**

Breadth-first  search (BFS)  finds  the shortest  path(s)  from one vertex (or a set of vertices)  to another  vertex (or a set of vertices)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/BFS%20Q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/BFS.png)

**LABEL PROPOGATION:**

Run static Label Propagation Algorithm for detecting communities in networks.

Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

LPA is a standard community detection algorithm for graphs. It is inexpensive computationally, although (1) convergence is not guaranteed and (2) one can end up with trivial solutions (all nodes identify into a single community).

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/LABEL%20PROP%20Q.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/LABEL%20PROP.png)

**SAVING TO FILE:**

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/SAVING%20TO%20FILE.png)

![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/DOC/SAVED%20TO%20FILE.png)