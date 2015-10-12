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