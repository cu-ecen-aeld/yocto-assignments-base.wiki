## SPI module support for Raspberry-pi

 * Motivation: <br>
As per the wiki page for yocto, the SPI protocol support was not available for the yocto build. As SPI is one of the important protocols used for communication between two different devices, students can build their user application code that establishes communication between two SPI devices.<br>

 * Implementation: <br>
Please refer Pull Request: <br>
The changes can be made in build.sh which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/build.sh) or <br>
The Changes can be made in the image which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/meta-aesd/recipes-aesd-assignments/images/core-image-aesd.bb)<br>
Following configurations are verified for Raspberry-pi 3b+
1) To enable SPI module, in the core-aesd-image bb file, ```ENABLE_SPI_BUS = 1``` or the local.conf can also be modified
2) To autoload the SPI module, in build.sh add, ```KERNEL_MODULE_AUTOLOAD:rpi += spidev```
3) To add spi tools support,```IMAGE_INSTALL:append = spi-tools```. 
4) Checking whether the spi module and autoload the spi module, use the following checks available in the above pull request or see the build.sh
5) For verification purposes, a loop backtest is performed where MISO and MOSI pins are connected together to verify the SPI functionality. The loopback test code can be found here [spi loopback test](https://github.com/rm-hull/spidev-test)
6) The relevant spi package with the loopback code can be found [here](https://github.com/cu-ecen-aeld/Finalproject-Shreyan-Bala-shared). The recipe for the SPI test application code can be found under meta-spi layer [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab). 
7) We need to modify the bb file to install the executable in the yocto build. The bb file modification can be found in the links shared above
8) After creating the spi package,in the core-aesd-image bb file add, ```CORE_IMAGE_EXTRA_INSTALL += spi-config``` to include the package. 
9) Now run build.sh tom include the SPI support

 * Verification: <br>

After booting, the following commands can verify whether the SPI module is installed properly <br>
1) ```lsmod | grep spi``` <br>
2) To access SPI interfaces from user space, the kernel provides us entry points as special files in /dev. This requires the loading of the following module. ```modprobe spidev``` <br>
3) The /dev/spidev0.0 interface can be queried by the following command ```spi-config -d /dev/spidev0.0 -q``` <br>

![SPI](https://user-images.githubusercontent.com/89858015/166079180-279028d5-61fa-4910-a936-03bb6790b72e.jpg)

Running loopback test to verify the SPI functionality. The MOSI and MISO (GPIO 10 and GPIO 9 pins) in raspberry pi 3b+ is connected. The loopback test will send a string from MOSI pins and MISO will echo the same data sent by MOSI pin.
1) In the first command the pin was not interconnected, we cannot get receive data sent by MOSI pin in MISO
2) In the second command, the pin was connected, we can get  receive data sent by MOSI pin in MISO

![spiloopbacktest](https://user-images.githubusercontent.com/89858015/166079240-315b9678-8f10-49f1-97be-72dc8b451055.jpg)

* References: <br>
https://www.rpsys.net/yocto-docs/dev-manual/dev-manual-common-tasks.html<br>
https://www.yoctoproject.org/pipermail/yocto/2015-December/027653.html<br>
https://www.sigmdel.ca/michel/ha/rpi/spi_on_pi_en.html<br>



