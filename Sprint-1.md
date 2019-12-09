## 1. Subsystem name : Crushing of cups.


## 2. Fabrication plan:
 Rollers rotate in opposite direction that is one in clockwise and other in anti-clockwise followed by the blades which is connected to 500 rpm motor.   

## 3. Interaction aspect details: 
Data interaction: User given data is sent and received Between IR sensor and microcontroller.

Energy interaction: Power is supplied to IR sensor through microcontroller and DC motor1 and motor2 through 12v adapter.


## 4. Built subsystem image:
 

## 5. Program:
int IRsensor1=15;
int IRsensor2=16;


void setup() {
 pinMode(2,OUTPUT);
 pinMode(3,OUTPUT);
 pinMode(6,OUTPUT);
 pinMode(7,OUTPUT);
 pinMode(15,OUTPUT);
 pinMode(16,OUTPUT);
 pinMode(9,OUTPUT);

pinMode(IRsensor1,INPUT);
pinMode(IRsensor2,INPUT);
 Serial.begin(9600);

}


void loop()
{
  
 
if(digitalRead(IRsensor1)==0)

  {
     digitalWrite(2,HIGH);
     digitalWrite(3,LOW);
     digitalWrite(7,HIGH);
     digitalWrite(6,LOW);
     delay(60000);
     digitalWrite(2,LOW);
     digitalWrite(3,LOW);
     digitalWrite(6,HIGH);
     digitalWrite(7,HIGH);
     
}
}