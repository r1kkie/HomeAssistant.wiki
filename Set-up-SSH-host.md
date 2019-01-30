Download PuTTy and install

Follow steps on https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-putty/ to generate a public key and private key.

Save the private key on your harddrive.

Copy the text in the Public key box from PuTTy keygen:
![](https://i.imgur.com/B2o3cjz.png)

Create a new text document and paste the public key in it and save and name it authorized_keys, remove the file-ending.

Close PuTTy key generator.

**ResinOS**
Place your authorized_keys file in your root folder of resin-boot on your sd-card running hassio.

Put back the sd card in your pie.

**HassOS**
Use a USB drive formatted with FAT, ext4, or NTFS and name it CONFIG (case sensitive). Create an authorized_keys file containing your public key, and place it in the root of the USB drive. From the UI, navigate to the hass.io system page and choose "Import from USB". Alternatively, the file will be imported from the USB when the hass.io device is rebooted.
Open PuTTy,

Type in your ip adress of your pie and port number 22222.

Under Connection - SSH - Auth brows for your private key file.
![](https://devops.profitbricks.com/static/img/tutorials/linux/putty_ssh_auth.png)

Press open and you will be asked to login, type in root. No password needed.

**ResinOS**
Your are now SSH:ed as host.

**HassOS**
Type "Login" (Or something similar) to get access to the host. There is a small text under the Hassio logo for that information.

Links:
https://developers.home-assistant.io/docs/en/hassio_debugging.html
https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-putty/






