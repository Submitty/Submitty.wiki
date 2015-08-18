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

## Directory Structure

The Directory structure for the instructor source and this repository in relation to csci1200 is shown below.
```
.
├── bin
│   ├── grade_students.sh
│   └── untrusted_runscript
├── courses
│   └── s15
│       └── csci1200
│           ├── bin
│           │   └── hw1
│           │       ├── compile.out
│           │       ├── configure.out
│           │       ├── run.out
│           │       └── validate.out
│           ├── config
│           │   ├── class.json
│           │   └── hw1_assignment_config.json
│           ├── hwconfig
│           │   └── hw1
│           │       ├── CMakeLists.txt
│           │       ├── config.h
│           │       ├── test_input
│           │       └── test_output
│           ├── submissions
│           ├── test_input
│           │   └── hw1
│           │       ├── example.txt
│           │       ├── gettysburg_address.txt
│           │       └── long_word.txt
│           └── test_output
│               └── hw1
├── gradingcode (Clone Repository here)
├── public -> gradingcode/public
├── setup.sh
└── to_be_graded
```