1. After installing the operating system, clone the git repository:  
`mkdir -p /usr/local/hss`  

`git clone https://github.com/RCOS-Grading-Server/HWserver.git /usr/local/hss/GIT_CHECKOUT_HWserver`  

1. Run the automated portion of the install  
`cd /usr/local/hss/GIT_CHECKOUT_HWserver`  

`./.setup/install_system.sh`  

1. Install your ssl certificates and update the apache configs in /etc/apache2/sites-available/ to use them  

1. edit **/etc/pam.d/common-passwd** to set your password requirements  

1. populate **/var/local/hss/instructors/valid** with a list of valid userids  

1. populate groups with authorized users  

1. update the sudoers file using `visudo`  

1. set up ssh keys for hwcron to be able to connect to the subversion server without a password  

1. add postgres to the shadow group on your database machine so that it can access the system file for authentication  
