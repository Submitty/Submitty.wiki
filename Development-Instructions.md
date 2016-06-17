We recommend that you all file edits within your checkout of the
Submitty GIT repository.  The installation procedure copies files from
the repository to the installation directories.

You do not need to commit your changes locally or push them to github
to test these changes.

Depending on the type of change, you will need to do different levels
of re-installation to test those changes. 



Once installed, you can test your installation by uploading files from
the [sample_submissions directory]
(https://github.com/Submitty/Submitty/tree/master/sample_files/sample_submissions).



* If you've changed any of the setup instructions
   (CONFIGURE_SUBMITTY.sh, INSTALL_SUBMITTY.sh, install_system.sh,
   etc.), you should do a full re-install to test those changes.  Exit
   the VM, and from the Submitty git repository your host machine,
   run:

   ```
   vagrant destroy
   vagrant up
   ```
   
   NOTE: This will delete any assignments you've uploaded to your VM
   installation.  And it will erase any files you have created/edited
   within your VM that are not part of the shared directory of the
   Submitty working repository.  It will also destroy the database,
   and any grading configuration or grading work that has been done.
 

* If you've changed the create course scripts...

  delete all courses

  _ FILL IN THESE INSTRUCTIONS _

  clear out the databases

  _ FILL IN THESE INSTRUCTIONS _

  create all courses

  _ FILL IN THESE INSTRUCTIONS _


* If you've changed the C++ code for the testing and autograding
   library, you should re-install the grading code (which rebuilds the
   grading library).  

   Similarly if you've added or changed any of the sample provided
   assignments within the Submitty repository, they need to be copied
   from the repository to the installation location.

   In either case, run:

   ```
   /usr/local/hss/INSTALL_SUBMITTY.sh
   ```

   And also re-run the BUILD_coursename.sh script for any courses that
   you're using for testing.

   ```
   /var/local/hss/courses/f15/csci1200/BUILD_csci1200.sh
   ```

   Or re-run all BUILD scripts
   _ FILL IN THESE INSTRUCTIONS _


* If you've changed any php files, re-install 

   ```
   /usr/local/hss/INSTALL_SUBMITTY.sh
   ```

* If you've changed a homework configuration that is not from the
  respository, just rebuild the course that uses that homework:

   ```
   /var/local/hss/courses/f15/csci1200/BUILD_csci1200.sh
   ```

Also, instructions to regrade previously submitted homeworks

Batch Regrade Homeworks
(https://github.com/Submitty/Submitty/wiki/Batch-Regrade-Homework)