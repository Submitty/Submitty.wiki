A "Gradeable" is any single item that will be graded automatically
and/or manually by the instructor/TAs.  We offer 3 basic types of data
entry for gradeables: electronic submission, numeric, or checkboxes.

1.  Use the "create/edit a gradeable" form to create a new gradeable.
    _NOTE: In order to use this form, the user must be marked as
    "instructor" for this course in the database._

2.  If you have modified or added a new electronic submission, you
    must re-run the BUILD_csciXXXX.sh script.


3. To manually test your course and assignment configurations, follow
   the student submitter instructions:

   [STUDENT SUBMITTER]
   (https://github.com/Submitty/Submitty/wiki/STUDENT-SUBMITTER)


4. You can confirm that the files were received by checking this directory: 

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


4. For SVN submissions, you may also inspect an archive of the
   files/directory structure SVN repo at submission time in this
   directory:

   ```/var/local/hss/courses/f15/csci1200/checkout/ASSIGNMENT_ID/USER_ID/VERSION ```    


5. Once automated testing & grading has completed, you can inspect
   some behind the scenes details of the automated grading by looking
   in this directory:

   ```/var/local/hss/courses/f15/csci1200/results/ASSIGNMENT_ID/USER_ID/VERSION ```

   In this directory you will find the ```.submit.grade``` summary of
   the automated grading results, and STDOUT, STDERR, execution
   logfiles for each test case.  You will also find log files for the
   compilation, runner, and validation components of automated grading
   that are helpful in debugging assignment configurations.



6. From the create/edit a gradeable page you can specify (or change):

   - the date/time the homework assignment should open to receive
     student submissions, 

   - the due date/time (plus allowed "late day" submissions), 

   - the date/time the system opens to allow TAs to grade, and

   - the date/time that the TA grades will be released to students.





_NOTE:  THIS WILL GO AWAY...  PROBABLY? RELEASE TA GRADES FOR ONE ASSIGNMENT_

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
