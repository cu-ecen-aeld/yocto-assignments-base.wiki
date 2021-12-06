# Overview

This page describes the use of libgpiod library to access GPIOs on the Raspberry Pi.
The library helps map the gpiochip0 char driver (found at /dev/gpiochip0) to the user space application.  
  
The old (and most used) way of interfacing with gpios was using the sysfs interface.
However, this method is deprecated since kernel v4.8 and is replaced with the
gpiochip0 char device driver. To use this driver, the maintainer of the GPIO kernel framework
(Bartosz Golaszewski) released the libgpiod library.  

Please refer to the working example at this [pull request](https://github.com/cu-ecen-aeld/yocto-assignments-base/pull/4).

## Test Application Implementation Steps

1. Start by installing the required package on your local machine

``` sudo apt-get install libgpiod-dev ```

This will install the required libgpiod development package along with its dependencies.

2. Use the [example code](https://github.com/cu-ecen-aeld/final-project-DhruvHMehta/tree/02e5b668f4e92846ab34ceb1fc604717b01f3a94/gpio)
which contains the gpioreadtest and gpiowritetest applications. These are
derived from the libgpiod examples provided by the author.  
Use the Makefile to compile these on your local machine first.

3. Create a recipe for installing this test code to your target machine. An [example recipe](https://github.com/DhruvHMehta/yocto-assignments-base/blob/master/meta-gpiotest/recipes-gpio-config/gpio-config/gpio-config_git.bb)
is shown which is contained in the gpiotest package. Note the use of
[DEPENDS](https://www.yoctoproject.org/docs/latest/ref-manual/ref-manual.html#var-DEPENDS) to build the application.

4. Modify the [build script](https://github.com/DhruvHMehta/yocto-assignments-base/blob/master/build.sh)
to add the new gpiotest package in the conf/bblayers.conf and the recipe in the conf/local.conf.
You will need to add poky, open-embedded and raspberrypi as submodules to your project before you run the script. (I verified this using the dunfell branch)

5. Build the image. You should see that the meta-gpiotest package is added. After flashing the image to the SD Card, boot your Raspberry Pi.

6. Check the /usr/bin directory. The gpioreadtest and gpiowritetest applications should be visible. You can run these and test the output at the
respective pins using a logic analyzer or an LED.

**GPIO Read on Pin 4** - First measurement is when the pin is floating, second is connecting it to GND

<img src="https://github.com/DhruvHMehta/yocto-assignments-base/blob/master/output_screenshots/Run%20on%20RPi.jpg" alt="alt text" width="500" height="800">
  

**GPIO Write on Pin 4 - 10uS** (Note: Example code sets the pin for 1s)

<img src="https://github.com/DhruvHMehta/yocto-assignments-base/blob/master/output_screenshots/GPIO%2010uS%20pulse.png" alt="alt text" width="800" height="500">  
  
7. You can now write your own application to interface with the GPIOs based on these example applications. Refer to the 
[libgpiod source](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/tree/include/gpiod.h) to figure out how 
to use the APIs.

## References

1. [libgpiod Presentation by Bartosz](https://secure-web.cisco.com/1SAM0GDk-OTV7TKQ64ixWRMSEsmR3S-MzQE55OXWm5X65Fr6irM5qPR1ejHwxxTNFuIW1PRJOnyWdt1lNp1wT1cPr2fTijHokZHyHpdPGgVM_gmmKyk7eq1PiRA6TFWhvkGHV01rc81ZuWl2Rj0LxcAFz6VCjrtLnfL-gRAa53HuZkqRFYGDtC2dfFnY3q_sJZmn1IApkWj7PKOqGuJO87U9-q9tXSYTgy4dkmf32f4XCAb9bYmZUFoROr8CdKfC1DyBiPGOAytfaik_0Ot_THos1V7DCuFrI_Sf15fTVKk0CmzWtp59AagEvlyZb1c5JWN6W1YYtvdNeYAyHyRA440tzOQU9onxtJWah1exDfP6asliTKYEgzK03TfQyH8ptm73DC0VnPIU0wtvRaWYpDbDIB8EeBvdYI4Q-2yACjJoILgYSgQaKV1F1U8-2czgp/https%3A%2F%2Fostconf.com%2Fsystem%2Fattachments%2Ffiles%2F000%2F001%2F532%2Foriginal%2FLinux_Piter_2018_-_New_GPIO_interface_for_linux_userspace.pdf%3F1541021776)
2. [Difference between sysfs and gpiochip0](https://embeddedbits.org/new-linux-kernel-gpio-user-space-interface/)
3. [More implementation and packages required](https://secure-web.cisco.com/1Lv7PRKF1g58og2qQ9oWSGA1VTZwZz5_SQKW5Z3zQf-nzlnzgyelVXQ2iDlqJAh55tMaY-0VzxJuxsiQhvjkmnRJgetEWl0a7ctD32bDAG4-jbN_2vWtP7CcglEgyj7yTjzugrFY6BNNSz0X-gqxBYNG6WctxSXrzzXnEP_5datPbtDAr6TPrT5ISQ7yHUx1g-0edA6loh5u5vQ-T-eTzfQMeEvACcAJimPKG778ozNPWKVY68NWQTCpOPOR-tWFN1luQ_1iC12OxZ0bj87z8Jpq8P_AQg-XxlGp93xrMXbhwAwopdlChcKQaUzpeQIKCOZv9h6yitks-JS7Zkz5vTwGsGDiYyd11iX3rhtVOGORZW0p6begS5yvnJTU30Fctl85SdkXFnB-D9P0MdHDpJ44SwC8fVyUim8VD_mmTWN2H_9jLhx9VMaXlZYpAFX4U/https%3A%2F%2Flloydrochester.com%2Fpost%2Fhardware%2Flibgpiod-intro-rpi%2F)
4. [Further reading from kernel.org documentation](https://www.kernel.org/doc/html/latest/driver-api/gpio/index.html)



