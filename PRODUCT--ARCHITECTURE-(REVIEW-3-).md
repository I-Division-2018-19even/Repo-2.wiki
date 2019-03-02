# CLUSTERING OF SUB-FUNCTIONS AND FUNCTIONS INTO SUBSYSTEMS IN GLASS BOX/FUNCTION TREE
![screenshot 196](https://user-images.githubusercontent.com/46927906/53042254-e2c31b00-34ab-11e9-8f1c-c2014b162870.png)

***
***
# IDENTIFIED LIST OF SUBSYSTEMS

SL.NO|SUBSYSTEMS
-|-
1|Switching subsystem
2|Reversing the input subsystem
3|Entertainment subsystem
***
***
# FUNCTIONAL TREE VS COMPONENT HIERARCHY
![screenshot 197](https://user-images.githubusercontent.com/46927906/53042265-e6ef3880-34ab-11e9-99da-7f72add0ac4f.png)

SL.NO|SUBSYSTEMS|COMPONENT
-|-|-
1|Switching subsystem|IR SENSOR, SWITCH STRIP WITH SLIDER
2|Reversing the input subsystem|JOINTED ROBOTIC ARM/HAND
3|Entertainment subsystem|IR SENSOR, LEDS, SD CARD AND MINISPEAKER

***

***

# SYSTEM INTERACTION DETAILS TABLE(FOR ALL THE SUBSYSTEMS)
## SUB SYSTEM 1
TYPE OF INTERACTION |SUB SYSTEM 2|SUB SYSTEM 3
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|1
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|0|0


**EXPLANATION**:A) As there is no transmission of energy from switching unit to the reversing input unit .

B) But there are signals to be transmitted from sub system 1 to sub system 2 i.e the lateral movement of switch strip starts after sensing the input and the switch to be reversed reaches the position where the arm is located and then the arm projects out and reverses the switch. 
Between sub system 1 and sub system 3 there is interaction of data because as the user inputs the switch the corresponding LED glows.

C) There is no material transfer between any subsystems. 

D)No spatial interactions between the sub systems 1 and 2 because the movement of the switch strip and arm is mechanically independent and also between 1 and 3 there is no spatial interaction.

***
## SUB SYSTEM 2
TYPE OF INTERACTION |SUB SYSTEM 1|SUB SYSTEM 3
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|1
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|0|0

**EXPLANATION**:A)As there is no transmission of energy from the reversing input unit to any subsystems 

B)But there are signals to be transmitted from sub system 1 to sub system 2 i.e the lateral movement of switch strip starts after sensing the input and the switch to be reversed reaches the position where the arm is located and then the arm projects out and reverses the switch.
Between sub system 2 and sub system 3 there is interaction of data because as the arm reverses the input switch the corresponding LED light turns off.

C)  There is no material transfer between any subsystems. 

D) The movement of arm is independent from the components of other subsystems.

***
## SUB SYSTEM 3
TYPE OF INTERACTION |SUB SYSTEM 1|SUB SYSTEM 2
-|-|-
ENERGY INTERACTION|0|0
DATA INTERACTION|1|1
MATERIAL INTERACTION|0|0
SPATIAL INTERACTION|0|0

**EXPLANATION**:A) As there is no transmission of energy from entertainment unit to switching unit  and to the reversing input unit 

B)But there are signals to be transmitted Between sub system 1 and sub system 3 there is interaction of data because as the user inputs the switch the corresponding LED glows.
Between sub system 2 and sub system 3 there is interaction of data because as the arm reverses the input switch then the corresponding LED light turns off.

C)There is no interaction of material between any sub system

D)There is no spatial interaction between the subsystems because all the movements are independent of each other.