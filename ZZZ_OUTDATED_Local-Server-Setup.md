

### Create Virtual Host
You'll need to set up a virtual host to be able to run the server locally on your machine. Apache comes with a default file for this, so we'll just copy it and modify it for our purposes. Run the command `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/hwserver.local.conf`.

In order to edit this new file, you'll have to open it with root permission. (I just used `gedit`, but you can use any editor of your choice, like `nano` or `subl`): `sudo gedit /etc/apache2/sites-available/hwserver.local.conf`

At the top of the file, locate the line `ServerAdmin webmaster@localhost`. Underneath this, add the following lines:
```
ServerName hwserver.local
ServerAlias www.server.local
```
Now, just below that where it says DocumentRoot, change the `/var/www` to your `[path_to_hwserver]/public`.

Below that, insert the following lines:
```
<Directory [path_to_hwserver]/public>
  Order allow,deny
  Allow from all
  Require all granted
</Directory>
```
IMPORTANT: Make sure there is NO SPACE between `allow,deny`.

When you're finished, save and close the file.

### Enable the Virtual Host File
Now that we've created this new virtual host, we need to enable Apache to use it, and then restart Apache. Run the following commands:
```
sudo a2ensite hwserver.local.conf
```
```
sudo service apache2 restart
```
If you see this message after restarting:
```
* Restarting web server apache2
 AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1. Set the 'ServerName' directive globally to suppress this message
```
that is perfectly normal, and doesn't have any impact on our site. If you see any other errors here, however, go back and make sure you did all the previous steps correctly.

### Edit Local Hosts File
Open up the `/etc/hosts` file (`sudo gedit /etc/hosts`) and add the following line:
```
127.0.0.1 hwserver.local
```
Save and close the file.


