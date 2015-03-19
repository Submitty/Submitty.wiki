## Quick Start (Get all necessary files and create default assignment)

In order to successfully complete the quick start, you will need either a Linux machine or Mac to run the homework server.  

1. Prior to running the setup script, make sure you have the follow files installed:
* Apache HTTP Web Server: ```$ sudo apt-get install apache2```
* Cmake: ```$ sudo apt-get install cmake```
* Clang: ```$ sudo apt-get install clang```
* G++: ```$ sudo apt-get install g++``` (or link clang to g++)
* libseccomp: ```$ sudo apt-get install libseccomp-dev```
* git: ```$ sudo apt-get install git```
* valgrind: ```$ sudo apt-get install valgrind```


For manual setup, go to [the manual setup page](https://github.com/RCOS-Grading-Server/HWserver/wiki/Manual-Setup).

###Setting up

1.  Make a directory in your home directory called _hwserver_ or something similar for quick reference, then use  `cd` to change into that new folder.
 * sudo chirp -R www-data _hwserver_ (all web content is now group www-data for linux, for mac use www_)
 * sudo chmod -R go-rwx _hwserver_
 * sudo chmod -R g+rx _hwserver_
 * sudo chmod g+s _hwserver_
1.  Download this file [https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh](setup.sh) into that directory using 

```$ wget:https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh```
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