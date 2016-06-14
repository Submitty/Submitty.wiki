## Clean Install and Run Full Test Suite 


To start with a fresh grading library install and build, and to run
the full test suite, pass the optional "clean" and "test" arguments to
the INSTALL.sh script:

```
sudo /usr/local/hss/INSTALL.sh clean test
```

_Note: Before making a pull request to the master branch you are
required to run the full test suite and fix or document (in your pull
request message) any test suite failures.


## Run Select Test Suite Modules


After fixing grading library code and or editing or writing new test
suite modules, you can run one or more select test modules from the
test suite, pass those as additional arguments.

```
sudo /usr/local/hss/INSTALL.sh test test_1 test_5
```

_Note: This is useful when you've made changes to the system code
since it will reinstall and rebuild the grading library._




C++
===
The testing framework for the C++ codebase is located within the `tests/integrationTests` directory.

Test Structure
--------------
Each test is stored within its own directory inside `tests/integrationTests/tests`. The general structure of such a test directory is a file `__init__.py` detailing test function in the directory root, along with several directories: `assignment_config`, `build`, `data`, and `validation`.

The `assignment_config` directory should contain a C++ header file `config.h` specifying the details of the assignment upon which testing will be performed. This is the same file used within installed assignments for configuration, so it will most likely be easiest to build upon an existing assignment configuration.

The `build` directory should usually be empty, as it is used to store the compilation output of the grading code. However, if for some reason the test author has link-level modifications (i.e. overriding `malloc`), object files placed within this directory will be linked into the final executable(s).

The `data` directory contains any student input necessary for the desired grading code to run. For example, if testing compilation, the `data` directory should contain source code. If testing validation of README files, the `data` directory should contain `README.txt`.

The `validation` directory contains author-provided files to be checked against the results of running grading code.

`__init__.py`
-------------
`__init__.py` defines the exact function of a test. A commented example of such a file is provided in `tests/integrationTests/tests/json/__init__.py`.






## Test Suite Module Directory Structure


The modules of the autograding test suite are located in the repository:
```
REPOSITORY/tests/integrationTests/tests/TEST_MODULE_NAME
```

The test suite installation process copies this directory tree to:
```
/usr/local/hss/test_suite/integrationTests/tests/TEST_MODULE_NAME
```
(WARNING: Do not edit the files in the installation directory since they will be overwritten.)


## Creating a new Test Module

To add a new test module, add a directory.  (Test module directories can be nested.)  
Required Components:  __init__.py,  assignment_config/config.h,  data directory,  validation directory.
*FILLIN MORE DETAILS*


The `run.py` script will return exit status 0 if all tests passed, and exit status 1 if any tests failed.