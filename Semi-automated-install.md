1. After installing the operating system, clone the git repository:  
`mkdir -p /usr/local/hss`  
`git clone https://github.com/RCOS-Grading-Server/HWserver.git /usr/local/hss/GIT_CHECKOUT_HWserver`

1. Run the automated portion of the install  
`cd /usr/local/hss/GIT_CHECKOUT_HWserver`  
`./.setup/install_system.sh`

1. Install your ssl certificates and update the apache configs in /etc/apache2/sites-available/ to use them  

1. edit **/etc/pam.d/common-password** to set your password requirements  
On the first line of the "Primary" block, use something along the lines of:  
`password requisite pam_passwdqc.so min=disabled,disabled,15,12,12 similar=deny enforce=everyone retry=3`  

1. populate **/var/local/hss/instructors/valid** with a list of valid userids  
If all valid users already have an account on the machine, one way to do this is:  
`ls /home > /var/local/instructors/valid`

1. populate groups with authorized users as appropriate, along the lines of:  
`adduser instructor course01`  
`adduser instructor course01_tas_www`  

1. Give limited sudo to instructors  
  update the sudoers file using `visudo` and add an entry at the end:  
`%course_builders	ALL=(ALL:ALL) /var/local/hss/bin/new.svnuser.pl,/var/local/hss/bin/rcsonly.pl,/usr/sbin/apache2ctl,/var/local/hss/bin/validate.svn.pl,/var/local/hss/bin/validate.rcs.pl`  

  add the instructor(s) to the course_builders group  

1. set up ssh keys for hwcron to be able to connect to the subversion server without a password  
`su hwcron`  
`ssh-keygen -t rsa -b 4096  `  
`ssh-copy-id hwcron@`_svnhost_    

1. add postgres to the shadow group on your database machine so that it can access the system file for authentication  
`adduser postgres shadow`  
