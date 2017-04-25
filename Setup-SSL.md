NEEDS TO BE UPDATED!!!!

SSL:
1. Set up port forwarding of port 443 and port 80 (external and internal source/target port) to your VM

2. Run following command
```
git clone https://github.com/letsencrypt/letsencrypt
```
3. Navigate to letsencrypt folder 
```
cd letsencrypt
```
Paste the following command, change email and adress
```
./letsencrypt-auto certonly --email youremail@address.com -d example.duckdns.org
```

On the "how would you like to authenticate with the Let's Encrypt CA?" page select 2 Automatically use a temporary webserver (standalone)

4. Remove the port forwards setup eariler, and set port 443 to forward to port 8123 on in your router settings.

5. Run the following command:
```
sudo chmod -R 777 /etc/letsencrypt
```

6. add the following to your configuration.yaml file
```
http:
  api_password: !secret api_password
  ssl_certificate: !secret ssl_certificate
  ssl_key: !secret ssl_key
```
7. In the share for home assistans, create a new filed called secrets.yaml

8. Add the following information to your secrets.yaml file, set a password and enter the links to the SSL cert/key you created in the previous task
```
#HTTP webpage
api_password: chooseapassword
ssl_certificate: '/etc/letsencrypt/live/domain.com/fullchain.pem'
ssl_key: '/etc/letsencrypt/live/domain.com/privkey.pem'
save the file and reboot the VM
```
Now you should be able to browse to https://yourdomain.com and receive a login prompt.