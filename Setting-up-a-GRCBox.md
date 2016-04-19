# Setting up your RPI2 device

Before running the GRCBox Server, some setting must be performed. Your RPI device must have multiple (i.e., more than 2) USB wireless (WiFi/LTE) adaptors, one of these MUST be a WiFi adaptor (see [[which wireless adaptors to use]]). You have to be careful that your USB wireless adaptors must be named consistently across reboots (i.e., device `wlan1` must always be the same device). 

This set-up can be done either [Manually](#manual-configuration) or using an [Install script](#install-script-configuration). 


<!-- section Install script configuration -->

## Install script configuration

To configure your GRCBox follow these steps:
* Boot up your Raspberry Pi <!-- with **no wifi dongle connected** to it.  -->
* Use the credentials `pi:raspberry` to log in. 
* Use `sudo su -` to get root credentials.
* Create a directory named `install-gbox` and cd there.

Now, the `InstallScript` script will create the required configuration files in the current running directory. Run it:

```
**$ /home/pi/GrcBox/GrcBoxServer/InstallScript**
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
After connecting all your wireless devices, wait a few seconds and press ENTER.

Then the script will now configure the hostapd daemon. First it will list your interfaces and ask you to select the inner interface, a ssid, and a channel for the inner network:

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
At this point, you can define the IP of your inner network or use the default value. You must enter the address network IP using the notation `<addr>/<mask>`.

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
Do you want to configure new ad-hoc network? (Y/n)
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
The last question will be repeated so you can configure as many Ad-hoc networks you want.

Once you have finished configuring your ad-hoc networks, the script will ask you if you want to copy the generated files and make the configuration permanent. The script will also backup original files in your current directory.


<!-- section Manual configuration -->
## Manual configuration

Beside having multiple (i.e., more than 2) USB wireless (WiFi/LTE) adaptors. [[Which wireless adaptors to use]]. You have to be careful that your USB wireless adaptors must be named consistently across reboots (i.e., device `wlan1` must always be the same device). 

You must:
1. Configure one of the USB wireless adaptors using `hostapd` to work as a WiFi access point.
1. IP-forwarding must be activated.
1. The reverse path filtering must be deactivated
1. The `dnsmasq` service must be running and configured to resolve `grcbox`  on the inner interface (/etc/hosts).
1. The `dnsmasq` service must also take care of dhcp requests.

<!-- 1. ¿¿¿¿If we want to be able to use SIP calls through the GRCBox we the kernel to load the nf_contrack_sip and nf_nat_sip.??? -->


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

## Where to go now

After the files have been copied, you can reboot your GRCBox and connect to your inner network with any device.

The image has been configure to auto load the modules required for VoIp, so now you can run [[The VoIP Call Example]]