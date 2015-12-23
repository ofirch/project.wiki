##SharedThoughts androiad Application

##connection to Device by Bluetooth connection
```java
 protected Void doInBackground(Void... devices) //while the progress dialog is shown,the connection is done in background
            { 
                if ((btSocket == null || !isBtConnected)&& address!=null){
                    try {
                        myBluetooth = BluetoothAdapter.getDefaultAdapter();//get the mobile bluetooth device
                        BluetoothDevice dispositivo = myBluetooth.getRemoteDevice(address);//connects to the device's address and checks if it's available
                        btSocket = dispositivo.createInsecureRfcommSocketToServiceRecord(myUUID);//create a RFCOMM (SPP) connectiond
                        btSocket.connect();//start connection
                        isBtConnected = true;
                    }
                    catch (IOException e) {
                        isBtConnected = false;//if the try failed, you can check the exception here
                    }
                    // update user interface - change button text and  show message that application connect/disconnect to Device
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            if( !isBtConnected) {
                                Toast.makeText(getApplicationContext(), "connection failed", Toast.LENGTH_LONG).show();
                                firstTime.setText("change Device");</br>
                            }
                            else
                            {
                                Toast.makeText(getApplicationContext(), "connect", Toast.LENGTH_LONG).show();
                                firstTime.setText("first time");
                            }
                            }

```
##listen to Device and wait for signal
```java
           try {       
                 while(isBtConnected) // while connecting to Device
                   if( btSocket.getInputStream().read()=='H') // if get signal H {
                      runOnUiThread(new Runnable() {   //update user interface - show message that get signal from Device 
                      @Override
                      public void run() {
                      Toast.makeText(getApplicationContext(), "get signal", Toast.LENGTH_LONG).show();
                      //send to the server signal that will send to anther Device 
                      }
                    });
                  }
                }
            catch (IOException e)
            {
            }
```