WEIGHTS ASSIGNED TO PRIORITY OBJECTIVES

|Objectives|Weightage|
|-|-|
|User friendly|9|
|digging|7|
|terrain|6|
|storage|5|
|portability|4|

PUGH chart

|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|-|-|-|-|-|-|
|User friendly|9|++|+|Reference|+|
|digging|7|++|--|Reference|+|
|terrain|6|-|--|Reference|-|
|storage|5|++|+|Reference|+|
|portability|4|+|-|Reference|++|
|+ score|=|46|14|Reference|20|
|- score|=|6|30|Reference|6|
|Total|=|40|-26|Reference|14|

JUSTIFICATION OF PUGH CHART

|Design|Objective|score given|justification|
|-|-|-|-|
||user friendly|++|this is because it has a very simple mechanism|
||digging|++|as it has a big bucket it can dig deep|
|1|terrain|-|the wheels are not the best for rough/harsh terrain|
||storage|++|as it has a big compartment it can store more samples|
||portability|+|as it does not include a lot of complicated mechanisms it is portable|
|||||
||user friendly|+|as it does not include complicated mechanism|
||digging|--|as it cannot collect much because of its mechanism|
|2|terrain|-|wheels are not that good for harsh terrain|
||storage|+|it includes a large storage to compensate the digging ability|
||portability|+|it includes a simpler mechanism then design 3 and is smaller|
|||||
||user friendly|+|It is simpler and easier to use|
||digging|+|contains a pan that can collect more amount of samples|
|4|terrain|-|track wheels perform better in rough terrain|
||storage|+|even though it does not include a storage compartment it can store enough samples|
||portability|++|smallest among all|

SELECTED DESIGN

Keeping in mind the scores given the selected design is **design 1**

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/IMG_20190221_161627__01.jpg)



CLUSTERING OF FUNCTIONS AND SUB-FUNCTIONS 

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/Screenshot%20(36).png)

FUNCTIONAL TREE VS COMPONENT HIERARCHY

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/Screenshot%20(35).png)

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/Screenshot%20(32).png)

SUB-SYSTEM'S

1. Digging
2. storing


SYSTEM INTERACTION DETAILS TABLE

1. INITIALIZING MOTION
 
|SNO|INTERACTIONS|DIGGING|STORING|
|-|-|-|-|
|1|Material|*|*||
|2|Data|*|||
|3|Energy|*|||
|4|Spatial|*|||

Motion subsystem interacts the digging subsystem by material,data,energy and spatial but the storage subsystem only interacts materially.

2. DIGGING

|SNO|INTERACTIONS|STORING|INITIALIZING MOTION|
|-|-|-|-|
|1|Material|*||
|2|Data|*|*|
|3|Energy|*|*|
|4|Spatial|*||

digging subsystem interacts the storage subsystem by material,data,energy and spatial but the storage subsystem interacts by data and energy.

3. STORING

|SNO|INTERACTIONS|DIGGING|INITIALIZING MOTION|
|-|-|-|-|
|1|Material|*||
|2|Data|*|*|
|3|Energy|*||
|4|Spatial|*|*|

storage subsystem interacts the digging subsystem by material,data,energy and spatial but the motion subsystem interacts by data and spatial.