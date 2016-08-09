# General Instructions
These are general details and instructions for testing the PHP code (both Unit and End-to-End). How you could setup things on specific OSes is shown below.

There are two different areas of testing currently done for the PHP code: _Unit Testing_ and _End-to-End Testing_. The unit tests require [PHPUnit](https://phpunit.de/) while the e2e tests require PHPUnit, [PHPUnit-Selenium](https://github.com/giorgiosironi/phpunit-selenium), [Selenium](http://www.seleniumhq.org/), and [PhantomJS](http://phantomjs.org/) (but can be configured to use Firefox if so desired, see below).

You can either get the .phar files from each individually or much more easily use [Composer](https://getcomposer.org/) to handle this for you. From the root of the repository, simply run:
```
composer install
```
This will download PHPUnit and PHPUnit-Selenium to the local machine and make it available via the vendor directory.

Note: If you're using PHP 5.5, you'll first need to run the command ```cp composer_55.json composer.json```

From there, to run the unit test suite, you can run from the root:
```
vendor/bin/phpunit --configuration tests/phpunit.xml
```

To run the e2e test suite, you need to download and run Selenium. This can be accomplished on a unix system by running:
```
.setup/local.sh
```
This will download selenium jar (defined in .setup/common/common-env.sh) to the ```.setup``` directory it it doesn't exist and then run it. It should be straightforward to do this in Windows as well manually. You will have to install the phantomjs binary to your computer as well.

Once done, you can run the e2e suite in the same way you did the unit tests, this time using a different configuration file (as it specifies a slightly modified bootstrap file for the tests):
```
vendor/bin/phpunit --configuration tests/phpunit_e2e.xml
```

It will use http://192.168.56.104 for the test url path, so you should have your vagrant vm up and running.

If you wish to use Firefox instead of PhantomJS for testing, edit `tests/e2e/BaseTestCase.php` setting the `browserName` to be `firefox` instead of `phantomjs` in the `$browsers` array as so:
```
    public static $browsers = array(
        array(
            'browserName' => 'firefox',
            'sessionStrategy' => 'shared'
        )
    );
```

### Mac Installation
If using a mac computer, the following commands can be run to set everything up for you for testing (assuming you've installed [Homebrew](http://brew.sh/):
```
brew tap homebrew/dupes
brew tap homebrew/versions
brew tap homebrew/homebrew-php
brew install php56
brew install composer
composer install
vendor/bin/phpunit --configuration tests/phpunit.xml
vendor/bin/phpunit --configuration tests/phpunit_e2e.xml
```