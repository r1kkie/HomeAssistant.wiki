Install Samba (File share)
1. Start bye typing
`Sudo apt-get install samba`
2. Edit the smb.conf file
`sudo nano /etc/samba/smb.conf`
3. Use ctrl+k to clear all
4. Paste the following config:
Configuration:
[global]
netbios name = RP2
server string = The Pi File Center
workgroup = WORKGROUP
hosts allow =
socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=65536 SO_SNDBUF=65536
remote announce =
remote browse sync =
5. Save and exit with
ctrl + X, Y, enter