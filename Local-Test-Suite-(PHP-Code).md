To test the PHP code, we utilize [PHPUnit](https://phpunit.de/) and [PHPUnit-Selenium](https://github.com/giorgiosironi/phpunit-selenium) packages.

To test the code, you should install [composer](https://getcomposer.org/) package manager and then type
```
composer install
```
at the root of the repository. This will download PHPUnit and PHPUnit-Selenium to the local machine and make it available via the vendor directory.

From there, to run the unit test suite, you can run from the root:
```
vendor/phpunit/phpunit/phpunit --configuration tests/phpunit.xml
```

To run the e2e test suite, you need to also configure and run Selenium. This can be accomplished on a unix system by running:
```
.setup/local.sh
```
This will download selenium jar to the ```.setup``` directory (if the jar does not exist) and then spin it up. 

To then run the test suite, you need to get the url of an actively running URL of the TAGrading side of Submitty (we assume you're using the Vagrant setup so you have a url of ```https://192.168.56.103```:
```
vendor/phpunit/phpunit/phpunit TEST_URL=https://192.168.56.103 --configuration tests/phpunit_e2e.xml
```

If you're using a different URL, you would need to change what ```TEST_URL``` points to.

Right now, the testing relies on having specific data in the database from the [travis.sql](https://github.com/Submitty/Submitty/blob/master/tests/setup/travis.sql) file. 