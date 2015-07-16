## Detailed instructions for installation on an Ubuntu 14.04 machine (or virtual machine)
### Create virtual network interfaces for hwgrading and subversion corresponding to DNS entries if needed

### Set up apache to run with suphp in pre-fork mode since not all code is thread safe  
apt-get install apache2 php5  
apt-get install libapache2-mod-suphp  

### Add packages  

apt-get install clang autoconf automake autotools-dev clisp diffstat emacs finger gdb git git-man hardening-includes krb5-user krb5-config libpam-krb5 python p7zip-full patchutils  postgresql-client postgresql-client-9.3 postgresql-client-common unzip valgrind zip libmagic-ocaml-dev common-lisp-controller libboost-all-dev javascript-common apache2-suexec-custom libapache2-mod-bw libapache2-mod-authnz-external libapache2-mod-authz-unixgroup libfile-mmagic-perl libgnupg-interface-perl php5-pgsql libbsd-resource-perl libarchive-zip-perl gcc g++ g++-multilib jq libseccomp-dev libseccomp2 seccomp  

### Enable Apache modules  

a2enmod include actions suexec bw authnz_external headers ssl

### Create Apache configs
* Make sure their name ends in .conf and put them into /etc/apache2/sites-available and then use a2ensite to enable it when ready
* There is a sample in HWserver/Docs that you will need to edit to fit your site

### Set Apache to use PAM for authentication
* edit /etc/pam.d/httpd with something along the lines of 

\#%PAM-1.0  
auth	required	pam_unix.so  
account	required	pam_unix.so  

### Set up subversion (if needed)

### Setting up HSS
