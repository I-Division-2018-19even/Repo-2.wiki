# CLUSTERING OF SUB-FUNCTIONS AND FUNCTIONS INTO SUBSYSTEMS IN GLASS BOX/FUNCTION TREE

![screenshot 191](https://user-images.githubusercontent.com/46927906/52916174-40b3ff00-3302-11e9-84d7-35c724f0505a.png)

***
***
# IDENTIFIED LIST OF SUBSYSTEMS
SL.NO|SUBSYSTEMS
-|-
1|Sensing subsystem
2|Reversing the input subsystem
3|Entertainment subsystem
***
***
# FUNCTIONAL TREE VS COMPONENT HIERARCHY


![screenshot 194](https://user-images.githubusercontent.com/46927906/52942697-75bb6280-3391-11e9-8624-546509f27e4f.png)

SL.NO|SUBSYSTEMS|COMPONENT
-|-|-
1|Sensing subsystem|SENSOR
2|Reversing the input subsystem|ROBOTIC ARM/HAND
3|Entertainment subsystem|SENSOR,LEDS AND SPEAKER

***

***

# SYSTEM INTERACTION DETAILS TABLE(FOR ALL THE SUBSYSTEMS)
## SUB SYSTEM 1
TYPE OF INTERACTION |SUB SYSTEM 2|SUB SYSTEM 3
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|1
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|1|0

**EXPLANATION**: As there is no transmission of energy from sensing unit to the reversing input unit ,but there are signals to be transmitted from sub system 1 to sub system 2 i.e the lateral movement starts after sensing the input and its position and hence it stops at the required position. There is no material transfer between any subsystems. 

***
## SUB SYSTEM 2
TYPE OF INTERACTION |SUB SYSTEM 1|SUB SYSTEM 3
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|0
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|1|0

**EXPLANATION**:As there is no transmission of energy from the reversing input unit to any subsystems ,but there are signals to be transmitted from sub system 1 to sub system 2 i.e the lateral movement starts after sensing the input and its position and hence it stops at the required position but no data interaction with system 3. There is no material transfer between any subsystems. 

***
## SUB SYSTEM 3
TYPE OF INTERACTION |SUB SYSTEM 1|SUB SYSTEM 2
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|0
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|1|0

**EXPLANATION**:As there is no transmission of energy from entertainment unit sensing unit and to the reversing input unit ,but there are signals to be transmitted from sub system 1 to sub system 3, i.e when the machine senses the user input it has to start led display and sound.There is no material transfer between any subsystems. 

***
