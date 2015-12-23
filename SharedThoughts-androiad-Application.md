##SharedThoughts androiad Application

##BlueTooth connection

 protected Void doInBackground(Void... devices) //while the progress dialog is shown, the connection is done in background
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
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            if( !isBtConnected) {
                                Toast.makeText(getApplicationContext(), "connection failed", Toast.LENGTH_LONG).show();
                                firstTime.setText("change Device");
                            }
                            else
                            {
                                Toast.makeText(getApplicationContext(), "connect", Toast.LENGTH_LONG).show();
                                firstTime.setText("first time");
                            }