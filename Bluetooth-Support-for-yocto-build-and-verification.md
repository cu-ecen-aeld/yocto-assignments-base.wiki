## Outline:
In this module, we will see the changes needed in the yocto configuration file to setup Bluetooth, pair and connect a smartphone with raspberry pi 3b+. To enable the inbuilt Bluetooth in Rpi 3b+ through Buildroot and implement a GATT server application, refer [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus)<br>

## Github Link
The changes can be made in build.sh which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/build.sh)

## Implementation
The following commands are added in the build.sh or in the core image aesd file
1) To add the bluetooth support add,```DISTRO_FEATURES:append = bluetooth``` <br>
2) To add the bluez linux blueooth stack(bluez5) and initiate a file transfer(obextftp), ```IMAGE_INSTALL:append = bluez5 obexftp``` <br>
3) Now we can run ./build.sh to add the Bluetooth support <br>

## Verification
### Bluetooth driver setup verification
After booting, the following commands can verify whether the bluetooth is installed properly <br> 
1. Check Bluetooth boot messages: ```dmesg | grep Bluetooth```
2. To Identify the Bluetooth device specification: ```hciconfig -a```
3. To get the bluetooth MAC address: ```hcitool dev```
4. To scan the nearby devices: ```hcitool -i hci0 scan```, you can also scan for the devices from the below commands
![BluetoothSetup](https://user-images.githubusercontent.com/89858015/166157067-face9243-70df-4846-8759-213cafe03022.jpg)


### Scanning, pairing, connecting, removing a device, info about the pair device
Alternatively, we can scan, pair, connect and remove the Bluetooth devices by the following commands Bluetoothctl is an interactive and easy-to-use tool for controlling Bluetooth devices. 
1. To enter the Bluetooth interactive mode, enter ```bluetoothctl``` in the console <br>
2. ```scan on``` - To scan the nearby devices
3. ```pair <MAC ADDRESS>``` - To pair with the device, in Fig 2 I have given ```pair 4C:4F:EE:EC:B5:82```
4. ```connect <MAC ADDRESS>``` - To connect with the device, in Fig 3, I have given connect ```4C:4F:EE:EC:B5:82```. I have verified it with smartphone <br>
5. ```remove <MAC ADDRESS>``` - To remove a paired a device from the Bluetooth 
6. ```trust <MAC ADDRESS>``` - To trust the paired device to connect easily in the future, 
7. ```info <MAC ADDRESS>``` - To get the info of the paired device, ```info 4C:4F:EE:EC:B5:82```

![bluetooth_pair_connect](https://user-images.githubusercontent.com/89858015/166157074-4c8b59b1-e134-4f77-92ad-c070e7b39307.jpg)
![BluetoothRemove](https://user-images.githubusercontent.com/89858015/166157085-00dc3dc2-a009-4857-8f1a-b722e12cddbb.jpg)
![info trust](https://user-images.githubusercontent.com/89858015/166157096-0f902f3a-64c5-413a-91b8-f144ca6c88a1.jpg)

## Future Work
After connecting the device, we can use obexftp to send files over the Bluetooth or we can also transmit sensor data over Bluetooth to smartphone or any other device






