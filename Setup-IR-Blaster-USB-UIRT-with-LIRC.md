1. Install Lirc
```
sudo apt-get install lirc
```

2.Find out if the RPi finds the UIRT with:
```
dmesg | grep -i usb
```
Look for something like:
```
15.045911] usb 1-2: FTDI USB Serial Device converter now attached to ttyUSB0
```
Note ttyUSB0

3. Change the configuration file for lirc
```
sudo nano /etc/lirc/hardware.conf
```
Change LIRCD_ARGS="" till `LIRC_ARGS="-d /dev/ttyUSB0"`
Change LOAD_MODULES till `false`
Change DRIVER till `uirt2_raw`
Ctrl + X -> Y to save and exit

4. Test so the UIRT is working with
```
mode2 --driver=uirt2_raw --device=/dev/ttyUSB0
```
Push a button on your remote and a code like this will be generated:
```
space 70500
pulse 950
space 750
pulse 1800
space 1650
pulse 950
space 750
pulse 950
```
There will also be some error messages but thats okey as long as you get the code after

5. Add the remotes you want
```
sudo nano /etc/lirc/lircd.conf
```
Ctrl + X, Y, enter to save and exit