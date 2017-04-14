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
9. Restart telldus
```
sudo /etc/init.d/telldusd restart
```