**M2-ICP-5**

TASK:To import the dataset as a csv file and create data frames directly and to create graph out of the data frame created; Concatenate chunks into list & convert to DataFrame; Remove duplicates; Name Columns; Output DataFrame; Create vertices; Show some vertices; Show some edges; Vertex in-Degree1; Vertex out-Degree; Apply the motif findings.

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

df.show()

// Print the schema in a tree format

df.printSchema()

// Register the DataFrame as a SQL temporary view

df1.createOrReplaceTempView("trip")

Now that you’ve imported your data, you’re going to need to build your graph. To do so you’re going to do two things. You are going to build the structure of the vertices (or nodes) and you’re going to build the structure of the edges. What’s awesome about GraphFrames is that this process is incredibly simple. All that you need to do is rename your name column to id in the vertices table and the start and end stations to src and dst respectively for the edges table.

val stationVertices = bikeStations

  .withColumnRenamed("name", "id")
  
  .distinct()

val tripEdges = tripData
  
  .withColumnRenamed("Start Station", "src")
  
  .withColumnRenamed("End Station", "dst")

Now we can build the graph.

val stationGraph = GraphFrame(stationVertices, tripEdges)


To find the number of trips that go into a specific station and leave from a specific station.

val inDeg = stationGraph.inDegrees

display(inDeg.orderBy(desc("inDegree")).limit(5))

val outDeg = stationGraph.outDegrees

display(outDeg.orderBy(desc("outDegree")).limit(5))

GraphFrames also support new algorithms:

Breadth-first search (BFS): Find shortest paths from one set of vertices to another

Motif finding: Search for structural patterns in a graph

Motif finding lets us make powerful queries. For example, to recommend whom to follow, we might search for triplets of users A,B,C where A follows B and B follows C, but A does not follow C.

val motifs = stationGraph.find("(a)-[e]->(b); (b)-[e2]->(a)")

motifs.show(50)

BONUS:Vertex degree; To find the most common destinations in the dataset from location to location;  To find the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from; To Save graphs generated to a file.

To find the vertices:

val ver = stationGraph.degrees
    
ver.show(5)

For the station with the highest ratio of in degrees but fewest out degrees as in, what station acts as almost a pure trip sink is nothing but a  station where trips end at but rarely start from. The conclusions of what we get from the above analysis should be relatively straightforward. If we have a higher value, that means many more trips come into that station than out, and a lower value means that many more trips leave from that station than come into it!

val degreeRatio = inDeg.join(outDeg, inDeg.col("id") === outDeg.col("id"))
  
.drop(outDeg.col("id"))
  
.selectExpr("id", "double(inDegree)/double(outDegree) as degreeRatio")

by performing a grouping operator and adding the edge counts together. This will yield a new graph except each edge will now be the sum of all of the semantically same edges

val topTrips = stationGraph
  
.edges
  
.groupBy("src", "dst")
  
.count()
  
.orderBy(desc("count"))
  
.limit(10)

Saving it to a file:

stationGraph.vertices.write.csv("/Users/anushakonakalla/Desktop/ICP/vertices")

    
stationGraph.edges.write.csv("/Users/anushakonakalla/Desktop/ICP/edges")
