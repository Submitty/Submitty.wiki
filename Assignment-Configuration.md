## Where to Store your Assignment Configurations

To allow backups and re-use of assignment configurations, we recommend
that assignment configurations be prepared in a separate version
controlled repository (e.g, GIT).

The assignment configuration may contain hidden input examples,
solution output, and/or solution code that should not be publicly
available to students.  Thus, this repository should be private or
shared only with other instructors or teaching assistants.

For example, we suggest storing these per course private repositories
on the server, with controlled permissions.  For example:

```
/var/local/submitty/private_course_repositories/computer_science_1/
/var/local/submitty/private_course_repositories/data_structures/
etc.
```


## Overall Structure of an Assignment Configuration


You can study the provided sample assignment configurations here:
[sample_files/sample_assignment_config]
(https://github.com/Submitty/Submitty/tree/master/sample_files/sample_assignment_config)

Each assignment configuration will have a top level directory with a
```config.json``` file.  Here is the general structure of a homework
configuration directory:
   
   ```
   my_python_homework
   ├── config.json                   [ required ]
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



## Phases of Autograding


#### First Phase:  Compilation

1. We create a temporary directory

2. The students submitted files are copied into the temporary
   directory.

3.  TheDuring the first phase of autograding, the submitted
   files are copied to a temporary directory, and necessaIf
   running/testing the assignment requires input text (or similar)
   files, place them in a ```test_input``` directory.  After
   compilation is completed, these files will be copied into the
   temporary run/test directory.


#### Second Phase* **Execution** If validation/grading the assignment requires output (text or
   similar) files, place them in a ```test_output``` directory.  Only
   _after_ all tests have been run, will these files be copied into
   the temporary run/test directory for comparison.


#### **Validation** If the assignment relies on code provided by the instructor, create
   a ```test_code``` directory and place the necessary files (and any
   necessary directory structure) in this directory.

   _NOTE: The system creates a temporary directory for compilation, copies
   the students' files to this location, and then copies any
   files/directories from the ```test_code``` directory (thus allowing
   instructor files with not-to-be-modified provided code to overwrite
   student files of the same name)._

   After compilation is completed, only the executable files are
   copied to the temporary directory for running/testing the code.






## Detailed Specification of a ``config.json`` file

You are allowed to have C/C++ style comments in a config.json file.
These will be removed before compilation of the autograding
executables.  




## Specification of a Testcase


Field: "type"
Type: string, one of "compilation", "file_check", "execution"
Default value: "execution"

Each test case has a type, the type dictates whether actions are
necessary for that test case during the different phases of
autograding (compilation, execution, and validation).





Field: "title"
Type: string
[ Required ]


Field: "details"
Type: string
[ OPTIONAL ]
Default value: ""


Field: "points"
Type: integer
Default value: 0


Field: "hidden"
Type: boolean
Default value: false


Field: "extra_credit"
Type: boolean
Default value: false


Field: "filename"
Type: string or array of strings
[ Required for File exists and compilation ]


Field: "executable_name"
Type: string or array of strings
[ Required for compilation ]

FIXME:  Should we rename/collapse this field to to filename??


Field: "command"
Type: string -or- array of strings

NOTE: simple wildcards allowed

Required for "compilation" and "execution" test cases.  Not allowed
for "file_check" test cases.

Each string command should be a LINUX command line that will be
executed during either the compilation or executation phases of
automated grading.



Field: "validation"
Type : array of validation objects

Required for "compilation" and "execution" test cases.  Not allowed
for "file_check" test cases.

Default value...  we automatically add checks for STDOUT.txt,
STDERR.txt, and the Execution Logfile...

If it's a STDERR.txt file for a Compilation... 


## Specification of a Validation Object


Field: "method"
Type : string
[ REQUIRED ]


Available methods:
These first four methods only require that you specify a filename.
* warnIfNotEmpty - Will throw a warning, but not cause the test to fail if the specified file is not empty
* errorIfNotEmpty - Will cause the test to fail if the specified file is not empty
* warnIfEmpty - Will throw a warning, but not cause the test to fail if the specified file is empty
* errorIfEmpty - Will cause the test to fail if the specified file is empty

These methods require a filename, instructor_file and optionally a deduction to be applied against the percentage of the file that is different.
* myersDiffbyLinebyWord - Runs the diff on a line by line basis focusing only on whole words being different
* myersDiffbyLineNoWhite - Runs the diff ignoring white space?
* myersDiffbyLine - Runs the diff on a line by line basis marking only the lines as different, not the exact contents that are different
* myersDiffbyLinebyChar - Runs the diff on a line by line basis marking the exact characters that differ
* myersDiffbyLinebyCharExtraStudentOutputOk  - Same as the above diff, but ignores extra lines that are in the student's output that aren't in the expected output
* diffLineSwapOk - Runs the diff, but allows the order of lines to be different between expected and the actual

The two methods are available only when running a java program (and using the associated JARS):
* EmmaCoverageReportGrader - This uses the additional field ```coverage_threshold``` to compare against for test success
* EmmaInstrumentationGrader
* JUnitTestGrader - This is for when running a test file directly through JUnit. The ```num_tests``` field should be defined as the expected number of JUnit tests to be run.
* MultipleJUnitTestGrader - This should used when using the provided TestRunner command which when passed a folder scans through and runs JUnit programmatically on files


Field: "actual_file"
Type : string or array of strings   
[ REQUIRED?? ]
NOTE: simple wildcards allowed



Field: "expected_file"
Type : string or array of strings   
[ OPTIONAL ]
NOTE: simple wildcards allowed



Field: "deduction"
Type : floating point, in range [ 0.0, 1.0 ]
Default Value: 1 / number of non-default validation objects in the "validation" array






## Customizing Resource Limitations

The instructor can override various resource limitations for the
testing process.  The default values for these resource limits are
specified here: [grading/default_config.h]
(../blob/master/grading/default_config.h)


## Customizing System Call Restrictions

The instructor can also override the default restrictions on use of
system call within the student code by whitelisting additional
categories of system calls: [grading/system_call_categories.h]
(../blob/master/grading/system_call_categories.h)
[grading/seccomp_functions.cpp]
(../blob/master/grading/seccomp_functions.cpp)






