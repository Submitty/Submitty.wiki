## INSTRUCTOR: TEST & DEBUG YOUR COURSE & ASSIGNMENT CONFIGURATIONS

1. To manually test your course and assignment configurations, follow
   the student submitter instructions:

   [STUDENT SUBMITTER]
   (https://github.com/Submitty/Submitty/wiki/STUDENT-SUBMITTER)


2. You can confirm that the files were received by checking this directory: 

   ```/var/local/hss/courses/f15/csci1200/submissions/ASSIGNMENT_ID/USER_ID/VERSION ``` 

   For direct file upload submissions (single file or .zip) this
   directory will contain all submitted files and any directory
   structure contained in the zip file.  In addition to the submitted
   files, in that directory you will also find a
   ```.submit.timestamp``` file.  This is the time of submission, not
   the time that automated grading started/finished.

   For submission via SVN, this directory will only contain the
   ```.submit.timestamp``` file.  This timestamp will be used to
   retrieve the state of the repo at the time of submission.


3. Once automated testing & grading has completed, you can inspect
   some behind the scenes details of the automated grading by looking
   in this directory:

   ```/var/local/hss/courses/f15/csci1200/results/ASSIGNMENT_ID/USER_ID/VERSION ```

   In this directory you will find the ```.submit.grade``` summary of
   the automated grading results, and STDOUT, STDERR, execution
   logfiles for each test case.  You will also find log files for the
   compilation, runner, and validation components of automated grading
   that are helpful in debugging assignment configurations.

   See also  XXXXX (another page) for more details.

4. For SVN submissions, you may also inspect an archive of the
   files/directory structure SVN repo at submission time in this
   directory:

   ```/var/local/hss/courses/f15/csci1200/checkout/ASSIGNMENT_ID/USER_ID/VERSION ```


## INSTRUCTOR: OPEN ASSIGNMENT FOR STUDENT SUBMISSIONS

1. To release an assignment and accept submission from non-dev_team
   members, edit:

   ``/var/local/hss/courses/f15/csci1200/config/class.json``

   For the specific homework, set this flag to true:

   ``"released":true,``


## INSTRUCTOR: PREPARE GRADING DATABASE INSTRUCTIONS

The database for your course will be named ```hss_csci1200_f15```
(replace ```csci1200``` and ```f15``` with your course id and term).
After the sysadmin has created the database, and populated the users
table with the names of all instructors and teaching assistants for
this course:

1. Configure site settings by navigating to the
   /account/admin-config.php (for example,
   https://hwgrading/account/admin-config.php?course=csci1100). There
   are several options to manage course name, default values,
   acceptable file extensions for submissions, etc. Configure them as
   desired.

2. Populate the ```students``` table

   When on the TAGrading site (as an administrator account), navigate
   to /account/admin-classlist.php and choose a CSV file that contains
   all students.

3. Add rubrics & specify hw grading assignments (if used)

   _FILLIN add details...._

4. Adjust late days for per student, per assignment extensions

   _NOTE: manual right now...   eventually replace with webform_


## INSTRUCTOR: RELEASE TA GRADES FOR ONE ASSIGNMENT

1. Log into the hwgrading website (Note: You must be an admin user for
   this course.)

2. From the top menu, chooose "Grading Tools" -> "Homework Report"

3. Select which homework you want to publish grades for & press
   "Generate Homework Reports"
 
    _FIXME:  need to explain the checkbox options... _

    After a short pause, you should get a popup saying that the reports were successfully generated.

4. Confirm that the plaintext grade files were generated for each student:

   ``/var/local/hss/courses/<SEMESTER>/<COURSE>/reports/<ASSIGNMENT>hw01/<STUDENT_USERNAME>.txt``

   Inspect these plaintext files, and make sure the full report from
   the autograder (including hidden grades) is pasted within the file,
   the title, description, & numerical grades from each part of the TA
   grading rubric are visible, and any custom notes from the TA appear
   correctly.

5. To publish these files to the students, edit:

   ``/var/local/hss/courses/f15/csci1200/config/class.json``

   For the specific homework, set this flag to true:

   ``"ta_grade_released":true,``

6. The file should now be visible on the submission page for that
   assignment, just below the testing/autograde information.

7. If a TA regrades a student to change the grade or comments to the
   student, the new grade won't be visible until the reports are
   re-generated.
