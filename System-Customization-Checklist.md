_NOTE: THIS FILE IS INTENDED TO BE SUGGESTIONS OR OPTIONAL
INSTRUCTIONS FOR THE SYS ADMIN OF A LIVE INSTALLATION._


### Customize upload students script 

   The system admin or instructor can upload student data from either
   an XLSX or CSV spreadsheet of their student classlist (obtained
   from the university registrar).

   ```
   sudo ./bin/setcsvfields W X Y Z
   ```
   
   Since the format of this data may vary between universities, this
   command allows customization of what columns from the spreadsheet
   represent students first name (W), last name (X), campus e-mail
   (Y), and registration Section ID (Z).

   For example: If the students' first name is column 13, last name
   is column 12, e-mail is column 15, and section ID is column 7, then
   the command is:

   ```
   sudo ./bin/setcsvfields 13 12 15 7
   ```



### Schedule backups of production server data

   Specifically, the configuration, submission, and results data for all courses:

   ```
   /var/local/submitty/courses/
   ```

   And the central location of the student SVN repositories (if used):

   ```
   /var/lib/svn/
   ```

   _FIXME: add notes about exclusions?  or other things to backup?_


### Capture cron error messages

   The ``` hwcron ``` user runs the [bin/grade_students.sh]
   (../blob/master/bin/grade_students.sh)
   script.  STDERR output from this script should be logged or emailed
   to ensure that system errors can be reported and addressed.

   See cron job details in [ INSTALL_SUBMITTY_template.sh ]
   (../blob/master/bin/.setup/INSTALL_template.sh).


### Configure log rotation 

   The defaults will work, but you may want to keep records around for
   longer and enable compression so that the logs don’t take up as
   much space.  Edit /etc/logrotate.conf and change the log rotation,
   retention, and compression settings to suit your situation.  The
   comments in the file will tell you what each setting is for, or see
   http://www.linuxcommand.org/man_pages/logrotate8.html for more
   details.


### Set password policy


   _FIXME: Duplicates info with 
   [Semi Automated Install]
   (Semi-automated-install),
   but more info here..._
 
   It is a good idea to enforce strong passwords and password aging
   Edit /etc/login.defs to set default password and account expiration
   and set the umask to block world readable/writable files by default
   (search for the keywords and update the values after them)

   ```     
   UMASK 026

   PASS_MAX_DAYS   730
   PASS_MIN_DAYS   0
   PASS_WARN_AGE   30    
   ```    

   Apply settings by running:

   ```     
   pam-auth-update 
   ``` 

   Accept the defaults from the above command.

   Edit /etc/pam.d/common-password to tweak settings under the line:

   ```
   # here are the per-package modules (the "Primary" block)
   ``` 

   along the lines of:
 
   ```    
   password  requisite  pam_passwdqc.so min=disabled,disabled,15,12,12 similar=deny enforce=everyone retry=3    
   ``` 

   Note: The values after min= correspond to password length minimum
   if they contain: a single character class, 2 classes, a passphrase,
   3 classes, 4 classes.



### Secure SSH

    _QUESTION: DOES THIS MATERIAL BELONG HERE?, OR IN SEMI-AUTOMATED
    INSTALL?, OR IS IT DEPRECATED?_

   Edit /etc/ssh/sshd_config to use only stronger encryption sets

   ```
   Protocol 2
   MACs hmac-sha1,umac-64@openssh.com,hmac-ripemd160
   Ciphers aes256-ctr,aes192-ctr,aes128-ctr,arcfour256,arcfour128 
   ```

   Block some brute-force ssh connections by typing the following at a command prompt:

   ``` 
   sudo bash
   iptables -I INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
   iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 8 -j DROP
   iptables-save > /root/eth0.fw
   exit
   ```
 
   Edit ``` /etc/rc.local ``` to automatically reload the software
   firewall on boot and add the following just before the ``` exit 0 ```

   ```
   /sbin/iptables-restore < /root/eth0.fw 
   ```

   Note: This method may not be appropriate or may need to be tuned
   if you normally expect a lot of ssh connections from a given host.
   You may also opt to whitelist addresses or networks that are
   allowed to connect more frequently.




### Clean up Apache configs

    _QUESTION: DOES THIS MATERIAL BELONG HERE?, OR IN SEMI-AUTOMATED
    INSTALL?, OR IS IT DEPRECATED?_

   You may wish to first disable or remove the default configurations
   to prevent unintended access to the web server (don’t do this if
   the default site is already in use)

   ```
   rm /etc/apache2/sites-enabled/000-default.conf 
   rm /etc/apache2/sites-enabled/default-ssl.conf
   rm /etc/apache2/sites-available/000-default.conf
   rm /etc/apache2/sites-available/default-ssl.conf
   ```

   You may also want to comment out the directory specific portions of
   ``` /etc/apache2/apache2.conf ``` so that you do not risk
   configuration conflicts with your other configurations.  (Things
   that begin with <Directory and end with </Directory>).


   Edit ``` /etc/apache2/conf-enabled/security.conf ``` and set the
   following options to limit the information the server gives to
   potential hackers:

   ```
   ServerTokens Prod
   ServerSignature Off
   ```


### Set Apache to use PAM (Pluggable Authentication Module) for authentication

    _QUESTION: DOES THIS MATERIAL BELONG HERE?, OR IN SEMI-AUTOMATED
    INSTALL?, OR IS IT DEPRECATED?_

   Create/edit ``` /etc/pam.d/httpd ``` with something along the lines of

   ```
   #%PAM-1.0
   auth required pam_unix.so
   account required pam_unix.so
   ```


### Edit PHP Settings

    _QUESTION: DOES THIS MATERIAL BELONG HERE?, OR IN SEMI-AUTOMATED
    INSTALL?, OR IS IT DEPRECATED?_

    _RESPONSE (Matt): We want to keep this and disable certain functions within apache2/php.ini (like exec) while leaving it default in cgi/php.ini I think_

   Edit these files:

   ```
   /etc/php5/cgi/php.ini 
   /etc/php5/apache2/php.ini 
   ```

   Find the entry for disable_functions and prepend the list of disabled functions with:

   ```popen,pclose,proc_open,chmod,php_real_logo_guid,php_egg_logo_guid,php_ini_scanned_files,php_ini_loaded_file,readlink,symlink,link,set_file_buffer,proc_close,proc_terminate,proc_get_status,proc_nice,getmyuid,getmygid,getmyinode,putenv,get_current_user,magic_quotes_runtime,set_magic_quotes_runtime,import_request_variables,ini_alter,stream_socket_client,stream_socket_server,stream_socket_accept,stream_socket_pair,stream_get_transports,stream_wrapper_restore,mb_send_mail,openlog,syslog,closelog,pfsockopen,posix_kill,apache_child_terminate,apache_get_modules,apache_get_version,apache_lookup_uri,apache_reset_timeout,apache_response_headers,virtual,system,phpinfo,exec,shell_exec,passthru,
   ```


