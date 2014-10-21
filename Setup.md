### Quick Start (Get all necessary files and create default assignment)

_Please be sure Apache HTTP Web Server has been installed prior to using this installation guide._

_note: your class name and homework ids should not have underscores in them!_

For manual setup, go to [the manual setup page](https://github.com/JFrei86/HWserver/wiki/Manual-Setup)

Copy the following shell script to a file, `setup.sh`, give necessary permissions via `chmod +x setup.sh` then run with `setup.sh`. This file, when run, will create the necessary directory structure, clone the necessary repos and create a sample assignment that will be available for students to upload to (TODO).

Once you set up the website to run, access your course by appending ?course=<your course name> to the end of the url.  i.e. http://hwserver.local/?course=csci1200
_This file is in progress and should be updated so that it always does exactly what needs to be done to accomplish the above task_

Download the most up to date version of this gist at: [Setup.sh](https://gist.github.com/kmcnellis/17e0720a01642dfb23ef)

Download it [here](https://gist.github.com/kmcnellis/17e0720a01642dfb23ef/download)

Clone url: `git@gist.github.com:/17e0720a01642dfb23ef.git` or `https://gist.github.com/17e0720a01642dfb23ef.git`


Some references on getting Apache permissions set up:
Mac OSX: http://stackoverflow.com/questions/2001881/correct-owner-group-permissions-for-apache-2-site-files-folders-under-mac-os-x

Linux: http://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver

http://articles.slicehost.com/2007/9/18/apache-virtual-hosts-permissions

http://serverfault.com/questions/124800/how-to-setup-linux-permissions-for-the-www-folder

```
#!/bin/bash
bin_dir=$(pwd)
echo $bin_dir
# Setup a basic project (DEVELOP or MASTER)
read -p "Developer? " dev
 
read -p "Linux (0) or Mac(1)? " comp
 
read -p "What is your class name? " class
 
read -p "Remove previous directories? " yn
if [ $yn = "y" ]; then
    echo "removing $class"
    sudo rm -fr $class
    echo "removing public"
    rm -fr public
    echo "removing to be graded"
    sudo rm -fr to_be_graded
    echo "removing to be bin"
    sudo rm -fr bin
fi
 
echo "Creating new directory structure"
 
# Setup $class "data and code" directory
mkdir $class
mkdir $class/bin
mkdir $class/config
mkdir $class/code
mkdir $class/code/hwconfig
mkdir $class/test_input
mkdir $class/test_output
mkdir $class/submissions
mkdir to_be_graded
mkdir bin
 
if [[ $comp = "1" ]] ; then
    sudo chown _www $class/submissions
else
    sudo chown www_data $class/submissions
fi
    sudo chgrp everyone $class/submissions
    sudo chmod 750 $class/submissions
    sudo chmod g+s $class/submissions
 
sudo chmod -R g+w to_be_graded
 
if [[ $dev = "y" || $dev = "yes"  || $dev = "Y"  || $dev = "Yes" ]] ; then
    echo "cloning develop"
    if ! git clone git@github.com:JFrei86/HWserver.git $class/code/rcos ; then
        echo "Repository or branch is invalid.  Check at https://github.com/JFrei86/HWserver"
        exit
    fi
    cd $class/code/rcos
    git fetch
    git checkout develop
    # git checkout demo
    echo "Adding development php auth"
    replace_with='if (!isset($_SERVER['"'PHP_AUTH_USER'"'])) {header('"'WWW-Authenticate: Basic realm=HWServer'"'); header('"'HTTP/1.0 401 Unauthorized'"'); exit;} else { $user = $_SERVER['"'PHP_AUTH_USER'"'];}'
    sed -i.orig -e s~"echo 'Internal Error - Not Authenticated'; exit();//here"~"$replace_with"~ public/index.php
    replace='if ($course == "default") {'
    replace_with='if ($course == "'$class'") {'
    sed -i.orig -e s~"$replace"~"$replace_with"~ public/controller/data_functions.php
    replace='$course != "default"'
    replace_with='$course != "'$class'"'
    sed -i.orig -e s~"$replace"~"$replace_with"~ public/controller/upload.php
    if [[ $comp = "1" ]] ; then
        echo "remove flock and valgrind check"
        sed -i.orig -e s~"flock"~"# flock"~ bashScript/grade_students.sh
 
        replace='valgrind "$bin_path/$assignment/validate.out"'
        replace_with='"$bin_path/$assignment/validate.out"'
        sed -i.orig2 -e s~"$replace"~"$replace_with"~ bashScript/grade_students.sh
    fi
 
    cd ../../../
else
    echo "cloning master"
    if ! git clone https://github.com/JFrei86/HWserver.git $class/code/rcos ; then
        echo "Repository or branch is invalid.  Check at https://github.com/JFrei86/HWserver"
        exit
    fi
    cd $class/code/rcos
    git fetch
    git checkout master
    cd ../../../
 
fi
 
# Setup Site
read -p "Move (m), Copy (c), or Link (l) site? (or do (n)othing) " site
if [[ $site = "l"  || $site = "link"  || $site = "Link"  || $site = "L" ]]; then
    echo "Linking site..."
    #Create site_path
    echo "../../../.." > $class/code/rcos/public/site_path.txt
 
    ln -s -f $class/code/rcos/public public
else
    if [[ $site = "c"  || $site = "copy"  || $site = "Copy"  ||  $site = "C" ]]; then
        echo "Copying site..."
        #Create site_path
        echo ".." > $class/code/rcos/public/site_path.txt
 
        cp -r $class/code/rcos/public public
    else
        if [[ $site = "m"  || $site = "move"  || $site = "Move"  ||  $site = "M" ]]; then
            echo "Moving site..."
            #Create site_path
            echo ".." > $class/code/rcos/public/site_path.txt
 
            mv  $class/code/rcos/public public
        else
            #Create site_path
            echo "../../../.." > $class/code/rcos/public/site_path.txt
 
        fi
    fi
fi
 
# Create default class.json
echo "creating class.json and site_path.txt"
cp $class/code/rcos/Sample_Files/sample_class/class.json $class/config/class.json
 
cp $class/code/rcos/Sample_Files/sample_class/sample_container.php public/view/"$class"_container.php
 
cp $class/code/rcos/Sample_Files/sample_class/sample_main.css public/resources/"$class"_main.css
 
cp $class/code/rcos/Sample_Files/sample_class/untrusted_runscript bin/untrusted_runscript
chmod +x bin/untrusted_runscript
 
echo "Creating sample assignment"
# cp -r $class/code/rcos/Sample_Files/sample_data/assignment_config.json $class/config/hw01_assignment_config.json
cp -r $class/code/rcos/Sample_Files/sample_assignments/hw1 $class/code/hwconfig/hw1
cp -r $class/code/rcos/Sample_Files/sample_class/Makefile $class/code/hwconfig/Makefile
 
echo "cd $class/code/hwconfig"
cd $class/code/hwconfig
 
echo "make all move CONFIG="$class"_hw1_text_justification"
make all move CONFIG=hw1
 
cd $bin_dir
 
if [[ ($dev = "y" || $dev = "yes"  || $dev = "Y"  || $dev = "Yes") && $comp = "0" ]]; then
    read -p "Add symlink to /var/www? (for apache) " yn
    if [ $yn = "y" ]; then
        sudo rm -f "/var/www/hws"
        sudo ln "$(pwd)/site/public" "/var/www/hws"
        echo "You can now access the site at 127.0.0.1/hws"
    fi
fi
 
echo "Done setting up $class"
 
# Start grader
echo $bin_dir
read -p "Would you like to start the bash grader script? " bash
echo "for bash grader, run:  $bin_dir/$class/code/rcos/bashScript/grade_students.sh $bin_dir to_be_graded"
if [[ $bash = "y" ]]; then
 
    $bin_dir/$class/code/rcos/bashScript/grade_students.sh $bin_dir to_be_graded
fi
```