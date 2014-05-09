The process of an instructor creating an assignment, a student submitting an assignment and a submission being compiled is complicated. The purpose of this file is to document the flow of this process inside the program.

## Instructor creating assignment

The instructor creates (or uses a provided) config.h configuration file to specify how an assignment is to be run, test cases for student points, and other various assignment parameters. The instructor then runs ```make assignment```. This will generate a folder for the assignment inside ```CSCI1200/results```, then populate this folder with a single file ```assignment_config.json```. ```class.json``` will be changed, setting the default student assignment to the new assignment. Two binaries, ```{assignment_name}_run``` and ```{assignment_name}_validate``` will be generated inside ```CSCI1200/bin```.

## Student Submitting Assignment

The student submits a zip file assignment. This zip file is extracted to ```CSCI1200/submissions/{assignment_name}/{user_id}/{submission_number}```. A file named ```to_be_compiled.txt``` is appended with a line with the path of the zip file extraction.

## Compilation and Validation (called by a cronjob regularly)

A bash script is run every so often to compile and validate files. This bash script is located at ```CSCI1200/bin/grade_students```  It will create the following files and directories within ```CSCI1200/results/{assignment_name}/{user_id}/{submission_number}```
* ```.../submission.json```
* ```.../{test_output_files}```

It should also generate  ```CSCI1200/results/{assignment_name}/{user_id}/user_assignment_config.json``` if it does not exist (from a template) [TBD].

### Specifics of how the bash script works
The bash script first checks for the existence of an ```in_progress.txt``` file in the bin directory; if it exists the script quits because the last cronjob has not yet finished.  If not, it creates it.  For the specified homework, it checks for text files whose filenames are RCS usernames; this means the user has submitted since the last cronjob.  It reads a number from the file--the latest submission number--and proceeds to call the runner in a temporary directory for that submission, then copies relevant results to the appropriate folder, deletes the username text files, and wipes the temporary directory.  Upon quitting it deletes ```in_progress.txt```.