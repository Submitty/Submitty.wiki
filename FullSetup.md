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


For manual setup, go to [the manual setup page](https://github.com/RCOS-Grading-Server/HWserver/wiki/Manual-Setup).

###Setting up

1.  Make a directory in your home directory called _hwserver_ or something similar for quick reference, then use  `cd` to change into that new folder.
 * sudo chgrp -R www-data _hwserver_ (all web content is now group www-data for linux, for mac use www_)
 * sudo chmod -R go-rwx _hwserver_
 * sudo chmod -R g+rx _hwserver_
 * sudo chmod g+s _hwserver_
1.  Download this file [setup.sh](https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh) into that directory
1.  Now, you should have a file called ```setup.sh```. Give ```setup.sh``` the correct permissions by typing in: ```chmod +x setup.sh```
1.  In your terminal, type in: ```$./setup.sh```
1.  You will now be prompted by several choices.  Follow the next few steps closely:
1.  It will ask you whether or not you want to clone develop.  If you wish to develop for the homework server, type _y_.  Otherwise, then type _n_.
1.  Next, type 0 if you’re using a Linux machine or 1 if you’re using a Mac.
1. Name your class.  Call it: csci1200
1. Enter your semester.  Call it: s15
1. This next question is important.  Make sure you choose copy by typing in _c_ and not any of the other choices.
13. Type _y_ for moving previous directories
14. Now just enter in your password, and the setup script should run.
15. When asked to add a symlink, just type _n_.
16. Type _n_ to not enter the bash grader script

Now you will have to configure apache to run your own local version of the homework server.  Go to the [Local Server Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Local-Server-Setup) to follow the steps to configuring apache.

Once you have set this up, you can access your course by appending `?course=<your course name>` to the end of the url, i.e. `http://hwserver.local/?course=csci1200`.

Download the most up to date version of this gist at (for develop): [Setup.sh](https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh)

Some references on getting Apache permissions set up:
Mac OSX: http://stackoverflow.com/questions/2001881/correct-owner-group-permissions-for-apache-2-site-files-folders-under-mac-os-x

http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/#sthash.OSlhzlRC.dpuf

Linux: http://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver

http://articles.slicehost.com/2007/9/18/apache-virtual-hosts-permissions

http://serverfault.com/questions/124800/how-to-setup-linux-permissions-for-the-www-folder