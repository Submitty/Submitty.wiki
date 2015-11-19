# Course Management: Assignment Configuration Details

Please first read:
[QUICKSTART: INSTRUCTOR or COURSE MANAGER]
(https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-INSTRUCTOR--or-COURSE-MANAGER)

## Assignment Configuration Repository

1. To allow backups and re-use of assignment configurations, we strongly recommend that assignment configurations be prepared in a separate directory/repository.  Sample assignments are available in the 
[sample_files/sample_assignment_config](https://github.com/RCOS-Grading-Server/HWserver/tree/master/sample_files/sample_assignment_config) directory.  

2. Your assignment configuration may contain solution output or other data that should not be publicly available to students.  We recommend that you establish a private repository that may be shared with other instructors of the same course in future terms.

## Configuration Directory File Structure

```
csci_1200_hw01
├── config.h
├── test_input           [ optional ]
│   └── input_1.txt
│   └── input_2.txt
│   └── input_3.txt
├── test_output          [ optional ]
│   └── output_1.txt
│   └── output_2.txt
│   └── output_3.txt
├── test_code            [ optional ]
    └── instructor_code_1.cpp
    └── instructor_code.h
```

1. Each assignment configuration will have a top level directory with a ```config.h``` file.  The master config.h file is provided here  _FIXME: insert link_  or you can copy this file from an existing assignment with similar testing and grading needs.

2.  If the assignment relies on code provided by the instructor, create a ```test_code``` directory and place the necessary files (and any necessary directory structure) in this directory.  

    The system creates a temporary directory for compilation, copies the students files to this location, and then copies any files/directories from the ```test_code``` directory (thus instructors files will overwrite student files of the same name).  

    After compilation is completed, only the executable files are copied to the temporary directory for running/testing the code.

3.  If running/testing the assignment requires input (text or similar) files, place them in a ```test_input``` directory.  After compilation is completed, these files will be copied into the temporary run/test directory.

4.  If validation/grading the assignment requires output (text or similar) files, place them in a ```test_output``` directory.  Only _after_ all tests have been run, will these files be copied into the temporary run/test directory for comparison.


## Customizing your ```config.h``` file

This sample will demonstrate the basic structure of your config.h  **This section is a work in progress.**

```C++
#ifndef __CONFIG_H__
#define __CONFIG_H__

// ===================================================================================

#define ASSIGNMENT_MESSAGE "Hello World!"

// Grading parameters
// IMPORTANT! Make sure TOTAL_POINTS matches the sum of points among all test cases.
#define TOTAL_POINTS 20
#define AUTO_POINTS 20
#define TA_POINTS 0
#define EXTRA_CREDIT_POINTS 0

// ===================================================================================

// Test cases
std::vector<TestCase> testcases
{
/************* README AND COMPILATION TESTS *****************/
    //TestCase::MakeFileExists() is for checking the existence of a file in a submission.
    TestCase::MakeFileExists(
        "README",            // Title of test
        "README.txt",        // File student must submit.
                             // Per issue #177, README.txt must be capitalized as shown here!
        TestCasePoints(5)    // Points awarded for submission
    ),

    // TestCase::MakeCompilation() is for checking that submitted source code will successfully compile
    // (and perhaps also link)
    TestCase::MakeCompilation(
        "Compilation",                                // Title of test
        "/usr/bin/clang++ -Wall -o a.out -- *.cpp",   // Compilation command line
        "a.out",                                      // Expected executable
                                                      // (make sure it matches with command line)
        TestCasePoints(5),                            // Points awarded for successful compilation
        {
            { RLIMIT_NPROC, 10 }                      // RLIMITs specify bounds of auto grader
        }
    ),

    // Output test cases...
    // You may have multiple TestCase::MakeTestCase objects for different input/output test cases
    // Text from input test file is sent to STDIN.  
    TestCase::MakeTestCase(
        "Output",                    // Title of test case
        "Details go here",           // Details of the test case (as shown by auto grader)
        "./a.out <test1_input.txt",  // Command to start student's program, with input text file.
        TestCasePoints(10),          // Points awarded for correct stdout.
        {
            //For STDOUT output grading
            new TestCaseComparison(&myersDiffbyLinebyChar,  // Comparison function (full list is shown below)
            "STDOUT.txt",                                   // Output file
            "Standard OUTPUT (STDOUT)",                     // Output file description
            "test1_output.txt",                             // Text file of expected output
            1.0),                                           // Grade Fraction - must be 1.0 for stdout tests 
	   
            //For STDERR output grading (note this is in the same TestCase::MakeTestCase object)
            new TestCaseComparison(&warnIfNotEmpty,  // Warning function based on expected stderr
            "STDERR.txt",                            // Output file
            "Standard ERROR (STDERR)",               // Output file description
            "",                                      // Text file of expected output
                                                     // ("" means nothing expected) 
            0.0)                                     // Grade Fraction - set to 0.0 for stderr.
        }
    )
};
#endif
```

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