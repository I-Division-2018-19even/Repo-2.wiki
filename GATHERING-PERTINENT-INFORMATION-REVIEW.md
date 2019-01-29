# Gathering Pertinent Information
## USELESS MACHINE 
### Let us find out what is useless machine? And where it was first started
This device — which is known as the Useless Machine, and more rarely as the Leave Me Alone Box — was conceived at Bell Laboratories in the early 1950s by the computer scientist Marvin Minsky, a pioneer in the field of artificial intelligence, who was at that point a grad student working a summer job. The first working model was constructed by his mentor, Claude Shannon, who later became known as the father of information theory. This context, the fact that the creators of this aggressively pointless gadget are emblematic figures in the ascendancy of machines over our contemporary world, lends a frisson of historical oddity to what is essentially an executive toy.

![Earlier useless machine](https://static01.nyt.com/images/2016/09/04/magazine/04lor/04mag-04lor-t_CA0-jumbo.jpg?quality=90&auto=webp)



##Arduino Controlled Pinball Machine

A standard sized pinball machine made using parts from the home store and pinball supply houses. The game play is controlled by an Arduino.

![](https://hackster.imgix.net/uploads/cover_image/file/111515/DSCN0391.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)


https://youtu.be/EELLFGi0vMk

1.Bob Blomquist

Arduino Controlled Pinball Machine

A standard sized pinball machine made using parts from the home store and pinball supply houses. The game play is controlled by an Arduino.
Things used in this project 
Hardware components

2.Arduino Mega 2560 & Genuino Mega 2560


  1)Adafruit 2-pin LCD Display

  2)24V Power Supply

  3)Adafruit Force Sensor

  4)Pop Bumper Assembly

  5)Pop Bumper Switch

  6)Target Switch

  7)Rollover Switch

  8)Flipper Assembly

  9)LED Lamps


Arduino Controlled Pinball Machine

Building an Arduino controlled pinball machine requires a combination of woodworking, mechanical, electronic and programming skills. This document will provide a description of how this machine was built.We used a spare piece plywood to prototype every component before installing in the actual machine. This will save you a lot of grief in the long run.

The Case

The case is made from oak faced plywood bought at the home store. All the dimensions in this document are in inches. The front and back panels are 20H x 23W. The side panels are 20H x 47L. The pieces were cut with mitered edges and connected using a biscuit joiner and wood glue. Pocket screws and glue would have also worked. The machine is going to take a lot of abuse so it needs to be strong. Before joining it together, I also cut a ¾” dado 1 inch up from the bottom. Do not glue the shelf. It needs to float to allow for expansion and contraction. The shelf was used to hold the main power supply and the power supply for the decorative LED light mounted under the lid. The playing surface is 22w x 42L. Note that it is significantly shorter than the cabinet. This gives us about 3 inches in front to pass wires up to the flipper buttons and to the LED lights. It also gives room for the ball plunger mechanism. The playing surface simply rests on some small wooden blocks screwed to the sides about 4 inches below the top of the case. To get at the guts of the machine, I simply open the lid, remove the playing field and flip it over.


