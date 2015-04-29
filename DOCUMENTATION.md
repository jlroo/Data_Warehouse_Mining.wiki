## RESOURCES
**Links to the Affinity Marketing Lab**

1. <a href="http://youtu.be/t_Il-0n8-LU" target="_blank">Create mining Table Part 1</a>
1. <a href="http://youtu.be/q2QfSZggv8E" target="_blank">Create Mining Table Part 2</a>
1. <a href="http://youtu.be/STged_KmC-A" target="_blank">Create Mining Table Part 3</a>
1. <a href="http://youtu.be/tP_H6yYI-mI" target="_blank">Create Mining Table Part 4</a>
1. <a href="http://youtu.be/hQ3_SsdQ2ms" target="_blank">Prepare Data for Mining</a>
1. <a href="http://youtu.be/WUwC_O7riGE" target="_blank">X Validate Weighted</a>
1. <a href="http://youtu.be/admUIKk4peo" target="_blank">X Validate Balance</a>
1. <a href="http://youtu.be/YUgIJqcyXxM" target="_blank">Create Lift Chart</a>
1. <a href="http://youtu.be/9-9ICmPMVOY" target="_blank">Compare Mining Methods</a>
1. <a href="http://youtu.be/pyKsat2pzSg" target="_blank">Deployment and Thresholds</a>


-----
## HOMEWORK

