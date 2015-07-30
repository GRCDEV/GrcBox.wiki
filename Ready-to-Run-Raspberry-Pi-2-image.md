### Download it
Download a ready to run RaspberryPi2 image: 

`$ wget http://www.grc.upv.es/software/grcbox/GrcBoxImage-30072015.img.gz`

## Check it
You can check the integrity of the file using the md5 sum attached to it:
```
$ wget http://www.grc.upv.es/software/grcbox/GrcBoxImage-30072015.img.gz.md5sum
$ md5sum -c GrcBoxImage-30072015.img.gz.md5sum 
GrcBoxImage-30072015.img.gz: OK
```
## Write it
Plug a 8GB SD card on your card reader and write it using dd:
```
$ sudo dd if=./GrcBoxImage-30072015.img bs=2M of=/dev/sdX
```
When it finishes your SD card will be ready to plug it into your Raspberry Pi 2.

## Configure it
You are almost there and your GRCBox is almost ready, but there are some files you need to adapt to your environment. Remember to:

* Configure the mac address of your interfaces at /etc/udev/rules.d/
* Configure your own ad-hoc network if you want it.

[This page](https://github.com/GRCDEV/GrcBox/wiki/Compiling-and-running-the-GRCBox-Server) can help you.

The image has been configure to auto load the modules required for VoIp, so now you can run [[The VoIP Call Example]]