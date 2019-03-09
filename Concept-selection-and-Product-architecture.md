## List of objectives

|**Objectives**|
|--------------|
|1. Fast working|
|2. Automatic|
|3. Easy to use|
|4. Use of standard parts|
|5. Cost|
|6. Portability|



## Weightage assigned to prioritized objectives
|**Objectives**|**Weightage**|
|--------------|-------------|
|Fast working|8|
|Automatic|7|
|Easy to use|6|
|Use of standard parts|5|
|Cost|3|
|Portability|3|

## PUGH chart:

|**Objectives**|**Weightage**|**Design idea 1**|**Design idea 2**|**Design idea 3**|**Design idea 4**|
|----------|---------|-------------|-------------|-------------|-------------|
|Fast working|8|+|Datum|0|+|
|Automatic|7|+|Datum|0|-|
|Easy to use|6|0|Datum|0|0|
|Use of standard parts|5|0|Datum|0|0|
|Cost|3|0|Datum|-|-|
|Portability|3|-|Datum|-|-|
|+ score|  |15|0|0|8|
|- score|  |-3|0|-6|-13|
|Total|  |12|0|-6|-5|

**The basic concept selected is:Design 1**

### Justification
|**Design no.1**|**Objective**|**Score given**|**Justification**|
|---------------|-------------|---------------|-----------------|
|1|Fast working|8|This Design can sort 2 skillets in a single process which is better than sorting a single skillet in a process in a given interval of time.                                              |
| |Automatic|7|This design uses or runs through an app with one click compare to QR-scan makes it more automatic and whole process remains the same.                                                |
| |Easy to use|0|Both the designs just need the input code and input unsorted skillets as the user action and the whole process is its on own giving the indication to the user and making the machine more easy to use.                                                |
| |Use of standard parts|0|Both the designs uses basics parts which are easily available in the market.                                    |
| |Cost|3|The design idea 1 uses LDR as the size detector which is very cheap as compared to the camera image sensor.                                                      |
| |Portability|-3|Design idea 1 is larger as compared to design idea 2 hence the compactness increases and portability decreases.                                              |
| 2 |Fast working|0|                -                              |
| |Automatic|0|                -                                 |
| |Easy to use|0|               -                                |
| |Use of standard parts|0|      -                               |
| |Cost|0|                     -                                 |
| |Portability|0|                -                               |
| 3  |Fast working|0|Both the designs can sort equal number of skillets in a given interval of time approximately.  |                                            
| |Automatic|0|The process in the design idea 2 and design idea 3 is nearly same having the inclined plane has the transfer sector and having single transfer cylindrical container as user input.                                                 |
| |Easy to use|0|Both the designs just need the input code and input unsorted skillets as the user action and the whole process is its on own giving the indication to the user and making the machine more easy to use.                                                   |
| |Use of standard parts|0|Both the designs uses basics parts which are easily available in the market.                                      |
| |Cost|-3|The design idea 3 uses photoelectric sensor which is more costlier than a color sensor . hence design idea 3 is not affordable.                                                        |
| |Portability|-3|Design idea 3 is larger as compared to design idea 2 hence the compactness increases and portability decreases.                                                      |
|4|Fast working|+8|This Design can sort 4 skillets in a single process since it uses 2 conveyor belts ,which is better than sorting a single skillet in a process of design idea 2 in a given interval of time.                                              |
| |Automatic|-7|Since the design idea 4 has chart as the input of the user makes it more manual than the design idea 2.                                                 |
| |Easy to use|0|Both the designs just need the input code and input unsorted skillets as the user action and the whole process is its on own giving the indication to the user and making the machine more easy to use.                                               |
| |Use of standard parts|0|Both the designs uses basics parts which are easily available in the market.                                      |
| |Cost|-3|The design idea 3 uses photoelectric sensor which is more costlier than a color sensor . hence design idea 4 is not affordable.                                                       |
| |Portability|-3| Design idea 4 is larger as compared to design idea 2 hence the compactness increases and portability decreases.                                                        |


