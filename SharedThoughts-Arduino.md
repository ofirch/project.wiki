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
<br>char command; // get from Bluetooth signal by get char 'H' </br>
<br>#define led 7  // connect to 7 pin in arduino</br>
<br>#define button 3 // connect to 3 pin in arduino</br>
<br>int buttonState = 0; // button state(on or off)</br>
<br></br>
<br></br>
<br></br>
<br>void setup()</br>
<br>{</br>

<br> Serial.begin(9600);        // 9600 bps </br>
<br> pinMode(led, OUTPUT);     // define that led is output pin from Arduino</br>
<br> pinMode(button, INPUT);   // define that button is input pin from Arduino</br>
<br> }</br>
<br></br>
<br> void loop()                 // while Arduino work</br>
<br> {</br>
<br>  buttonState = digitalRead(button);        // </br>
<br>  if (buttonState == HIGH)// check if the pushbutton is pressed.</br>
<br>    {</br>
<br>     ledOn();</br>
<br>      ledOff();</br>
<br>      Serial.println("Send signal");</br>
<br>      Serial.write('H');</br>
<br>    }</br>
<br></br>
<br>  while ( Serial.available() )      // if data is available to read form Bluetooth</br>
<br>  {</br>
<br>    command = Serial.read();         // read it and store it in 'command'</br>
<br>    if ( command == 'H' )              // if 'H' was received</br>
<br>    {</br>
<br>      ledOn();</br>
<br>      ledOff();</br>
<br>      Serial.println("Get signal");   // print to Arduino software in computer</br>
<br>    }</br>
<br></br>
<br>    if (buttonState == HIGH)     // check if the pushbutton is pressed.</br>
<br>    {</br>
<br>      ledOn();</br>
<br>      ledOff();</br>
<br>      Serial.println("Send signal"); </br>
<br>      Serial.write('H');</br>
<br>    }</br>
<br>  }</br>
<br>}</br>
<br></br>
<br>void ledOn()</br>
<br>{</br>
<br>  analogWrite(led, 255);</br>
<br>  delay(1000);</br>
<br>}</br>
<br></br>
<br>void ledOff()</br>
<br>{</br>
<br>  analogWrite(led, 0);</br>
<br>  delay(1000);</br>
<br>}</br>