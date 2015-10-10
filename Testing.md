The current test framework for this project currently relies on the following technologies to be installed:
* Apache
* PHP >= 5.3  
* php-xdebug
* phpunit (with phpunit_selenium extension)
* Postgres >= 9.3
* Selenium 2+ (this can be downloaded via [./tests/setup/local.sh](https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/local.sh)

Apache should be configured such that it's serving the TAGradingServer at ```http://localhost/TAGradingServer``` and public directory out of ```http://localhost/public```. You must manually edit the tests currently to use a different base url than "http://localhost/".

On our localhost machine, create the database ```test_hwgrading``` and populate it with the following three .sql files:
* [tables.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/tables.sql)
* [inserts.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/inserts.sql)
* [travis.sql](https://github.com/RCOS-Grading-Server/HWserver/blob/master/tests/setup/travis.sql)

To then run the tests:
```
phpunit --configuration tests/phpunit.xml
```

This will run through all unit tests and then all e2e tests (using only firefox).