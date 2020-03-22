
## Team Members and Collaboration:
* **Jagadheesh Maroju**  -- MapReduce algorithm to find out mutual friends on facebook data set.
* **Paul Gomes** -- MapReduce algorithm on youtube dataset
* **Hari Raju** --    Hive Use Case.
* **Praveen Poluri**  -- Solr Use Case.

## Aim: 
*  **MapReduce For facebook mutual friends:** To implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop  through map-reduce diagram
This Lab assignment is about finding the mutual friends of a persons in facebook using map reduce.

* **Hive:**
  ---**Hari**--
* **Solr and Lucene:**
1. Create a Solr Collection including our own Field Types.
2. Perform 10 intuitive questions in Dataset(e.g.:pattern recognition,topic discussion, most important terms, etc.). Use  your innovation to think out of box. 
3. Implement atleast 5 nested queries among the 10. c.Record the time execution for the queries.

## Introduction:
* MapReduce:
MapReduce is a programming model for writing applications that can process Big Data in parallel on multiple nodes. MapReduce provides analytical capabilities for analyzing huge volumes of complex data.
* Hive:
------  Hari ------
* Solr and Lucene:
Apache Solr and Apache Lucene are two web applications that have been built to provide open source search platforms. Solr offers improved Internet search with real-time full-text search and index features. ... Whereas, Lucene is a Java library-based solution used for indexing and searching data.
Apache Solr is an open source search platform built upon a Java library called Lucene. Solr is a popular search platform for Web sites because it can index and search multiple sites and return recommendations for related content based on the search query's taxonomy.

### Objective: To implement Hadoop MapReduce, Hive, Apache Solr and Lucene on different datasets.

### Algorithms:

* MapReduce Algorithm for Facebook Dataset:
1 . The given data set is in the format 
A:B,C,D
B:A,C,D,E
C:A,B,D,E 
D:A,B,C,E
E:B,C,D


In mapper, first split with tab to get the friends of A then the first one will be (A:B,C,D), now split the each array with ':' then store the person(A) in a key string and his/her friends into an array. Now split the second array(B,C,D) with ',' and store them into the output. This procedure goes till the last set of data set using for loop to generate the key,value pairs. 

 The above procedure will keep on continue till the last person of the dataset.
 
  After splitting the data with tab, then the array 0th index will contain A:B,C,D so in mapper this 0th index will check with all the other values of the array to get the key,value pairs.

So mapper will generate key,value pairs as follows:
A-B     B,C,D,A,C,D,E
A-C     B,C,D,A,B,D,E
A-D     B,C,D,A,B,C,E
A-E     B,C,D,B,C,D
B-C     A,C,D,E,A,B,D,E
B-D     A,C,D,E,A,B,C,E
B-E     A,C,D,E,B,C,D
C-D     A,B,D,E,A,B,C,E
C-E     A,B,D,E,B,C,D
D-E     A,B,C,E,B,C,D


Now in reducer it takes the each key,value pair and splits the values by ',' and checks if any value in that array repeats. If any values repeats, it will get stored into output and appends with ,. This will be continued for all the key,value pairs and generates the output as follows:

A-B     C,D
A-C     B,D
A-D     B,C
A-E     B,C,D
B-C     A,D,E
B-D     A,C,E
B-E     C,D
C-D     A,B,E
C-E     B,D
D-E     B,C

* MapReduce Algorithm for Youtube dataset:

--- **Paul** ------


## Tasks:(implementation with screenshots and description)

### Task1:

Mapper:
In mapper, split each line with tab and store into an array. Now take first element of array and then loop into the remaining arrays in that split the each array again with : symbol then store the first element of each array in key and the second element of each array to be appended to output text with ,.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Use%20case%201%20-%20Map%20reduce%20facebook/Documentation/Mapper.png)

Reducer:
In reducer, it takes the output key from mapper and split with , and loop through each element to find out any repeated element(this is going to be the mutual friend) is there. If any element is repeated that will get stored into reducer output with , separated. This process will continue to all the values from mapper.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Use%20case%201%20-%20Map%20reduce%20facebook/Documentation/Reducer.png)

Main function implementation and output:

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Use%20case%201%20-%20Map%20reduce%20facebook/Documentation/Main%20function.png)

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Use%20case%201%20-%20Map%20reduce%20facebook/Documentation/Output.png)
### Task2:

----**Paul** -----

### Task3:
---**Hari** ---
### Task4:

--**Praveen**--

## Limitations:
* MapReduce:
* Slow processing speed.
* Support for batch processing only.
* Latency
* Not easy to use since it involves in java coding.
* Security
* No caching
* Lengthy line of code
* Hive:

**Hari**

* Solr and Lucene:

**Praveen**

## References:

## Conclusion:



