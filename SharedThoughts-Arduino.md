##SharedThoughts Arduino

 Arduino, Bluetooth, resister  ,button ,  led :
   
###led 
  + plus pin connected to digtal pin7 in Arduino
  - minus pin connected to  GND  in Arduino.

###Bluetooth    
 + RXD  pin to TX in arduino
 + TXD  pin to RX in arduino
 + vcc to 3.3v in arduino
 + GND to GND in arduino 



###button 
 + plus pin connected to digtal pin3 in Arduino 
 - minus pin connected to  GND  in Arduino 

###resister 
 + connected to - pin   in button 
 + connected to digtal pin3 in Arduino


##arduino code:

void loop()
{
  buttonState = digitalRead(button);
  if (buttonState == HIGH)// check if the pushbutton is pressed.
    {
      ledOn();
      ledOff();
      Serial.println("Send signal");
      Serial.write('H');
    }
  while ( Serial.available() )      // if data is available to read
  {
    command = Serial.read();         // read it and store it in 'val'
    if ( command == 'H' )              // if 'H' was received
    {
      ledOn();
      ledOff();
      Serial.println("Get signal");
    }
    if (buttonState == HIGH)// check if the pushbutton is pressed.
    {
      ledOn();
      ledOff();
      Serial.println("Send signal");
      Serial.write('H');
    }
  }
}

void ledOn()
{
  analogWrite(led, 255);
  delay(1000);
}

void ledOff()
{
  analogWrite(led, 0);
  delay(1000);
}


