### Debugging support for yocto build (Tested with Raspebrry pi)

 * Motivation: <br>
While I was implementing the socket application, I ran in to segfault issue. As per the wiki page, there was no gdb support added to the yocto build. For projects involving socket communication, linked lists and other data structures, there are good chances students will run into a segmentation fault.<br>

 * Implementation: <br>
Make the changed in your core-aesd-image file. Following configurations are verified for Raspberry-pi 3b+<br>
1) To add gdb in the image, ```IMAGE_INSTALL:append = gdb```
2) To add debug tools support in the yocto build, ```IMAGE_FEATURES += tools-debug```
3) Now run build.sh to add the gdb support

 * Verification: <br>
1) After booting, we will run an executable that has a segfault issue and the other code without a segfault issue. Do to the executable directory and type gdb <executable name>. You can give ‘r’ for run command and bt for backtrace. The below image is a segfault program where the IP address is not provided with a client which resulted in a segfault.
![gdbsupportsegfault](https://user-images.githubusercontent.com/89858015/166079952-e3bf1861-ac01-469c-ba5f-d742910a915f.jpg)

2) In the second image, the code does not have a segfault issue. 
![codewithnosegfault](https://user-images.githubusercontent.com/89858015/166080005-8d515307-adc6-4e74-8325-7800be0f3e92.jpg)


* References: <br>
1) https://mikeframpo.net/notes/2021/06/20/yocto-debugging-gdb.html
2)https://eastrivervillage.com/debugging-application-with-cross-gdb-yocto/#:~:text=Add%20gdbserver%20tool%20to%20the,gdbserver%20that%20listens%20on%20network.&text=It%20will%20start%20the%20program,for%20remote%2Dgdb%20to%20attach.

