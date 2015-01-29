# HOMEWORK 1

EXERCISES|
----|----	
| **CHAPTER 1**:  	[1](#exercise-11), [2](#exercise-12), [3](#exercise-13), [4](#exercise-14), [5](#exercise-15), [6](#exercise-16) |
| **CHAPTER 2**:	[2](#exercise-22), [3](#exercise-22), [4](#exercise-22), [6](#exercise-26) |

## Chapter 1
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
DIS CLASS |

Difference between Characterization and Clustering |
---|---
CHAR|CLUS |

Difference between Classification and Regression |
---|---
CLASS|REG |

Similarities between Discrimination and Classification| 
----|----
DIS|CLASS |

Similarities between Characterization and Clustering |
----|----
CHAR|CLUS |

Similarities between Classification and Regression |
----|----
CLASS|REG |


Discrimination differs from classification in that the former refers to a comparison of the general
features of target class data objects with the general features of objects from one or a set of contrast-
ing classes, while the latter is the process of finding a set of models (or functions) that describe and
distinguish data classes or concepts for the purpose of being able to use the model to predict the class
of objects whose class label is unknown. Discrimination and classification are similar in that they both
deal with the analysis of class data objects.

• Characterization differs from clustering in that the former refers to a summarization of the general
characteristics or features of a target class of data while the latter deals with the analysis of data objects
without consulting a known class label. This pair of tasks is similar in that they both deal with grouping
together objects or data that are related or have high similarity in comparison to one another.

• Classification differs from prediction in that the former is the process of finding a set of models
(or functions) that describe and distinguish data class or concepts while the latter predicts missing or
unavailable, and often numerical, data values. This pair of tasks is similar in that they both are tools for
prediction: Classification is used for predicting the class label of data objects and prediction is typically
used for predicting missing numerical data values.

### Exercise 1.6

**Based on your observations, describe another possible kind of knowledge that needs to be discovered by data mining methods but has not been listed in this chapter.**

**Does it require a mining methodology that is quite different from those outlined in this chapter?**

Personally I believe that IoT (Internet of things) requires a new type of data mining approach as IoT have multiple inputs and outputs from many devices that are integrated around a particular application, subject or user. Creating a all new world where data with different schemas, categories, values and measures have to be interconnected in order to gain insides of these interactions between multiple things.

IoT (Internet of things) is the interconnection of uniquely identifiable embedded computing devices within the existing Internet infrastructure. (Sources: http://www.cisco.com/web/solutions/trends/iot/overview.html)

## Chapter 2
### Exercise 2.2

**Suppose that the data for analysis includes the attribute age. The age values for the data tuples are (in increasing order)**

19, 20, 20, 23, 25, 25, 29, 29, 29, 29, 33, 35, 35, 38, 38, 38, 40, 42, 46, 48, 53, 75, 79, 80

**(a) What is the mean of the data?What is the median?**

**(b) What is the mode of the data? Comment on the data’s modality (i.e., bimodal,trimodal, etc.).**

**(c) What is the midrange of the data?**

**(d) Can you find (roughly) the first quartile (Q1) and the third quartile (Q3) of the data?**

**(e) Give the five-number summary of the data.**

**(f) Show a boxplot of the data.**

**(g) How is a quantile–quantile plot different from a quantile plot?*8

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

![BOXPLOT](https://lh3.googleusercontent.com/AHVytuHNJ-DDsi_OaSLG0lRrpl9DUhVZMdM1-oKHt43H0DRQVzlLeM8ltX0jBcR5jqHAaVMP54Q=w1255-h574)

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

![SCATTER_PLOT](https://lh5.googleusercontent.com/nsFjy_LkVOUMvF7VAnqsJiMxcL51KJaDFV4U70JwRsVUtFKeOnbLixXRB5-6HfQnaiOGFv9bAT4=w1255-h574)

![QQ_PLOT](https://lh6.googleusercontent.com/EVG_NINJ4ydhLh0wcA2hfYhCfQJFD5xiwPla_HXi1tHrDqOX93sfeAOlH5xfon5vd0n9ttS6_CM=w1255-h574)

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

![TABLE1](https://lh3.googleusercontent.com/QsPyoa8CPzE_8e3EezUvTGX3Whm-SBkUp7F7mR_D1_csMZ2PYxEmsk__KK2warbQ1pUvkBTKC0o=w1255-h574)

![TABLE2](https://lh5.googleusercontent.com/BGSUOUkcNHOzKHZuZuZ0DtRz8qAaXV0omTsFOrLtkORkzzaYVrFzyL0YypqtVbpIya8pyOuxWAk=w1255-h574)

![TABLE3](https://lh4.googleusercontent.com/I484EUyVrwdl-Sw9lRJaKyJRveWnNXHtX2Rowbz1bzx9DPQG7oY6Ltw6wSSY4PoiuC8zRl-AEP0=w1255-h574)

![TABLE4](https://lh3.googleusercontent.com/jrMRk9JeESfvFtoGB2ffWv3_BCyuUIxvXtXLss3gy-ymzdjB3uNOYIZLOUZeEnCTJ52gaFHW9rw=w1255-h574)
