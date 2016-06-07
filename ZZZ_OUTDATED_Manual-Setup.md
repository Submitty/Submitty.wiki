_Please be sure Apache HTTP Web Server has been installed prior to using this installation guide._

_note: your class name and homework ids should not have underscores in them!_

For automatic setup/examples, take a look at [the setup page](https://github.com/Submitty/Submitty/wiki/Setup),

Setup the following directory structure, cloning this repo into _"gradingcode"_ and the folder _"public"_ from the repo into the top directory.  A sample _"hw1"_ folder can be found under _"Sample_Files/sample_assignment_config"_ and the c makefile is under _"Sample_Files/Sample_CMakeLists.txt"_. A sample class.config (csci1200/config/class.json) can also be found in _"Sample_Files/sample_class"_.

Then ```cd csci1200/code/hwconfig``` and run ```CXX=/usr/bin/clang++ cmake . && make -j 2```

Then, to start the automatic grader, type (where binder is the parent directory)  ```bindir/csci1200/code/gradingcode/bashScript/grade_students.sh binder to_be_graded```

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