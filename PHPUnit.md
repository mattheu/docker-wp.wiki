PHPUnit is installed in the `php` container. I have been able to get tests to run OK, but could definitely work on improving this. 

Things I did:

* To avoid downloading lots of stuff every time you run tests, there is a directory `wp-test` that is shared with the `php` container that can contain anything needed run tests. This includes wp-tests-lib and possibly a fresh WP install too.
* Create a bash script that will both run the install script and run the tests. You maybe don't HAVE to do this, but in a CI environment this step would probably be necessary. [See example below.](https://github.com/mattheu/docker-wp/wiki/PHPUnit#example-bash-script-for-running-tests)
* Run tests like so: 
    * For tests in the project root (www) `docker-compose run --rm php run-my-tests-script.sh`
    * For tests in a theme or plugin: `docker-compose run --rm -w /var/www/html/wp-content/plugins/my-plugin php ./bin/run-my-tests-script.sh`

## Notes

* In this example the test suite uses the single database in the `db` container. Which would be the same database as your local environment. But this is OK because it uses a different db prefix (`wptest_`). 

## Example bash script for running tests.

```bash
#!/usr/bin/env bash

export WP_TESTS_DIR=/tmp/wp-test/wordpress-tests-lib
export WP_CORE_DIR=/tmp/wp-test/wp

./bin/install-wp-tests.sh wordpress root root db latest true;
phpunit;
```