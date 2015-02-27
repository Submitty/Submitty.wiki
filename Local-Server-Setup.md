NOTE: This guide assumes you have already completed the setup as described in the [Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Setup) wiki.

If you're using Ubuntu (the link is for 14.04, but I also got it to work for 12.04), you'll want to be following this tutorial, but please read through the rest of these directions as you're doing so:

https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts

After installing Apache, you should be at Step One - Create the Directory Structure.
You can ignore this step since the directory structure is already in place.

NOTE: anywhere in the tutorial where ```/var/www/example.com/public_html``` is referenced, you'll want to be using ```project_dir/public```, where ```project_dir``` is the directory where you put all the homework server files.
Ignore any steps that involve ```test.com```, as we only need one site set up.

Continue through Step Two to set up ownership and permissions.

Skip Step Three because, again, we already have the necessary files in place.

Step Four involves the setup of a virtual host.  Follow these directions closely, replacing ```example.com``` with ```hwserver.local```.  The ```DocumentRoot``` should be ```project_dir/public```.

IMPORTANT:
You'll need to add the following lines to that file as well (still inside the virtual host block):
```
<Directory /home/[user]/hwserver/public>
  Order allow,deny
  Allow from all
  Require all granted
</Directory>
```
If ```/home/[user]/hwserver/public``` isn't the correct path to your ```hwserver/public``` directory, use whatever is.

NOTES:
- If you don't have ```nano``` installed, you can use another editor like ```gedit``` or ```subl``` (Sublime).
- Don't worry about the ```ServerAdmin``` email.
- For ```ServerName``` and ```ServerAlias```, use ```hwserver.local``` and ```www.hwserver.local```, respectively.
Skip the Copy First Virtual Host... step as we only need to have one virtual host set up.

In Step Five, use ```hwserver.local.conf``` instead of ```example.com.conf```, and ignore the ```test.com``` one.

For Step Six, just open the ```/etc/hosts``` file (you'll need permissions - use ```sudo gedit /etc/hosts```, or use whatever editor you want in place of ```gedit```) and add ```127.0.0.1 hwserver.local``` to the end of the file.

For Step Seven, if you type ```http://hwserver.local/?course=csci1200``` into your browser bar and it works, great!  Else, we might need to do a little more work.

If PHP isn't installed, go ahead and install it with ```sudo apt-get install php5```.

If you're getting a Forbidden error, some of the permissions might need to be changed.  Go through and make sure that the folders under ```project_dir``` all have ```drwxr-sr-x``` permissions (use the command ```ls -l``` to check these), as well as any parent folders of ```project_dir```.  To change the permissions, use ```sudo chmod 755 <directory>``` where ```<directory>``` is any directory that doesn't have the correct permissions.
