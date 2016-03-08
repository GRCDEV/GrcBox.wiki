This page explains how to compile and run the GRCBoxServer in your RPI2 device. The installation instruction are based on a [RASPBERRY PI 2 model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) with a [Raspbian Jessie **Lite**](https://www.raspberrypi.org/downloads/raspbian/) Release date: 2016-02-26 installed.
We use a 8 GB SD card, so before installing anything is better to expand the available filesystem to the maximum (`sudo raspi-config => Expand Filesystem`).

Remember that there is a ready to run _image_ available. It is not always updated to the latest `GRCBoxServer.jar` version but it will save you most of the configuration steps. Go to the "[[Ready to Run Raspberry Pi 2 image]]" section to get information about it.

## Installing the required software

Compiling the GrcBoxServer requires various packages to be installed (`sudo apt-get install ...`) from the Debian repository.

First of all you need the version 8 of the Java JDK, so:
```
$ sudo apt-get install openjdk-8-jdk
```
Infos on how to configure the correct version can be found [here](http://www.savagehomeautomation.com/raspi-jdk8). Something similar to
```
$ sudo update-java-alternatives -s jdk-8-oracle-arm32-vfp-hflt 
$ export JAVA_HOME="/usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt"
$ export PATH=$PATH:$JAVA_HOME/bin 
$ export JDK_HOME = $JAVA_HOME_
```
should work.

Then you'll need:

> * ant
> * hostapd
> * dnsmasq
> * iptables-persistent
> * libdbus-java

This documentation has been validated using a Raspbian GNU/Linux 8 (jessie) (Release date: 2016-02-26 ), using the following packages versions: Apache Ant(TM) v1.9.4, hostapd v2.3, Dnsmasq v2.72, <!-- ifplugd 0.28-19 -->Both, this document as well as the GrcBox may not be valid for any other version of the software.


Finally, you'll have to install the version 1.1.9 of the `network-manager` package, which, at the moment of this writing (March 8th, 2016) is in the _testing_ status. To do this you'll have to use [`apt-pinning`](https://wiki.debian.org/es/AptPreferences).
You have to configure the `/etc/apt/preferences` file with the following content:
```
Package: * 
Pin: release a=stable 
Pin-Priority: 900 

Package: * 
Pin: release o=Debian 
Pin-Priority: -10 
```
and the `/etc/apt/sources.list` file with the following content:
```
deb http://mirrordirector.raspbian.org/raspbian/ stable main contrib non-free rpi 
deb http://mirrordirector.raspbian.org/raspbian/ testing main contrib non-free rpi 
```

then execute:
```
$ sudo aptitude update
$ sudo aptitude install -t testing network-manager
```
The first option should be the proper one.

### Installing RockSaw Library
The RockSaw library is used to provide a MulticastProxy needed for MulticastRules. To install the RockSaw library follow these steps:

```
$ wget https://www.savarese.com/downloads/rocksaw/rocksaw-1.1.0-src.tar.gz #Download it from https://www.savarese.com/software/rocksaw/
$ tar -xzvpf rocksaw-1.1.0-src.tar.gz #Uncompress
$ cd rocksaw-1.1.0-src
$ ant compile.jni #Compile jni code, jar is already included in GrcBoxServer.jar
$ sudo cp lib/librocksaw.so /usr/lib/jni #copy the jni library to our path
```


## Compiling the GRCBox Server
This document assumes that you got the code and read the "[[Getting the GRCBox code]]" section.

Now, with a terminal at the `GrcBoxServer` folder execute the following:
```
$ ant -f build.xml
$ ant -f exportJar.xml
```

Now you should have a `GrcBoxServer.jar` file in the root repository directory. 

## Setting up your RPI2 device

Before running the GRCBox Server, there are some steps you must perform.

1. Your RPI2 device must have multiple (i.e., more than 2) USB wireless (WiFi/LTE) adaptors. [[Which wireless adaptors to use]].
1. Your USB wireless adaptors must be named consistently across reboots. **¿¿HOW??**
1. One of the USB wireless adaptors must be configured using `hostapd` to work as a WiFi access point.
1. IP-forwarding must be activated.
1. The reverse path filtering must be deactivated
1. The `dnsmasq` service must be running and configured to resolve “grcbox” **¿¿the public ip??** on the inner interface (/etc/hosts).
1. The `dnsmasq` service must also take care of dhcp requests.
1. You need to install the `librocksaw` (included in GRCBox repository .\lib).
1. ¿¿¿¿If we want to be able to use SIP calls through the GRCBox we the kernel to load the nf_contrack_sip and nf_nat_sip.???


## Configuring the dependencies

### HostApd Configuration
The hostapd file configuration is located in `/etc/hostapd/hostapd.conf`. Currently, we have configured the GRCBox access point to run without authentication. We only need to configure the ssid, the working channel, the max number of stations, and the inner interface. The configuration file looks as follows:
```
interface=wlan0
logger_syslog=-1
logger_syslog_level=2
logger_stdout=-1
logger_stdout_level=2
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
ssid=grcbox
country_code=ES
hw_mode=g
channel=1
max_num_sta=5
```
### Network Configuration

While the outer interfaces are managed by the network manager daemon, the inner interface must be configured in the `/etc/network/interfaces` file.

```
allow-hotplug wlan0 #This line will start hostapd whenever the interface is detected.
iface wlan0 inet static
    hostapd /etc/hostapd/hostapd.conf
    address 192.168.44.1
    netmask 255.255.255.0
```

### DNSMasq Configuration

The `dnsmasq` daemon is in charge of DHCP and DNS requests. It is configured in `/etc/dnsmasq.conf`. In this file we only need to modify the DHCP range variable at line 157 which must match the public IP of the inner interface and **¿¿the interface??**. Concerning the DNS system, we also need to add a line on the /etc/hosts file to resolve the name “grcbox” to the public IP of the inner interface.

```
#dnsmasq.conf
domain-needed
interface=wlan0
dhcp-range=192.168.44.50,192.168.44.55,12h
```

```
#/etc/hosts
#add a new line
192.168.44.1 grcbox
```

### Ip Forwarding and Reverse Path filtering
To make this configurations permanent we need to modify the file /etc/sysctl.conf.

```
net.ipv4.conf.default.rp_filter=0
net.ipv4.conf.all.rp_filter=0
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
```

Now you should be able to run the GrcBox.



<!-- comment -->
## Running and Configuring the GRCBoxServer
Once you have installed and configured all the dependencies you will be able to run the GRCBoxServer, but first you need to configure it.

##Configuring the GRCBoxServer
A configuration file called config.json must be present in the running directory. Since Json does not support comments this page is the only documentation for that file. An example `config.json` file is in the repository.

```
{  
   "@class" : "es.upv.grc.grcbox.server.GrcBoxConfig",  
   "innerInterfaces" : [ "wlan0" ],  
   "outerInterfaces" : [ "wlan1", "wlan2" ],  
   "debug" : false,  
   "keepAliveTime" : 100000  
}
```
Where:
```  
@class :don't touch this line
“innerInterfaces” : [ <a list of inner interfaces separated by a comma> “wlan0”],
“outerInterfaces” : [ <a list of outer interfaces separated by a comma> “wlan1”, “wlan2” ],
“keepAliveTime” : <time between keep alive signal from registered applications> TIMEINMILISECONS.
```
The server will only listen for requests from the inner interfaces.

## Running the GRCBoxServer

The server must be run as root. Once the server is running smartphones associated to your AP must be able to browse the Internet.

To run the server we need to load the JNI library to our path. Try to run it:

```
# LD_LIBRARY_PATH=/usr/lib/jni java -jar /root/GrcBoxServer.jar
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

The server currently is quite verbose. We are working on suppressing most of the output in future releases.

The GRCBoxServer is designed to recognize changes on the interfaces, when an interface goes down it will be detected:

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
there are several solutions to run the GRCBoxServer at startup. We have chosen to create an script in the `/root` directory and add it to the `etc/rc.local/` file. both files look as following:

```
# cat runGrcBox 
#!/bin/sh
#
# Automatically start the GrcBoxServer
#
cd /root
LD_LIBRARY_PATH=/usr/lib/jni java -jar /root/GrcBoxServer.jar 1>/root/grcBoxServer.log  2>/root/grcBoxServer.err.log &
```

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