## Selection of design
According to PUGH chart, **Design idea 1** scores the highest and is the best among the 4 designs. So, **Design 1** is selected.
## Design Idea 1:

![concept1final](https://user-images.githubusercontent.com/46927252/52918944-0444cb00-3323-11e9-9c38-f9da23e3be2f.jpg)


## Clustering Of the function and sub-functions to create the sub-system list:

![whatsapp image 2019-02-18 at 1 23 21 am](https://user-images.githubusercontent.com/46927252/52918884-68b35a80-3322-11e9-9030-28af79ec46e4.jpeg)

## Components hierarchy:

![whatsapp image 2019-02-18 at 1 23 21 am 1](https://user-images.githubusercontent.com/46927252/52918924-c9db2e00-3322-11e9-8d5d-654a38eb762a.jpeg)


## Identified Sub-System list:

|SI.no|Sub-System name|
|-----|---------------|
|1|Initial Storing unit|
|2|Input/loading unit|
|3|Sorting unit|
|4|Transfer unit|
|5|indication unit|

## Interactions between the subsystems:

### Sub System 1:
| |Sub System 2| Sub System 3|Sub System 4|Sub System 5|
|-|------------|-------------|------------|------------|
| Energy Interaction|1 |0 |0 | 0|
|Data Interaction|0 |0 |0 |0 |
|Material Interaction| 1| 0|0 | 0|
|Spatial Interaction|1 |0 | 0|0 | 

### Explanation:
To start the machine initially a input energy must be given from the storing unit to the input unit,and the skillets must be transferred from the the initial storage to the loading unit to continue the further process to sort,the storing unit gives some constraints like limited colors and sizes in the storage to the input unit in which users can access as a code.

### Sub System 2:
| |Sub System 1| Sub System 3|Sub System 4|Sub System 5|
|-|------------|-------------|------------|------------|
| Energy Interaction|0 |0 |0 |0|
|Data Interaction|1 |1 |0 |0 |
|Material Interaction|0 | 1| 0|0 |
|Spatial Interaction|0 | 0|0 | 0| 

### Explanation:
The input unit sends or gives the data to the storing unit to take the skillets from there to sort into given user color and size,and sends the data to sorting unit that to start sorting based on the users input, and transfers the skillets from the load taken by the robotic arm to the sorting unit to sort the skillet. 

### Sub System 3:
| |Sub System 1| Sub System 2|Sub System 4|Sub System 5|
|-|------------|-------------|------------|------------|
| Energy Interaction|0 |0 |0 |0 |
|Data Interaction|0 |0 |1 |1 |
|Material Interaction|0 |0 |1 |0 |
|Spatial Interaction| 0|1 | 0|0 | 

### Explanation:
The sorting unit gives the data to the transfer unit to start the conveyor belt since the sorting is done and also gives the data to the indication unit to display this color has been sorted,and skillet is moved from sorting sector to the transfer sector to move them into their respective containers,and gives some constraints to the input unit like sorting this many number can be sorted in a given time , more than that cannot be accepted.

### Sub System 4:
| |Sub System 1| Sub System 2|Sub System 3|Sub System 5|
|-|------------|-------------|------------|------------|
| Energy Interaction|0 | 0|0 |0 |
|Data Interaction|0 |0 | 0|1 |
|Material Interaction|0 |0 |0 |1 |
|Spatial Interaction|0 |0 |0 |0 | 

### Explanation:
The transfer unit sends the data that sorted skillet is transferred to the container and it can display the indication and moves the skillets to the indicating unit to store the sorted skillet in their respective containers.

### Sub System 5:
| |Sub System 1| Sub System 2|Sub System 3|Sub System 4|
|-|------------|-------------|------------|------------|
| Energy Interaction|0 |0 |0 |0 |
|Data Interaction|1 |0 |1 |1 |
|Material Interaction|0 |0 | 0| 0|
|Spatial Interaction|0 |0 |0 |0 | 

### Explanation:
The indication unit sends the data to the storing unit that new process can be started ,after completion of one process, also sends the data to the sorting and transfer unit to stop the process when the final storage unit it full.        
