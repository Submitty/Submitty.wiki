### Create a New Gradeable

1.  Only "instructor" level users can create a new gradeable.  After
    logging in, instructors have a black bar at the top of the page
    with various course configuration and maintenance options.

2.  To create a new gradeable, instructor users should click the "New
    Gradeable" button in the top right corner, under the Submitty logo
    (not in the black bar).

3.  Fill out this form (details in the following sections).  Most of
    the fields can be changed later.  2 fields cannot be changed after
    the initial gradeable creation.

    * Unique id of the gradeable.  This id should not have spaces.
      This id will be used as the name of the subdirectory storing
      files for this gradeable, etc.  We suggest "hw01", "lab_12",
      "midterm", "lecture_quiz_2a", etc.

    * Type of gradeable.  (see below)

4.  When you've finished filling out this information press "Add
    Gradeable".


### Types of Gradeables

A "Gradeable" is any single item that will be graded automatically
and/or manually by the instructor/TAs.  We offer 3 basic types of
gradeables: electronic submission, numeric, or checkboxes.


* **_Electronic Submission_** should be used for
   homework/project/exercise file uploads by students (e.g., code,
   .pdfs, images, etc.).  Electronic Submission can be automatically
   graded, fully manually graded, or a combination of both.


* **_Numeric_** is used for data entry of quizzes or exams where the
   scores for each student are a simple array of one or more numbers
   (possibly with a short text comment).  We provide a spreadsheet
   like interface for manual data entry of the numeric scores per
   problem that are summed for a total score.  Or you can just enter
   the total score as a single column.  We also provide a .csv upload
   if you numeric scores for this gradeable are already in an
   electronic format.


* **_Checkpoints_** should be used for manually graded items with one
   or more parts that are marked as full, half, or no credit.  This is
   commonly used for in class exercises (e.g., lab or recitation)
   where the TAs verify the students have completed the exercise and
   demonstrated sufficient competency with the material.  Similar to
   numeric gradeables, we provide a spreadsheet-like interface for
   manual data entry.




### Autograding Configuration Path

 For Electronic File uploads you must specify the autograding
    configuration path.  This is the full path to the config.json file
    stored on the submission server.

    Read more about these automated grading configurations here:  
    [Assignment Configuration](Assignment-Configuration)
    
    If you do not need any automated testing or grading; that is, if
    you are collecting files for the TAs to fully manually grade,
    choose one of the sample assignments.

    __FIXME: FILL IN PATH__



### Gradeable Dates & Times

From the create/edit a gradeable page you can specify (or change):

   * the date/time the homework assignment should open to receive
     student submissions, 

   * the due date/time (plus allowed "late day" submissions), 

   * the date/time the system opens to allow TAs/mentors/graders to
     grade, and

   * the date/time that the TA/mentor grades will be released to
     students.
   
   - how the grading is distributed/assigned to the
     TAs/mentors/graders (into either registration or rotating
     sections)

   - the grading permissions (who can grade this gradeable)



### Grading User Groups

Grading permission denotes the lowest privileged user that may grade
the gradeable. Grading permissions fall into 1 of 4 categories.

    * The highest privileged is (1), "instructor" who has unlimited
      access.

    * Then next highest is (2), "full access grader" who can view and
      edit grades for all sections. 

    * The third highest is (3), "limited access grader" who can only
      see and grade sections or gradeables they are assigned to. 

    * The least privileged user is (4) "student" who has no access to
      grading.

Both full access graders and limited access graders are assigned
sections of students to grade for each gradeable (by registration or
rotating section, see above).  When these users log in to the system
they are presented with only the grading work they have not yet
completed.  The difference between these grading types is that full
access graders can navigate to inspect or regrade any student for that
gradeable (even sections they are not assigned).  Limited access
graders are restricted.



