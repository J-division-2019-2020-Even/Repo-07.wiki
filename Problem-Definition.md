# **Need Statement**
A recycling plant receives various size bottles every day. The system needs an automated machine that separates these bottles based on their diameter which later sends them to their particular sections. Hence adds to the recycling system.

**1.1 Question & Answer**

|Si.No|Questions|Answers|Objective/Function/Constraint|
|---|---|---|---|
|1|Should the machine be automatic or manual?|The machine should be semi-automatic.|Objective|
|2|Machine should be fixed or portable?|The machine should be portable.|Objective|
|3|What should be the weight?|Less than 4kgs|Constraint|
|4|What should be the size?|3ft x 3ft x 3ft|Constraint|
|5|How many categories of bottle-sizes are to be needed?|3|Constraint|
|4|Should the machine be user-friendly?|Yes|Objective|
|5|What features do you expect?|->It should indicate when the process is under action.|Function|
| | |->It should count the number of bottles in each category.| |
| | |->It should sort out the bottles and store them in separate boxes.| |
| | |->It should sense the bottle.| |
|6|How many bottles should be separated per minute?|Atleast 3 bottles per minute.|Constraint.|
|7|What should be the maximum bottle size limit?|Approximately 20 cm of diameter.|Constrait|
|8|Should the machine be accurate?|Yes.|Objective|
|9|How much can the machine cost?|Atmost 4000 Rs/-|Constraint|
|10|How much can the machine cost?|Objective|
| | |-> 2 - 6 cm| |
| | |-> 6 - 12 cm| |
| | |-> 12 - 20 cm| |

## **1.2 Basic Survey and requirements**

|Si No|Observation from Surveys Requirements|
|---|---|
|1.| Weight of Machine It should be easy to carry and transportable|
|2. | No of operations The machine should work fine for at least 8 to 10 attempts|
|3.| Cost Machine should be built with minimum budget|
|4.| No of bottles to be capped The machine should cap two bottles per minute|
|5.| Materials to be used Materials used to build, must be non-toxic and light weight|

## **1.3 Identifying Client's Objectives**

|Si NO|Objectives|
|---|---|
|1|The machine should be semi-automatic.|
|2|The machine should be user friendly|
|3|The machine should be accurate.|
|4|The machine should segregate into 3 categories i.e. 2-6cm, 6-12 cm, 12-20 cm|
|5|The machine should be portable.|

## **1.4 Identify constraints**

|Si NO|Constraints|
|---|---|
|1|The machine should not weigh more than 4kgs.|
|2|The machine must be able to fit in a volume of 3ft x 3ft x 3ft.|
|3|The machine should be able to sort bottles into 3 categories.|
|4|The machine must at least sort 3 bottles per minute.|
|5|The machine should atmost sort a bottle of 20cm in dia.|
|6|The machine should not cost more than Rs 4000|

## **1.5 Establish Functions**

|Si NO|Functions|
|---|---|
|1|It should indicate when the process is under action.|
|2|It should count the number of bottles in each category.|
|3|It should sort out the bottles and store them in separate boxes.|
|4|It should sense the bottle.|

# **Conceptual Design and Product Architecture**

## **2.1 Establishing Functions**

|Si NO|Functions|
|---|---|
|1|Handle Bottle|
|2|Sense bottle|
|3|Hold or release bottle|
|4|Grip Bottle|
|5|Not squeeze bottle|
|6|Measure|
|7|Compare the reading|
|8|Give correct output to segregate|
|9|Indicate machine on/off|
|10|Indicate process completion|
|11|Indicate measured diameter|
|12|Caseing for the whole machine|
|13|Store the bottles seperatly|

## **2.2 Function Tree**

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/function_tree.jpg)

## **2.3 Functional Clustering**

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/function_clustering.jpg)

## **2.4 Sub-systems identified**

|Si No|Sub systems|
|---|---|
|1|Bottle handling unit|
|2|Measuring and separating unit|
|3|Interface unit|
|4|Casing|

## **2.5 Establishing Means –Morphological Chart**

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/morphological%20chart%20with%20pics-page-001.jpg)

## **2.6  Concept Generation**

### 2.6.1 Concept 1

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/concept%201.jpg)

### 2.6.2 Concept 2

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/concept%202.jpg)

### 2.6.3 Concept 3

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/concept%203.jpg)

### 2.6.4 Concept 4

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/concept%204.jpg)

## **2.7 Concept Selection**

### 2.7.1 Weightage to objective

|Si No|Objectives|Weightages|
|---|---|---|
|1|Semi automatic|8|
|2|Accuracy|10|
|3| User-friendly |6|
|4|Ease of manufacturing|7|

### 2.7.2 Pugh Chart

|Objectives|Concept 1|Concept 2|Concept 3|Concept 4|
|---|---|---|---|---|
|Semi automatic|+|Datum|+|+|
|Accuracy|-|Datum|+|+|
|User friendly|+|Datum|-|++|
|Ease of manufacturing|+|Datum|-|++|
|+ Score|22|0|22|52|
|- Score|16|0|14|0|
|Total|6|0|8|52|

## Justification
| Concepts | Objectives|score given |justification|
|---------|------------|----------|---------|
|Concept 1| | ||
| | Semi automatic| +|It has a conveyor system and seperater|
| | Accuracy|-|the sensor used is not accurate for bottles.|
| |User friendly|+| It displays the diameter and indicates if there is any error|
| |ease of manufacturing|+|Uses minimum parts.|
| | | | |
|Concept 2| | ||
| | Semi automatic| 0| No specific separator is used. Gravity does the work|
| | Accuracy|0|It has a sensor which is not suitable for bottles.|
| | User-friendly |0|It has indications. |
| |ease of manufacturing|0|It has more parts|
| | | | |
|Concept 3| | ||
| | Semi automatic| +|gravity does the work|
| | Accuracy|+|It shows accurate measurement|
| |User friendly|+|It is a gravity-fed device|
| |ease of manufacturing|-|It also needs more standard parts|
| | | | |
|Concept 4| | ||
| | Semi automatic|+|It only need a user at the start|
| | Accuracy|+|This concept gives more accurate results. |
| | User-friendly |++|No manpower is required and displays results accurately |
| |ease of manufacturing|++|It can also be built in a basic workshop|

## **Selected design**

![](https://github.com/J-division-2019-2020-Even/Repo-07/blob/master/concept%204.jpg)





