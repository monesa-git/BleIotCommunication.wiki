The main aim of the app is to control a smart bulb. App uses BlueTooth to connect with smart bulb and
<br>help to control functions like Bulb on/off, the temperature reading (blub has a temperature sensor),<br>
and play an embedded sound from the bulb.

The app requires Bluetooth permission in order to send/receive data to/from the bulb.<br>
### required permissions 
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

### Scanning
After completing the checks the App will search for BLE devices. App already has UUID of Bulb hence it will only scan for Smart bulb.