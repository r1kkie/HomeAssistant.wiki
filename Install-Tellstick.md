1. Add the following to the repositoriet for telldus
```
sudo sh -c 'echo "deb http://download.telldus.com/debian/ stable main" >> /etc/apt/sources.list'
```
2. Add the following key
```
sudo apt-key adv --fetch-keys http://download.telldus.se/debian/telldus-public.key
```
3. Update pakageinfo
```
sudo apt-get update
```
4. Install telldus and the drivers
```
sudo apt-get install -y telldus-core libftdi1
```
5. Check if the PI finds the tellstick by running
```
lsusb
```
6. Control that the telldus-deamin is startad
```
/etc/init.d/telldusd status
```
7. Check that the drivers is loaded
```
lsmod
```
8. Edit the tellstick.conf file
```
sudo nano /etc/tellstick.conf
```
```
user = "nobody"
group = "plugdev"
deviceNode = "/dev/tellstick"
ignoreControllerConfirmation = "false"
device {
  id = 1
  name = "Blind - Left"
  controller = 0
  protocol = "hasta"
  model = "selflearningv2:rollertrol"
  parameters {
    # devices = ""
    house = "39657"
    unit = "1"
    # code = ""
    # system = ""
    # units = ""
    # fade = ""
  }
}
device {
  id = 2
  name = "Blind - Right"
  controller = 0
  protocol = "hasta"
  model = "selflearningv2:rollertrol"
  parameters {
    # devices = ""
    house = "39657"
    unit = "2"
    # code = ""
    # system = ""
    # units = ""
    # fade = ""
  }
}
controller {
  id = 1
  # name = ""
  type = 1
  serial = "A703AJW6"
}

```
9. Restart telldus
```
sudo /etc/init.d/telldusd restart
```