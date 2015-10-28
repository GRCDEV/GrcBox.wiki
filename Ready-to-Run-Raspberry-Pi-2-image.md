## Download it
Download a ready to run [[RaspberryPi2 image| http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz]]: 

`$ wget http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz`

## Write it to your sd card
Plug in a 8GB SD card on your card reader and write it using dd:
```
$ sudo dd if=./GrcBoxImage-GrcBoxImage-20152610.img bs=2M of=/dev/sdX
```
When it finishes your SD card will be ready to plug it into your Raspberry Pi 2.

## Configure it
To configure your GRCBox follow these steps:

* Boot up your Raspberry Pi with **no wifi dongle connected** to it. 
* Use the credentials `pi:raspberry` to log in. 
* Use `sudo su -` to get root credentials.
* In `/root` there is a script called `InstallScript` this script will help with the configuration. The script will create the required configuration files in the current running directory. Run it with `./InstallScript`

### Configuration script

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
After connecting all your wireless devices press ENTER.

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

After the files have been copied, you can reboot your GRCBox and connect to your inner network with any device.

## Where to go now
The image has been configure to auto load the modules required for VoIp, so now you can run [[The VoIP Call Example]]