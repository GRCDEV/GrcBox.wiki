## Download it
Download a ready to run [[RaspberryPi2 image| http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz]]: 

`$ wget http://www.grc.upv.es/software/grcbox/GRCBoxImage-20152610.img.tar.gz`

## Write it to your sd card
Plug in a 8GB SD card on your card reader and write it using dd:
```
$ sudo dd if=./GrcBoxImage-GrcBoxImage-20152610.img bs=2M of=/dev/sdX
```
When it finishes your SD card will be ready to plug it into your Raspberry Pi 2.


