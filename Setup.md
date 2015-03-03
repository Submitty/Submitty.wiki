## Quick Start (Get all necessary files and create default assignment)

In order to successfully complete the quick start, you will need either a Linux machine or Mac to run the homework server.  

1. Prior to running the setup script, make sure you have the follow files installed:
* Apache HTTP Web Server: ```$sudo apt-get install apache2```
* Cmake: ```$sudo apt-get install cmake```
* Clang: ```$sudo apt-get install clang```
* libseccomp: ```$sudo apt-get install libseccomp-dev```
* git: ```$sudo apt-get install git```

For manual setup, go to [the manual setup page](https://github.com/RCOS-Grading-Server/HWserver/wiki/Manual-Setup).

###Setting up

1.  Make a directory in your home directory called _hwserver_ or something similar for quick reference, then use  `cd` to change into that new folder.
2.  **NOTE**: You may need to generate a ssh-key for the next couple of steps. Go to this [link](https://help.github.com/articles/generating-ssh-keys/)
3.  Copy this link: ```git@gist.github.com:/17e0720a01642dfb23ef.git``` 
4.  Give ```setup.sh``` the correct permissions by typing in: ```chmod +x setup.sh```
5.  In your terminal, type: ```$git clone```, and then paste the link.
6.  Now, you should have a file called ```setup.sh```.  In your terminal, type in: ```$./setup.sh```
7.  You will now be prompted by several choices.  Follow the next few steps closely:
8.  It will ask you whether or not you want to clone develop.  If you wish to develop for the homework server, type _y_.  Otherwise, then type _n_.
9.  Next, type 0 if you’re using a Linux machine or 1 if you’re using a Mac.
10. Name your class.  Keep it something simple.  _Note: Your class name and homework ids should not have underscores in them!_ For example: csci1200
11. Enter your semester.  Once again keep it something simple.  For example: s15 for spring semester 2015
12. This next question is important.  Make sure you choose copy by typing in _c_ and not any of the other choices.
13. Type _y_ for moving previous directories
14. Now just enter in your password, and the setup script should run.
15. When asked to add a symlink, just type _n_.
16. Type _n_ to not enter the bash grader script

Now you will have to configure apache to run your own local version of the homework server.  Go to the [Local Server Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Local-Server-Setup) to follow the steps to configuring apache.

Once you have set this up, you can access your course by appending `?course=<your course name>` to the end of the url, i.e. `http://hwserver.local/?course=csci1200`.

Download the most up to date version of this gist at: [Setup.sh](https://gist.github.com/kmcnellis/17e0720a01642dfb23ef)

Some references on getting Apache permissions set up:
Mac OSX: http://stackoverflow.com/questions/2001881/correct-owner-group-permissions-for-apache-2-site-files-folders-under-mac-os-x

http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/#sthash.OSlhzlRC.dpuf

Linux: http://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver

http://articles.slicehost.com/2007/9/18/apache-virtual-hosts-permissions

http://serverfault.com/questions/124800/how-to-setup-linux-permissions-for-the-www-folder
