Download PuTTy and install

Follow steps on https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-putty/ to generate a public key and private key.

Save the private key on your harddrive.

Copy the text in the Public key box from PuTTy keygen:
![](https://i.imgur.com/B2o3cjz.png)

Create a new text document and paste the public key in it and save and name it authorized_keys, remove the file-ending.

Close PuTTy key generator.

Place your aythorized_keys file in your root folder of resin-boot on your sd-card running hassio.

Put back the sd card in your pie.

Open PuTTy,

Type in your ip adress of your pie and port number 22222.

Under Connection - SSH - Auth brows for your private key file.
![](https://devops.profitbricks.com/static/img/tutorials/linux/putty_ssh_auth.png)

Press open and you will be asked to login, type in root. No password needed.

Your are now SSH:ed as host.

Links:
https://developers.home-assistant.io/docs/en/hassio_debugging.html
https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-putty/






