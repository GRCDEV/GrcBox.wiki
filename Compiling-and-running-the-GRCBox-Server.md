This page explain how to compile and run the GRCBoxServer in your computer. This document assumes that you have got the code and read [[this|Getting-the-GRCBox-code]].

First we explain how you can compile the GrcBoxServer.jar and then how to run it in your computer.

There is a ready to run RaspberryPi image available. It is not always updated to the last GRCBoxServer.jar version but it will save you most the configuration steps. Go to the [[last section|https://github.com/GRCDEV/GrcBox/wiki/Compiling-and-running-the-GRCBox-Server.#ready-to-run-raspberry-pi-image]] to get information about it.

## Compiling the GRCBox Server
### Dependencies
Compiling the GrcBoxServer requires the following packages from the Debian repository:

> * lib-dbus-java
> * network-manager
> * ant
> * hostapd
> * dnsmasq
> * iptables-persistent



To compile the GrcBoxServer simply open a terminal at /GrcBoxServer and compile it using ant:
```
$ant -f exportJar.xml
```
Now you have a GrcBoxServer.jar file in the root repository directory. You can copy it to your RaspberryPi but before you can run it, there are some step you must do.

## Before running the GRCBox Server

* You need a node with multiple wireless interfaces.

* Your usb wireless interfaces must be named consistently across reboots.

* One of the interfaces must be configured using hostapd to provide a wireless access point.

* Ip forwarding must be activated.

* The reverse path filtering must be deactivated

* The dnsmasq service must be running and configured to resolve “grcbox” the public ip on the inner interface (/etc/hosts).

* The dnsmasq service also takes care of dhcp requests.

* Need to install librocksaw (included in GRCBox repository).

* If we want to be able to use SIP calls through the GRCBox we the kernel to load the nf_contrack_sip and nf_nat_sip.

## Software Version

This documentation has been validated on Debian “jessie/sid” using the following packages:

> * hostapd 2.2

> * Dnsmasq 2.71

> * ifplugd 0.28-19

> * network-manager 0.9.10

Both, this document as well as the GrcBox may not be valid for any other version of the software.

## Auto-configuring your node
In `/GrcBoxServer/` there is a script called `InstallScript` this script will help with the configuration. The script will create the required configuration files in your current running directory.

Connect **all your wireless interfaces** to your node and run it with:

```
$./InstallScript
_______________________________________________________________________________
* This is the GRCBox installation script.                                     *
* This script will guide you through the GrcBox configuration.                *

#############################################################################
## By default it creates configuration files in the local directory.
## Use -P to store configuration files and change the system 
## configuration.
#############################################################################

It will cover the following steps:
1) Detect your USB WiFi dongles and assign them permanent names
2) Give a new SSID to your GrcBox's inner network and configure the hostapd
daemon with the default connfiguration
3) Assign a static IP address to your inner interface and configure dnsmasq to
resolve the name grcbox to that address
4) Check the RockSaw  Library installation
5) Configure an Ad-Hoc network with static IP addressing and channel
6) Create a runGrcBox script and add it to the rc.local script
7) Check and activate IP routing
Detecting your wifi cards. Please connect the wifi dongles...
Press ENTER to start:
```
After pressing ENTER, the script will show your first wireless card and ask for a static interface.

```
Naming your WiFi cards
CARD 0
	 Iface: wlan4, Type: wifi,
    	 Vendor: Cisco-Linksys LLC, MAC: 00:1E:E5:DF:47:DA
Enter the new name for this card:(wlan0)

Default name given:wlan0
```
Then the script will configure the hostapd daemon. First it will list your recently named interfaces and ask you to select the inner interface, a ssid, :

```
Which interface should be your inner interface?
0)wlan0
1)wlan1
Select inner interface(0-1):
0
Write a ssid
GrcBox2
Write a channel
1
Configuring hostapd for interface  wlan0
```
The next step is to configure the network and the DNSmasq daemon:

```
Configuring hostapd for interface  wlan0
Configuring network and DNSmasq daemon
Introduce the network IP address/mask:(192.168.42.0/24)
```
Then it will check the existence of the RockShaw library:
```
Checking RockSaw Library installation...
librocksaw.so not found. Check your RockSaw library installation.
Press ENTER to continue
```
Then it will check if the IP routing has been configured
```
Checking Ip routing configuration
Ip Routing has not been properly configured
Add the following lines to your /etc/sysctl.conf file
net.ipv4.conf.default.rp_filter=0
net.ipv4.conf.all.rp_filter=0
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
```
In case the IP routing is not properly configured it will show you the options you should add to your sysctl.conf file.

Finally, it will ask you if you want to configure an ad-hoc network:
```
Do you want to configure an ad-hoc network? (Y/n)
Y
Configure an Ad-Hoc network
Which interface should be your Ad-hoc interface?
0)wlan1
Select the ad-hoc interface(0-0):
0
Configuring ad-hoc networking for interface  wlan1
Write the SSID of your Ad-Hoc Network:
GRCBoxAdHoc          
Write the IP of your ad-hoc interface.
Remember this IP must be unique into the network.
192.168.47.2
Which band should be used? ("bg" or "a")
a
Which channel should be used?
34
```
If everything went properly, the script should have been created 5 configuration files
```
$ ls -1
10-networkIfaces.rules
GRCBoxAdHoc
dnsmasq.conf
hostapd.conf
interfaces.new
```
Now you only have to move those files to their locations:
```
$ mv 10-networkIfaces.rules /etc/udev/rules.d/
$ mv GRCBoxAdHoc /etc/NetworkManager/system-connections/
$ mv dnsmasq.conf /etc/
$ mv hostapd.conf /etc/hostapd/
$ mv interfaces.new /etc/network/interfaces
```
Now you can go to the Running section.

## Manual Configuration
If you prefer to configure your node manually follow this section.

### HostApd Configuration
The hostapd file configuration is located in /etc/hostapd/hostapd.conf. Currently, we have configured the GrcBox access point to run without security. We only need to configure the ssid, the working channel, the max number of stations, and the inner interface. The configuration file looks as follows:
```
interface=wlan0
logger_syslog=-1
logger_syslog_level=2
logger_stdout=-1
logger_stdout_level=2
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
ssid=GrcBox
country_code=ES
hw_mode=g
channel=1
max_num_sta=5
```
### Network Configuration

While the outer interfaces are managed by the network manager daemon, the inner interface must be configured in the /etc/network/interfaces file.

```
allow-hotplug wlan0 #This line will start hostapd whenever the interface is detected.
iface wlan0 inet static
    hostapd /etc/hostapd/hostapd.conf
    address 192.168.44.1
    netmask 255.255.255.0
```

### DNSMasq Configuration

The dnsmasq daemon is in charge of DHCP and DNS requests. It is configured in /etc/dnsmasq.conf. In this file we only need to modify the dhcp range variable at line 157 which must match the public IP of the inner interface and the interface. Concerning the dns system, we also need to add a line on the /etc/hosts file to resolve the name “grcbox” to the public IP of the inner interface.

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
To make this configurations permanents we need to modify the file /etc/sysctl.conf.

```
net.ipv4.conf.default.rp_filter=0
net.ipv4.conf.all.rp_filter=0
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
```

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

# Running and Configuring the GRCBoxServer
Once you have installed and configures all the dependencies you will be able to run the GRCBoxServer, but first you need to configure it.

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

# Ready to Run Raspberry Pi image
You can download a ready-to-run raspberry Pi disk image from here: http://www.grc.upv.es/software/grcbox/GrcBoxTestVANET.img.gz

Uncompress and copy it to your SD using dd. When installed in a raspberry pi with 2 wifi interfaces, it will create a network called GrcBoxX (where * is a number) and connect to an ad-hoc network called “testVANET” with the second interface. It will also started the GrcBoxServer listening on the wlan0 interface.

You can configure the name of the network editing /etc/hostapd/hostapd.conf before running your RPi. If you are oing to install the same image in several RPis to get an ad-hoc network, remember to change the IP of the wlan1 interface editing the file located in /etc/NetworkManager/system-connections/testVANET.
