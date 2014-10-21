_Please be sure Apache HTTP Web Server has been installed prior to using this installation guide._

_note: your class name and homework ids should not have underscores in them!_

For automatic setup/examples, take a look at [the setup page](https://github.com/JFrei86/HWserver/wiki/Setup),

Setup the following directory structure, cloning this repo into _"rcos"_ and the folder _"public"_ from the repo into the top directory.  A sample _"hw1"_ folder can be found under _"Sample_Files/sample_assignments"_ and the makefile is under _"Sample_Files/sample_class"_. A sample class.config (csci1200/config/class.json) can also be found in _"Sample_Files/sample_class"_.

Then ```cd csci1200/code/hwconfig``` and run ```make all move CONFIG=hw1```

Then, to start the automatic grader, type (where bindir is the parent directory)  ```bindir/csci1200/code/rcos/bashScript/grade_students.sh binder to_be_graded```

```
.
├── bin
│   └── untrusted_runscript
├── csci1200 (or your class name)
│   ├── bin
│   │   └── hw1
│   │       └── assignment_config.json
│   ├── code
│   │   ├── hwconfig (From the sample_assignments)
│   │   │   ├── Makefile
│   │   │   └── hw1
│   │   │       ├── config.h
│   │   │       ├── test_input
│   │   │       └── test_output
│   │   └── rcos (the HWserver repository)
│   │       ├── LICENSE.md
│   │       ├── README.md
│   │       ├── bashScript
│   │       │   └── grade_students.sh
│   │       ├── grading
│   │       │   ├── TestCase.cpp
│   │       │   ├── TestCase.h
│   │       │   ├── Validator.cpp
│   │       │   ├── compile.cpp
│   │       │   ├── config.cpp
│   │       │   ├── execute.cpp
│   │       │   └── runner.cpp
│   │       └── modules
│   │           ├── STRutil.h
│   │           ├── clean.cpp
│   │           ├── clean.h
│   │           ├── diffNaive.cpp
│   │           ├── difference.cpp
│   │           ├── difference.h
│   │           ├── metaData.h
│   │           ├── modules.h
│   │           ├── myersDiff.cpp
│   │           ├── myersDiff.h
│   │           ├── runDiff.h
│   │           ├── testResults.h
│   │           ├── textMasking.cpp
│   │           ├── textMasking.h
│   │           ├── tokenSearch.cpp
│   │           ├── tokenSearch.h
│   │           ├── tokens.cpp
│   │           └── tokens.h
│   ├── config
│   │   ├── class.json
│   │   └── hw1_assignment_config.json
│   ├── results
│   ├── submissions
│   ├── test_input
│   │   └── hw1
│   │       └── example_in.txt
│   └── test_output
│       ├── hw1
│           └── example_out.txt
├── public (from HWserver/public)
|   ├── controller
|   │   ├── check_refresh.php
|   │   ├── controller_functions.php
|   │   ├── data_functions.php
|   │   ├── data_functions.php.orig
|   │   ├── homework.php
|   │   ├── update.php
|   │   ├── upload.php
|   │   └── upload.php.orig
|   ├── diff-viewer
|   │   ├── diff.css
|   │   ├── diff.js
|   │   ├── diff_queue.js
|   │   ├── highlight.js
|   │   ├── jquery.js
|   │   ├── test_diffviewer.html
|   │   └── underscore.js
|   ├── index.php
|   ├── index.php.orig
|   ├── resources
|   │   ├── badge.css
|   │   ├── bootmin.css
|   │   ├── csci1200_main.css
|   │   ├── rpi_cs_transparent_black.png
|   │   └── script
|   │       ├── jquery.js
|   │       ├── less.js
|   │       └── main.js
|   ├── site_path.txt
|   └── view
|       ├── csci1200_container.php
|       └── homework.php
└── to_be_graded
```