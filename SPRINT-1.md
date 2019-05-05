SPRINT 1 

MOVEMENT SUBSYSTEM

The mechanical parts we used here are a 8mm thick foam board,M3 nut's,M3 bolt's,M3 washer's,motor, motor clamps and dummy shaft

The electronic parts are relay's,arduino mega 2560,jumper wires,bread board and motor's.

FABRICATION PROCESS

The foam board which was cut into the required proportion is drilled to fit the motor clamps where at one end motors are fit and the other end dummy shafts are used.

Then tires are put over the motors and the dummy shafts screwed tight and then the removable track belts is fit in such a way that each and every tire receive same power.

The motors are then connected to 2 channel relays which is inturn connected to an arduino mega 2560 and a 12V power supply.

The power supply used varied 12v lead acid battery and 12v adapter. 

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


