### Quick Start (Get all necessary files and create default assignment)

_Please be sure Apache HTTP Web Server has been installed prior to using this installation guide._

_Note: You must install CMake, clang, and libseccomp before the code will build._

_Note: Your class name and homework ids should not have underscores in them!_

For manual setup, go to [the manual setup page](https://github.com/RCOS-Grading-Server/HWserver/wiki/Manual-Setup).

Identify the folder where you will want to keep all the homework server files - a good idea would be to just use a folder called `hwserver` somewhere in your home folder.

Download the `setup.sh` file to this folder (link below), give it necessary permissions via `chmod +x setup.sh`, then run with `setup.sh`. This file, when run, will create the necessary directory structure, clone the necessary repos and create a sample assignment that will be available for students to upload to.

Now, to set up the submission server to run locally on your computer, follow the [Local Server Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Local-Server-Setup) guide.

Once you have set this up, you can access your course by appending `?course=<your course name>` to the end of the url, i.e. `http://hwserver.local/?course=csci1200`.

Download the most up to date version of this gist at: [Setup.sh](https://gist.github.com/kmcnellis/17e0720a01642dfb23ef)

Clone url: `git@gist.github.com:/17e0720a01642dfb23ef.git` or `https://gist.github.com/17e0720a01642dfb23ef.git`


Some references on getting Apache permissions set up:
Mac OSX: http://stackoverflow.com/questions/2001881/correct-owner-group-permissions-for-apache-2-site-files-folders-under-mac-os-x

http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/#sthash.OSlhzlRC.dpuf

Linux: http://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver

http://articles.slicehost.com/2007/9/18/apache-virtual-hosts-permissions

http://serverfault.com/questions/124800/how-to-setup-linux-permissions-for-the-www-folder

