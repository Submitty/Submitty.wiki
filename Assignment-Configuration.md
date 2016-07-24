1. To allow backups and re-use of assignment configurations, we
   recommend that assignment configurations be prepared in a separate
   directory/repository.  

   Because the assignment configuration may contain hidden input
   examples, solution output, and/or solution code that should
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

   The instructor can override various resource limitations for the
   testing process.  The default values for these resource limits are
   specified here: [grading/default_config.h]
   (../blob/master/grading/default_config.h)

   The instructor can also override the default restrictions on use of
   system call within the student code by whitelisting additional
   categories of system calls:
   [grading/system_call_categories.h]
   (../blob/master/grading/system_call_categories.h)  
   [grading/seccomp_functions.cpp]
   (../blob/master/grading/seccomp_functions.cpp)  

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
   the students' files to this location, and then copies any
   files/directories from the ```test_code``` directory (thus allowing
   instructor files with not-to-be-modified provided code to overwrite
   student files of the same name)._

   After compilation is completed, only the executable files are
   copied to the temporary directory for running/testing the code.

## Writing a test case
These are the available ways to have test cases:
Types of tests:
* FileExists
* Compilation
* Validation

These are specified in the "type" field in the config.json file. If no type is specified it defaults to using validation. If validation is specified, then you must also specify a "validation" field which is an array of validation methods where at least "method" and "filename" are specified with optionally "instructor_file" and "deduction".

Methods for Validation:
* warnIfNotEmpty - Will throw a warning, but not cause the test to fail if the specified file is not empty
* errorIfNotEmpty - Will cause the test to fail if the specified file is not empty
* warnIfEmpty - Will throw a warning, but not cause the test to fail if the specified file is empty
* errorIfEmpty - Will cause the test to fail if the specified file is empty
* myersDiffbyLinebyWord - Runs the diff on a line by line basis focusing only on whole words being different
* myersDiffbyLineNoWhite - Runs the diff ignoring white space?
* myersDiffbyLine - Runs the diff on a line by line basis marking only the lines as different, not the exact contents that are different
* myersDiffbyLinebyChar - Runs the diff on a line by line basis marking the exact characters that differ
* myersDiffbyLinebyCharExtraStudentOutputOk  - Same as the above diff, but ignores extra lines that are in the student's output that aren't in the expected output
* diffLineSwapOk - Runs the diff, but allows the order of lines to be different between expected and the actual


