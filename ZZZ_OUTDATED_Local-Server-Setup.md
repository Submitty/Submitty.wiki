NOTE: This guide assumes you have already completed the setup as described in the [Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Setup) wiki.

This wiki is written assuming you are using Ubuntu 14.04.

Before you begin, identify the FULL PATH to the folder where you ran the setup script (it will probably be something like this: `/home/[your name]/hwserver`.) Anywhere in these instructions where `[path_to_hwserver]` is referenced, replace it with your own path.

### Install Apache and PHP
If you haven't already, make sure you install Apache: `sudo apt-get install apache2`

Also, if you don't have PHP installed, go ahead and install that as well: `sudo apt-get install php5`

### Set Up Permissions
You'll need to make sure that the folders storing the site content can be accessed and/or modified. To ensure this, run the following commands:
```
sudo chown -R $USER:$USER [path_to_hwserver]/public
```
```
sudo chmod -R 755 [path_to_hwserver]
```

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

### Seeing if it Works
Assuming you've done everything correctly, you should now be able to go to your browser and type in the following address: `http://hwserver.local/?course=csci1200`. If it prompts you for login credentials, great! It's working. Use your RCS ID and password to get in. You should then see the CSCI1200 homework submission page.

In order to allow the page to unzip the submitted files and save them in the submissions folder, you need to give Apache permissions to the folder. `www-data` is the user that Apache uses, so run the command `sudo chown www-data
[path-to-hwserver]/courses/s15/csci1200/submissions`.

Now create a new group called `everyone` using `sudo groupadd everyone`. If this group already exists, make sure you and the `www-data` users are part of the group. If not, to add users to the group, open the group file: `sudo gedit /etc/group`. At the very bottom of this file you should see the `everyone` group. Following the colon, add `[your username],www-data`, where `[your username]` is your Ubuntu username. Save and close the file. 

Type in `groups` to make sure your user is part of the `everyone` group. You should see your username, www-data, and everyone in the list that appears. If you do not see 'everyone' on the list then type in `sudo usermod -a -G everyone [your Ubuntu username]`. You will then need to log out and log back in to make the change hold.

Then, run the following commands:
```
sudo chgrp everyone [path-to-hwserver]/courses/s15/csci1200/submissions
sudo chmod 750 [path-to-hwserver]/courses/s15/csci1200/submissions
sudo chmod g+s [path-to-hwserver]/courses/s15/csci1200/submissions
sudo chmod g+w [path-to-hwserver]/to_be_graded
```
This should set up the appropriate permissions.