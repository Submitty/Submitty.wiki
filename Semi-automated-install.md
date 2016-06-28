_FIXME: WE WILL RENAME THIS FILE TO "MANUAL SETUP OF LIVE SERVER" (OR
SIMILAR), ONCE WE HAVE REMOVED ALL OF THE MANY OUTDATED FILES NAMED
"SETUP"._


1. [Install Ubuntu 14.04 server edition]
   (Ubuntu-14.04-Server-Edition)


2. After installing the operating system, clone the git repository:  

   ```
   mkdir -p /usr/local/submitty  
   git clone https://github.com/Submitty/Submitty.git /usr/local/submitty/GIT_CHECKOUT_HWserver
   ```

3. Run the automated portion of the install  

   ```
   cd /usr/local/submitty/GIT_CHECKOUT_HWserver  
   ./.setup/install_system.sh`
   ```

   _FIXME: [CONFIGURE_SUBMITTY.sh]
   (../blob/master/.setup/CONFIGURE_SUBMITTY.sh)
   asks questions (database host, user, password, etc) in
   here... right?  Add some explanation?_

4. From checked out GIT repository:
  
    ```cp Docs/sample_apache_config /etc/apache2/sites-available/submit-ssl.conf```  

    ```cp Docs/hwgrading.conf /etc/apache2/sites-available/hwgrading.conf```  

    and update the ip address for the VirtualHost, ServerAdmin,
    ServerName, DocumentRoot, paths, and SSL key locations as needed.
    Use

    ```a2ensite submit-ssl```  
    ```a2ensite hwgrading```  

    to enable the configurations.

5. Edit the sites in /etc/apache2/sites-available/ to point to your SSL certificate(s).
   (Using snake oil certificates will work, but you may run into problems with browsers not trusting them, so we recommend getting certificates from a recognized Certificate Authority.)

6. You need to either comment out the system call to validate.auth.pl in /var/local/hss/bin/authonly.pl and
   new.svn.user.pl or populate **/var/local/submitty/instructors/valid** with a list of valid userids.  
   If all valid users already have an account on the machine, one way to do this is: 

   ```
   ls /home > /var/local/instructors/valid`
   ```

7. Set up ssh keys for hwcron to be able to connect to the subversion server without a password  

   ```
   su hwcron
   ssh-keygen -t rsa -b 4096 
   ssh-copy-id hwcron@_svnhost_    
   ```

8. Add postgres to the shadow group on your database machine so that
   it can access the system file for authentication

   ```
   adduser postgres shadow
   ```

9. Edit /root/bin/top.txt and /root/bin/bottom.txt to make sure they
    are pointed at the right path, using the right SSL keys, and have
    any customizations you need.  (edit SSLCertificateFile,
    SSLCertificateKeyFile, and comment out SSLCertificatChainFile in
    bottom.txt if you are using a snakeoil certificate)


10. Edit /root/bin/gen.middle to make sure $dir is set correctly, the
    AuthName reflects what you use, and that the "require group" line
    has the right group name for your course.~~

11. Test apache config with:  `apache2ctl -t`~~

12. If everything looks ok, restart apache with:  `service apache2 restart'
