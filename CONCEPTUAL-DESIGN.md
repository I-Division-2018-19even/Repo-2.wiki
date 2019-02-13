# PROBLEM DEFINITION

"Design an innovative useless machine as an entertainment source in a company workplace which should be aesthetic, user friendly,affordable and portable as an office desk toy.It's weight should not exceed 3kg. It's cost should not exceed RS.4000.It should be able to function with one user at a time.The size of the machine should be around 210 X 297 mm(A4 SIZE). Its functioning time should be minimum 3 hours.It will reduce the stress as there will be more interaction i.e by taking the input(rotating wheel,button press,toggle switch in)from the user and reversing it.The machine will search for the input toggle and by lateral movement it reverses it, rotates the wheel in anticlockwise,for the button it presses in, for the toggle it retraces.This loop shall continue until the user gives the input.The machine continues reversing until all the given toggle inputs are brought in equilibrium."

# LIST OF FUNCTIONS
1.For one input(WHEEL,BUTTON,TOGGLE) it reverses the given input.

2.The machine senses and searches for the input position and by lateral movement it rotates the wheel in anticlockwise,for the button it presses in, for the toggle it retraces.

3.This loop continues until the user gives the input.

4.The machine continues reversing until all the given inputs are brought in equilibrium.


# BLACK BOX REPRESENTATION
![screenshot 181](https://user-images.githubusercontent.com/46927906/52681255-35a74a80-2f61-11e9-8219-035ac31c4cf9.png)

***
# GLASS BOX REPRESENTATION
![screenshot 179](https://user-images.githubusercontent.com/46927906/52681095-b87bd580-2f60-11e9-9654-788a8606176a.png)

***
# USER SYSTEM INTERACTION

USER |SYSTEM INTERACTION
-|-
1.USER TURNS THE BATTERY ON|MACHINE ACTIVATION
  **|LEDS ACTIVATION
  **|SPEAKERS ACTIVATION
2.USER ROTATES THE WHEEL |SENSING 
**|READS THE POSITION
**|MOVEMENT OF THE ARM
**|ARM IS RAISED 
**|HOLD THE WHEEL BY THE ARM GRIPPER
**|ROTATE THE WHEEL IN THE OPPOSITE DIRECTION
3.USER PUSHES THE TOGGLE IN|SENSING
**|READS THE POSITION
**|MOVEMENT OF THE ARM
**|ARM IS RAISED
**|PUSH THE TOGGLE OUT
4.USER RAISES THE BUTTON UP|SENSING
**|READS THE POSITION
**|MOVEMENT OF THE ARM
**|ARM IS RAISED
**|THE BUTTON IS PUSHED INSIDE 
5.USER TURNS OFF|ALL THE SYSTEMS GET DEACTIVATED

***
# FUNCTIONAL TREE
![screenshot 182](https://user-images.githubusercontent.com/46927906/52681294-5bccea80-2f61-11e9-8901-2231122f0345.png)

***
# MORPHOLOGICAL CHART
![screenshot 180](https://user-images.githubusercontent.com/46927906/52681097-ba459900-2f60-11e9-88a4-78302959b6a9.png)
