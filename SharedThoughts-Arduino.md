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
+ char command; // get from Bluetooth signal by get char 'H' 
+ #define led 7  // connect to 7 pin in arduino
+ #define button 3 // connect to 3 pin in arduino
+ int buttonState = 0; // button state(on or off)


+ void setup()
+ {

 + Serial.begin(9600);        // 9600 bps 
 + pinMode(led, OUTPUT);     // define that led is output pin from Arduino
 + pinMode(button, INPUT);   // define that button is input pin from Arduino
+ }

+ void loop()                 // while Arduino work
+ {
+  buttonState = digitalRead(button);        // 
+  if (buttonState == HIGH)// check if the pushbutton is pressed.
+    {
+     ledOn();
+      ledOff();
+      Serial.println("Send signal");
+      Serial.write('H');
+    }
+
+  while ( Serial.available() )      // if data is available to read form Bluetooth
+  {
+    command = Serial.read();         // read it and store it in 'command'
+    if ( command == 'H' )              // if 'H' was received
+    {
+      ledOn();
+      ledOff();
+      Serial.println("Get signal");   // print to Arduino software in computer
+    }
+
+    if (buttonState == HIGH)     // check if the pushbutton is pressed.
+    {
+      ledOn();
+      ledOff();
+      Serial.println("Send signal"); 
+      Serial.write('H');
+    }
+  }
+}

+void ledOn()
+{
+  analogWrite(led, 255);
+  delay(1000);
+}

+void ledOff()
+{
+  analogWrite(led, 0);
+  delay(1000);
+}