## Chapter 1
EXERCISES|
----|----	
| [1](#exercise-11), [2](#exercise-12), [3](#exercise-13), [4](#exercise-14), [5](#exercise-15), [6](#exercise-16) |

### Exercise 1.1

**What is data mining? In your answer, address the following:**

**(a) Is it another hype?**

**(b) Is it a simple transformation or application of technology developed from databases, statistics, machine learning, and pattern recognition?**

**(c) We have presented a view that data mining is the result of the evolution of database technology. Do you think that data mining is also the result of the evolution of machine learning research? Can you present such views based on the historical progress of this discipline? Address the same for the fields of statistics and pattern recognition.**

**(d) Describe the steps involved in data mining when viewed as a process of knowledge discovery.**

**ANSWER**

Quoting the book data mining is the equivalent to "knowledge mining from data". A term that represents in a very comprehensive way the process that finds a small set of information (gold nuggets) from a vast source of raw materials. There are another terms similar to data mining like knowledge extraction, data/pattern analysis, data
archaeology, and data dredging, among others. The Data mining term is believe to have roots from the popularly used term, knowledge discovery from data, or KDD. Some people consider Data Mining a series of tools to obtain knowledge.

This is a field that incorporated different techniques during the process to obtain knowledge, this techniques come from many different fields from Artificial intelligence, applied science to graphic design (statistics, machine learning, pattern recognition, database and data warehouse systems, information retrieval, visualization, algorithms, high performance computing ) among many others it seems like the numbers of fields that can be related to Data mining is endless.
	 
|Forms of data preprocessing to prepared for mining|
----|----
1. Data cleaning (to remove noise and inconsistent data)|
2. Data integration (where multiple data sources may be combined)|
3. Data selection (where data relevant to the analysis task are retrieved from the database)|
4. Data transformation (where data are transformed and consolidated into forms appropriate for mining by performing summary or aggregation operations)|
5. Data mining (an essential process where intelligent methods are applied to extract data patterns)|
6. Pattern evaluation (to identify the truly interesting patterns representing knowledge based on interestingness measures)|
7. Knowledge presentation (where visualization and knowledge representation techniques are used to present mined knowledge to users)|

### Exercise 1.2

**How is a data warehouse different from a database? How are they similar?**

Differences between Data warehouse and Database |
---|--- 
Information from different periods of time that as a common schema for easy analysis and decision making. Represents the current status of the data being stored.This data is interrelated and their schema might be different depending of the type of information being stored. |

Similarities between Data warehouse and Database|
---|---
Both are a repository (central location) in which data is stored constantly and managed in large amounts. |

### Exercise 1.3

**Define each of the following data mining functionalitieS : characterization, discrimination, association and correlation analysis, classification, regression, clustering, and outlier analysis.**

**Give examples of each data mining functionality, using a real-life database that you are familiar with.**

**ANSWER**

**Characterization:** Can be done by summarizing general characteristics of a population or sample. 
* Characteristics of Users that like to play games of mobile phones and Users that dont play games on mobile phones.

**Discrimination:** Compares general characteristics of the target population or sample with a contrary population or sample to the target one.
* Users that like to use their mobile phones in Loud and users that like to use their phone is silent.

**Correlation/Association Analysis:** Is determine by the association of attribute and/or values that have a common frequency in a given data set. 
* A survey showing that people that own two smartphones also own a Home theater system. 

**Classification:** Is can be define as a set of models/functions that describe/distinguish different types of data and concepts
* When a data set is missing  numerical values we can still use classification methods to gain insides of that particular data set.

**Regression:** Is an statistical process for estimating the relationships among variables. There are many techniques for modeling and analyzing multiple variables (Dependent VS Independent variable).
* We can use regression when calculating the mileage per gallon of a new hybrid car.

**Clustering:** I a way to analyzes data objects disregarding preconceive ideas about it. The data is can be clustered/grouped in different ways one is by maximizing the intraclass similarity and one other by minimizing the interclass similarity.
* In marketing research cluster analysis is widely as it helps to segment consumers into groups making the analysis process more focus and reliable.

**Outlier analysis:** Is an observation that deviates drastically from the other observations in the population/sample.
* An outlier may indicate bad data, either a mistake made during the data entry of software problems also outliers may be due to random variation in the sample and in some cases they are very important in order to prove or disprove theories.  

### Exercise 1.4

**Present an example where data mining is crucial to the success of a business. What data mining functionalities does this business need (e.g., think of the kinds of patterns that could be mined)?**

**Can such patterns be generated alternatively by data query processing or simple statistical analysis?**
	
There are plenty examples of data mining use in real business applications. With the boom of social media consumers are more open about what they like and how they interact with many products creating an incredible opportunity for business to take advantage of this valuable information.(customers' behaviors, buying habits, preference, among others). Moreover this information is constantly changing business are gaining information from consumers every seconds and its important to leverage and manipulate this information in a efficient and responsible matter. 
In contrast non data mining method are useful when the information that we need is accessible and  easy to process after that companies can perform regular data queries and statistical analysis to  generate a particular strategy for the business.
	
### Exercise 1.5

**Explain the difference and similarity between discrimination and classification, between characterization and clustering, and between classification and regression.**

Difference between Discrimination and Classification|
---|---
Comparing general features for a population or sample VS contrasting classes of the same population/sample.|

Difference between Characterization and Clustering |
---|---
Models/functions to describe/distinguish data classes to model and predict. Summary of general characteristics or features of the target population/sample.|

Difference between Classification and Regression |
---|---
Classification is the process of finding a set of models at of the population/sample. Regression predicts data that it isnt available at the time of the analysis this data is often numerical data values.|

Similarities between Discrimination and Classification| 
----|----
Both measure nominal data type and analyze object |

Similarities between Characterization and Clustering |
----|----
Grouping of objects or related data to compare against data set values|

Similarities between Classification and Regression |
----|----
Both are use to predict possible trends, one object data type the other numerical values|

### Exercise 1.6

**Based on your observations, describe another possible kind of knowledge that needs to be discovered by data mining methods but has not been listed in this chapter.**

**Does it require a mining methodology that is quite different from those outlined in this chapter?**

Personally I believe that IoT (Internet of things) requires a new type of data mining approach as IoT have multiple inputs and outputs from many devices that are integrated around a particular application, subject or user. Creating a all new world where data with different schemas, categories, values and measures have to be interconnected in order to gain insides of these interactions between multiple things.

> IoT (Internet of things) is the interconnection of uniquely identifiable embedded computing devices within the existing Internet infrastructure. (Sources: http://www.cisco.com/web/solutions/trends/iot/overview.html)

## Chapter 2
EXERCISES|
----|----
| [2](#exercise-22), [3](#exercise-22), [4](#exercise-22), [6](#exercise-26) |

### Exercise 2.2

**Suppose that the data for analysis includes the attribute age. The age values for the data tuples are (in increasing order)**

19, 20, 20, 23, 25, 25, 29, 29, 29, 29, 33, 35, 35, 38, 38, 38, 40, 42, 46, 48, 53, 75, 79, 80

**(a) What is the mean of the data?What is the median?**

**(b) What is the mode of the data? Comment on the data’s modality (i.e., bimodal,trimodal, etc.).**

**(c) What is the midrange of the data?**

**(d) Can you find (roughly) the first quartile (Q1) and the third quartile (Q3) of the data?**

**(e) Give the five-number summary of the data.**

**(f) Show a boxplot of the data.**

**(g) How is a quantile–quantile plot different from a quantile plot?**

**R CODE**

    > DATA2.2 <- c(19, 20, 20, 23, 25, 25, 29, 29, 29, 29, 33, 35, 35, 38, 
          38, 38, 40, 42, 46, 48, 53, 75, 79, 80)
    > stat.desc(DATA2.2)
    > boxplot(DATA2.2, main="DATA TUPLES", ylab="AGE")

**Decriptive Statistics**

nbr.val | nbr.null | nbr.na | min | max | range | sum |
----|----|----|----|----|----|----|
24.00 | 0.00 | 0.00 | 19.00 | 80.00 | 61.00 | 928.00 |

median | mean | SE.mean CI.mean.0.95 | var | std.dev | coef.var |
----|----|----|----|----|----|----|
35.00 | 38.656 | 3.59 | 7.44 | 310.92 | 17.63 | 0.45 |

![BOXPLOT](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/BOXPLOT.png)

**Modality** = values occurring with the greatest frequency.
In this data we have value 29 as the entry that repeats with greatest frequency. 

A QQ Plot is a different type of plot from a box plot in the sense that QQ plots measure the distribution of one univariate against the corresponding quantiles of another univariate distribution.

### Exercise 2.3

**Suppose that the values for a given set of data are grouped into intervals. The intervals and corresponding frequencies are as follows:**

Time (in minutes) | Freq. |	Rel.  Freq. |	Cum Freq.|
----|----|----|----|
0 but less than 5 |	74 |	0.37 |	0.37|
5 but less than 10 |	44 |	0.22 |	0.59 |
10 but less than 15 |	30 |	0.15 |	0.74 |
15 but less than 20 |	20 |	0.1 |	0.84 |
20 but less than 25	| 14 |	0.07 |	0.91 |
25 but less than 30 |	14 | 0.07 |	0.98 |
30 or more |	4 | 	0.02 |	1 |
TOTAL = 200 | | | |
 	
**a. What is the width of each class?**	

**b. How many sessions in the sample?**

**c. What is the relative frequency of sessions 15 but less than 20?**
	
**d. What is the cumulative frequency of sessions 15 but less than 20?**
		
**e. In what class does the median occur?**

**f. Compute an approximate median.**

**R CODE**

    > DATA2.3<-c(74,44,30,20,14,14,4)
    > summary(DATA2.3)

Min. | 1st Qu. | Median  |  Mean | 3rd Qu. |  Max. |
----|----|----|----|----|----|
4.00 |  14.00 |  20.00 | 28.57 | 37.00 | 74.00 |
	   
ANSWERS|
---|---
**a.** L_1 = 5|
**b.** n = 200|
**c.** Σfreq_l = 0.1 |
**d.** Freq_median = 20|
**e.** Width = 35|
**f.** Median =	28.57|

### Exercise 2.4

**Suppose that a hospital tested the age and body fat data for 18 randomly selected adults with the following results:**

|AGE | % FAT | AGE | % FAT |
---|---|---|---|
23 |	9.5| 52 |34.6|
23 |	26.5|54 |42.5|
27 |	7.8|54 |28.8|
27 |	17.8|56 |33.4|
39 |	31.4|57 |30.2|
41 |	25.9|58 |34.1|
47 |	27.4|58 |32.9|
49 |	27.2|60 |41.2|
50 |	31.2|61 |35.7|

**(a) Calculate the mean, median, and standard deviation of age and %fat.**

**(b) Draw the boxplots for age and %fat.**

**(c) Draw a scatter plot and a q-q plot based on these two variables.**

**R CODE**

    > AGE <-c(23,23,27,27,39,41,47,49,50,52,
      + 54,54,56,57,58,58,60,61)
		
    > FAT_PER<-c(9.5,26.5,7.8,17.8,31.4,25.9,27.4,27.2,
      + 31.2,34.6,42.5,28.8,33.4,30.2,34.1,32.9,41.2,35.7)
		
    > plot(AGE, FAT_PER, main="SCATTER PLOT AGE VS FAT%",
      + xlab="AGE", ylab="FAT PERCENTAGE")

    # regression line (FAT_PER~AGE)
    > abline(lm(FAT_PER~AGE), col="red") 

    # lowess line (AGE,FAT_PER)
    > lines(lowess(FAT_PER~AGE), col="blue")

    > plot(SORT_AGE, SORT_FAT, main="QQ PLOT AGE VS FAT%",
     + xlab="AGE", ylab="FAT PERCENTAGE")

    # regression line (SORT_FAT_PER~SORT_AGE)
    > abline(lm(SORT_FAT~SORT_AGE), col="red")

    # lowess line (SORT_AGE,SORT_FAT_PER)
    > lines(lowess(SORT_FAT~SORT_AGE), col="blue") 

    > dist(rbind(x, y), method = "euclidean")

**RESULTS**

![SCATTER_PLOT](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/SCATTER_PLOT.png)

![QQ_PLOT](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/QQ_PLOT.png)

### Exercise 2.6

**Given two objects represented by the tuples (5, 1,22, 7) and (10, 0, 20, 4):**

**(a) Compute the Euclidean distance between the two objects.**

**(b) Compute the Manhattan distance between the two objects.**

**(c) Compute the Minkowski distance between the two objects, using q D 3.**

**(d) Compute the supremum distance between the two objects.**

**R CODE**

        > i <- c(5, 1,22, 7)
        > j <- c(10, 0, 20, 4)
        > dist(rbind(i, j), method = "euclidean")
        > dist(rbind(i, j), method = "manhattan")
        > dist(rbind(i, j), method = "minkowski")
        > dist(rbind(i, j), method = "maximum")

**RESULTS**

![TABLE1](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/TABLES_1.png)

![TABLE2](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/TABLES_2.png)

![TABLE3](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/TABLES_3.png)

![TABLE4](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/TABLES_4.png)

## Chapter 3

EXERCISES|
----|----
| [1](#exercise-31), [2](#exercise-32), [3](#exercise-33), [4](#exercise-34),[7](#exercise-37),[11](#exercise-311) |

### Exercise 3.1
**Data quality can be assessed in terms of several issues, including accuracy, completeness, and consistency. For each of the above three issues, discuss how data quality assessment can depend on the intended use of the data, giving examples. Propose two other dimensions of data quality.**

**ANSWER**

**Accuracy :** 

**Completeness :**

**Consistency :**

**Transportability/Integration :**

**Size :**

### Exercise 3.2

**Describe the methods and how they were or could have been implemented in the IRIS dataset.**

### Exercise 3.3

**Use the following data:** 15,19,20,20,23,25,25,29,29,29,29,33,35,35,38,38,38,40,42,46,48,53,75,79

**Using only the first 24 data entries, Smoothing by bin means, bin-depth of 3**

Sum of Bin | Mean | New Bin |
---|---|---|
Bin 1: | m | new bin |			
Bin 2: | m | |	
Bin 3: | m | |			
Bin 4: | m | new |			
Bin 5: | m | new |			
Bin 6: | m | new |		
Bin 7: | m | new |		
Bin 8: | m | new |		
			

### Exercise 3.4

**Regarding data integration:**

**a. List some domain-specific (e.g., business, scientific, etc., NOT technical) reasons why heterogeneous data sources may require integration. Synonyms, homonyms, formatting issues, levels of granularity, etc.**

**c. What is a schema?  What is the difference between static schema integration and partial dynamic integration?**

**Give one example of when each would be appropriate.**

### Exercise 3.7

DATA

15, 19, 20 , 20, 23, 25, 25, 29, 29, 29, 29, 33, 35, 35, 38, 38, 38, 40, 42, 46, 48, 53, 75, 79, 80

Normalization by decimal scaling|
----|----
v' =| N |

(* Expalin how many decimal places you are using for the scaling.)

**d. Which of the normalization methods would be appropriate for the IRIS dataset?**

**Discuss one of the numeric attributes, such as PetalWidth.**

**(Consider the limitations of the various methods.)**

**decimal scaling :**

**min-max :**

**z-score :**

### Exercise 3.11

Data	 |
----|----|
15 | 35|
19| 38|
20| 38|
20| 38|
23| 40|
25| 42|
25| 46|
29| 48|
29| 53|
 75|| 79|
| 80|
| |

Bins |
----|---
20 ,30 ,40 ,50 , 60 , 70 , 80 |

## Chapter 4:	
EXERCISES|
----|----
| [1](#exercise-41), [2](#exercise-42), [3](#exercise-43), [4](#exercise-44),[5](#exercise-45),[6](#exercise-46) |

### Exercise 4.1

**State why, for the integration of multiple heterogeneous information sources, many companies in industry prefer the update-driven approach (which constructs and uses data warehouses), rather than the query-driven approach (which applies wrappers and integrators).** 

**Describe situations where the query-driven approach is preferable to the update-driven approach.**

**ANSWER**
For decision-making queries and frequently asked queries, the update-driven approach is more preferable. This is because expensive data integration and aggregate computation are done before query processing time. For the data collected in multiple heterogeneous databases to be used in decision-making processes, any semantic heterogeneity problems among multiple databases must be analyzed and solved so that the data can be integrated and summarized. If the query-driven approach is employed, these queries will be translated into multiple (often complex) queries for each individual database. The translated queries will compete for resources with the activities at the local sites, thus degrading their performance. In addition, these queries will generate a complex answer set, which will require further ﬁltering and integration. Thus, the query-driven approach is, in general, inefficient and expensive. The update-driven approach employed in data warehousing is faster and more efficient since most of the queries needed could be done off-line. For queries that either are used rarely, reference the most current data, and/or do not require aggregations, the query-driven approach is preferable over the update-driven approach. In this case, it may not be justiﬁable for an organization to pay the heavy expenses of building and maintaining a data warehouse if only a small number and/or relatively small-sized databases are used. This is also the case if the queries rely on the current data because data warehouses do not contain the most current information 

### Exercise 4.2

**Briefly compare the following concepts. You may use an example to explain your point(s).**

**(a) Snowflake schema, fact constellation, starnet query model**

The snowﬂake schema and fact constellation are both variants of the star schema model, which consists of a fact table and a set of dimension tables; the snowﬂake schema contains some normalized dimension tables, whereas the fact constellation contains a set of fact tables that share some common dimension tables. A starnet query model is a query model (not a schema model), which consists of a set of radial lines emanating from a central point. Each radial line represents one dimension and each point (called a “footprint”) along the line represents a level of the dimension. Each step away from the center represents the stepping down of a concept hierarchy of the dimension. The starnet query model, as suggested by its name, is used for querying and provides users with a global view of OLAP operations.

**(b) Data cleaning, data transformation, refresh**

Data cleaning is the process of detecting errors in the data and rectifying them when possible. Data transformation is the process of converting the data from heterogeneous sources to a uniﬁed data warehouse format or semantics. Refresh is the function propagating the updates from the data sources to the warehouse.

**(c) Discovery-driven cube, multifeature cube, virtual warehouse**

An enterprise warehouse collects all of the information about subjects spanning the entire organization, whereas a data mart contains a subset of corporate-wide data that is of value to a speciﬁc group of users. An enterprise warehouse provides corporate-wide data integration, usually from one or more operational systems or external information providers, and is cross-functional in scope, whereas the data mart is conﬁned to speciﬁc selected subjects (such as customer, item, and sales for a marketing data mart). An enterprise warehouse typically contains detailed data as well as summarized data, whereas the data in a data mart tend to be summarized. An enterprise data warehouse may be implemented on traditional mainframes, computer superservers, or parallel architecture platforms, while data marts are usually implemented on low-cost departmental servers that are UNIX/LINUX- or Windows-based. The implementation cycle of an enterprise warehouse may take months or years, whereas that of a data mart is more likely to be measured in weeks. A virtual warehouse is a set of views over operational databases. For eﬃcient query processing, only some of the possible summary views may be materialized. A virtual warehouse is easy to build but requires excess capacity on operational database servers.

### Exercise 4.3

**Consider the following situation:**

**Shipping costs can vary, even for the same item, depending on the inventory warehouse from which the product is shipped.  Therefore, for each sale, the data warehouse must store the sales amount, units sold and shipping cost for the specific product, vendor and warehouse combination of that specific sale.**

**The following attributes are being stored in the data warehouse for each sale (sales amount, unit sold, shipping cost).**

For each Vendor | 
---|---
Vendor ID#|
Vendor Name|
Vendor Type|


For each Product|
---|---
Product SKU#|
Product Description|
Product Category|
Category Manager|

|For each Warehouse|
---|---
Warehouse Key|
Warehouse Name|	
Street Address|	
City|
State|	
Zip Code|

**Construct a star-schema and a snowflake schema for this data warehouse.**

![img4.3](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/STAR_SCHEMA.png)
		
**Determine the keys, and construct new keys as you extract additional entities for the snowflake schema.**
![img4.32](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/Snowflake_schema.png)

### Exercise 4.4

**Suppose that a data warehouse for Big University consists of the four dimensions student, course, semester, and instructor, and two measures count and avg grade. At the lowest conceptual level (e.g., for a given student, course, semester, and instructor combination), the avg grade measure stores the actual course grade of the student. At higher conceptual levels, avg grade stores the average grade for the given combination.**

**Part-a (the snowflake schema) is completed below.**

![img4.4](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/CS_TABLE.png)

**Using this schema, starting with the base cuboid [student, course, semester, instructor], what specific OLAP operations (e.g., roll up from semester to year) should one perform in order to list the following:**

To list the average grade for all of my students (my instructor_id is 007)|
---|---
Roll up course -> department -> student_id ->university|
Roll up instructor_id -> rank -> student_id ->university|
dice on course, student , intructor with department=CS, university=loyola,instructor_id=007|
drill down on student from university to student_name|

To list the average grade for all CS majors|
---|---
Roll up course -> department -> student_id ->university|
dice on course, student , with department=CS, university=loyola|
drill down on student from university to major|

To list the average grade for all CS majors in 2012|
---|---
Roll up course -> department -> student_id ->university|
Roll up semester_id -> year|
dice on course, student, year , with department=CS, university=loyola, year=2012|
drill down on student from university to major|

To list the average grade of English courses for each student|
---|---
Roll up course -> department -> student_id ->university|
dice on course, student , with course_name=English university=loyola|
drill down on student from university to student_name|

To list the average grade of English courses for all students|
---|---
Roll up course -> department -> student_id ->university|
dice on course, student , with course_name=English university=loyola|
drill down on course from department to course_name|

To list the average grade for each student in the year 2012|
---|---
Roll up on fact_table from student_id ->avg_grade|
Roll up on semester from semester_id -> year|
dice on semester , with  year=2012|
drill down on student from university to student_name|
drill down on fact_table from avg_grade|

To list the average grade for all students in the year 2012|
---|---
Roll up on fact_table from student_id ->avg_grade|
Roll up on semester from semester_id -> year|
dice on semester,university , with  year=2012, university=loyola|
drill down on student from university|

### Exercise 4.5

**Suppose that a data warehouse consists of the four dimensions date, spectator, location, and game, and the two measures count and charge, where charge is the fare that a spectator pays when watching a game on a given date. Spectators may be students, adults, or seniors, with each category having its own charge rate.(Given the Star schema below.)**	

![img4.4](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/STAR_SCHEMA_HW.png)

**a. Given the dimensions shown in the star schema, give an example of a concept hierarchy? This may be a dimension, or even parts of a dimension. (Given:  Spectator status is indeed hierarchical--so don't use that as an example.)**

Dimension date, parts of data, also dimension location and its parts.

**b. Give an example of a dimension that most likely has attributes that are not part of a concept hierarchy.**

The dimension that most likely has attributes that are not part of a concept hierarchy is the game dimension.

**c. Starting with the base cuboid [date, spectator, location, game], what specific OLAP operations should one perform in order to list the total charge paid in the year 2012?**

TOTAL CHARGE PAID IN 2012|
---|---
for every dimension roll up to all skip date|
roll up on date  to year|
slice on date = "2012"|

**d. Starting with the base cuboid [date, spectator, location, game], what specific OLAP operations should one perform in order to list the total charge paid by adult Chicagoans in the year 2012?**

TOTAL CHARGE PAID BY ADULT 2012 |
---|---
roll up on spectator to status |
roll up on location to city |
roll up on date to year |
roll up on game to all |
dice parameter status = "adult", city =Chicago, year="2012" |

### Exercise 4.16

**A data warehouse can be modeled by either a star schema or a snowflake schema. Briefly describe the similarities and the differences of the two models, and then analyze their advantages and disadvantages with regard to one another. Give your opinion of which might be more empirically useful and state the reasons behind your answer.**

**Answer the questions in the text, but use as an example the 3-D data cube shown in Figure 4.3 on p. 138. That is the same as the left-most cuboid in Figure 4.4, but without the dimension of Supplier. Although the book states that Fig 4.3 is not a base cuboid (rather, they state it is a cuboid summarized by Supplier), it displays the same data as the first base cuboid in Figure 4.4. So for the purposes of this assignment, treat Fig 4.3 as a base cuboid.**						
									
**A data cube, C, has n dimensions, and each dimension has exactly p distinct values in the base cuboid.
Assume that there are no concept hierarchies associated with the dimensions. For our example, n=3 and p=4**							
									
**a. What is the maximum number of cells possible in the base cuboid? (To visualize, the cuboid is pictured in Figure 4.3.)**	

|Max No. of Cells|
---|--
|p^n = 4^3 = 64|
				
**b. What is the minimum number of cells possible in the base cuboid? Give an example, listing those cells that constitute an example of a minimum number. For instance, cells (1,1,1) (1,1,2), (1,1,3) and (1,1,4)   (This is an incorrect example.) Then, give the values of those cells.  For instance, (Q1, home entertainment, Vancouver) (from Fig. 4.3).**

The minimum number of cells possible in the base cuboid is p=4.

|Example|
---|---
cell (1,1,1)|cell (Q1, home entertainment, Vancouver)|
cell (2,2,2)|cell (Q2, computer, Toronto)|
cell (3,3,3)|cell (Q3, phone, NY)|	
cell (4,4,4)|cell (Q4, security, Chicago)|
						
**c. What is the maximum number of cells possible (including both base cells and aggregate cells) in the data cube, C?** 

**Again, using the example of Figure 4.3, what is the maximum number of cells?**

**How many cells in the base cuboid?**

**How many cells in the 3-D cuboids? How many cells in the 2-D cuboids?**

**How many cells in the 1-D cuboids? How many cells in the Apex?**

| | TABLE | |
---|---|---|
|	Cells in the base cuboid | (p+1)^n = (4+1)^3 = 5^3 = 125   ,    SUM	|	125	|
|					| 4^3 = 64  For only on base cuboid(3 dimensions)|	64	|
| Cells in the 2-D cuboids	|	4^2 * 3 =  48				|	48	|
|					|	Three cuboids:   [time, item], [time, location], [item, location],(2-Dimentions). Number of max cells: 4^2 max cells.	| 	|
|	Cells in the 1-D cuboids			|	4^1 * 3 = 12  Three cuboids:  [time], [location], [item]With 1-Dimention. Number of max cells: 4^1 max cells.					|12	|
|	Cells in the Apex	|						|	1	|
|	Minimum number of cells possible in the data cube C	|				|	29	|

**d. What is the minimum number of cells possible in the data cube, C?**

Minimum number of cells possible in the data cube with n dimensions and p values is: (2^n - 1) * p +1
For this case we have that:

|n=3, p=4| | |
---|---|---|
Apex| |	1 cell |
1-D |	3 cuboids * 4 cells |12 cells 
2-D |	3 cuboids * 4 cells | 12 cells
base |	1 cuboidc * 4 cells | 4 cells
| | Total:	29 cells|


## Chapter 5:	
EXERCISES|
----|----
|[1](#exercise-51) [2](#exercise-52), [3](#exercise-54), [4](#exercise-55) |

### Exercise 5.1

**Consider a base cuboid of 4 dimensions with 3 base cells:**

|Base cuboid of 4 dimensions| | |
---|---|---|
|base cell c1|base cell c2|Base cell c3|

![img5.1](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/table51.png)

| Base cuboid of 4 dimensions| | |
---|---|---|
|(a1, a2, a3, d4)|(a1, b2, b3, d4)|(c1, b2, a3, d4)|
		
**a.  How many non-empty cuboids will a full data cube contain?**

**b.  How many non-empty aggregate (i.e. nonbase) cells will a full cube contain?**

**c.  How many nonempty aggregate cells will an iceberg cube contain?**
		
**NOTES:**	

**1.  Notice that there is one overlapped element across all 3 cells.**

**2.  Notice that there is one additional overlapped elements between cell 1 and cell 3.**	

**3.  Notice that there is 1 additional (single overlapped) element between cell 2 and cell 3.**	

**4.  Notcie that there is 1 additional (single overlapped) element between cell 1 and cell 2.**
		
**A good way to proceed might be:**

**1.  How many double overlapped cells are there?**

**2.  How many single overlapped should be subtracted for overlaps between cell2 and cell3?**

**3.  Now consider Cell1 and Cell2.  If you were considering them separately, just those two cells,how many overlapped cells would there be (they have 3 elements in common)?So how many would you subtract? But wait!!! You already subtracted some of those, because they are double overlapps.So how many do you have left to subtract?**

**4.  Now consider Cell1 and Cell 3**
		
### Exercise 5.2

**There are several typical cube computation methods, such as MultiWay [ZDN97], BUC[BR99], and Star-Cubing [XHLW03]. Briefly describe these three methods (i.e., use one or two lines to outline the key points), and compare their feasibility and performance under the following conditions:**

Its work to note that in this book data cubes as are viewed as a lattice of cuboids, where a drill-down moves from the all cuboid (apex), downward in the lattice.

**Multiway:** Its a bottom-up approach with simultaneous array aggregation, sharing precomputed results, and minimizing memory requirement.

**BUC:** It is a top-down approach that recursive partition and conquer, shared sorting.

**Star-Cubing:** Bundles top-down and bottom-up integration using star-tree, enabling simultaneous computation while allows Apriori pruning.

**(a) Computing a dense full cube of low dimensionality (e.g., less than eight dimensions).**

When Computing dense full cube of less than 8 dimensions (low dimensionality). MultiWay and Star-Cubing work are better than BUC.

**(b) Computing an iceberg cube of around 10 dimensions with a highly skewed data distribution.**

When computing an iceberg cube of around 10 dimensions with a highly skewed data distribution, MultiWay works fine for iceberg cubes and Star-Cubing works better than BUC for highly skewed data sets.

**(c) Computing a sparse iceberg cube of high dimensionality (e.g., over 100 dimensions).**

when computing a sparse iceberg cube of high dimensionality with over 100 dimensions. MultiWay works for iceberg cubes. But neither BUC nor Star-Cubing work efficiently for high dimensional data. For these cases the closed-cube and shell-fragment approaches may work better.

### Exercise 5.4

**Suppose that a base cuboid has three dimensions, A, B, C, with the following number of cells:**

**|A| =500, |B| = 5000, and |C| = 50.**

**Suppose that each dimension is evenly partitioned into 5 equal-size portions for chunking.**

**(a)Assuming each dimension has only one level, draw the complete lattice of the cube.**

![img5.4](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/lattice.jpg)

**(b) If each cube cell stores one measure with 1 byte,  what is the size of each portion in A, B and C?**

|Size of each Portion|
---|---
| 100 |
|1000|
|10|

**What is the total size of the computed cube if the cube is dense?**

|Total size of the computed| | |
---|---
|apex:|all: 1 |	subtotal:	1|
|1-D|A:  500  B: 5000  C: 50|	subtotal:	5550|
|2-D|AB: 2,500,000      BC: 250,000      AC: 25,000 |subtotal:	2,775,000|
|3-D|ABC:  125,000,000 |	subtotal:	125,000,000|
| | |TOTAL:|	127,780,551|

**(d) State the order for computing the chunks in the cube that requires the least amount of space, and compute the total amount of main memory space required for computing the 2-D planes. The order of computation that requires the least amount of space is C-A-B.**

|Order for computing the Chunks|Dimensions| | |Amount of memory space|
---|---|---|---|---|
|1:| The whole AC plane | (the two smallest dimensions)|50 * 500 |25,000|
|2:|One column of BC | (smallest & largest )|10 * 5000 |50,000|
|3:|One chunk o AB| (middle & largest)|	100 * 1000 |100,000|
|  |  |  |  |TOTAL:	175,000|


### Exercise 5.6

**Suppose that there are only 2 base cells in a 50-dimensional base cuboid:**

**{(a1, a2, a3,a4 …., a49, a50), (a1, a2, a3, b4, ….. , b49, b50)}**

**Compute the # of non-empty aggregate cells.**

**List the overlapped cells.**

For each base cell there are 2^50 - 1 aggregate cells. Then subtract 1 for the base, therefore the 2 base cells generate 2 * (2^50 - 1) = 2^51 - 2 aggregate cells.				
				
|Non-Empty Aggregate Cells|
---|---
|(a1, a2, a3, *, *,...*)|
|(a1, a2, *, *, *,.....*)|			
|(a1, *, a3, *, *,.....*)|				
|(a1, *, *, ...........*)|				
|(*, a2, *, *, ........*)|				
|(*, a2, a3, *, .......*)|				
|(*, *, a3, *, ........*)|				
|(*, *, ...............*)|				

## Chapter 6:	
EXERCISES|
----|----
| [6](#exercise-66), [14c](#exercise-614c) |

### Exercise 6.6

**Find frequent itemsets, using both apriori and FP-tree For apriori:  show each C_k an L_k, as demonstrated in class For FP:  show each tree iteration**

**Create the strong association rules that can be inferred from L_2.Create the strong assocation rules for set SOR. To create association rules where min_sup = 60% and min_conf = 80%**

|For each set, L,  generate all non-empty sets.  For each non-empty subset, s:|
---|---
|support_count is simply how often it appears in the list.|
|support is support_count over total # of transactions|		
|confidence = support_count(L) / support_count (s)|			
|BTW, this is P(Y and K)/ P(K).  It's conditional probability|
|More precisely, it's also P(Y U K)/P(K)|

|min_sup = 60%|60% of 5 transactions = 3|
---|---
T100| {S,T,A,N,D}|				
T200|{M,A,N,E,S}|			
T300|{M, E,N,D,S}|				
T400|{S,A,D,L,Y}|			
T500|{S,A,N,D,M}|

![img6.61](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/table661.jpg)

**Combinations of the current frequent itemsets, all elements are considered but the last must be identical.**

![img6.62](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/table662.jpg)

![img6.63](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/table663.jpg)

**Before moving on to evaluate the itemsets to check if (support >=3), we have to use the apriori property.
"All subsets of a freq itemset must be frequent."**

|Apriori Property|
---|---|
|SAM:  subset AM is not frequent, so don't include.|
|DNM:  subset DM is not frequent, so don't include.|				
|SDM:  subset DM is not frequent, so don't include.|				

![img6.66](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/table666.jpg)

**FP-Growth**

|min_sup = 60%|60% of 5 transactions = 3|
---|---|
T100| {S,T,A,N,D}|				
T200|{M,A,N,E,S}|			
T300|{M, E,N,D,S}|				
T400|{S,A,D,L,Y}|			
T500|{S,A,N,D,M}|

|Strong Association Rules|
---|--
|{K,O}==> E|
|{E,O}==K|

The frequency is determine by K, E, M, O, Y, is descending order.

|Frequency|
---|---
|S: 5|
|T: 1|
|A: 4|
|N: 4|
|D: 4|
|M: 3|
|E: 2|
|L: 1|
|Y: 1|

![img6.67](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/tree1.jpg)
![img6.68](https://raw.githubusercontent.com/jlroo/Data_Warehouse_Mining/master/HW/tree2.jpg)

### Exercise 6.14c
Use the data below:

| |hot dogs|~hot dogs|
---|---|---|
|Hamburgers|1500|1000|
|~Hamburgers|2000|500|

|Compute the Chi-Square statistic.|
---|---
|1.  Add a totals row and column to your contingency table.|
|2.  Create a new contingency table with the expected frequencies.|
|3.  What is the chi-square critical value?|
|3.  Compute the chi-square statistic.|
|4.  What is your conclusion regarding independence?|

**Compare several pattern evaluation measures.  Refer to Table 6.9 on page 269.**

**1.  Using the data from this problem  complete one row of a table similar to the one on p. 269.**

**2.  Interpret your results.**

|It will help, if you complete the following statistics first:|
---|--|
|P(Hamburgers):|
|P(Hot Dogs):|
|P(Hamburgers|HotDogs):|
|P(HotDogs|Hamburgers):|

**Event A will be "Hamburgers" and Event B will be "Hot Dogs"**

**Once your contingency table is complete, and you have also computing the above conditional probabilities:It is probably easier to use the formula that express the measurement in terms of conditional probabilites.These are bolded and blue below:**

|Conditional probabilites|
---|---
|all_conf =  sup(Hamburgers U Hot Dogs)/Max(sup(Hamburgers), sup(Hot Dogs))|
|all_conf = min[P(A  B,P(B A)|
|lift = P(Hamburgers U Hot Dogs)/P(hot dog) P(hamburgers)|
|lift = P(B  A)/P(B)|
|max_confidence = max( sup(ab)/sup(a), sup(ab)/sup(b) )|
|max_confidence = MAX[PA B),P(B A)]|
|Kulczynski = sup(ab)/2 *  (1/sup(a) + 1/sup(b) )|
|Kulczynski = 1/2[PA B)+P(B A)]|
|cosine = sup(ab)/sqrt(sup(a) * sup(b))|
|cosine = SQRT[P(A B) * P(B A)]	|

| |hot dogs|~hot dogs| |
---|---
|hamburgers|2000|500|2500|	
|~hamburgers|1000|1500|2500|
| |3000|2000|5000|

|Probabilities|
---|---
|P(Hamburgers)|0.4|
|P(Hot Dogs)|1.2|
|P(Hamburgers U Hot Dogs)|0.4|

|Pattern evaluation measures| |
---|---|
|Lift = P(Hamburgers U Hot Dogs)/P(hot dog) P(hamburgers)|0.133|
|All Confidence =  sup(Hamburgers and Hot Dogs)/Max(sup(Hamburgers), sup(HotDogs))|0.666|
|Max Confidence =max( sup(ab)/sup(a), sup(ab)/sup(b) )|0.8|
|Kulczynski = sup(ab)/2 *  (1/sup(a) + 1/sup(b) )|0.733	|
|Cosine = sup(ab)/sqrt(sup(a) * sup(b))|0.730|		

| |Expected Frequencies| |
---|---|---|
| |hot dogs|~hot dogs|
|hamburgers|1500|1000|
|~hamburgers|1500|1000|
		
| |(Observed - Expected)^2| |
---|---|---|
|hot dogs|~hot dogs| |
|hamburgers|166.666|250|
|~hamburgers|166.667|250|
		
|d.f. | 1 |Interpretation|
---|---|---|
|Chi-Square-stat:|833.3333333|Reject null hypothesis |
|Chi-square-critical:|	3.841|Variables are NOT independent|
		

## Chapter 7:
EXERCISES|
----|----
| [7.6](#exercise-76)|

### Exercise 7.6



**a.**

**v є S**
		
NO | ANTIMONOTONIC |		
---|---
|	| For Case #2, v NOT IN S.  IF (V+4) = S THEN v IN S'.  Therefore is not ANTIMONOTONIC.|

YES | MONOTONIC	|
---|---	
|	| For Case #1, v IN S. S' SUPERSET OF S, THEN S' CONTAINS ALL ELEMENTS IN S, therefore v in S'.|
		
**b.**

**S | V**
		
YES|ANTIMONOTONIC|
---|---
|	|For Case #5:  S NOT SUBSET OF V, 4 IS NOT IN V. a SUPERSET of S MUST HAVE 4, and NOT A SUBSET of V.|
	
NO	|MONOTONIC|
---|---		
|	|For Case #6:  S SUBSET V. S' NOT SUBSET V.|		
		
**c.**	

**MIN(S) <= V**			

NO|ANTIMONOTONIC|
---|---
|	| For Case #3:  MIN(S) = 8 NOT < 5, and MIN(S') = 1 < 5|		

YES|MONOTONIC|		
---|---
|	|For Case #1:   MIN < 4. For all supersets of S the element 1 is contained. |	
		
**d.**

**MAX(S) <= V**
	
|YES|ANTIMONOTONIC|
---|---		
|	|For Case 2 OR Case 3:  MAX(S) = 10 NOT < 5, Therefore S' MUST CONTAIN 10 .|

|NO|MONOTONIC|
---|---		
|	|For Case #1:  MAX(S) = 4 <= 4. and MAX(S') = 5 > 4.|		
		
**e.**	

**MAX(S) >= V**		

|NO |	ANTIMONOTONIC|
---|---		
|	|For Case #1:  MAX(S) = 3 NOT >= 4. and MAX(S') = 5 >=4.|

|YES|MONOTONIC|
---|---		
|	|For Cases 1, 2, 3:  MAX(S) FOR EVERY CASE >= 4.FOR AL SUPERSETS must contain S >= 4. MAX must be larger >= 4.|

## Chapter 8:	
EXERCISES|
----|----
| [7](#exercise-87), [12](#exercise-812) |

### Exercise 8.7
### Exercise 8.12

## Chapter 9:	
EXERCISES|
----|----
| [1](#exercise-91), [3](#exercise-93), [4](#exercise-94), [6](#exercise-96) |

### Exercise 9.1
### Exercise 9.3
### Exercise 9.4
### Exercise 9.6

## Chapter 10:	
EXERCISES|
----|----
| [1](#exercise-101), [2](#exercise-102), [6](#exercise-106), [10](#exercise-1010) |

### Exercise 10.1
### Exercise 10.2
### Exercise 10.6
### Exercise 10.10
### Exercise 10.16