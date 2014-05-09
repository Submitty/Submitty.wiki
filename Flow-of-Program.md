The process of an instructor creating an assignment, a student submitting an assignment and a submission being compiled is complicated. The purpose of this file is to document the flow of this process inside the program.

## Instructor creating assignment

The instructor creates (or uses a provided) config.h configuration file to specify how an assignment is to be run, test cases for student points, and other various assignment parameters. The instructor then runs ```make assignment```. This will generate a folder for the assignment inside ```CSCI1200/results```, then populate this folder with a single file ```assignment_config.json```. ```class.json``` will be changed, setting the default student assignment to the new assignment. Two binaries, ```{assignment_name}_run``` and ```{assignment_name}_validate``` will be generated inside ```CSCI1200/bin```.

## Student Submitting Assignment

The student submits a zip file assignment. This zip file is extracted to ```CSCI1200/submissions/{assignment_name}/{user_id}/{submission_number}```. A file named ```to_be_compiled.txt``` is appended with a line with the path of the zip file extraction.

## Compilation and Validation (called by a cronjob regularly)

A bash script is run every so often to compile and validate files. This bash script is located at ```CSCI1200/bin/grade_students``` this script should be run with the following arguments... ```path/to/submissions/to_be_compiled.txt /path/to/submissions```. It will create the following files and directories within ```CSCI1200/results/{assignment_name}/{user_id}/{submission_number}```
* ```.../submission.json```
* ```.../{test_output_files}```

It should also generate  ```CSCI1200/results/{assignment_name}/{user_id}/user_assignment_config.json``` if it does not exist (from a template) [TBD].

The validator should be run with the following arguments:
```validator <path-to-user> <submission#> <time-of-submission> <readme-result> <compile-result>``` where ```readme-result``` is the result of checking for the readme (0 if not found, 1 if found) and ```compile-result``` is the result of compilation (0 if failed, 1 if success).

### Specifics of how the bash script works
The bash script looks at every student submission path within ```CSCI1200/submissions/to_be_compiled.txt``` . For each entry, it copies files from ```CSCI1200/submissions/{submission_path}``` to a temporary directory. It Then copies files from ```CSCI1200/hwconfig/{assignment_name}/instructor``` to ```{tmp_dir}/.instructor```. It then runs ```CSCI1200/bin/{assignment_name}_run``` with ```{tmp_dir}``` as the path argument. The runner will generate all the output files for the validator to grade the assignments. The validator is then run with ```CSCI1200/hwconfig/{assignment_name}_validate```. This temporary directory is then copied to ```CSCI1200/results/{assignment_name}/{user_id}/{submission_number}/```.