##SharedThoughts android Application

##connection to Device by Bluetooth connection
```java
//while the progress dialog is shown,the connection is done in background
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
                            }
                            else
                            {
                                Toast.makeText(getApplicationContext(), "connect", Toast.LENGTH_LONG).show();
                            }
                            progress.dismiss();
                        }
                    });
                }

                  

```

<figure><img src="http://i.imgur.com/vtMldHn.jpg" alt="image" width="400"></figure> 
##listen to Device and wait for signal
```java
      while (isBtConnected) {
                        try {
                            if (btSocket.getInputStream().read() == 'H') {

                                JsonObjectRequest request2 = new JsonObjectRequest(Request.Method.POST, "http://sharedthoughts-sharedthoughts.rhcloud.com/login/signalSend", new JSONObject(hm),
                                        new Response.Listener<JSONObject>() {
                                            @Override
                                            public void onResponse(JSONObject response) {
                                                try {
                                                    if (response.getString("response").equals("ok")) {
                                                        Toast.makeText(getApplicationContext(), "signal send", Toast.LENGTH_LONG).show();
                                                    }

                                                } catch (JSONException e) {
                                                    Toast.makeText(getApplicationContext(), "error,signal dont send", Toast.LENGTH_LONG).show();

                                                }
                                            }


                                        }, new Response.ErrorListener() {
                                    @Override
                                    public void onErrorResponse(VolleyError error) {
                                    }
                                });
                                queue.add(request2);

                            }} catch (IOException e) {
                        }


                        JsonObjectRequest request = new JsonObjectRequest(Request.Method.POST, "http://sharedthoughts-sharedthoughts.rhcloud.com/login/signalGet", new JSONObject(hm),
                                        new Response.Listener<JSONObject>() {
                                            @Override
                                            public void onResponse(JSONObject response) {
                                                try {
                                                    if (response.getString("response").equals("ok")) {
                                                        try {
                                                            Toast.makeText(getApplicationContext(), "signal  get", Toast.LENGTH_SHORT).show();
                                                            btSocket.getOutputStream().write("H".toString().getBytes());
                                                            int hour = Calendar.getInstance().get(Calendar.HOUR_OF_DAY);
                                                            if (hour >= 8 && hour < 10) {
                                                                H1++;
                                                                editor2.putInt(h1, H1);
                                                            } else if (hour >= 10 && hour < 12) {
                                                                H2++;
                                                                editor2.putInt(h2, H2);
                                                            } else if (hour >= 12 && hour < 14) {
                                                                H3++;
                                                                editor2.putInt(h3, H3);
                                                            } else if (hour >= 14 && hour < 16) {
                                                                H4++;
                                                                editor2.putInt(h4, H4);
                                                            } else if (hour >= 16 && hour < 18) {
                                                                H5++;
                                                                editor2.putInt(h5, H5);
                                                            } else if (hour >= 18 && hour < 20) {
                                                                H6++;
                                                                editor2.putInt(h6, H6);
                                                            } else if (hour >= 20 && hour < 22) {
                                                                H7++;
                                                                editor2.putInt(h7, H7);
                                                            } else if (hour >= 22 && hour < 24) {
                                                                H8++;
                                                                editor2.putInt(h8, H8);
                                                            } else if (hour < 8) {
                                                                H9++;
                                                                editor2.putInt(h9, H9);
                                                            }

                                                            editor2.putString(date, formattedDate);
                                                            editor2.commit();
                                                            editor2.apply();
                                                            //get hour and h++
                                                        } catch (IOException e) {
                                                            Toast.makeText(getApplicationContext(), "Error,signal don't get", Toast.LENGTH_LONG).show();
                                                        }

                                                    }

                                                } catch (JSONException e) {

                                                }
                                            }

                                        }, new Response.ErrorListener() {
                                    @Override
                                    public void onErrorResponse(VolleyError error) {

                                    }

                                });

                                queue.add(request);
                    }
                return null;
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
<figure><img src="http://i.imgur.com/GYwX3cL.png" alt="image" width="400"></figure> 