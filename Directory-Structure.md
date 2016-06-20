1. Login to the homework server.  _NOTE: If you are a developer/admin,
   you will need to switch user to the instructor user for that
   specific course, e.g.: `sudo su smithj`_


2. Go to the top level directory for that course.  For example:

   ``` 
   cd /var/local/hss/courses/f15/csci1200/ 
   ```

   _NOTE: If your course is cross-listed (e.g., 4000 level for
   undergraduates 6000 level for graduate students), you probably want
   to choose just one course number for the directory.  You can assign
   students to different registration sections to help organize the
   rainbow grades chart._


3.  Here is an overview of the course directory structure:


   ```
   var
   └── local
       └── hss
           └── courses
               └── {semesters}          [e.g., "f15", "s16", "f16", ... ]
                   └── {courses}        [e.g., "csci1100", "csci1200", ... ]
                       ├── BUILD_{course_name}.sh
                       ├── bin
                       |   └── {course assignments}   [e.g., "hw01", "hw02", ... ]
                       |       └── {autograder executables}
                       ├── config
                       |   └── {course and assignment json config files}
                       ├── results
                       |   └── {course assignments}
                       |       └── {students}         [e.g., "jonesa", "smithj", ... ]
                       |           └── {versions}     [e.g., "1", "2", "3", ... ]
                       |               └── {grades, logs, myers-diff data}
                       ├── submissions
                       |   └── {course assignments}
                       |       └── {students}
                       |           └── user_assignment_settings.json
                       |           └── {versions}
                       |               └── {student source code, readme, timestamp if it is a single-part homework}
                       |               └── {parts if it is a multi-part homework}  [e.g., "part1", "part2", "part3", ... ]
                       |                   └── {student source code, readme, timestamp}
                       ├── test_code
                       |   └── {course assignments}
                       |       └── {instructor source code files used in assignment}
                       ├── test_input
                       |   └── {course assignments}
                       |       └── {input text files used for grading}
                       └── test_output
                           └── {course assignments}
                               └── {text files of expected outputs}
   ```
   

4. In that directory, you'll find a copy of the [build_course.sh
   script](../blob/master/bin/build_course.sh),
   named ```BUILD_csci1200.sh``` containing customizations for your
   course.

   _NOTE: The configuration starts with a few sample assignment
   configurations from the repository that will help developers test
   the installation._

   _FIXME: SOON THIS FILE WILL NOT BE MANUALLY EDITED._


    If desired, add and/or comment out assignments in the
   ```BUILD_csci1200.sh``` script to customize your course.  Each
   ```build_homework``` line in this file corresponds to an assignment
   configuration.


   For more details, please see: [Course Management: Assignment
   Configuration
   Details](Assignment-Configuration)


5. Edit the ```config/class.json``` file for your course.

   First, you'll want to add yourself and other instructors/TAs to the
   ```dev_team``` list.

    ```"dev_team": [ "smithj", "jonesa", "brownt" ],```

  _FIXME: SOON THIS FILE WILL NOT BE MANUALLY EDITED._

   Each time you add an assignment, you will add an entry for that
   assignment.  Be sure to use the same id as in your
   BUILD_csci1200.sh script.



6. Run the build_course script.  _NOTE: You will need to re-run this
   script each time you add or modify an assignment._

   ```./BUILD_csci1200.sh ```

   NOTE: The script copies your homework configuration and testing
   files to the different subdirectories (```build```,
   ```test_code```, ```test_input```, ```test_output```, and
   ```config```), and compiles the ```config.h``` file with the core
   grading code located in
   [/usr/local/hss/src/grading/](https://github.com/Submitty/Submitty/tree/master/grading)
   to produce executables (stored in the ```bin``` diretory) that will
   be used for grading each submission.




