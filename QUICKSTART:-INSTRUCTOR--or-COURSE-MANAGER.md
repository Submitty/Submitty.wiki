
## INSTRUCTOR: COURSE MANAGEMENT INSTRUCTIONS 

1. Login to the homework server.  _NOTE:  If you are a developer/admin, you will need to switch user to the instructor user for that specific course, e.g.:  ```sudo su smithj```_

2.  Go to the top level directory for that course.  For example:

  ``` cd /var/local/hss/courses/f15/csci1200/ ```

    _NOTE: If your course is cross-listed (e.g., 4000 level for undergraduates 6000 level for graduate students), you probably want to choose just one course number for the directory.  You can assign students to different sections ("lab sections") to help organize the rainbow grades chart._

3. In that directory, you'll find a copy of the  [build_course.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/build_course.sh), named ```BUILD_csci1200.sh``` containing customizations for your course.  

   _NOTE: The configuration starts with a few sample assignment configurations from the repository that will help developers test the installation._  

4. If desired, add and/or comment out assignments in the ```BUILD_csci1200.sh``` script to customize your course.  
  Each ```build_homework``` line in this file corresponds to an assignment configuration.

5. As needed, create or modify the configurations for each assignment.  We recommend that you store your assignment configurations in either a shared or private repository as appropriate.

   For more details, please see:
   [Course Management: Assignment Configuration Details](https://github.com/RCOS-Grading-Server/HWserver/wiki/Course-Management:-Assignment-Configuration-Details)

6. Edit the ```config/class.json``` file for your course.  

  First, you'll want to add yourself and other instructors/TAs to the ```dev_team``` list.  

  ```"dev_team": [ "smithj", "jonesa", "brownt" ],```

  Each time you add an assignment, you will add an entry for that assignment.  Be sure to use the same id as in your BUILD_csci1200.sh script.  

  For more details, please see: _FIXME: FILL IN PAGE OF DOCUMENTATION ON CLASS CONFIGURATION_.

  _FIXME:  We should automate the generation of this file..._


7. Run the build_course script.  _NOTE: You will need to re-run this script each time you add or modify an assignment._

   ```./BUILD_csci1200.sh ```

   NOTE:  The script copies your homework configuration and testing files to the different subdirectories (```build```, ```test_code```, ```test_input```, ```test_output```, and ```config```), and compiles the ```config.h``` file with the core grading code located in [/usr/local/hss/src/grading/](https://github.com/RCOS-Grading-Server/HWserver/tree/master/grading) to produce executables (stored in the ```bin``` diretory) that will be used for grading each submission.  




## INSTRUCTOR: CREATING STUDENT ACCOUNTS  

The instructions below will grant access to students in your course to the homework submission site.  

_Note:  When you need to add a few late add students to your course, you only need to put the userids for the new accounts in this file.  All previously added accounts are unchanged.  Similarly, if you include the userid of a student who already has an account, it will not change that account._

When finished creating accounts, delete all of the names from the file, so it is ready for the next instructor to add their students.

For courses requiring subversion repositories:  

 1.  Edit ```/var/local/hss/instructors/svnlist``` to contain a list of new RCS userids to add (one per line).   

 2.  Execute:

     ```sudo /usr/local/hss/bin/new.svnuser.pl ```

    If there are no errors, 

      ```sudo apache2ctl graceful```

All other classes:  

1.   Edit ```/var/local/hss/instructors/rcslist``` to contain a list of new RCS userids to add (one per line)  

2.   Execute 

     ```sudo /usr/local/hss/bin/rcsonly.pl```

Add students to database

1.   Get the .xlsx spreadsheet with student registration details for your course.  

2.   Make sure it only contains the header row, and a row for each student in your class (don't delete the header row, don't delete any columns).

    * __RPI Computer Science Instructors:__
    
        * Do _not_ edit the class list spreadhseet as given to you by a department administrative assistant.

        * Do convert the spreadsheet to a CSV file (comma delimited) using Microsoft Office Excel, Libre Office Calc, or other similar spreadsheet software.

    * __Instructors at other Universities:__  Currently, the CSV file expected is designed around RPI's enrollment data.  To imitate:

        1. Create a CSV, comma delimited, with 23 columns/fields per row.

        2. The first row is header information.  It is skipped, but must exist.  Since it is skipped, each column/field of the first row can be all empty data.

        3. In the remaining rows (__count 0 based__):

            * Column 6: Student's enrolled section ID (integer value)

            * Column 11: Student's last name

            * Column 12: Student's first name

            * Column 14: Student's university email address

                * The student's e-mail address is used to determine the student's campus computer systems identification.  e.g. ```doej@anyuniversity.edu``` will imply ```doej``` as the student's campus computer systems identification.  This information is currently used to authenticate a student's login to the system.  Therefore, __This column/field _cannot_ be empty.__

            * The remaining columns/fields are ignored and can be empty.

            * [Issue #239](https://github.com/RCOS-Grading-Server/HWserver/issues/239) is open to address this.

3.   Log in to the hwgrading website.  (You must be an administrator for that course.)

4.   upload classlist  
  Select System Management, Upload Classlist, and then Browse to select the file.


## INSTRUCTOR: TEST & DEBUG YOUR COURSE & ASSIGNMENT CONFIGURATIONS

1.  To manually test your course and assignment configurations, follow the student submitter instructions:

    [QUICKSTART: STUDENT HOMEWORK SUBMITTER](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-STUDENT-HOMEWORK-SUBMITTER)


2.  You can confirm that the files were received by checking this directory: 

    ```/var/local/hss/courses/f15/csci1200/submissions/ASSIGNMENT_ID/USER_ID/VERSION ``` 

    For direct file upload submissions (single file or .zip) this directory will contain all submitted files and any directory structure contained in the zip file.   In addition to the submitted files, in that directory you will also find a ```.submit.timestamp``` file.  This is the time of submission, not the time that automated grading started/finished.

    For submission via SVN, this directory will only contain the ```.submit.timestamp``` file.  This timestamp will be used to retrieve the state of the repo at the time of submission.


3.  Once automated testing & grading has completed, you can inspect some behind the scenes details of the automated grading by looking in this directory:

    ```/var/local/hss/courses/f15/csci1200/results/ASSIGNMENT_ID/USER_ID/VERSION ```

   In this directory you will find the ```.submit.grade``` summary of the automated grading results, and STDOUT, STDERR, execution logfiles for each test case.   You will also find log files for the compilation, runner, and validation components of automated grading that are helpful in debugging assignment configurations.  

   See also  XXXXX (another page) for more details.

4.  For SVN submissions, you may also inspect an archive of the files/directory structure SVN repo at submission time in this directory:

    ```/var/local/hss/courses/f15/csci1200/checkout/ASSIGNMENT_ID/USER_ID/VERSION ```


## INSTRUCTOR: BATCH REGRADE PREVIOUSLY SUBMITTED ASSIGNMENTS

If you have made changes to the configuration for an assignment and want to reprocess your previous submissions, or an error in the assignment configuration was detected after students submitted homeworks, you can queue these previous submissions for regrading by using the [regrade.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/regrade.sh).

1.  For example, to regrade student smithj's 5th submission for hw02, run this command:

    ```/usr/local/hss/bin/regrade.sh /var/local/hss/courses/f15/csci1200/submissions/hw02/smithj/5 ```

2.  Instead to regrade every version of student smithj's hw02, run this command:

    ```/usr/local/hss/bin/regrade.sh /var/local/hss/courses/f15/csci1200/submissions/hw02/smithj ```

3.  And to regrade all students submissions of hw02, run this command:

    ```/usr/local/hss/bin/regrade.sh /var/local/hss/courses/f15/csci1200/submissions/hw02 ```

4.  Note that if the number of submissions matching the specified pattern is greater than 50, the script will require interactive confirmation before queueing those homework submissions for reprocessing.

5.  You may also want to use the [grading_done.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/grading_done.sh) to keep track of the progress in reprocessing a large set of submissions.

    ```/usr/local/hss/bin/grading_done.sh ```


## INSTRUCTOR: OPEN ASSIGNMENT FOR STUDENT SUBMISSIONS

1.  To release an assignment and accept submission from non-dev_team members, edit:

    ``/var/local/hss/courses/f15/csci1200/config/class.json``

    For the specific homework, set this flag to true:

   ``"released":true,``


## INSTRUCTOR: PREPARE GRADING DATABASE INSTRUCTIONS

The database for your course will be named ```hss_csci1200_f15``` (replace ```csci1200``` and ```f15``` with your course id and term).  After the sysadmin has created the database, and populated the users table with the names of all instructors and teaching assistants for this course:

1.  Configure site settings by navigating to the /account/admin-config.php (for example, https://hwgrading/account/admin-config.php?course=csci1100). There are several options to manage course name, default values, acceptable file extensions for submissions, etc. Configure them as desired.

2.  Populate ```relationships_users table```  
    Verify the section_id and determine the user_id of each person being added with:  
        select * from sections;  
        select * from users;  
        
    Add to relationships users with something along the lines of:  
        insert into relationships_users (user_id,section_id) values (3,6);  

3.  Populate the ```students``` table

    When on the TAGrading site (as an administrator account), navigate to /account/admin-classlist.php and choose a CSV file that contains all students.

4.  Add rubrics & specify hw grading assignments (if used)

    _FILLIN add details...._

5.  Adjust late days for per student, per assignment extensions

    _NOTE: manual right now...   eventually replace with webform_


## INSTRUCTOR: RELEASE TA GRADES FOR ONE ASSIGNMENT

1. Log into the hwgrading website  (Note: You must be an admin user for this course.)

2.  From the top menu, chooose "Grading Tools" -> "Homework Report"

3.  Select which homework you want to publish grades for & press "Generate Homework Reports"
 
    _FIXME:  need to explain the checkbox options... _

    After a short pause, you should get a popup saying that the reports were successfully generated.

4.  Confirm that the plaintext grade files were generated for each student:

    ``/var/local/hss/courses/<SEMESTER>/<COURSE>/reports/<ASSIGNMENT>hw01/<STUDENT_USERNAME>.txt``

    Inspect these plaintext files, and make sure the full report from the autograder (including hidden grades) is pasted within the file, the title, description, & numerical grades from each part of the TA grading rubric are visible, and any custom notes from the TA appear correctly.

5.  To publish these files to the students, edit:

    ``/var/local/hss/courses/f15/csci1200/config/class.json``

    For the specific homework, set this flag to true:

    ``"ta_grade_released":true,``

6.  The file should now be visible on the submission page for that assignment, just below the testing/autograde information.

7.  If a TA regrades a student to change the grade or comments to the student, the new grade won't be visible until the reports are re-generated.


## INSTRUCTOR: MANAGING COURSE GRADES

[Instructions for preparing "Rainbow Grades Chart"](https://github.com/RCOS-Grading-Server/HWserver/wiki/Rainbow-Grades-Chart)
