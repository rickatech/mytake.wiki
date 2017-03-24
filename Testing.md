Experimental

The phpunit branch now has simple stub code for unit testing.  Pull down latest mytake code, change into mytake directory, then just invoke phpunit.  It should automatically run test scripts that are in the tests sub-directory.

    $ cd mytake
    
    $ phpunit
    
      PHPUnit
      .
      Time: 812 ms, Memory: 4.00Mb
      OK (1 test, 1 assertion)


Smoke Testing

Quick manual checks after setting up a new instance or making non-trivial changes.

* Home page renders okay.  The key/login icon present
* Signup/actvation work.  Try copying and pasting activation code, or clicking the activation link.
* Upon login, the default profile images should be present and correct.
* Change password should work.