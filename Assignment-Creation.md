# Assigment Creation
1. Populate a config.h file with the values defined in the example found in this repository
2. Move the Sample_Files/Sample_CMakeLists.txt to the same directory:
3. Calling the make file:  
<code>CXX=/usr/bin/clang++ cmake . && make -j 2</code>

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