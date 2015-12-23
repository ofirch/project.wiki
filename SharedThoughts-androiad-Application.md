##SharedThoughts androiad Application

##connection to Device by Bluetooth connection

<br> protected Void doInBackground(Void... devices) //while the progress dialog is shown,the connection is done in background</br>
          <br>  { </br>
           <br>     if ((btSocket == null || !isBtConnected)&& address!=null){</br>
              <br>      try {</br>
               <br>         myBluetooth = BluetoothAdapter.getDefaultAdapter();//get the mobile bluetooth device</br>
                <br>        BluetoothDevice dispositivo = myBluetooth.getRemoteDevice(address);//connects to the device's address and checks if it's available</br>
                  <br>      btSocket = dispositivo.createInsecureRfcommSocketToServiceRecord(myUUID);//create a RFCOMM (SPP) connectiond</br>
                   <br>     btSocket.connect();//start connection</br>
                   <br>     isBtConnected = true;</br>
                  <br>  }</br>
                  <br>  catch (IOException e) {</br>
                   <br>     isBtConnected = false;//if the try failed, you can check the exception here</br>
                   <br> }</br>
                   <br> // update user interface - change button text and  show message that application connect/disconnect to Device</br>
                   <br> runOnUiThread(new Runnable() {</br>
                     <br>   @Override</br>
                      <br>  public void run() {</br>
                        <br>    if( !isBtConnected) {</br>
                         <br>       Toast.makeText(getApplicationContext(), "connection failed", Toast.LENGTH_LONG).show();</br>
                         <br>       firstTime.setText("change Device");</br>
                         <br>   }</br>
                         <br>   else</br>
                         <br>   {</br>
                          <br>      Toast.makeText(getApplicationContext(), "connect", Toast.LENGTH_LONG).show();</br>
                          <br>      firstTime.setText("first time");</br>
                          <br>  }</br>
                          <br>  }</br>


##listen to Device and wait for signal

          <br>         try {        </br>
            <br>           while(isBtConnected) // while connecting to Device</br>
              <br>             if( btSocket.getInputStream().read()=='H') // if get signal H {</br>
 <br>  //update user interface - show message that get signal from Device </br>
                <br>               runOnUiThread(new Runnable() {</br>
                   <br>                @Override</br>
                        <br>           public void run() {</br>
                        <br>               Toast.makeText(getApplicationContext(), "get signal", Toast.LENGTH_LONG).show();</br>
                  <br>                 }</br>
                      <br>         });</br>
                     <br>      }</br>
                <br>   }</br>
                 <br>  catch (IOException e)</br>
                 <br>  {</br>
                 <br>  }</br>