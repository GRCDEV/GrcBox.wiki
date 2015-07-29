This page explain how to compile and run the GRCBoxServer in your computer. This document assumes that you have got the code and read [Getting-the-GRCBox-code].

First we explain how you can compile the GrcBoxServer.jar and then how to run it in your computer.

### Dependencies
Compiling the GrcBoxServer requires the following packages from the Debian repository:

> * lib-dbus-java

> * ant

## Compiling the GRCBox Server
To compile the GrcBoxServer simply open a terminal at /GrcBoxServer and compile it using ant:
```
$ant -f exportJar.xml
```

## Before running the GRCBox Server

* You need a node with multiple wireless interfaces.

* One of the interfaces must be configured using hostapd to provide a wireless access point.

* Ip forwarding must be activated.

* The reverse path filtering must be deactivated

* The dnsmasq service must be running and configured to resolve “grcbox” the public ip on the inner interface (/etc/hosts).

* The dnsmasq service also takes care of dhcp requests.

* Need to install librocksaw (included in GRCBox repository).

## Software Version

This documentation has been validated on Debian “jessie/sid” using the following packages:

> * hostapd 2.2

> * Dnsmasq 2.71

> * ifplugd 0.28-19

> * network-manager 0.9.10

Both, this document as well as the GrcBox may not be valid for any other version of the software.

### HostApd Configuration

The hostapd file configuration is located in /etc/hostapd/hostapd.conf. Currently, we have configured the GrcBox access point to run without security. We only need to configure the ssid, the working channel, the max number of stations, and the inner interface. The configuration file looks as follows:

`interface=wlan0`
`logger_syslog=-1`
`logger_syslog_level=2`
`logger_stdout=-1`
`logger_stdout_level=2`
`ctrl_interface=/var/run/hostapd`
`ctrl_interface_group=0`
`ssid=GrcBox`
`country_code=FI`
`hw_mode=g`
`channel=1`
`max_num_sta=5`

### Network Configuration

While the outer interfaces are managed by the network manager daemon, the inner interface must be configured in the /etc/network/interfaces file.

`allow-hotplug wlan0 #This line will start hostapd whenever the interface is detected.`
`iface wlan0 inet static`
        `hostapd /etc/hostapd/hostapd.conf`
        `address 192.168.44.1`
        `netmask 255.255.255.0`

### DNSMasq Configuration

The dnsmasq daemon is in charge of DHCP and DNS requests. It is configured in /etc/dnsmasq.conf. In this file we only need to modify the dhcp range variable at line 157 which must match the public IP of the inner interface and the interface. Concerning the dns system, we also need to add a line on the /etc/hosts file to resolve the name “grcbox” to the public IP of the inner interface.

```
`#dnsmasq.conf`
`domain-needed`
`interface=wlan0`
`dhcp-range=192.168.44.50,192.168.44.55,12h`
```

```
#/etc/hosts
#add a new line
192.168.44.1 grcbox
```

### Ip Forwarding and Reverse Path filtering
To make this configurations permanents we need to modify the file /etc/sysctl.conf.

`net.ipv4.conf.default.rp_filter=0`
`net.ipv4.conf.all.rp_filter=0`
`net.ipv4.ip_forward=1`
`net.ipv6.conf.all.forwarding=1`

### Installing RockSaw Library

The RockSaw library is used to provide a MulticastProxy needed for MulticastRules. To install the RockSaw library follow these steps:

```
$ wget https://www.savarese.com/downloads/rocksaw/rocksaw-1.1.0-src.tar.gz #Download it from https://www.savarese.com/software/rocksaw/
$ tar -xzvpf rocksaw-1.1.0-src.tar.gz #Uncompress
$ export JDK_HOME="/usr/lib/jvm/jdk-8-oracle-arm-vfp-hflt" #Define your JDK_HOME according to your system
$ cd rocksaw-1.1.0-src
$ ant compile.jni #Compile jni code, jar is already included in GrcBoxServer.jar
$ sudo cp lib/librocksaw.so /usr/lib/jni #copy the jni library to our path
```
Now you should be able to run the GrcBox.

# Ready to Run Raspberry Pi image
You can download a ready-to-run raspberry Pi disk image from here: http://www.grc.upv.es/software/grcbox/GrcBoxTestVANET.img.gz

Uncompress and copy it to your SD using dd. When installed in a raspberry pi with 2 wifi interfaces, it will create a network called GrcBoxX (where * is a number) and connect to an ad-hoc network called “testVANET” with the second interface. It will also started the GrcBoxServer listening on the wlan0 interface.

You can configure the name of the network editing /etc/hostapd/hostapd.conf before running your RPi. If you are oing to install the same image in several RPis to get an ad-hoc network, remember to change the IP of the wlan1 interface editing the file located in /etc/NetworkManager/system-connections/testVANET.

# Configuration of the GRCBox service

A configuration file called config.json must be present in the running directory. Since Json does not support comments this page is the only documentation for that file.

```
{  
   "@class" : "es.upv.grc.grcbox.server.GrcBoxConfig",  
   "innerInterfaces" : [ "eth1" ],  
   "outerInterfaces" : [ "eth0", "wlan0" ],  
   "debug" : true,  
   "keepAliveTime" : 100000  
}
```
```  
@class :don't touch this line
“innerInterfaces” : [ <a list of inner interfaces separated by a comma> “wlan0”],
“outerInterfaces” : [ <a list of outer interfaces separated by a comma> “wlan1”, “wlan2” ],
“keepAliveTime” : <time between keep alive signal from registered applications> TIMEINMILISECONS.
```
The server will only listen for requests from the inner interfaces.

The server must be run as root. Once the server is running smartphones associated to your AP must be able to browse the Internet.

To run the server we need to load the JNI library to our path:

`# LD_LIBRARY_PATH=/usr/lib/jni java -jar GrcBoxServer.jar`
## Configuration of the GRCBox service

A configuration file called config.json must be present in the running directory. Since Json does not support comments this page is the only documentation for that file.

```
{  
   "@class" : "es.upv.grc.grcbox.server.GrcBoxConfig",  
   "innerInterfaces" : [ "eth1" ],  
   "outerInterfaces" : [ "eth0", "wlan0" ],  
   "debug" : true,  
   "keepAliveTime" : 100000  
}
```
```  
@class :don't touch this line
“innerInterfaces” : [ <a list of inner interfaces separated by a comma> “wlan0”],
“outerInterfaces” : [ <a list of outer interfaces separated by a comma> “wlan1”, “wlan2” ],
“keepAliveTime” : <time between keep alive signal from registered applications> TIMEINMILISECONS.
```
The server will only listen for requests from the inner interfaces.

The server must be run as root. Once the server is running smartphones associated to your AP must be able to browse the Internet.

To run the server we need to load the JNI library to our path:

`# LD_LIBRARY_PATH=/usr/lib/jni java -jar GrcBoxServer.jar`