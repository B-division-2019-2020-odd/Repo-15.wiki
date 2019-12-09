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
![DC](https://user-images.githubusercontent.com/54529786/70415150-029aee00-1a82-11ea-8037-59e8501c71cb.png)