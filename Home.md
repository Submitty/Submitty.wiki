## CS Labstaff Documentation
Computer Science Labstaff is providing these documents to assist RCOS development efforts.  These documents are _in progress_.  Please contact labstaff over any questions.  The documents are locked to read-only as a preventative measure against Internet vandalism.
* [VM Setup](https://docs.google.com/document/d/198CYDic6g3Wxofnr67toRETvSrSXXyePbWjxWEc_Qeo/edit?usp=sharing)
* [Server Install](https://docs.google.com/document/d/1IUJY4Six-EH28YFoqtN4Rsx1bHFYx9FuPyUVRraHspU/edit?usp=sharing)


* Clone the github repository to a directory on your local machine
  (we suggest /usr/local/hss/GIT_CHECKOUT_HWserver, but this is not required)

* In the top level of the checkout, you'll find the CONFIGURE.sh script.  Run this script.  (Options for customization will be available in future versions.)  NOTE: The CONFIGURE.sh script creates an INSTALL.sh script, in the same directory.

* As root/sudo, run the INSTALL.sh script.


## Local Setup  DEPRECATED
_note: your class name and homework ids should not have underscores in them!_

See [setup](https://github.com/JFrei86/HWserver/wiki/Setup) for a quickstart setup on your local machine.  Just make sure permissions are set correctly! 

See [manual setup](https://github.com/JFrei86/HWserver/wiki/Manual-Setup) For a look at how to setup everything yourself

### Adding new assignment
To add a new assignment, put it in _"$YourClass/code/hwconfig/$hwID"_, the test inputs into _"$YourClass/code/hwconfig/$hwID/test_input"_, and the test outputs into _"$YourClass/code/hwconfig/$hwID/test_output"_ and then run ```make all move CONFIG=$hwID```

Make sure to also add an entry to _"csci1200/config/class.json"_

### Grading
Submissions go to _"$YourClass/submissions/$hwID/$username/$SubmisionNumber"_
Grades and outputs go to _"$YourClass/results/$hwID/$username/$SubmisionNumber"_

#### Autograder
To start the automatic grader, type (where bindir is the parent directory) ```sudo bindir/gradingcode/bashScript/grade_students.sh bindir to_be_graded```

#### Re-grade
Just run ```touch to_be_graded/$YourClass__$hwID__$username__$SubmisionNumber```



## Modules
### Myers Difference
### Simple Difference
A naive comparison between student and instructor output. Since this does a per character comparision, insertions or deletions will cause a shift in the indices being compared, so errors in the beginning will propagate and cause the entire output to be wrong. While useful for quick small output, not recommended for large bodies of text unless instructor desires to be strict on formatting of expected output.
See [Naive Difference](https://github.com/JFrei86/HWserver/wiki/Naive-Difference)
### Token Searching
### Cleaning Text
Used for formatting raw output from students and converting the format for various other modules. This module is a dependency for a majority of the modules in this library and will be required for creating custom grading modules. See the link below:
See [Cleaning Text](https://github.com/JFrei86/HWserver/wiki/Cleaning-Text)
### Text Masking
### Custom Modules
## Validation
## Runner
## Test Cases
### Format
### Filename Fields
### Command
### Checks
## Site
### Diff Viewer
The diff viewer is used to display the difference between a student's solution and an instructor's solution on a webpage.

It does this by taking in the student's answer, the instructor's answer, and a file describing the line and character differences (see [difference.json](difference-file)).

See [diff viewer](diff-viewer)