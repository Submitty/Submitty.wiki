## Detailed instructions for installation on an Ubuntu 14.04 machine (or virtual machine)
### Create virtual network interfaces for hwgrading and subversion corresponding to DNS entries if needed

### Set up apache to run with suphp in pre-fork mode since not all code thread is safe  
apt-get install apache2 php5  
apt-get install libapache2-mod-suphp  

### Add packages  

apt-get install clang autoconf automake autotools-dev clisp diffstat emacs finger gdb git git-man hardening-includes krb5-user krb5-config libpam-krb5 python p7zip-full patchutils  postgresql-client postgresql-client-9.3 postgresql-client-common unzip valgrind zip libmagic-ocaml-dev common-lisp-controller libboost-all-dev javascript-common apache2-suexec-custom libapache2-mod-bw libapache2-mod-authnz-external libapache2-mod-authz-unixgroup libfile-mmagic-perl libgnupg-interface-perl php5-pgsql libbsd-resource-perl libarchive-zip-perl gcc g++ g++-multilib jq libseccomp-dev libseccomp2 seccomp  

### Enable Apache modules  

a2enmod include actions suexec bw authnz_external headers ssl

### Create Apache configs
* Make sure their name ends in .conf and put them into /etc/apache2/sites-available and then use a2ensite to enable it when ready
* There is a sample in HWserver/Docs that you will need to edit to fit your site
* edit /etc/apache2/conf-enabled/security.conf

    ServerTokens Prod  
    ServerSignature Off 

### Set Apache to use PAM for authentication
* edit /etc/pam.d/httpd with something along the lines of 

\#%PAM-1.0  
auth	required	pam_unix.so  
account	required	pam_unix.so  

### Edit suphp.conf settings
* update docroot to include the location of parent directories with your web files in colon separated format
* set allow_file_group_writable=true only if you need to have a group of people able to edit the files
* set allow_directory_group_writable=true only if you need to have a group of people able to add/delete files and directories
* do not allow world writable files or directories or you will have even less security than without suphp

### Edit php settings
* update /etc/php5/cgi/php.ini and make sure it is world readable.  Consider settings along the lines of: 
    max_execution_time=60  
    memory_limit = 128M  
    upload_max_filesize = 10M  
    post_max_size = 10M  
    allow_url_include=Off  
    allow_url_fopen= Off  
    error_log = php_errors.log   
    set expose_php off  
    set session.cookie_httponly=1  
* find the entry for disable_functions and prepend the list of disabled functions with:  
popen,pclose,proc_open,chmod,php_real_logo_guid,php_egg_logo_guid,php_ini_scanned_files,php_ini_loaded_file,readlink,symlink,link,set_file_buffer,proc_close,proc_terminate,proc_get_status,proc_nice,getmyuid,getmygid,getmyinode,putenv,get_current_user,magic_quotes_runtime,set_magic_quotes_runtime,import_request_variables,ini_alter,stream_socket_client,stream_socket_server,stream_socket_accept,stream_socket_pair,stream_get_transports,stream_wrapper_restore,mb_send_mail,openlog,syslog,closelog,pfsockopen,posix_kill,apache_child_terminate,apache_get_modules,apache_get_version,apache_lookup_uri,apache_reset_timeout,apache_response_headers,virtual,system,phpinfo,exec,shell_exec,passthru,

### Setting up SUBMITTY  

adduser hwphp  
adduser hwcron  
adduser untrusted  
addgroup hwcronphp  
addgroup submit3-editors  
addgroup instructors  

* for each course, create a group for the instructor along the lines of:  

addgroup course_csci1100

*  and for the instructor, TAs, hwcron, and hwphp  

addgroup course_csci1100_tas_www  

* create files and fix permissions  

mkdir -p /local/scratch0/submit  
chown hwphp:hwphp /local/scratch0/submit  
chmod 2771 /local/scratch0/submit  
chown hwphp /local/scratch0  

### Set up scripts
* in /root/bin

## Set up subversion (if needed)
apt-get install subversion subversion-tools  
apt-get install libapache2-svn  
a2enmod dav  
a2enmod dav_fs  
a2enmod authz_svn  
a2enmod authz_groupfile  

* copy HWserver/Docs/sample_svnserve to /etc/init.d/svnserve 

chmod +x /etc/init.d/svnserve  
update-rc.d svnserve defaults  
mkdir /local/svn  
chmod g+s /local/svn  

* make a parent directory for any classes requiring subversion repositories such as:  

mkdir /local/svn/csci2600  
chown www-data:svn-csci2600 /local/svn/csci2600  

* set up ssh keys for hwcron to connect to the subversion repository (as hwcron)  

ssh-keygen -t rsa -b 4096  
ssh-copy-id hwcron@_subversionhostname_

### set up files and scripts for generating the apache config for subversion  
mkdir -p /usr/submitty  
mkdir -p /root/bin  
touch /usr/submitty/rcslist
touch /usr/submitty/svnlist

* copy HWserver/Docs/sample_bin/top.txt, bottom.txt, gen.middle, regen.apache to /root/bin/ and chgrp them to instructors  
* copy HWserver/Docs/sample_bin/new.svnuser.pl and rcsonly.pl to /usr/submitty/ and chgrp them to instructors  
* fix file permissions  
chmod 750 /root/bin/gen.middle /root/bin/regen.apache  
chmod 760 /usr/submitty/rcslist /usr/submitty/svnlist  

### give limited sudo to instructors to create student accounts and repositories and reload the apache config after more repositories are added (if desired)  
* use visudo to add a line at the bottom:  
%instructors    ALL=(ALL:ALL) /usr/submitty/new.svnuser.pl,/usr/submitty/rcsonly.pl,/usr/sbin/apache2ctl  

