SPRINT 1 

MOVEMENT SUBSYSTEM

The mechanical parts we used here are a 8mm thick foam board,M3 nut's,M3 bolt's,M3 washer's,motor, motor clamps and dummy shaft
The electronic parts are relay's,arduino mega 2560,jumper wires,bread board and motor's.

CODE
{
  char data=Serial.read();
  if(data=='2')
   {
    
    Serial.println("FORWARD");
    digitalWrite(12,LOW);
    digitalWrite(13,HIGH);
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
   }
 else if(data=='1')
   {
    Serial.println("BACKWARD");
    digitalWrite(12,HIGH);
    digitalWrite(13,LOW);
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
   }
  else if(data=='3')
   {
    Serial.println("RIGHT");
    digitalWrite(12,HIGH);
    digitalWrite(13,HIGH);
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
   }
  else if(data=='4')
   {
    Serial.println("LEFT");
    digitalWrite(12,LOW);
    digitalWrite(13,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
   }
  else if(data=='0')
   {
    Serial.println("STOP");
    digitalWrite(12,HIGH);
    digitalWrite(13,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
   }

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/WhatsApp%20Image%202019-04-02%20at%2019.53.57.jpeg)


STORAGE AND HOUSING SUBSYSTEM
The parts used here are formboard of 3mm thickness and acrylic sheet
![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/WhatsApp%20Image%202019-04-10%20at%2014.53.28.jpeg)
