_NOTE: WE WILL RENAME THIS FILE TO "MANUAL SETUP OF LIVE SERVER" (OR
SIMILAR), ONCE WE HAVE REMOVE ALL OF THE OTHER FILES NAMED "SETUP"._


1. [Install Ubuntu 14.04 server edition](
   https://github.com/Submitty/Submitty/wiki/Ubuntu-14.04-Server-Edition)


2. After installing the operating system, clone the git repository:  

   ```
   mkdir -p /usr/local/hss  
   git clone https://github.com/Submitty/Submitty.git /usr/local/hss/GIT_CHECKOUT_HWserver
   ```

3. Run the automated portion of the install  

   ```
   cd /usr/local/hss/GIT_CHECKOUT_HWserver`  
   ./.setup/install_system.sh`
   ```

   _FIXME: [CONFIGURE_SUBMITTY.sh]
   (https://github.com/Submitty/Submitty/blob/master/CONFIGURE_SUBMITTY.sh)
   asks questions (database host, user, password, etc) in
   here... right?_


4. Install your ssl certificates and update the apache configs in
   /etc/apache2/sites-available/ to use them

   _FIXME: Where do we describe the requirements for SSL certificates?
   (# of certificates, & reason for requiring)_


5. Edit **/etc/pam.d/common-password** to set your password
   requirements On the first line of the "Primary" block, use
   something along the lines of:

   ``` 
   password requisite pam_passwdqc.so min=disabled,disabled,15,12,12 similar=deny enforce=everyone retry=3
   ``` 

   _FIXME: Duplicate with info in 
   [System Customization Checklist]
   (https://github.com/Submitty/Submitty/wiki/System-Customization-Checklist)


6. Populate **/var/local/hss/instructors/valid** with a list of valid
   userids.  If all valid users already have an account on the
   machine, one way to do this is: 

   ```
   ls /home > /var/local/instructors/valid`
   ```

7. Populate groups with authorized users as appropriate, along the lines of:  

   ```
   adduser instructor course01
   adduser instructor course01_tas_www
   ```

8. Give limited sudo to instructors.  Update the sudoers file using
   `visudo` and add an entry at the end:

   ```
   %course_builders	ALL=(ALL:ALL) /var/local/hss/bin/new.svnuser.pl,/var/local/hss/bin/rcsonly.pl,/usr/sbin/apache2ctl,/var/local/hss/bin/validate.svn.pl,/var/local/hss/bin/validate.rcs.pl
   ```

9. Add the instructor(s) to the course_builders group  

   ```
   adduser instructor course_builders
   ```

10. Set up ssh keys for hwcron to be able to connect to the subversion server without a password  

   ```
   su hwcron
   ssh-keygen -t rsa -b 4096 
   ssh-copy-id hwcron@`_svnhost_    
   ```

10. Add postgres to the shadow group on your database machine so that
it can access the system file for authentication 

   ```
   adduser postgres shadow
   ```