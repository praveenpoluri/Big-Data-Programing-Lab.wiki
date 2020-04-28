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
* Please find the documentation here [Wiki Link](https://github.com/paul-gmz/BDP-Lab2/wiki)

* **Dataframes:**

## Introduction:

1. Running queries on spark data frames created using below datasets
    [https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv](https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv)

   [https://www.kaggle.com/kemical/kickstarter-projectsa](https://www.kaggle.com/kemical/kickstarter-projectsa)


### Question a:
Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.

### Solution steps:

1. Created data frame using the world cup matches data set and renamed the columns properly.

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Spark%20Data%20Frame.PNG)

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Struct%20Type.PNG)


### Question b:
Perform   10   intuitive   questions   in   Dataset 

### Solution steps:

### Query 1:
top 5 home teams with highest number of goals.

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query1.PNG)
 
### Query 2:
Top 10 matches with highest number of goals

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query2.PNG)

### Query 3:
number of matches held year wise

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query3.PNG)

### Query 4:
number of matches in each group stage

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query4.PNG)

### Query 5:
Teams with the count of winning matches

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query5.PNG)

### Query 6:
matches held with extra time given

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query6.PNG)

### Query 7:
top 5 stadiums occupied highest number of spectators for the matches in dataset

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query7.PNG)

### Query 8:
Matches held on 8th June 1958

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query8.PNG)


### Query 9:
maximum all type of goals scored year wise

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query9.PNG)

### Query 10:
describe type of goals which gives count,mean,min and max

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query10.PNG)

### Query 11:
number of matches played in the year 1954

   ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/Query11.PNG)


### Question c:
Perform  any  5  queries  in  Spark  RDD’s  and  Spark  Data  Frames.

### Solution steps:

Create RDD with the data set worldcup matches and ran queries on data frame and created RDD
 
   ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/RDD.PNG)

Query 1:
total number of goals scored by a winning team in all the matches

  ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-1.PNG)

### Query 2:
How many times each country won cup

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-2.PNG)

### Query 3:
countries with highest number of matches played in all the years 

 ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-3.PNG)

### Query 4:
records with country and winner same

   ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-4.PNG)

  ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-4-1.PNG)

### Query 5:
distinct countries in the records

   ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-5.PNG)

### Query 6:
fetch record where country is USA

   ![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/SparkDF/DF-RDD-6.PNG)


  

* **Spark Streaming:**

1. Created a socket and assigned a port 8085 to stream the twitter data

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/Spark%20Streaming/streaming%20data1.png)

2. overloaded the method on_data which load the input data and prints the message

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/Spark%20Streaming/streaming%20data2.png)

3. Run the TwitterStreamData.py to stream the twitter data, uotput is shown below

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/Spark%20Streaming/streaming%20data.png)

4. Written the program to print the word count of the twitter streaming data

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/Spark%20Streaming/wordcountprog.png)

5. Below is the output of the program wordcount

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab2/Documents/Spark%20Streaming/wordcount.png)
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