![](https://hackster.imgix.net/uploads/image/file/112729/DSCN0390.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)




The case and the playing surface are all built at right angles. The pitch of the game is provided by the legs as shown by this side view. Pinball machines can have angles from as little as 1 to up to 7 degrees. The higher the angle the faster the game. Since I wasn’t sure what angle I was going to need, I designed the legs to be adjustable. The legs themselves are wooden and available at most home stores. I then drilled a hole 12 inches deep in the end of each leg using an auger bit. At the bottom end I used to a two component epoxy to insert a 3/8 inch tee nut. Be careful not to get any glue on the threads or where it will block the hole you drilled. I then inserted a 12 inch 3/8 inch thread rod into the leg and I threaded a nut onto the rod. I then attached a leveling foot to the end. The leveling foot and tee nuts we got at the links below. 
http://www.mscdirect.com/product/details/40610032
http://www.mscdirect.com/product/details/67300962
Table leg mounting plates were simply screwed to the bottom shelf and the legs screwed in. To adjust the height of the machine, simply loosen the nut and then screw the threaded rod in or out. Then retighten the nut to make sure that the table stays secure.
The electric cord comes from a power strip that I attached to the back of the machine. Everything gets plugged in there, so that one switch turns everything on or off. The USB cable is there, so that I can reprogram the Arduino board without having to remove the playing field. 


The Lid


The lid frame is made out of oak and is the same out dimension as the cabinet. The top and sides are 1.5 inches wide, while the bottom is 5 inches wide. The extra width on the bottom is used to hide the gap between the playing field and the cabinet. A dado was run down the inner edge of the frame pieces to hold the Plexiglas cover. I used Plexiglas instead of glass because it is lighter, safer and easier to cut. The lid was put together using pocket screws. I did this so that I could take it apart in case the Plexiglas ever needed replacing. I also mounted a strip of colorful LED lights under the lid for decorative purposes. Finally, I mounted the lid to the case using a piano hinge that I recessed into both the lid and the case.


![](https://hackster.imgix.net/uploads/image/file/112730/DSCN0378.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)


Arduino


The Arduino Mega 2560 basically does four things. It determines when switches are activated, it turns lights on or off accordingly, it keeps track of the scoring, and it displays the score and ball number on a small LCD. Most of the wiring is pretty simple. For example, the targets are connected to one of the Arduino’s digital inputs and to the ground. The input is configured using a statement as shown below.
pinMode(Pin_Number,INPUT_PULLUP)
When the code detects that the input has changed from high to low, it knows that the target has been struck and then turns on the appropriate LED pinball light. 
The only complication in this is from the Pop Bumpers. The rollover switches and targets used in this game all get their power from the Arduino. The Pop Bumpers get theirs from a separate 25 volt power supply as they need more juice than the Arduino can supply. The Pop Bumpers do have a switch activates them, but I can’t read it directly because of the high voltage. Consequently, I first send the output from the Pop Bumper switch to a voltage divider. An example of a voltage divider can be found in the link below.


Voltage Divider


Once through the voltage divider, the voltage is reduced to 5 volts and the Arduino can handle it. I found out that I got less false readings with these if I used the Analog inputs, since the voltage dividers seem to always leak some current. With the Analog inputs, I could check that a threshold was exceeded so that I could easily separate a signal from noise. 
During play, if all of a certain type of device (target, pop bumpers, or rollovers) had been activated, I programed the Arduino to flash all the lights for those devices and then increased the scoring for them. 
I also used a small force sensor to tell when a ball had been lost. This allows me to keep track of the number of balls played and determine when the game is over. When the game is over, all of the lights flash in sequence.
Finally, I used the Arduino to display the score and ball number.
The attached wiring diagram shows how one of each of the major components was wired. The diagram would be too confusing if they were all displayed.


Power Supply


To power the pinball components, I went with a 24 volt power supply. This unit had plenty of power for the flippers and the sidekicks. It is a little weak for the pop bumpers. You may wish to use a stronger power supply for these. If you do, you will have to make your own voltage dividers, since I could only find ones that had a maximum of 25 volts. Information about how to make a voltage divider can be found here.
Rather than connect everything directly to the power supply, I ran wires from it to a pair of bus bars than I mounted onto the underside of the playing field. This made it a lot easier to connect the different components. You can see one of the bus bars in the second picture in the Slingshot section. They are available at the home store in the electrical department.


Ball Shooter or Plunger


The ball shooter or plunger was purchased at the following link
http://www.marcospecialties.com/pinball-parts/B-12445
A hole needs to be drilled through the front of the case for the plunger to pass through. It is then screwed into the inside of the case. Great care has to be done to make sure that the plunger is properly aligned with the playing field. Place a straight edge on the playing field and mark the point where it hits the inside of the case. Then go up enough so that the middle of the plunger is equal in height to half the height of the pinball. (Pinballs are 1 and 1/16 inches in size and are available at Pinball.)


Playing Field


The playing field is made out of ¼ inch birch faced plywood. To make the game more decorative, I bought a picture from the Nasa link below.
http://hubblesite.org/gallery/printshop/ps35/
I first sprayed the plywood with contact adhesive and then laminated the poster onto it. I then turned it over and trimmed it to size.


Flippers


The flippers were purchased at the link below.

http://www.pinballlife.com/index.php?p=product&id=172

![](https://hackster.imgix.net/uploads/image/file/112731/temp.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

When we buy most pinball components, they tend to come with no useful instructions. The way to wire the flippers in shown in the picture below. It came from this link.
n addition to the flipper mechanism, you will need a flipper bat, flipper switch and a button.




Slingshots

![](https://hackster.imgix.net/uploads/image/file/112732/DSCN0374.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)


![](https://hackster.imgix.net/uploads/image/file/112733/DSCN0382.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)


A full slingshot assembly can be found here. You will also need pins and the rubber bands. You can find them at the same location. Also shown is a picture of the slingshot when mounted underneath. I should point out that 16 gauge wire was used for all of the components hooked up to the 24 volt power supply and 22 gauge wire was used for the connections to the Arduino board. 
The first picture also shows some metal rails next to the flipper bats. I could not find a place to buy the rails, so I made them. I used some chrome steel wire that I found in the home store. It was used to mark lawns when they’ve been sprayed with insecticide. I cut and bent the wire. I then drilled holes in the playing field and epoxied the rails in place.


Pop Bumpers

![](https://hackster.imgix.net/uploads/image/file/112734/DSCN0376.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)

![](https://hackster.imgix.net/uploads/image/file/112735/DSCN0380.JPG?auto=compress%2Cformat&w=740&h=555&fit=max)


Pop bumpers assemblies can be purchased here. You will also need switches and caps. Pop bumpers are installed by drilling three holes, two for the metal support rods and one for the shaft that triggers the switch. When a ball rolls into the white disk seen on the top view, it pushes the shaft down. This triggers the leaf switch, which then activates the solenoid. The solenoid then pulls a metal ring down that sends the ball in the opposite direction. 
Targets, rollover switches and lights


The targets are available at the link below. 


http://www.marcospecialties.com/pinball-parts/A-14691-5


Rollover switches and mounts can be found below.


http://www.actionpinball.com/parts.php?item=A-12687


The lamps that I used are no longer made, but equivalents are shown below.


http://www.actionpinball.com/parts.php?item=LED4555


You will also need the lamp mounts shown below.


http://www.actionpinball.com/parts.php?item=077-5030-00


Wiring of all of these is basically the same and was mentioned in the Arduino section. 


# # # # TIC TAC TOE

As you can see, we are using a touch screen and we are playing against the computer. A simple game like Tic Tac Toe is is a great introduction to game programming and Artificial Intelligence. Even though we won’t be using any Artificial Intelligence Algorithms in this game, we will understand why Artificial Intelligence Algorithms are required in more complex games.

https://youtu.be/vXuttFxP_to


Developing games for Arduino is not easy and requires a lot of time. But we can build some simple games for Arduino because it is fun and it will allow us to explore some more advanced programming topics, like Artificial intelligence. It is a great learning experience and at the end you will have a nice game for the kids!

the parts needed in order to build this project are the following:
An Arduino Uno 
A 2.8” Touch Screen 

![](https://cdn.instructables.com/F8X/LSG1/J20P6HB0/F8XLSG1J20P6HB0.LARGE.jpg?auto=webp&crop=3:2)

The cost of the project is very low. It is only 15$.

The display offers a resolution of 320x240 pixels and it comes as a shield which makes the connection with Arduino extremely easy. As you can see, the display uses almost all of the digital and analog pins of the Arduino Uno. When using this shield we are left with only 2 digital pins and 1 analog pin for our projects. Fortunately, the display works fine with the Arduino Mega as well, so we when we need more pins we can use the Arduino Mega instead of the Arduino Uno. Unfortunately this display does not work with the Arduino Due or the Wemos D1 ESP8266 board. Another advantage of the shield is that it offers a micro SD slot which is very easy to use.

![](https://cdn.instructables.com/FVJ/K9J5/J20P6H9O/FVJK9J5J20P6H9O.LARGE.jpg?auto=webp&width=415&crop=3:2)

After connecting the screen to the Arduino Uno, we can load the code and we are ready to play. 
At first, we press the “Start Game” button and the game starts. The Arduino plays first. We can then play our move simply by touching the screen. The Arduino then plays its move and so on. The player who succeeds in placing three of their marks in a horizontal, vertical, or diagonal row wins the game. When the game is over, the Game Over screen appears. We can then press the play again button to start the game again. 
The Arduino is very good at this game. It will win most of the games, or if you are a very good player the game will end in a draw. I intentionally designed this algorithm to make some mistakes in order to give the human player a chance to win. By adding two more lines to the code of the game, we can make the Arduino impossible to lose the game. But how can a 2$ chip, the Arduino CPU, beat the human brain? Is the program we developed smarter than the human brain?


![](https://cdn.instructables.com/FWY/BU05/J20PCE1R/FWYBU05J20PCE1R.LARGE.jpg?auto=webp&width=600&crop=3:2)

![](https://cdn.instructables.com/FI6/1GEG/J20PCE34/FI61GEGJ20PCE34.LARGE.jpg?auto=webp&width=600&crop=3:2)

The computer always plays first. This decision alone, makes the game much easier for the Arduino to win. The first move is always a corner. The, second move for the Arduino is also a random corner from the remaining without caring about the player move at all. From this point on, the Arduino first checks if the player can win in the next move and blocks that move. If the player can’t win in a single move, it plays a corner move if it is available or a random one from the remaining. That’s it, this simple algorithm can beat the human player every time or at the worst case scenario the game will result in a draw. This is not the best tic tac toe game algorithm, but one of the simplest.


This algorithm can be implemented in Arduino easily, because the Tic Tac Toe game is very simple, and we can easily analyze it and solve it. If we design the game tree we can discover some winning strategies and easily implement them in code or we can let the CPU compute the game tree in real time and chose the best move by itself. Of course, the algorithm we use in this game is very simple, because the game is very simple. If we try to design a winning algorithm for chess, even if we use the fastest computer we can’t compute the game tree in a thousand years! For games like this, we need another approach, we need some Artificial Intelligence algorithms and of course huge processing power. More on this in a future video.

Let’s take a quick look at the code of the project. We need three libraries in order the code to compile. 

Modified Adafruit TFTLCD: http://educ8s.tv/arduino-touch-screen-tutorial
Adafruit GFX: https://github.com/adafruit/Adafruit-GFX-Library
Touchscreen: https://github.com/adafruit/Touch-Screen-Library
As you can see, even a simple game like this, require more than 600 lines of code. The code is complex, so I won’t try to explain it in short tutorial. I will show you the implementation of the algorithm for the Arduino moves though.


If yes we block that move, most of the times. We don’t block all the moves in order to give the human player a chance to win. Can you find which moves are not blocked? After blocking the move, we play a remaining corner, or a random move. You can study the code, and implement your own unbeatable algorithm easily. As always you can find the code of the project attached on this instructable.


![](https://cdn.instructables.com/FE4/RXF4/J20P6H9A/FE4RXF4J20P6H9A.LARGE.jpg?auto=webp&width=415&crop=3:2)


As you can see, even with an Arduino Uno, we can build an unbeatable algorithm for simple games. This project is great, because it is easy to build, and at the same time a great introduction to Artificial intelligence and game programming. I will try to build some more advanced projects with Artificial Intelligence in the future using the more powerful Raspberry Pi so stay tuned! I would love to hear your opinion about this project.



                                              SIMON SAYS MEMORY GAME

First we will cover how to set up the components on a breadboard. Then we will cover the Code used and how it all works. Then we can modify the code to customize the game to our liking.

https://www.instructables.com/id/Arduino-Simon-Says/

Materials Needed:
Arduino (I used a Nove) 
Bread Board 
Jumper Wires 
4 different colored LEDs 
4 100 Ohm Resistors 
4 Push Buttons 
Small Speaker 
This is a very simple project that any first time Arduino developer can do. Teaching you how to implement multiple buttons and LEDs as well as adding sound to a project. 

![](https://cdn.instructables.com/FA5/NY84/GYR36LIB/FA5NY84GYR36LIB.LARGE.jpg?auto=webp&width=400)


![](https://cdn.instructables.com/FVU/OG3K/GYUY0O2C/FVUOG3KGYUY0O2C.LARGE.jpg?auto=webp&width=400)


![](https://cdn.instructables.com/FQA/D63B/GYQFN0LN/FQAD63BGYQFN0LN.LARGE.jpg?auto=webp&width=400)




For this setup we will be taking advantage of the internal pull up resistors that the Adruino Nove and newer have built in.

First you'll want to lay out your buttons on the bottom section of your Breadboard. We'll tie one lead of the buttons directly to ground. The other lead will be wired to the Arduino's Digital pins 2, 3, 4, and 5. I ran a wire to the top half of the board to keep the wires running from the board to the Arduino out of the way. 

Now we want to lay out the LEDs above the buttons. We'll plug the LEDs in with the switches so the Cathode is on the same strip as the side of the button that is tied to ground. Well arrange it so the Anode plugs in off to the side of the button. Now we'll take out 100 Ohm resistor and put it inline with the Anodeto the top section of the breadboard. Now we can connect a wire from the resistor to the Arduino.  The LEDs will be using Digital pins 8, 9, 10, and 11. So make sure the buttons and LED are lined up as follows: 
Button on pin 2 with LED on pin 8 
Button on pin 3 with LED on pin 9 
Button on pin 4 with LED on pin 10 
Button on pin 5 with LED on pin 11 
Finally we connect the Speaker so that the black wire is to ground and the red wire is on pin 12 through. You can add a 10K potentiometer in line with the 1K resistor to give yourself a volume control. But i found the speaker is just load enough as is. Lets not forget to supply a ground wire between the Arduino and the breadboard. 


The sketch was originally made by Robert Spann back in 2009. I used an earlier version of his sketch since i didn't like the way he integrated sound in later versions of the sketch. To give the game sound i decided to use the Tone.h Library. The Library hasn't been updated since the release of Arduino 1.0, so i went ahead and updated it to be compatible with Arduino 1.0. In doing so i cut out any backwards compatibility with older IDEs. So if your running an older version of the IDE then used the link in the next step to download the original library. I've attached a copy of the updated library on this page. So be sure to download it and place it in your Arduino/Libraries folder or the sketch will not compile under Arduino 1.0


![](https://cdn.instructables.com/F9V/2B0B/GYQESKOP/F9V2B0BGYQESKOP.LARGE.jpg?auto=webp)



For information about the tone library you can check out the creators wiki page about the library.
http://code.google.com/p/rogue-code/wiki/ToneLibraryDocumentation

Basically how the sounds work is the Library creates a square wave of the specified frequency. You define what notes you want played in the start of the sketch. You also need to define how long each note will be played. The picture shows what notes the library is able to generate. 

You can change any of the Notes and duration times to create whatever bit of music you want to have played. The duration times i played around with till they sounded right to me. But the duration of 100 amounts to an 1/8 note, 200 is a quarter note, 300 is basically a dotted quarter note, 400 a half note and 500 a dotted half note. The unit plays through the tune pretty fast but you can control the speed by placing a delay in the loop that plays the tune. If you change the number of notes used in any of the tunes you'll need to update the section where the tune is played.


![](https://cdn.instructables.com/FEZ/MFOS/GYQESKT4/FEZMFOSGYQESKT4.LARGE.jpg?auto=webp&width=933)

We use a For() statement to run a loop through the tune we want to play. In the "for (int thisNote = 0; thisNote < 13; thisNote ++) {" line the number 13 referes to the number of notes in the tune. The code starts at the first note and generates the tone for the specified duration. While its doing that the code is lighting a corresponding LED depending on what note it is at in the sequence. So you can go in and change which LED is lighted under what note to make the lights dance as you see fit. The delay placed after turning off the LEDs controls the tempo of the music. In this case when the 13th note has been played the program moves on.

The main body of the sketch (void loop()) is where the program reads the randomly generated array and starts blinking the LEDS and playing a note. Any notes you redefine there need to be duplicated in the void input() so the same note is played back when you hit the buttons.

The tone played when you miss the sequence i kept as a simple 2 note tone that looped a couple of times. You will find that in the void fail() section of the sketch.


https://youtu.be/YSUjbtdV54g
 

So there you have it. An easy to build and easy to customize Simon Says game for your Arduino. I hope you learned something new here. Feel free to expand on it and make it your own. I look forward to seeing any variations you may have on the game. I'd especially like to see any finished products you might produce.


# # # # TRUTH OR DARE

https://www.youtube.com/watch?v=5Wkp-4IVOkU

https://www.youtube.com/watch?v=sQBhkfdfMsA

https://www.youtube.com/watch?v=gJ1dVj1G8UE

