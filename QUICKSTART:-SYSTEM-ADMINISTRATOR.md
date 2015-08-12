## ADMIN: SETUP/INSTALLATION INSTRUCTIONS

The Homework Submission Server is currently supported _only_ on Ubuntu 14.04 (Trusty Tahr) Server.
Some Linux server experience will be helpful in utilizing this wiki. 

1. [Virtual Machine (VM) Setup](https://docs.google.com/document/d/198CYDic6g3Wxofnr67toRETvSrSXXyePbWjxWEc_Qeo/edit?usp=sharing)

   _NOTE: This documentation is in progress by Labstaff.  It is currently read-only, but when the initial version is complete, maintenance of this document will be handed off to the authorized developers of this repository.  Contact labstaff AT cs.rpi.edu with questions/feedback on this document._

2. [Server Install](https://docs.google.com/document/d/1IUJY4Six-EH28YFoqtN4Rsx1bHFYx9FuPyUVRraHspU/edit?usp=sharing)

   _NOTE: This documentation is in progress by Labstaff.  It is currently read-only, but when the initial version is complete, maintenance of this document will be handed off to the authorized developers of this repository.  Contact labstaff AT cs.rpi.edu with questions/feedback on this document._

3. Clone the [GitHub HSS repository](https://github.com/RCOS-Grading-Server/HWserver) to a directory on your local machine.  Checkout the desired branch/commit.
  _NOTE: We suggest ``` /usr/local/hss/GIT_CHECKOUT_HWserver ```, but this is not required._

4. In the top level of the checkout, you'll find the [CONFIGURE.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/CONFIGURE.sh) script.  Run this script. 

 ``` ./CONFIGURE.sh ```

  _NOTE: Options for customization of various paths, etc. will be available in future versions.  The CONFIGURE.sh script creates an INSTALL.sh script, in the same directory._

5. As root/sudo, run the INSTALL.sh script.  _NOTE: This is a copy of the [bin/INSTALL_template.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/INSTALL_template.sh) script, with the key variables filled in._

 ``` ./INSTALL.sh ```

  To first clean out any previous installation (code only, leaves data directory with all course and assignment configurations and all student submissions intact), run

 ``` ./INSTALL.sh clean ```

6. If there are existing courses in the data directory, it's a good idea to re-build all courses and all assignments.  Note: This does not delete any previously submitted assignments.

   _FIXME: FILLIN THIS INFORMATION_

7.  And let the instructors know and the system updates in case they need to regrade any previously submitted assignments or want to use new features for future homeworks.

   _FIXME: FILLIN THIS INFORMATION_


## ADMIN: CREATE THE CRON JOB

1.  The system requires a background process that starts automatically and runs continuously, checking for new submissions and promptly grading them in chronological order.   This script must be run as the ```hwcron``` user.

2.  As the ```hwcron``` user, open and edit that user's crontab file:

    ```crontab -e```

3.  Add a line to this file, for example:

     ```0,15,30,45  *  *   *   *     /usr/local/hss/bin/grade_students.sh to_be_graded > /dev/null```

    This line will start a background process as the hwcron user every 15 minutes running the [grade_students.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/grade_students.sh).  If there are no homeworks to grade, this process sleeps and re-awakes repeatedly, then terminates after approximately 16 minutes.  If its a busy submission night, each process will run longer than 15 minutes and multiple processes will run in parallel.  Note that the ```grade_students.sh``` script checks for other processes and will terminate early if 

4.  Note that standard (non error) output of this script is discarded.  You will want to verify that the standard error output is logged or emailed to a responsible user, so problems can be properly addressed.


## ADMIN: COURSE CREATION INSTRUCTIONS 

1. First, locate the [create_course.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/create_course.sh) in the ```bin``` directory of the installation (```/usr/local/hss/bin/create_course.sh``` by default).  _NOTE: This is a copy of the file in the repo with several key variables replaced by the installation script._

2.  Now, as root/sudo, run this script to create a few courses.  For example:

   ```sudo ./create_course.sh f15 csci1200 smithj course_csci1200_tas_www```

   This creates a course for the Fall 2015 semester, with course ID ```csci1200```, head instructor ```smithj``` and TA group ```course_csci1200_tas_www```.  _Note: The TA group must contain the head instructor, any other instructors or head TAs who will help with configuration or builds of the homework, and the special users ```hwphp``` and ```hwcron```._

3.  You can confirm that a directory has been created and populated with initial files in the data directory.  For this example (if you chose the default data directory location) the directory files will be here:

  ```/var/local/hss/courses/f15/csci1200/ ```




