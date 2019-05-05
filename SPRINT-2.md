DIGGING SUBSYSTEM

The mechanical parts we used are a metal sheet for the digging bucket,M2 nut's and bolt's,M6 nut's and bolt's
The electronic parts used here are a metal servo motor,jumper wires

FABRICATION PROCESS

A thin metal sheet is taken cut into required dimensions which is folded in such a way that it is able to collect maximum samples and a foam sheet is fit in between such a way that the collected samples fall into the storage.

The bucket is connected to a metal servo and a shaft.

CODE

 else if(data=='6')

   {

Serial.println("STORE");
  for (pos = 15; pos <= 110; pos += 1) 

{ 

    myservo.write(pos);              
    delay(15);                       

  }

   }

   else if(data=='5')

   {

    Serial.println("DIG");
  for (pos = 120; pos >= 0; pos -= 1) 
    myservo.write(pos);              
    delay(15);                       

  }

![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/WhatsApp%20Image%202019-04-07%20at%2020.06.18.jpeg)![](![](https://github.com/h-division-2018-2019-even/Repo-15/blob/master/WhatsApp%20Image%202019-04-07%20at%2020.06.18.jpeg))
