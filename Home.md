## ADMIN: SETUP/INSTALLATION INSTRUCTIONS (NEW! SUMMER 2015)
Computer Science Labstaff is providing these documents to assist RCOS development efforts.  This documentation is _in progress_.   The first two links are locked to read-only as a preventative measure against Internet vandalism.  Please contact labstaff over any questions/feedback.

1. [VM Setup](https://docs.google.com/document/d/198CYDic6g3Wxofnr67toRETvSrSXXyePbWjxWEc_Qeo/edit?usp=sharing)

2. [Server Install](https://docs.google.com/document/d/1IUJY4Six-EH28YFoqtN4Rsx1bHFYx9FuPyUVRraHspU/edit?usp=sharing)

3. Clone the github repository to a directory on your local machine.  Checkout the desired branch/commit.
  _NOTE: We suggest ``` /usr/local/hss/GIT_CHECKOUT_HWserver ```, but this is not required._

4. In the top level of the checkout, you'll find the [CONFIGURE.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/CONFIGURE.sh) script.  Run this script. 

 ``` ./CONFIGURE.sh ```

  _NOTE: Options for customization will be available in future versions.  The CONFIGURE.sh script creates an INSTALL.sh script, in the same directory._

5. As root/sudo, run the INSTALL.sh script.  _NOTE: This is a copy of the [bin/INSTALL_template.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/INSTALL_template.sh) script, with the key variables filled in._

 ``` ./INSTALL.sh ```

  To first clean out any previous installation (code only, leaves data directory intact), run

 ``` ./INSTALL.sh clean ```

6. If there are existing courses in the data directory, it's a good idea to re-build all courses and all assignments.  Note: This does not delete any previously submitted assignments.

   _FIXME: FILLIN THIS INFORMATION_

7.  And let the instructor's know in case they need to regrade any previously submitted assignments.

   _FIXME: FILLIN THIS INFORMATION_

## ADMIN: CREATE THE CRON JOB

1.  The system requires a background process that starts automatically and runs continuously, checking for new submissions and promptly grading them in chronological order.   This script must be run as the ```hwcron``` user.

2.  As the ```hwcron``` user, open and edit that user's crontab file:

    ```crontab -e```

3.  Add a line to this file, for example:

     ```0,15,30,45  *  *   *   *     /usr/local/hss/bin/grade_students.sh /usr/local/hss /var/local/hss to_be_graded > /dev/null```

    This line will start a background process as the hwcron user every 15 minutes running the [grade_students.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/grade_students.sh).  If there are no homeworks to grade, this process sleeps and re-awakes repeatedly, then terminates after approximately 16 minutes.  If its a busy submission night, multiple processes will run in parallel.

4.  Note that standard (non error) output of this script is discarded.  You will want to verify that the standard error output is logged or emailed to a responsible user, so problems can be properly addressed.


## ADMIN: COURSE CREATION INSTRUCTIONS (NEW! SUMMER 2015)

1. First, locate the [create_course.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/create_course.sh) in the ```bin``` directory of the installation (```/usr/local/hss/bin/create_course.sh``` by default).  _NOTE: This is a copy of the file in the repo with several key variables replaced by the installation script._

2.  Now, as root/sudo, run this script to create a few courses.  For example:

   ```sudo ./create_course.sh f15 csci1200 smithj course_csci1200_tas_www```

   This creates a course for the Fall 2015 semester, with course ID ```csci1200```, head instructor ```smithj``` and TA group ```course_csci1200_tas_www```.  _Note: The TA group must contain the head instructor, any other instructors or head TAs who will help with configuration or builds of the homework, and the special users ```hwphp``` and ```hwcron```._

3.  You can confirm that a directory has been created and populated with initial files in the data directory.  For this example (if you chose the default data directory location) the directory files will be here:

  ```/var/local/hss/courses/f15/csci1200/ ```


## INSTRUCTOR: COURSE MANAGEMENT INSTRUCTIONS (NEW! SUMMER 2015)

1. As the instructor user (``` smithj ``` in the above example), go to the top level directory for that course.  For example:

  ``` cd /var/local/hss/courses/f15/csci1200/ ```

2. In that directory, you'll a copy of the  [build_course.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/build_course.sh), named ```BUILD_csci1200.sh``` and containing customizations for your course.  Edit the file as needed and run this script.  _NOTE: Each time you add an assignment, you must add a line to this file._

3. Each time you make changes to the ```BUILD_csci1200.sh``` file, you must run the script which copies the configuration and testing files to the different subdirectories (build, test_code, test_input, test_output, and config).  See XXX_SOME_OTHER_PAGE_XXX for more information on the course directory structure.

3. Edit the config/class.json file for your course.  Each time you add an assignment, you will add an entry for that assignment.  Be sure to use the same id as in your BUILD_csci1200.sh script.  See also _FILL IN NAME OF PAGE_ documentation for more options on class configuration.

### Grading
Submissions go to _"$YourClass/submissions/$hwID/$username/$SubmisionNumber"_
Grades and outputs go to _"$YourClass/results/$hwID/$username/$SubmisionNumber"_


#### Re-grade
Just run ```touch to_be_graded/$YourClass__$hwID__$username__$SubmisionNumber```



## Modules
### Myers Difference
### Simple Difference
A naive comparison between student and instructor output. Since this does a per character comparision, insertions or deletions will cause a shift in the indices being compared, so errors in the beginning will propagate and cause the entire output to be wrong. While useful for quick small output, not recommended for large bodies of text unless instructor desires to be strict on formatting of expected output.
See [Naive Difference](https://github.com/JFrei86/HWserver/wiki/Naive-Difference)
### Token Searching
### Cleaning Text
Used for formatting raw output from students and converting the format for various other modules. This module is a dependency for a majority of the modules in this library and will be required for creating custom grading modules. See the link below:
See [Cleaning Text](https://github.com/JFrei86/HWserver/wiki/Cleaning-Text)
### Text Masking
### Custom Modules
## Validation
## Runner
## Test Cases
### Format
### Filename Fields
### Command
### Checks
## Site
### Diff Viewer
The diff viewer is used to display the difference between a student's solution and an instructor's solution on a webpage.

It does this by taking in the student's answer, the instructor's answer, and a file describing the line and character differences (see [difference.json](difference-file)).

See [diff viewer](diff-viewer)