# Description
This page helps you integrate a GPIO Device Driver using syscalls into your Yocto build and test it out by controlling an LED.

# Links to Implementation
1. [GPIO open source repository](https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver)
2. [Forked local repository](https://github.com/MaanasMDK/RPI_GPIO_Driver/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver)
3. [Load script for driver](https://github.com/MaanasMDK/RPI_GPIO_Driver/blob/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver/aesdgpio_load)
4. [Unload script for driver](https://github.com/MaanasMDK/RPI_GPIO_Driver/blob/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver/aesdgpio_unload)
5. [Recipe for GPIO driver](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/main/meta-aesd/recipes-gpio/gpio/gpio_git.bb)

# Steps to setup the driver repository
1. Fork from the driver repository from [here](https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver).

2. See reference commit at https://github.com/Embetronicx/Tutorials/commit/e225a9ef8ba02afbcf4790d57f78fefba5fd86c7 for changes including:
 * Adding a load and unload script to load and unload at startup.  This could alternatively be placed in your rootfs overlay
 * Modifying the build script to align with the makefile.

3. Create a recipe linked to the forked repository and build your Yocto image with this recipe.
  * See example recipe at [here](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/main/meta-aesd/recipes-gpio/gpio/gpio_git.bb).

# Testing GPIO driver on the target

1. Load the driver using modprobe. 
```
modprobe aesdgpio.ko
```
2. Check if driver is loaded using lsmod
<img width="768" alt="image" src="https://user-images.githubusercontent.com/89494511/235792333-5bc4ce70-37fa-47ea-96ff-b743bb3ee5e0.png">

3. Turn the GPIO on/off to control the LED.
```
echo 1 > /dev/ext_device
echo 0 > /dev/ext_device
```
 
## A small demonstration of GPIO driver
https://user-images.githubusercontent.com/89494511/235794104-82c22e6c-1915-47c6-a997-4c25bc9b14fe.MOV

# References
https://embetronicx.com/tutorials/linux/device-drivers/gpio-driver-basic-using-raspberry-pi/

