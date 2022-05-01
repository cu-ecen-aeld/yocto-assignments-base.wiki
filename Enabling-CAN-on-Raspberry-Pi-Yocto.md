## Motivation:<br>
As per the wiki page for yocto, the CAN protocol support was not available for the yocto build. As CAN is one of the important protocols used for communication between two different devices, students can build their user application code that establishes communication between two CAN devices. 

## Github Link
The changes can be made in build.sh which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/build.sh)

## Implementation:
In the core-image-aesd.bb file, the following image should be included<br>
1) To enable CAN module, add,```ENABLE_CAN = 1``` or the local.conf can also be modified
2) To autoload the CAN module, add, ```KERNEL_MODULE_AUTOLOAD:rpi += mcp251x flexcan```
3) To add CAN tools support, ```IMAGE_INSTALL:append = can-utils iproute2```
4) By default, the frequency of the crystal oscillator is set to 16 Mhz. Since in the MCP2515 module, the crystal oscillator is 8 Mhz, the following <br> variable also needs to be set ```CAN_OSCILLATOR = 8000000```
5) To reflect the changes in local.conf, we have to verify whether the changes are already made in local.conf. The code can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/build.sh)

## Verification
After booting, the following commands can verify whether the CAN  module is installed properly
![YoctoVerificationCAN](https://user-images.githubusercontent.com/89858015/166157645-44a3770d-60ed-4fb7-aa28-fad84bfc1267.jpg)
1. ```lsmod | grep can```
2. ```dmesg | grep -i can```

## Future Work / Next steps 
### Verfication
This section has not been tested / verified yet. We have to verify whether the CAN bus is established by connecting it with a CAN device or establishing CAN communication between two raspberry pi's. The Raspberry Pi does not have an inherent CAN support, due to the Raspberry Pi’s Broadcom SoCs (System on a Chip) do not have a CAN controller, but it can be added using USB or CAN adapters. Thus we require an MCP2515 module which is a CAN bus board module that uses CAN interface of raspberry pi and convert it into a CAN interface. Thus we added mcp251x to autoload the CAN module.<br>

1.To verify the CAN bus is established, we need to check the following commands ```modprobe mcp251x``` <br>
2. Setting the baudrate: ```ip link set can0 up type can bitrate 125000``` <br>
3. Once the driver is installed and the bitrate is set, the CAN interface can be started by giving the following command: ```ifconfig can0 up``` <br>
4. To dump all the messages in the bus: ```candump can0``` <br>
5. To send a message in the CAN bus: ```cansend can0 610#000000``` <br>
6. When CAN bus is no longer needed, the CAN bus is brought down: ```ip link set can0 down``` <br>

## References
References
1. https://elinux.org/R-Car/Boards/CAN
2. https://forums.raspberrypi.com/viewtopic.php?t=141052
3. https://linuxjedi.co.uk/2021/12/01/making-a-can-bus-module-work-with-a-raspberry-pi/
4. https://meta-raspberrypi.readthedocs.io/en/latest/extra-build-config.html
5. https://forums.raspberrypi.com/viewtopic.php?t=141052

