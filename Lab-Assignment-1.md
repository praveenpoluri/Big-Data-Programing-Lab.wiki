
## Team Members and Collaboration:
* **Jagadheesh Maroju**  -- MapReduce algorithm to find out mutual friends on facebook data set.
* **Paul Gomes** -- MapReduce algorithm on youtube dataset
* **Sai Prasad Raju** --    Hive Use Case.
* **Praveen Poluri**  -- Solr Use Case.

## Aim: 
*  **MapReduce For facebook mutual friends:** To implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop  through map-reduce diagram
This Lab assignment is about finding the mutual friends of a persons in facebook using map reduce.

* **Hive:**
1. Create Hive Table and perform queries for Use case based on Superheroes data set
2. Use built-in functions in the queries
3. Perform 10 intuitive questions in Data set(e.g.:   pattern recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box.

* **Solr and Lucene:**
1. Create a Solr Collection including our own Field Types.
2. Perform 10 intuitive questions in Dataset(e.g.:pattern recognition,topic discussion, most important terms, etc.). Use  your innovation to think out of box. 
3. Implement atleast 5 nested queries among the 10. c.Record the time execution for the queries.

## Introduction:
* MapReduce:
MapReduce is a programming model for writing applications that can process Big Data in parallel on multiple nodes. MapReduce provides analytical capabilities for analyzing huge volumes of complex data.

* HIVE:
Hive is a warehouse system which is used to store the structured data on Hadoop filesystem.
Hive uses Hive SQL to implement the queries and it is similar to SQl language
It is used for reading, writing, and managing large data sets that are stored in Apache Hadoop files.
Hive gives a SQL-like interface to query data stored in various databases and file systems that integrate with Hadoop.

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




## Task2: HIVE
Enter into hive using Hive command.

Create database called hivedb in hive using below command:

create database hivedb;

After creating the database we need to use the same for creating the table by using below command:

use hivedb;

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/hivedb.png)

**Create a table called heroes_info using the below command: **

create table heroes_info(id int, name string, gender string, eyecolor string, race string, haircolor string, height int, publisher string, skincolor string, alignment string, weight int) row format delimited fields terminated by ‘,’ stored as textfile;

Load the heroes_information.csv into the newly created table heroes_info using following command: 
load data local inpath‘/home/cloudera/Downloads/heroes_information’ into table heroes_info;
Query the heroes_info table to check the data has been loaded into table using below command: 
select * from heroes_info;

Repeat the above steps for creating a table called super_hero_powers and load the data in to it.

Select *from super_power_heroes;

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/super_heroes_info.png)

## Queries:
### Query1:
To get total weight of the heroes whose height is above 100.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query1.png)

### Query2:
To get the name and height of heroes order by height.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query2.png)


### Query3:
Concatinate the gender and height of heroes who has no hair color.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query3.png)

### Query4:
Select average height of the heroes whose gender is female.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query4.png)

### Query5:
Print name of the heroes whose height is between 150 and 160.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query5.png)

### Query6:
Write a case query to print gender.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query6.png)

### Query7:
write a join query to join two tables heroes_info and super_heroes and print the selected columns from two tables.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query7.png)

### Query8:
create a table called joined_table and store the selected columns from both the tables into newly created table.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query8.png)

### Query9:
Get count of heroes whose height is between 170 and 200, weight is between 50 and 100.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query9.png)

### Query10:
Get name of the heroes in which publisher includes 'Comics'.
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Hive/Documentation/query10.png)

### Task4: Solr and Lucene

* Generated a instance directory lab1 using the following solrctl command
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/inst-gen.PNG)

* To verify the generated lab1 instance directory i am listing the directory using following ls command:
![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/ls-gen-inst.PNG)

* Check for the existence of schema.xml which is default solr schema file using the above solr command.

* Created an instance directory lab7 using the solrctl command as shown below:

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/cre-inst-coll.PNG)

* Created a collection lab7 using the solrctl command as shown above.
* We can visualize the solrctl collection in Solr UI as shown below and copy the data from superheroes dataset and paste it in Sol collection as shown in below UI:(https://www.kaggle.com/claudiodavi/superhero-set/data#heroes_information.csv)

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/luc-win-file-load.PNG)

### Queries:

* **Query1:** To get all the rows of the table when Height=185.0

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q1-height-185.0.PNG)

* **Query2:** To get all the names of superheroes(filter) where Gender is Male and published by Marvel Comics

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q2-gen-male-pub-maco-filter-name.PNG)

* **Query3:** To filter name, Gender and Height of super heroes whose height is between 191 and 200.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q2-gen-male-pub-maco-filter-name.PNG)

* **Query4:** To filter name, Gender and Height of super heroes where race is human

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q4-race-human-fil-na-Ge-He-Pub.PNG)

* **Query5:** To get name, Gender, Publisher and Height of super heroes whose name start with Agent in descending order of height.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q5-name-agent-height-desc-fil-na-ge-hei-pub.PNG)

* **Query6:** To get name, Gender, Publisher and Height of super heroes whose name start with Agent with highlight filter(hl.fl) on name, Gender.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q6-hl.PNG)

* **Query7:** To get name, Gender, Publisher and Height of super heroes whose name start with Agent with start row 1 and end row 3, display in json format.

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q7.PNG)

* **Query8:**  To get name, Gender, Publisher and Height of super heroes whose name start with Agent with facet field as height:

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q8-facet.PNG)

* **Query9:** To get name, Gender, Publisher and Height of super heroes whose name start with Agent with start row 1 and end row 3, display in json format facet field as height and facet prefix as 170

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q9-facet.PNG)

* **Query10:** To get name, Gender, Publisher and Height of super heroes whose name start with Agent with raw query parameter Gender Female and facet field:

![](https://github.com/praveenpoluri/Big-Data-Programing-Lab/blob/master/Lab1/Solr/Documentation/q10.PNG)

## Limitations:
* MapReduce:
 Slow processing speed.
 Support for batch processing only.
 Latency
 Not easy to use since it involves in java coding.
 Security
 No caching
 Lengthy line of code

* Lucene:

 No formal support contracts
 No assured availability of training or other professional services to fulfill specific software needs or assist with 
 building an application
 No formalized release testing program, release schedule or assurance of upgrade compatability, though Lucene/Solr 
 contributions must have unit testing before they are committed to the code, and releases receive integrated testing

**Hive**
Limited subquery support
It doesnot support updates and deletes
Hive has OLTP processing issues.
As it is a free source software no support would be provided.

## References:

https://www.tutorialspoint.com/apache_solr/apache_solr_faceting.htm
https://www.kaggle.com/claudiodavi/superhero-set/data#heroes_information.csv

## Conclusion:

Implemented various tasks in MapReduce, Hive, Solr using Hadoop Ecosystem.







