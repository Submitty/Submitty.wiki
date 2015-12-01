PHP
===
The current test framework for this project currently relies on the following technologies to be installed:
* Apache
* PHP >= 5.5  
* php-xdebug
* phpunit (with phpunit_selenium extension)
* Postgres >= 9.3
* Selenium 2+ (this can be downloaded via [./tests/setup/local.sh](https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/local.sh)

By default, we ```http://localhost/``` as a base url for testing the server, but you can specify a different base url by specifying TEST_URL as a commandline argument when running phpunit. For example, if you wanted to use the URL of ```http://localhost/HWserver```, you would use the command:
```$ TEST_URL=http://localhost/HWserver phpunit --configuration tests/phpunit.xml```

For the database, you need to create the database ```test_hwgrading``` and populate it with the following three .sql files:
* [tables.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/tables.sql)
* [inserts.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/inserts.sql)
* [travis.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/travis.sql)

To then run the tests:
```
phpunit --configuration tests/phpunit.xml
```

This will run through all unit tests and then all e2e tests (using only firefox).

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
`__init__.py` defines the exact function of a test. A commented example of such a file is provided at http://github.com/RCOS-Grading-Server/HWserver/tests/integrationTests/tests/json/__init__.py.

Installing and Running Tests
----------------------------
Before use, the test suite is copied to a location outside of the repository structure. This is currently predefined as `/var/local/hss/autograde_tests`. The user who will be running the testcase should have read-write-execute access to this directory.

Running `tests/integrationTests/scripts/install_autograding_tests.py` will install the test suite. This should be run whenever a test is modified.

Running `tests/integrationTests/scripts/run.py`, given no arguments, will run the installed test suite. If given an argument, it will run only the given test module (for example, if a test folder `test1` exists within `tests/integrationTests/tests`, calling `run.py test1` will run only that test.

The `run.py` script will return exit status 0 if all tests passed, and exit status 1 if any tests failed.