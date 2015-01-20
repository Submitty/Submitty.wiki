1. Check for new submissions
2. For each user in the new submissions list:  
  a. Get the most recent submission and unzip it to $ROOT/csci1200/submit/hw#/user/  
  b. Copy source code and readme to /tmp as well as any instructor files for recompilation  
  c. Compile student code and echo g++ status to temporary variable  
  d. Run the runner binary in $ROOT/$SEMESTER/$CLASS/bin/       (ensure g++ recompilation commands are correct)  
          **NOTE: The runner must be edited to switch users on the server to the untrusted user between runs and compiles**  
  e. Run the validator binary in $ROOT/$SEMESTER/$CLASS/bin/ with the arguments: {submit_num} {submit_time} {compilation_exit_code}  
  f. copy the results of the validation and run to the proper directory(ies) with the proper permissions (results?)
          **NOTE: Validation provides grades and logs**  