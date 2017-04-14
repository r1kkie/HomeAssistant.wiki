1. Run apt-get update
```
sudo apt-get update
```
2. Install samba
```
Sudo apt-get install samba
```
3. Open samba config in nano
```
sudo nano /etc/samba/smb.conf
```
3. Remove existing config by pressing and holding "ctrl+k"
4. Paste the following config
```
Configuration:
[global]
netbios name = RP2
server string = The Pi File Center
workgroup = WORKGROUP
hosts allow =
socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=65536 SO_SNDBUF=65536
remote announce =
remote browse sync =

[HOMEPI]
path = /home/pi
comment = No comment
browsable = yes
read only = no
valid users =
writable = yes
guest ok = yes
public = yes
create mask = 0777
directory mask = 0777
force user = root
force create mode = 0777
force directory mode = 0777
hosts allow =

[HOME ASSISTANT]
path = /home/homeassistant/.homeassistant/
comment = No comment
browsable = yes
read only = no
valid users =
writable = yes
guest ok = yes
public = yes
create mask = 0777
directory mask = 0777
force user = root
force create mode = 0777
force directory mode = 0777
hosts allow =
```

4.Ctrl + X to save and exit
5. Set up a user and password for samba share
```
share: sudo smbpasswd -a pi
```
6. Restart samba
```
sudo service smbd restart
```