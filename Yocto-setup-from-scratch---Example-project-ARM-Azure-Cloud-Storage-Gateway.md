
The ARM-Azure Cloud Storage Gateway project aims to develop an embedded storage controller that will store user data into a SATA drive and interface with Microsoft Azure to enable cloud connectivity. The core of the storage controller will be the TI AM1808 chip, which has a high-performance ARM926EJ-S core with a built-in SATA controller.

To program the TI AM1808, a Yocto-based build system has been, allowing developers to create custom Linux distributions tailored to specific needs. The Linux kernel will be configured to enable the SATA and Ethernet interfaces to connect with Azure Blob Storage via the REST interface.

The project will require enabling support for the Embest SBC8018 board in both Linux Kernel and U-Boot. After porting the changes to the latest kernel and U-Boot, support for the platform needs to be added to the Yocto environment.

In this article I am going to describe the steps of creating a full project.

