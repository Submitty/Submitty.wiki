Before pushing your changes to Github, make sure your code passes the
local test suite.  You must fix or document (in your pull request
message) any test suite failures.


### Clean Submitty Installation and Run Full Test Suite

To start with a fresh grading library install and build, and to run
the full test suite, pass the optional "clean" and "test" arguments to
the INSTALL_SUBMITTY.sh script:

``` sudo /usr/local/hss/INSTALL_SUBMITTY.sh clean test ```



### Run Only Select Test Suite Modules

As you are debugging and fixing grading library code and or editing or
writing new test suite modules, you can run one or more select test
modules from the test suite, pass those as additional arguments.

``` sudo /usr/local/hss/INSTALL_SUBMITTY.sh test test_1 test_5 ```



### Test Suite Directory Structure


The testing framework for the C++ codebase is located within the
`tests/integrationTests` directory.  Each test module is stored within
its own directory inside `tests/integrationTests/tests`.  Test modules
can be organized into a nested hierarchy of directories.

The general structure of such a test directory is a file `__init__.py`
detailing test function in the directory root, along with several
directories: `assignment_config`, `build`, `data`, and `validation`.

The `assignment_config` directory should contain a C++ header file
`config.h` (see [Assignment
Configuration](https://github.com/Submitty/Submitty/wiki/Assignment-Configuration))
specifying the details of the assignment upon which testing will be
performed.

The `data` directory contains any student input necessary for the
desired grading code to run. For example, if testing compilation, the
`data` directory should contain source code. If testing validation of
README files, the `data` directory should contain `README.txt`.

The `validation` directory contains test module author-provided files
to be checked against the results of running grading code.


~~FIXME: CUT?  The `build` directory should usually be empty, as it is
used to store the compilation output of the grading code. However, if
for some reason the test author has link-level modifications
(i.e. overriding `malloc`), object files placed within this directory
will be linked into the final executable(s).~~



### Test Suite Installation Process


The modules of the autograding test suite are located in the repository:

``` REPOSITORY/tests/integrationTests/tests/TEST_MODULE_NAME ```


The test suite installation process copies this directory tree to:

``` /usr/local/hss/test_suite/integrationTests/tests/TEST_MODULE_NAME ```

(WARNING: Do not edit the files in the installation directory since
they will be overwritten.)


The `run.py` script will return exit status 0 if all tests passed, and
exit status 1 if any tests failed.