###  Grading by **_Registration Section_** or **_Rotating Section_**.


   *   Gradeables assigned by **_Registration Section_** are graded by
       a fixed set of one or more graders per section across all
       gradeables for the entire term.  For example, grader John is
       assigned to registration sections 1 and 2.  For gradeables
       "g1", "g2", "g3", which are graded by registration section,
       John will always grade the same set of students, those assigned
       to registration section 1 and registration section 2.

       _NOTE: Typically registration section grading should be used for
       lab checkpoint data entry, and exam data entry._


   *   Gradeables assigned by **_Rotating Section_** are graded by a
       set of users per gradeable (not fixed for the entire term).  For
       gradeables "g4", "g5", "g6", which are graded by rotating
       section, John may be assigned different sets of users to
       grade. For "g4" he may grade users assigned to rotating section
       3, for "g5" he may grade users in rotating sections 1 and 2, and
       for "g6" he may not be assigned any rotating sections.

       _NOTE: Often rotating section grading is useful for homework
       grading.  This way each student receives feedback from multiple
       TAs throughout the term.  It can even out differences in grading
       between the TAs and is perceived by the students as being more
       fair (you're not always graded by the "mean" TA)._




### Edit an Existing Gradeable

To edit an existing gradeable, from your main page select the "Edit"
box at the end of the row for that gradeable.

You can change some of the Gradeable information later (e.g., dates
and title).  But you can't change the id, or type of gradeable after
you initially save.  You shouldn't edit the TA rubric after the TAs
have begun grading!



### Build/Debug all Grading Configurations

After adding one or more new electronic submission gradeables, or if
you have modified any of the assignment configuration files, you must
re-run the BUILD_csciXXXX.sh script.

1.  Log in to the server.  Navigate to your top level directory, e.g.

    ```
    /var/local/submitty/courses/f16/csci1200/
    ``` 

2.  Run the script, e.g.:

    ```
    ./BUILD_csci1200.sh
    ``` 

3.  Fix any errors in your configurations, and re-run as necessary.



### Test your Assignment Configurations

1. To manually test your course and assignment configurations, follow
   the [ student submitter instructions ] (STUDENT-SUBMITTER)


2. You can confirm that the files were received by checking this
   directory:

   ```
   /var/local/submitty/courses/f16/csci1200/submissions/ASSIGNMENT_ID/USER_ID/VERSION
   ``` 

   For direct file upload submissions (single file or .zip) this
   directory will contain all submitted files and any directory
   structure contained in the zip file.  In addition to the submitted
   files, in that directory you will also find a
   `.submit.timestamp` file.  This is the time of submission, not
   the time that automated grading started/finished.

   For submission via SVN, this directory will only contain the
   `.submit.timestamp` file.  This timestamp will be used to retrieve
   the state of the repo at the time of submission.


4. For SVN submissions, you may also inspect an archive of the
   files/directory structure SVN repo at submission time in this
   directory:

   ```
   /var/local/submitty/courses/f16/csci1200/checkout/ASSIGNMENT_ID/USER_ID/VERSION
   ```    


5. Once automated testing & grading has completed, you can inspect
   some behind the scenes details of the automated grading by looking
   in this directory:

   ```
   /var/local/submitty/courses/f16/csci1200/results/ASSIGNMENT_ID/USER_ID/VERSION
   ```

   In this directory you will find the `results_grade.txt` summary of
   the automated grading results, and STDOUT, STDERR, execution
   logfiles for each test case.  You will also find log files for the
   compilation, runner, and validation components of automated grading
   that are helpful in debugging assignment configurations.



### RELEASE TA GRADES FOR ONE ASSIGNMENT

_NOTE:  THIS WILL GO AWAY...  PROBABLY? _

1. Log into the hwgrading website (Note: You must be an admin user for
   this course.)

2. From the top menu, choose "Grading Tools" -> "Homework Report"

3. Select which homework you want to publish grades for & press
   "Generate Homework Reports"
 
    _FIXME:  need to explain the checkbox options... _

    After a short pause, you should get a popup saying that the reports were successfully generated.

4. Confirm that the plaintext grade files were generated for each student:

   ``/var/local/submitty/courses/<SEMESTER>/<COURSE>/reports/<ASSIGNMENT>hw01/<STUDENT_USERNAME>.txt``

   Inspect these plaintext files, and make sure the full report from
   the autograder (including hidden grades) is pasted within the file,
   the title, description, & numerical grades (from each part of the TA
   grading rubric) are visible, and any custom notes from the TA appear
   correctly.

5. To publish these files to the students, edit:

   ``/var/local/submitty/courses/f16/csci1200/config/class.json``

   For the specific homework, set this flag to true:

   ``"ta_grade_released":true,``

6. The file should now be visible on the submission page for that
   assignment, just below the testing/autograde information.

7. If a TA regrades a student to change the grade or comments to the
   student, the new grade won't be visible until the reports are
   re-generated.
