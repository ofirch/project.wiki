##SharedThoughts androiad Application

##connection to Device by Bluetooth connection
```java
//while the progress dialog is shown,the connection is done in background
 protected Void doInBackground(Void... devices) 
  { 
      if ((btSocket == null || !isBtConnected)&& address!=null){
         try {
            myBluetooth = BluetoothAdapter.getDefaultAdapter();//get the mobile bluetooth device
            //connects to the device's address and checks if it's available
            BluetoothDevice dispositivo = myBluetooth.getRemoteDevice(address);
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
                         firstTime.setText("change Device");//connection failed , by press first time button user can select anther Device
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

##first enter to application, the user select Device and save Device mac address in application, from the next enter the application will connected automaticly to Device 
```java
// Call Back method  to get the Message form other Activity    override the method
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        // check if the request code is same as what is passed  here it is 2
        if (requestCode == 2) {
            address = data.getStringExtra("ADDRES");// user select Device -get address from anther screen  
            if (address != null && !isBtConnected)
            {
                new ConnectBT().execute(); // call tread to connect blueTooth device by mac address
                try {
                    editor.putString(Utils.adress, address); // save mac address in application
                    editor.apply();                          // save mac address in application
                }
                catch (NullPointerException e)
                {
                }

            }

        }

    }

```
