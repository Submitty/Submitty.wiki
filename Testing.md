The current test framework for this project currently relies on the following technologies to be installed:
* Apache
* PHP >= 5.3  
* php-xdebug
* phpunit (with phpunit_selenium extension)
* Postgres >= 9.3

Apache should be configured such that it's serving the directories at ```http://localhost/TAGradingServer``` and ```http://localhost/public``` (this will most likely change in the future, or add capacity to test at different base URLs).

On our localhost machine, create the database ```test_hwgrading``` and populate it with the following three .sql files:
* (tables.sql)[https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/tables.sql]
* (inserts.sql)[https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/inserts.sql]
* (travis.sql)[https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/travis.sql]

After setting everything up, to run the entire test suite, you must download and start a selenium instance. Running the (/tests/setup/local.sh)[https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/local.sh] file should do this for you.

To run the tests:
```
phpunit --configuration tests/phpunit.xml
```

This will run through all unit tests and then all e2e tests (within Selenium) using Firefox only.