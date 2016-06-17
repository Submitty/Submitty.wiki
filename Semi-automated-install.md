_FIXME: WE WILL RENAME THIS FILE TO "MANUAL SETUP OF LIVE SERVER" (OR
SIMILAR), ONCE WE HAVE REMOVED ALL OF THE MANY OUTDATED FILES NAMED
"SETUP"._


1. [Install Ubuntu 14.04 server edition]
   (Ubuntu-14.04-Server-Edition)


2. After installing the operating system, clone the git repository:  

   ```
   mkdir -p /usr/local/hss  
   git clone https://github.com/Submitty/Submitty.git /usr/local/hss/GIT_CHECKOUT_HWserver
   ```

3. Run the automated portion of the install  

   ```
   cd /usr/local/hss/GIT_CHECKOUT_HWserver  
   ./.setup/install_system.sh`
   ```

   _FIXME: [CONFIGURE_SUBMITTY.sh]
   (https://github.com/Submitty/Submitty/blob/master/CONFIGURE_SUBMITTY.sh)
   asks questions (database host, user, password, etc) in
   here... right?  Add some explanation?_


4. Install your ssl certificates and update the apache configs in
   /etc/apache2/sites-available/ to use them

   _FIXME: Where do we describe the requirements for SSL certificates?
   (# of certificates, & reason for requiring, etc.)_


5. Edit **/etc/pam.d/common-password** to set your password
   requirements On the first line of the "Primary" block, use
   something along the lines of:

   ``` 
   password requisite pam_passwdqc.so min=disabled,disabled,15,12,12 similar=deny enforce=everyone retry=3
   ``` 

   _FIXME: Duplicate with info in 
   [System Customization Checklist]
   (System-Customization-Checklist)
   More details are in other location...?


6. Populate **/var/local/hss/instructors/valid** with a list of valid
   userids.  If all valid users already have an account on the
   machine, one way to do this is: 

   ```
   ls /home > /var/local/instructors/valid`
   ```

   _QUESTION: Does this step allow login with system password instead
   of RCS/PAM password?_


7. Set up ssh keys for hwcron to be able to connect to the subversion server without a password  

   ```
   su hwcron
   ssh-keygen -t rsa -b 4096 
   ssh-copy-id hwcron@`_svnhost_    
   ```
   
   _FIXME MAYBE?  That last line looks fishy, is that a formatting typo?_


8. Add postgres to the shadow group on your database machine so that
   it can access the system file for authentication

   ```
   adduser postgres shadow
   ```




---

_QUESTION:  Is the stuff below deprecated?  Should it be cut?_


~~9. Customize paths in Docs/sample_bin/admin_scripts_setup if you are
   not using the defaults and then run
   ```Docs/sample_bin/admin_scripts_setup``` to install the scripts
   used in account creation and apache configuration updates~~


~~10. Edit /root/bin/top.txt and /root/bin/bottom.txt to make sure they
    are pointed at the right path, using the right SSL keys, and have
    any customizations you need.  (edit SSLCertificateFile,
    SSLCertificateKeyFile, and comment out SSLCertificatChainFile in
    bottom.txt if you are using a snakeoil certificate)~~


~~11. Edit /root/bin/gen.middle to make sure $dir is set correctly, the
    AuthName reflects what you use, and that the "require group" line
    has the right group name for your course.~~


~~12. From checked out GIT repository:  ~~
  
    ```cp Docs/sample_apache_config /etc/apache2/sites-available/submit-ssl.conf```  

    ```cp Docs/hwgrading.conf /etc/apache2/sites-available/hwgrading.conf```  

    and update the ip address for the VirtualHost, ServerAdmin,
    ServerName, DocumentRoot, paths, and SSL key locations as needed.
    Use

    ```a2ensite submit-ssl```  
    ```a2ensite hwgrading```  

    to enable the configurations.


~~13. Test apache config with:  `apache2ctl -t`~~

~~14. If everything looks ok, restart apache with:  `service apache2 restart`~~

