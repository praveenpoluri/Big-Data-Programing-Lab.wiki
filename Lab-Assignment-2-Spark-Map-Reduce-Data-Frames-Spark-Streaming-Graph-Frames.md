## Team Members and Collaboration:

* **Paul Gomes** -- MapReduce algorithm to find facebook mutual friends on Spark
* **Jagadheesh Maroju**  -- Dataframes
* **Sai Prasad Raju** --    Spark Streaming
* **Praveen Poluri**  -- Graph Frames

## Aim: 

*  **MapReduce For facebook mutual friends:** To implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark through map-reduce diagram.This Lab assignment is about finding the mutual friends of a person in facebook using map reduce.

* **Dataframes:** Creating Dataframe on given csv file and run 10 spark queries for pattern recognition, topic discussion on Dataframes using world cup dataset given

* **Spark-Streaming:** To perform Word-Count on Twitter Streaming Data using Spark.

* **Graphframes:** To perform pagerank using graphframes by creating dataframes, graphframes on given dataset.

## Introduction:

**Spark Mapreduce:**
In fact, the key difference between Hadoop MapReduce and Spark lies in the approach to processing: Spark can do it in-memory, while Hadoop MapReduce has to read from and write to a disk. As a result, the speed of processing differs significantly – Spark may be up to 100 times faster. However, the volume of data processed also differs: Hadoop MapReduce is able to work with far larger data sets than Spark.

**Spark Dataframe:**
A Spark DataFrame is a distributed collection of data organized into named columns that provides operations to filter, group, or compute aggregates, and can be used with Spark SQL. DataFrames can be constructed from structured data files, existing RDDs, tables in Hive, or external databases.

**Spark Streaming:** Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. ... Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.

**Spark Graphframes:**
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames.

## Tools:
* Apache Spark
* Hadoop Map reduce
* Pycharm
* Intellij
* Jupyter notebooks

## Implementation:

* **Map-Reduce Spark:**
---- Paul----


* **Dataframes:**

## Introduction:

1. Running queries on spark data frames created using below datasets
    [https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv](https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv)

   [https://www.kaggle.com/kemical/kickstarter-projectsa](https://www.kaggle.com/kemical/kickstarter-projectsa)


Question a:
Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.

 

* **Spark Streaming:**

-------- sai prasad-------

* **Graphframes:**

* Imported depedencies required for spark, sql context, dataframes and graphframes
 
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/GraphFrames-Task-4/Screenshots/import_dependencies.PNG)

* Created spark context to connect to spark and created sql context to execute sql queries.
* Created a dataframe using sqlcontext read api with header true. Registered temptable wordgame and showed it.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/GraphFrames-Task-4/Screenshots/dataframe_sql_create.PNG)

* Deleted all the duplicates and created a new dataframe and registered a new temp table for new dataframe created after deleting duplicates.
* Created vertices and edges for graphfarmes creation using sqlcontext of dataframes.
* Imported garaphframes,Created graph on created edges, vertices using graphframes API.
* Implemented pagerank algorithm on graph created with resetProbability and maximum number of iterations as parameters.
* Viewed vertices from graphframe created after implementing pagerank algorithm.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/GraphFrames-Task-4/Screenshots/vertices_edges_create.PNG)

* Viewed edges from graphframe created after implementing pagerank algorithm.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/GraphFrames-Task-4/Screenshots/pagerank-show.PNG)

## Limitations:

**Map-Reduce Spark:**
* No File Management System.
* No Real-Time Data Processing.
* Expensive.
* Small Files Issue.
* Latency.
* The lesser number of Algorithms

**Dataframes:**
* With DataFrames you loose type-safety. Depending on the language you are using this can also be considered a drawback.
* instead the operations are built and optimized for by using the information available in the DataFrame's schema.

**Spark Streaming:**
* No File Management System. There is no file management system in Apache Spark, need to be integrated with other
* platforms.
* No Real-Time Data Processing.
* Expensive.
* Small Files Issue.
* Latency.

**Graphframes:**
* API not supported for most languages.
* Motifs are not allowed to contain edges without any named elements: "()-[]->()" .

## Conclusion:
Implemented Spark map reduce, Dataframes, sql on dataframes, spark streaming, graphframes on given datasets.

## References:
* https://www.scnsoft.com/blog/spark-vs-hadoop-mapreduce
* https://spark.apache.org/docs/latest/api/python/index.html
* https://spark.apache.org/docs/latest/streaming-programming-guide.html
* https://graphframes.github.io/graphframes/docs/_site/index.html
* https://graphframes.github.io/graphframes/docs/_site/user-guide.html
* https://graphframes.github.io/graphframes/docs/_site/api/python/index.html

