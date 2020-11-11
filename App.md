##Smart Bulb Controller

The main aim of the app is to control a smart bulb. App uses BlueTooth to connect with smart bulb and
<br>help to control functions like Bulb on/off, the temperature reading (blub has a temperature sensor),<br>
and play an embedded sound from the bulb.

The app requires Bluetooth permission in order to send/receive data to/from the bulb.<br>
### Required permissions 
```
<uses-permission android:name="android.permission.BLUETOOTH"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
<uses-feature android:name="android.hardware.bluetooth_le" android:required="true"/>
```
The last line in the above section will not the app in the Play store to any device which does not support BLE.
As per the android policy if any application needs access to BLE protocols they need to have location permission as well.<br>
In case if BLE device is sharing a location then the user indirectly shares his/her location.
```
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```
### Checks
- There is a possibility that the user might sideload the app and the device may not support BLE,
in that case, whenever the app starts it checks for BLE support if no then the app will close itself.
- There is a possibility that the user may not have provided the required permissions,
in that case, the app check for granted permissions, if any required permission is not granted<br>
it will ask for it and if the user says no to that alert app will close itself.
- If Bluetooth is not "On", the app will ask the user to turn on Bluetooth, 
if the user says no app will close itself.
- If the location is not "On", the app will ask the user to turn on Location,
if the user says no app will close itself.

The below screenshot shows the smart bulb which is in the advertising state which means that it is not connected with any device.

<img src="https://github.com/monesa-git/BleIotCommunication/blob/master/Images/advertising.jpeg" width="200" height="395"><br>

### Scanning
Once the app is opened the app starts searching for the indicated UUID and connects to the BLE device. If there is no device found then it stops after 20 seconds. Once the device is connected
> * The user is able to view the temperature.
> * The user can switch on/off the bulb
> * The user can enable or disable the beep sound

The below screenshot shows the smart bulb which is in the connected state which means that it is connected to the device.

<img src="https://github.com/monesa-git/BleIotCommunication/blob/master/Images/connected.jpeg" width="200" height="395"><br>

### Data Design
BluetoothGhatt is used for communication. Once the services are discovered the characteristic of the services are read. 
For temperature as it constantly changes, notify characteristics has been used.
For read and write, readCharacteristic and writeCharacteristic functions have been used respectively.

The below screenshot shows the loading screen when the app is trying to find the smartbulb.

<img src="https://github.com/monesa-git/BleIotCommunication/blob/master/Images/scanning.jpeg" width="200" height="395"><br>

> * onConnectionStateChange
> * onServicesDiscovered
> * onCharacteristicRead
> * onCharacteristicChanged
> * onCharacteristicWrite

The above methods are overridden from BluetoothGhatt and are used for implementation.

The below screenshot shows the app is now connected and receives constant notification from the smartbulb ble and the user can control the other app.

<img src="https://github.com/monesa-git/BleIotCommunication/blob/master/Images/info.jpeg" width="200" height="395"><br>