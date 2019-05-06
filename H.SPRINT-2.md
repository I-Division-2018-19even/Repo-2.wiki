# Building Phase
## Sub system: Arm movement
# BOM
![Screenshot (7)](https://user-images.githubusercontent.com/46933302/57211385-b07e7f80-6ffd-11e9-8f66-08000ff83d79.png)


# Fabrication Plan
Parts of the sprints|Fabrication|
-|-
1.Guide track|Aluminium 8cm
2.Rack|Plastic rack of 12 cm
3.Gear 1|diameter 4 cm
4.Gear 2|diameter 2.5 cm

## INTERACTION ASPECTS
EXPLANATION:A)As there is no transmission of energy from the reversing input unit to any subsystem

B)But there are signals to be transmitted from sub system 1 to sub system 2 i.e the lateral movement of switch strip starts after sensing the input and the switch to be reversed reaches the position where the arm is located and then the arm projects out and reverses the switch.

C) There is no material transfer between other subsystem.

D) The movement of arm is independent from the components of other subsystem.

# PROGRAM

int flag=0;

int c=0;

char f="";

#define ENA 10

#define ENB 11

#define ENC 34

#define END 22

int A = 170;
 
int B = 1023;

int C = 1023;

int D= 800;

void setup() 
{
  // put your setup code here, to run once:
pinMode(2,INPUT);

pinMode(3,INPUT);

pinMode(4,INPUT);

pinMode(5,INPUT);

pinMode(6,OUTPUT);

pinMode(7,OUTPUT);


pinMode(8,OUTPUT);

pinMode(9,OUTPUT); 

pinMode(28,OUTPUT); 

pinMode(29,OUTPUT); 

pinMode(ENA,OUTPUT);

pinMode(ENB,OUTPUT); 

pinMode(36,OUTPUT);

pinMode(38,OUTPUT); 

pinMode(ENC,OUTPUT);

pinMode(END,OUTPUT);

pinMode(26,OUTPUT);

pinMode(24,OUTPUT);

Serial.begin(9600);

}

void loop() {
  digitalWrite(28, HIGH); 

  digitalWrite(29, LOW); // turn the LED on (HIGH is the voltage level

  digitalWrite(26,LOW);

  digitalWrite(24,HIGH);

  analogWrite(END, D);
                     
  // put your main code here, to run repeatedly:
f="";

if (digitalRead(2) == 0)

{  
digitalWrite(28, LOW); 

  digitalWrite(29, HIGH);

  Serial.println("1ST");

  f='3';
  
}

  if (digitalRead(3) == 0)
{ 
digitalWrite(28, LOW); 

  digitalWrite(29, HIGH);

  Serial.println("2ND");

  f='1';
 
}

  if (digitalRead(4) == 0)
{
  digitalWrite(28, LOW); 

  digitalWrite(29, HIGH);

  Serial.println("3RD");

  f='2';
  
}

  if (digitalRead(5) == 0)
{
  digitalWrite(28, LOW); 

  digitalWrite(29, HIGH);

  Serial.println("4TH");

  f='4';
  
}

Serial.println("Enter a number: ");

switch(f)
{

  case '0':

  break;

  case '1':

  c=0;

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

   analogWrite(ENA, A);

  delay(1100);//TUNE FOR FORWARD RACK


  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  delay(500);

  digitalWrite(36,HIGH);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

   analogWrite(ENB, B);

  delay(300);//TUNE FOR FORWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

  delay(700);

  digitalWrite(8,LOW);

  digitalWrite(9,HIGH);

  analogWrite(ENB, B);

  delay(300);//TUNE FOR BACKWARD AR MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);
 
   digitalWrite(36,LOW);//arm wheeloff

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH);

  analogWrite(ENA, A);

  delay(1000);//TUNE FOR BACKWARD RACK MOVEMENT

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  break;
  
  case '2':

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

   analogWrite(ENA, A);

  delay(300);//TUNE FOR FORWARD RACK

    digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);
  
  delay(500);
    
digitalWrite(36,HIGH);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

   analogWrite(ENB, B);

  delay(300);//TUNE FOR FORWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

  delay(700);

  digitalWrite(8,LOW);

  digitalWrite(9,HIGH);

  analogWrite(ENB, B);

  delay(300);//TUNE FOR BACKWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

    digitalWrite(36,LOW);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(6,LOW);
  
digitalWrite(7,HIGH);

  analogWrite(ENA, A);

  delay(300);//TUNE FOR BACKWARD RACK MOVEMENT 

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  break;
  
  case '3':

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH);

   analogWrite(ENA, A);

  delay(500);//TUNE FOR FORWARD RACK MOVEMENT

    digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);
  
  delay(500);

    digitalWrite(36,HIGH);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  
digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

   analogWrite(ENB, B);

  delay(170);//TUNE FOR FORWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

  delay(700);

  digitalWrite(8,LOW);

  digitalWrite(9,HIGH);

  analogWrite(ENB, B);

  delay(170);//TUNE FOR BACKWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

    digitalWrite(36,LOW);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  delay(500);//TUNE FOR BACKWARD RACK MOVEMENT

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  break;
  
  case '4':

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH);

   analogWrite(ENA, A);


  delay(1600);//TUNE FOR FORWARD RACK MOVEMENT

    digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  
  delay(500);

    digitalWrite(36,HIGH);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

   analogWrite(ENB, B);

  delay(200);//TUNE FOR FORWRD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);//BWV

  delay(700);

  digitalWrite(8,LOW);

  digitalWrite(9,HIGH);

  analogWrite(ENB, B);

  delay(200);//TUNE FOR BACKWARD ARM MOVEMENT

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  analogWrite(ENB, B);

    digitalWrite(36,LOW);//arm wheelon

  digitalWrite(38,LOW);

  analogWrite(ENC, C);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  delay(1700 );//TUNE FOR BACKWARD RACK MOVEMENT

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  analogWrite(ENA, A);

  break;
}
}

# Images
![Screenshot (241)](https://user-images.githubusercontent.com/46927906/57210090-fd138c00-6ff8-11e9-93eb-6dfc269d5e4a.png)
![Screenshot (242)](https://user-images.githubusercontent.com/46927906/57210093-fe44b900-6ff8-11e9-87ee-2ef7f3a86601.png)

Functionality test report

FUNCTION|PLANNED INPUTS|TEST PROCEDURE FOR CHECKING|EXPECTED OUTPUT FOR THE FUNCTION|ACTUAL OUT AFTER FUNCTION|PASS/FAIL 
-|-|-|-|-|-|
1|Changed input|Forward movement of the arm|reversing the input wheel |Reversed the wheel|Pass