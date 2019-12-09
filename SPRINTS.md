# 1.SPRINT 1:STORAGE 
### FABRICATION PLAN
WE HAVE USED 5MM FOAM SHEET TO BUILD THE STORAGE BOX ,SERVO MOTOR IS USED TO CONTROL FLOW OF ELAICHI FROM STORAGE.
###  Interaction aspect details
 WHEN THE USER PRESS THE BUTTON C IN THE KEYPAD ,SERVO ROTATES TO 90 DEGREE .  
### PROGRAM
#include <Keypad.h>
#include<Servo.h>
Servo myservo; 
int pos=90;
const byte ROWS = 4; //four rows
const byte COLS = 4; //three columns
char keys[ROWS][COLS] = {
  {'1','2','3'},
  {'4','5','6'},
  {'7','8','9'},
  {'*','0','#'}
};
byte colPins[ROWS]={14,15,16,17};
byte rowPins[COLS]={18,19,21,20};
Keypad keypad = Keypad( makeKeymap(keys), rowPins, colPins, ROWS, COLS );

void setup(){
  
  myservo.attach(50);
    Serial.begin(9600);

}
  
void loop(){ 

    char key = keypad.getKey();

  if (key=='4')
  {
    Serial.println(key);
     myservo.write(90);
  delay(2);
      myservo.write(30);
 delay(2);
   
 
}
}
### BUILT IMAGE
![SERVO](https://user-images.githubusercontent.com/54529786/70415150-029aee00-1a82-11ea-8037-59e8501c71cb.png)
# 2.SPRINT 2: DISPENSE 
### FABRICATION PLAN
WE HAVE USED 1 CONVEYOR BELT, ACRYLIC SUPPORT ,2 NYLON RODS ,ONE 60rpm MOTOR.
### Interaction aspect details
WHEN USER INSERTS TOKEN IR SENSOR DETECTS IT & DC MOTOR ROTATES FOR 10 SECONDS.
### BUILT IMAGE
![N](https://user-images.githubusercontent.com/54529786/70415749-61149c00-1a83-11ea-9624-9a17f276e119.jpeg)
### PROGRAM

int value;
void setup() {
  // put your setup code here, to run once:
  pinMode(44,OUTPUT);
  pinMode(46,OUTPUT);
pinMode(28,INPUT);
Serial.begin(9600);
}
 
void loop() {
  // put your main code here, to run repeatedly:
value=digitalRead(28);
if(value==1)
{
  Serial.println("no token");

  
}
else if (value==0)
{
  Serial.println("token");
     delay(1000);
  digitalWrite(44,HIGH);
  digitalWrite(46,LOW);
  delay(10000);
  //delay(10000);
  digitalWrite(44,LOW);
  digitalWrite(46,LOW);
  delay(1000);
  
}
}
# SPRINT 3: DISPLAY
### FABRICATION PLAN
WE HAVE USED 1 KEYPAD, 1 LCD SCREEN FOR DISPLAY .
### Interaction aspect details
WHEN SYSTEM CONNECTED TO POWER SOURCE LCD DISPLACES " WELCOME TO VENDING MACHINE , INSERT TOKEN & PRESS C".
WHEN USER INSERTS TOKEN IR SENSOR DETECTS IT & USER PRESS C  & LCD DISPLAYS "COLLECT YOUR MATERIAL".
### BUILT IMAGE 
![LCD](https://user-images.githubusercontent.com/54529786/70416139-58709580-1a84-11ea-9616-6eaab8f75e27.png)
### PROGRAM
#include<LiquidCrystal.h>
LiquidCrystal lcd( 12,13,5,4,3,2);
void setup() {
  // put your setup code here, to run once:
lcd.begin(16,2);        
}

void loop() {
  // put your main code here, to run repeatedly:
lcd.print("WELCOME TO ");
delay(1000);
lcd.clear();
delay(1000);
lcd.print("VENDING MACHINE"); 
delay(1000);
lcd.clear();
delay(1000);
lcd.print("PRESS C");
delay(1000);
lcd.clear();
delay(1000);
lcd.print("& Insert Token");
delay(1000);
lcd.clear();
delay(1000);
}
# MOTOR SIZING & BATTERY SIZING:
* WE NEED ONE 60 RPM MOTOR TO DISPENSE ELAICHI.
* WE NEED 12V TWO BATTERY FOR OUR SYSTEM TO WORK FOR 3 HOURS CONTINIOUSLY.
# BILL OF MATERIAL:
![BOM](https://user-images.githubusercontent.com/54529786/70416400-0b40f380-1a85-11ea-9ba9-797f28bb0e08.jpeg)
![BOM](https://user-images.githubusercontent.com/54529786/70416483-2d3a7600-1a85-11ea-8a45-c140e3c51294.jpeg)