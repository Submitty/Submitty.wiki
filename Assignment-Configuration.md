1. To allow backups and re-use of assignment configurations, we
   recommend that assignment configurations be prepared in a separate
   directory/repository.  

   Because the assignment configuration may contain hidden input
   examples, solution output, and/or solution code that that should
   not be publicly available to students, so this repository should be
   private or shared only with other instructors or teaching
   assistants.


2. Here is the general structure of a homework configuration directory:
   
   ```
   csci_1200_hw01
   ├── config.h
   ├── test_input                    [ optional ]
   │   └── input_1.txt
   │   └── input_2.txt
   │   └── input_3.txt
   ├── test_output                   [ optional ]
   │   └── output_1.txt
   │   └── output_2.txt
   │   └── output_3.txt
   ├── test_code                     [ optional ]
       └── instructor_code_1.cpp
       └── instructor_code.h
   ```


3. Study the provided sample assignments here:
   [sample_files/sample_assignment_config]
   (https://github.com/Submitty/Submitty/tree/master/sample_files/sample_assignment_config)
   directory.


4. Each assignment configuration will have a top level directory with
   a ```config.h``` file.  The configuration file enumerates the
   sequence of test cases that are essentially LINUX command lines
   that should be run while testing the student's program.  Each
   command line is accompanied by one or more comparison functions
   that award points to the result of that test case.

   The configuration file also
   [grading/default_config.h]
   (https://github.com/Submitty/Submitty/blob/master/grading/default_config.h)

5. If running/testing the assignment requires input text (or similar)
   files, place them in a ```test_input``` directory.  After
   compilation is completed, these files will be copied into the
   temporary run/test directory.


6. If validation/grading the assignment requires output (text or
   similar) files, place them in a ```test_output``` directory.  Only
   _after_ all tests have been run, will these files be copied into
   the temporary run/test directory for comparison.


7. If the assignment relies on code provided by the instructor, create
   a ```test_code``` directory and place the necessary files (and any
   necessary directory structure) in this directory.

   _NOTE: The system creates a temporary directory for compilation, copies
   the students files to this location, and then copies any
   files/directories from the ```test_code``` directory (thus allowing
   instructor files with not-to-be-modified provided code to overwrite
   student files of the same name)._

   After compilation is completed, only the executable files are
   copied to the temporary directory for running/testing the code.



## Customizing your ```config.h``` file

This sample will demonstrate the basic structure of your config.h  



List of applicable RLIMIT properties and default settings
```
RLIMIT_CPU           10                  // 10 seconds per test
RLIMIT_FSIZE         100*1000            // 100 KB created file size
RLIMIT_DATA          500*1000*1000       // 500 MB heap
RLIMIT_STACK         500*1000*1000       // 500 MB stack
RLIMIT_CORE          0                   // Don't allow core files
RLIMIT_RSS           RLIM_INFINITY       // Deprecated
RLIMIT_NPROC         0                   // No additional processes
RLIMIT_NOFILE        100                 // 100 file descriptors
RLIMIT_MEMLOCK       500*1000*1000       // 500 MB RAM
RLIMIT_AS            1*1000*1000*1000    // 1 GB virtual memory address space
RLIMIT_LOCKS         100                 // 100 files open
RLIMIT_SIGPENDING    0
RLIMIT_MSGQUEUE      0
RLIMIT_NICE          RLIM_INFINITY
RLIMIT_RTPRIO        0
RLIMIT_RTTIME        0
```

List of STDOUT comparison functions:
* ```myersDiffbyLinebyWord```
* ```myersDiffbyLineNoWhite```
* ```myersDiffbyLine```
* ```myersDiffbyLinebyChar```
* ```myersDiffbyLinebyCharExtraStudentOutputOK```

List of STDERR warning functions:
* ```warnIfNotEmpty```
* ```errorIfNotEmpty```
* ```errorIfEmpty```

## Directory Structure

This is the server's directory structure for a course.  Directories/files listed in braces (e.g. ```{semesters}```) indicate a _set of_ directories/files, while those without braces are _specific_ directories/files.

```
var
└── local
    └── hss
        └── courses
            └── {semesters}
                └── {courses}
                    ├── bin
                    |   └── {course assignments}
                    |       └── {autograder executables}
                    ├── config
                    |   └── {course and assignment json config files}
                    ├── results
                    |   └── {course assignments}
                    |       └── {students}
                    |           └── {submissions}
                    |               └── {grades, logs, myers-diff data}
                    ├── submissions
                    |   └── {course assignments}
                    |       └── {students}
                    |           └── {submissions}
                    |               └── {student source code, readme, timestamp}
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