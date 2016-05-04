This page explains how to (1) set up a Raspberry Pi and (2) how to compile and run the GRCBoxServer in it. The installation instructions are based on a [RASPBERRY PI 2 model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) (it should also work with a RASPBERRY PI 3 model B) using a [Raspbian Jessie **Lite**](https://www.raspberrypi.org/downloads/raspbian/) Release date: 2016-03-18.
We use a 8 GB SD card; before installing anything is better to expand the available filesystem to the maximum (`sudo raspi-config => Expand Filesystem`).

_Note: there is also a [[ready to run image (26 Oct 2015) image| http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz]] available which is not always updated to the latest `GRCBoxServer` version but that will save you most of the configuration steps_

<!-- `$ wget http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz` -->

# Setting-up a Raspberry Pi

We assume that you are working as `root` (`$ sudo su -`). The RPI must have a connection to Internet via Ethernet.
Once installed the OS, please execute:

```
$ apt-get update
$ apt-get install git
```
## Installing the required packages and software

Compiling the GrcBoxServer requires various packages to be installed from the Debian repository.

First of all you need the version 8 of the Java JDK, so:
```
$ apt-get install openjdk-8-jdk
$ export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-armhf"
$ export PATH=$PATH:$JAVA_HOME/bin 
$ export JDK_HOME=$JAVA_HOME
```
(More infos on how to configure the correct version can be found [here](http://www.savagehomeautomation.com/raspi-jdk8).) 
<!-- maybe is not necessary $ sudo update-java-alternatives -s java-1.8.0-openjdk-armhf -->

Then you'll need to install the following packages:

> * ant
> * hostapd
> * dnsmasq
> * iptables-persistent
> * libdbus-java

This documentation has been validated using the following packages versions: Apache Ant(TM) v1.9.4, hostapd v2.3, Dnsmasq v2.72. 
Issues may be found for any other version of the software.
<!-- eliminado "ifplugd 0.28-19" -->

Then, you have to install the version 1.1.94 of the `network-manager` package, which, at the moment of this writing (April 19th, 2016) is in the _testing_ status. To do this you'll have to use [`apt-pinning`](https://wiki.debian.org/es/AptPreferences).
You have to configure the `/etc/apt/preferences` file with the following content:
```
Package: * 
Pin: release a=stable 
Pin-Priority: 900 

Package: * 
Pin: release o=Debian 
Pin-Priority: -10 
```
and insert at the top of the `/etc/apt/sources.list` file, the following content:
```
deb http://mirrordirector.raspbian.org/raspbian/ stable main contrib non-free rpi 
deb http://mirrordirector.raspbian.org/raspbian/ testing main contrib non-free rpi 
```

then execute:
```
$ aptitude update
$ aptitude install -t testing network-manager
```
The first option you'll be offered should be the proper one. Then you'll have to reboot.


Finally, you'll have to install the RockSaw library which is used to provide a MulticastProxy needed for MulticastRules. RockSaw is a simple API for performing network I/O with raw sockets in Java. To install the RockSaw library follow these steps:

```
$ wget https://www.savarese.com/downloads/rocksaw/rocksaw-1.1.0-src.tar.gz
$ tar -xzvpf rocksaw-1.1.0-src.tar.gz
$ cd rocksaw-1.1.0
$ ant compile.jni
$ cp lib/librocksaw.so /usr/lib/jni
```

Remember to check that the `java` environment variables (`JAVA_HOME; PATH; JDK_HOME`) are properly set. 
In case `www.savarese.com` is not working, a copy of the library is available in the `GrcBox/repository` folder.

## Compiling the GRCBox Server
Please read the "[[Getting the GRCBox code]]" section to obtain a copy of the source code. 
We still assume that you are working as `root`(`$ sudo su -`).

Now, with a terminal in the `GrcBox/GrcBoxServer` folder execute the following:
```
$ ant -f build.xml
$ ant -f exportJar.xml
```

Now you should have a `GrcBoxServer.jar` file in the root repository directory. 

<strong>NOTE:</strong> _There is an [[image available| http://www.grc.upv.es/software/grcbox/grcbox_jl20160318_8gb.img.zip]] prepared according to  all the preceding steps. Once installed, first execute a `git pull` in the GrcBox directory to get the latest update of the code._


## Configuring the GRCBoxServer

Before you can run a GRCBox some configuration must be done. 

1. First, follow the instructions in the "[[GRCBox network devices configuration]]" section.
1. Then, create the configuration file `config.json` in the running directory. There is an example `config.json` file available in the `GrcBox/repository` folder. It contains the following:

```
{  
   "@class" : "es.upv.grc.grcbox.server.GrcBoxConfig",  
   "innerInterfaces" : [ "wlan0" ],  
   "outerInterfaces" : [ "wlan1" ],  
   "debug" : false,  
   "keepAliveTime" : 100000  
}
```
Where:
```  
@class : _don't touch this line_
“innerInterfaces” : [ <a list of inner interfaces separated by a comma> “wlan0”],
“outerInterfaces” : [ <a list of outer interfaces separated by a comma> “wlan1”, “wlan2” ],
“keepAliveTime” : <time between keep alive signal from registered applications> TIMEINMILISECONS.
```
The server will only listen for requests from the inner interfaces.


# Running the GRCBoxServer
Once you have installed and configured all the dependencies you will be able to run the GRCBoxServer. Once the server is running, smartphones associated to your inner interface should be able to browse the Internet.
The server must be run as root. 

Execute it by doing:

```
$ java -jar GrcBoxServer.jar
```

<!-- LD_LIBRARY_PATH=/usr/lib/jni in front it seems that is not required -->

The server currently is quite verbose, next versions will allow to vary the amount of information printed. You'll get something similar to:
```
Jul 10, 2015 9:36:05 AM es.upv.grc.grcbox.server.GrcBoxServerApplication main
INFO: Working Directory = /root
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDevicesInfo
INFO: Processing interface lo
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDevicesInfo
INFO: Processing interface eth0
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDevicesInfo
INFO: Processing interface wlan0
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDeviceFromDbus
INFO: iface IP 134981824
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDevicesInfo
INFO: Processing interface wlan1
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager int2Ip
INFO: Long 134981824 to String
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.rulesdb.RulesDB initializeOutIface
INFO: Create routing table for Iface wlan1
ip rule add fwmark 7 table 7
Jul 10, 2015 9:36:10 AM es.upv.grc.grcbox.server.rulesdb.RulesDB initializeOutIface
INFO: Adding default routing rule for Iface  wlan1
ip route add table 7 default dev wlan1
Jul 10, 2015 9:36:11 AM org.restlet.engine.connector.NetServerHelper start
INFO: Starting the internal [HTTP/1.1] server on port 8080
```

The GRCBoxServer is designed to recognise changes on the interfaces, when an interface goes down it will be detected:

```
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager updateDevStatus
INFO: Device wlan1 has been updated
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.rulesdb.RulesDB removeOutIface
INFO: Remove nat rule from iptables 
-D POSTROUTING -o wlan1 -j MASQUERADE
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.rulesdb.RulesDB removeOutIface
INFO: Remove route from routing table 
ip route del default table 7
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.rulesdb.RulesDB removeOutIface
INFO: Remove routing table for Iface wlan1
ip rule del fwmark 7
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.rulesdb.RulesDB$IfaceManager interfaceChanged
INFO: Interface has changed wlan1
```
The interface will also be detected again when it comes up:
```
Jul 10, 2015 9:38:34 AM es.upv.grc.grcbox.server.rulesdb.RulesDB$IfaceManager interfaceChanged
INFO: Interface has changed wlan1
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager readDeviceFromDbus
INFO: iface IP 134981824
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager int2Ip
INFO: Long 134981824 to String
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.networkInterfaces.NetworkInterfaceManager updateDevStatus
INFO: Device wlan1 has been updated
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.rulesdb.RulesDB initializeOutIface
INFO: Create routing table for Iface wlan1
ip rule add fwmark 7 table 7
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.rulesdb.RulesDB initializeOutIface
INFO: Adding default routing rule for Iface  wlan1
ip route add table 7 default dev wlan1
Jul 10, 2015 9:39:43 AM es.upv.grc.grcbox.server.rulesdb.RulesDB$IfaceManager interfaceChanged
INFO: Interface has changed wlan1
```
If you are using a RaspberryPi with USB interface you recommend you to have as stable as possible configuration. The RaspberryPis tend to _lose_ interfaces :(.

## Starting the GRCBoxServer at startup
There are several solutions to run the GRCBoxServer at startup. One possibility id the script that you can find the in the `GrcBox/repository/`. Copy it in the `/root` directory and add it to the `/etc/rc.local/` file.
This file looks as follows:

```
#!/bin/sh
#
# Automatically start the GrcBoxServer
#
cd /root
LD_LIBRARY_PATH=/usr/lib/jni java -jar /root/GrcBoxServer.jar 1>/root/grcBoxServer.log  2>/root/grcBoxServer.err.log &
```

_OTHER OPTIONS_

```
# cat connectTestVANET 
#!/bin/bash
#
# Automatically try to connect to '' when WiFi is enabled
#
# the output of nmcli should be in English
LC_ALL=C
# loop for a while until NetworkManager is accepting commands
while [[ "$(nmcli -t -f NAME connection show --active)" != *"testVANET"* ]]
do
 nmcli con up testVANET ifname wlan1
 sleep 15
done

exit 0
```

```
# cat /etc/rc.local 
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

printf "Connecting to testVANET ad-hoc network"
/root/connectTestVANET &
printf "Launching the GrcBoxServer logging to /root/GrcBoxServer.log"
/root/runGrcBox &
exit 0
```