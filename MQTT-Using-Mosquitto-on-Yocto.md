# Description
This page helps you to build MQTT services on a Yocto image and shows how to use mosquitto broker to send messages between two devices.

# Links to implementation
1. [core-image-aesd.bb changes](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/8f641b926dd986f8d83dad5587f9695ab6576ba4/meta-aesd/recipes-aesd-assignments/images/core-image-aesd.bb#L11)
2. [Build script changes to add meta-networking layer](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/8f641b926dd986f8d83dad5587f9695ab6576ba4/build.sh#L127)
3. [mosquitto publisher implementation](https://github.com/cu-ecen-aeld/final-project-nihalthirunakarasu/blob/main/mqtt-publisher/mqtt-publisher.sh)
4. [mosquitto subscriber implementation](https://github.com/cu-ecen-aeld/final-project-nihalthirunakarasu/blob/main/mqtt-subscriber/mqtt-subscriber.sh)

# Steps required to add Mosquitto MQTT into Yocto
1.  Add the meta-networking layer into your image. The mosquitto services are contained within the recipes-connectivity of the meta-networking layer from the meta-openembedded repository.
The assumption here is that meta-openembedded has been installed as a git submodule in your project repository. If not, the steps are
```
git submodule add https://github.com/openembedded/meta-openembedded.git
cd meta-openembedded
git checkout kirkstone
```
To add meta-networking to your build.sh file
```
bitbake-layers show-layers | grep "meta-networking" > /dev/null
layer_networking_info=$?

if [ $layer_networking_info -ne 0 ];then
	echo "Adding meta-networking layer"
	bitbake-layers add-layer ../meta-openembedded/meta-networking
else
	echo "meta-networking layer already exists"
fi
```

 
2. Adding the mosquitto broker package and the mosquitto-clients package into your core-image-aesd.bb file

```
# Adding the package for mosquitto services  
CORE_IMAGE_EXTRA_INSTALL += " mosquitto mosquitto-clients"
```
3. Build the image by running the build script.
`./build.sh`

# Setting up the image before using MQTT
1. Make sure the system is connected to internet and the IP address is noted. To setup wifi please refer [here](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/WiFi-and-ssh-Configuration-on-RaspberryPi-with-Yocto-Image).

2. Edit the mosquitto.conf file to allow external connections and set the listener port. On the Yocto image booted target edit the /etc/mosquitto/mosquitto.conf file to add the following lines.
```
allow_anonymous true
listener 1883
```
3. Start the mosquitto broker service using the following command. Note that -d is to run the broker as a daemon.
```
mosquitto -c /etc/mosquitto/mosquitto.conf -d
```

# Transferring messages using Mosquitto broker

1. mosquitto_pub is used to publish a message to the broker. The syntax to publish a message is as follows
```
mosquitto_pub -t <Topic> -h <Broker_IP> -m <Message>
```
<img width="448" alt="image" src="https://user-images.githubusercontent.com/89494511/235769796-51bc94be-31d3-4df7-9e70-253a814af6ba.png">

2. mosquitto_sub is used to subscribe to a particular topic and receive messages. The syntax to publish a message is as follows
```
mosquitto_sub -t <Topic> -h <Broker_IP>
```
<img width="323" alt="image" src="https://user-images.githubusercontent.com/89494511/235770111-49d9a8b9-554b-49ac-81d8-460fcab41e07.png">

## You're all set!! Time to build cool applications using MQTT :)