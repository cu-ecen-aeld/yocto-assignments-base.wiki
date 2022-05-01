
## Motivation: <br>
While I was implementing the socket application, I ran in to segfault issue. As per the wiki page, there was no gdb support added to the yocto build. For projects involving socket communication, linked lists and other data structures, there are good chances students will run into a segmentation fault.<br>

## Implementation: <br>
The changes can be made in build.sh which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/build.sh) or <br>
The changes can be made in the image  which can be found [here](https://github.com/cu-ecen-aeld/final-project-shreyan-collab/blob/main/meta-aesd/recipes-aesd-assignments/images/core-image-aesd.bb)<br>
### Gdb
Make the changes in image. Following configurations are verified for Raspberry-pi 3b+<br>
1) To add gdb in the image, ```IMAGE_INSTALL:append = gdb```
2) To add debug tools support in the yocto build, ```IMAGE_FEATURES += tools-debug```
3) Now run build.sh to add the gdb support

### RemoteGdb
1) To add gdb server in the image, add  ```IMAGE_INSTALL:append = gdb gdbserver ```
2) To add debug & profiling, tools support and in the yocto build. We also need to add all the source and debug packages for remote debugging to work. ```IMAGE_FEATURES += tools-debug  src-pkgs dbg-pkgs``` in the image

### Valgrind
1) To add valgrind support in the image,```IMAGE_INSTALL:append = valgrind```
2) To add the debug and profiling tools, ```IMAGE_FEATURES += tools-debug tools-profile eclipse-debug```

## Verification: <br>
### Gdb
1) After booting, we will run an executable that has a segfault issue and the other code without a segfault issue. Do to the executable directory and type gdb <executable name>. You can give ```r``` for run command and bt for backtrace. The below image is a segfault program where the IP address is not provided with a client which resulted in a segfault.
![gdbsupportsegfault](https://user-images.githubusercontent.com/89858015/166079952-e3bf1861-ac01-469c-ba5f-d742910a915f.jpg)

2) In the second image, the code does not have a segfault issue. 
![codewithnosegfault](https://user-images.githubusercontent.com/89858015/166080005-8d515307-adc6-4e74-8325-7800be0f3e92.jpg)

### RemoteGdb
1) The remote gdb support is verified using two raspberry pi. One acting as the target and the other one acting as a host. In the target Rpi with Ip address 10.0.0.35, the executable is run through gdbserver with the following command.
```gdbserver :PORTNUMBER "executable path"```
In the image, the command given is
```gdbserver :1234 /usr/bin/client``` where 1234 is the port number 

![remotegdbclienttarget](https://user-images.githubusercontent.com/89858015/166081103-17454c9a-bf37-4996-823f-d8668b76580c.jpg)

2) From host Rpi we will debug an application in the target raspberry pi. We need to enter gdb mode in host Rpi. As you can see in the below image, the host Rpi (10.0.0.38) is connected to target Rpi(10.0.0.38) by the command 
```target remote <hostRpi IP address:PORTNUMBER>```.
In this example the command given is
```target remote 10.0.0.35:1234```

3) The required object files are read from the target Rpi. We have to give run and continue commands to debug the target application
![remotegdbclienthost](https://user-images.githubusercontent.com/89858015/166081263-4ddddcf1-7a22-4554-8061-1e7a9ff0e9a9.jpg)

### Valgrind
1) After bootup of Rpi, the valgrind functionality can be checked by giving the following command ```valgrind --leak-check=full -v "executable path"```. In the following image, I have tested the client application through Valgrind.
![valgrind1](https://user-images.githubusercontent.com/89858015/166081272-d7b8c362-4345-4b7f-9bcc-3168e244c86a.jpg)

2) The memory leak information is provided at the end
![valgrind2](https://user-images.githubusercontent.com/89858015/166081285-4a96e5a9-d46e-4e93-85b9-ead0f0d41dbc.jpg)

## References: <br>
1) https://mikeframpo.net/notes/2021/06/20/yocto-debugging-gdb.html
2) https://www.oreilly.com/library/view/mastering-embedded-linux/9781787283282/25b6d1c4-80e9-46da-b0be-8bd333631c7d.xhtml

