The current TestCase object is very specific for a certain type of test case. To expand this model, it will be broken up into the following structure:

##TestCase
### Pretesting Assertion
The Pretesting Assertion is **one or more expressions** that determine whether or not this test case will run. This can be used if a student fails prior test cases and this test case can only run if they passed the previous ones. This allows flexibility for the instructor to make test cases that short circuit if certain criteria is not met.

### Executions
There may be more than one command run per test case. A command is run **using the student's program or instructor's solution** to generate a specific form of output. **This may generate one or more files that need to be checked.** Any executables called by this will already be compiled so that the test case does not need to be aware of the recompilation.

### Checks
This is used to verify the results of certain files. The current TestCase object assumes that there will always be CERR and COUT streams to catch, but these should be broken up into separate checks. This allows the test case to support checking multiple files after one execution. This also makes the TestCase class, and the Validator, independent of Data Structures as not all classes have CERR and COUT to catch. The grading function used in the test case would be moved here.

### Post-testing Assertion
The Post testing Assertion is an expression that determines how the checks will determine the points for the Test Case. This can be used to give points only if all of the checks pass, or partial credit if certain test cases pass. This in combination with the more advanced grading algorithms will be used for comparison.


## TestCase Structure
### Required
At the very least, one run and one check are required for a test case. Pretesting assertions are not required and post-testing assertions default to the result of the grading function in the check.  

The current TestCase can be represented using this model with the following form:

```
Pretesting Assertion: None
Run: The command line to run in TestCase.command
Check: CERR (grading function: warn if not empty)
Check: COUT (grading function: warn if not empty)
Check: Expected_Out (grading function: defined in the current TestCase.cmp function pointer)
Post-Test Assertion: The results of the Expected_Out Check
```

This TestCase model scales to support README checks, compilation, and Valgrind checking. For README and Compilation, the TestCase model would contain an empty check and a post-test assertion can be whether or not the README was found or the compilation succeeded. Executions and Checks can be interleaved.