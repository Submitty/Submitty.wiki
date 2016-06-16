### Schedule backups of production server data.

   Specifically:

   ``` /var/local/hss/courses/ ```

   ``` /var/lib/svn/ ```


### Capture cron error messages

    Configure logging or emailing any STDERR output of the hwcron
    user.  This will ensure that system errors can be reported and
    addressed.

    See [ INSTALL_SUBMITTY_template.sh ]
    (https://github.com/Submitty/Submitty/blob/master/bin/INSTALL_template.sh)


### Configure log rotation 

   The defaults will work, but you may want to keep records around for
   longer and enable compression so that the logs don’t take up as
   much space.  Edit /etc/logrotate.conf and change the log rotation,
   retention, and compression settings to suit your situation.  The
   comments in the file will tell you what each setting is for, or see
   http://www.linuxcommand.org/man_pages/logrotate8.html for more
   details.


### Set password policy


    It is a good idea to enforce strong passwords and password aging
    with something along the lines of the following:

    ``` 
    apt-get -qqy install libpam-passwdqc 
    ```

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

    Edit /etc/pam.d/common-password to tweak settings under the line
    “# here are the per-package modules (the "Primary" block)” along
    the lines of:
 
    ``` 
    password    requisite           pam_passwdqc.so min=disabled,disabled,15,12,12 similar=deny enforce=everyone retry=3    
    ```

    Note: The values after min= correspond to password length minimum
    if they contain: a single character class, 2 classes, a passphrase,
    3 classes, 4 classes.



### Secure SSH


    Edit /etc/ssh/sshd_config to use only stronger encryption sets

    ``` Protocol 2
    MACs hmac-sha1,umac-64@openssh.com,hmac-ripemd160
    Ciphers aes256-ctr,aes192-ctr,aes128-ctr,arcfour256,arcfour128 ```

    Block some brute-force ssh connections by typing the following at a command prompt:

    ```
    sudo bash
    iptables -I INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
    iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 8 -j DROP
    iptables-save > /root/eth0.fw
    exit
    ```

    Edit ``` /etc/rc.local ``` to automatically reload the software
    firewall on boot and add the following just before the "``` exit
    0 ```"

    ``` /sbin/iptables-restore < /root/eth0.fw ```

    Note: This method may not be appropriate or may need to be tuned
    if you normally expect a lot of ssh connections from a given host.
    You may also opt to whitelist addresses or networks that are
    allowed to connect more frequently
