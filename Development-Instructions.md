We recommend that you do all file edits within your checkout of the
Submitty GIT repository.  This is a shared directory between the host
machine and the virtual machine, so you can use your favorite
code/text editor on your local machine.

The different stages of the installation and build process copy files
from the repository to the installation directories, substitute
variables, compile libraries, and change permissions.  Depending on
the type of change, you will need to do different levels of
re-installation to test those changes.  The instructions below apply
to changes you have made within your local Submitty checkout
(including pulling new code from GitHub or switching to another
branch).

---

*  If you've changed any of the setup instructions
   (CONFIGURE_SUBMITTY.sh, INSTALL_SUBMITTY.sh, install_system.sh,
   etc.), you must do a full re-install to test those changes.  Exit
   the VM, and from the Submitty git repository on your host machine,
   run:

   ```
   vagrant destroy
   vagrant up
   ```
   
   _NOTE: This will delete any assignments you've uploaded to your VM
   installation.  And it will erase any files you have created/edited
   within your VM that are not part of the shared directory of the
   Submitty working repository.  It will also destroy the database,
   and any grading configuration or grading work that has been done._
 
---

*  If you've changed the script to create a new course, or the course
   database:

   _FIXME: This procedure does not exist.  But this is a draft._

   _NOTE: To avoid accidental use on the live server, these
   instructions will not be written in a script!  Instead, you can
   copy paste them into your development VM._

    1. Delete the all course data:
    
       ```
       sudo rm -rf /var/local/hss/courses
       ```

    2. Delete all course databases:

       ```
       export PGPASSWORD="hsdbu" 
       psql -h localhost -U hsdbu --list | grep hss_* | awk '{print $1}' | xargs -I "@@" dropdb -h localhost -U hsdbu "@@"
       unset PGPASSWORD
       ```

    4. Re-install Submitty

       ```
       /usr/local/hss/INSTALL_SUBMITTY.sh clean
       ```

    3. Recreate the default courses:

       ```
       /usr/local/hss/GIT_CHECKOUT_Submitty/.setup/add_sample_courses.sh 
       ```

       _PATH WILL CHANGE...  move all installation scripts to .setup_
 
---

* If you've changed the C++ code for the testing and autograding
  library, you must re-install the grading code (which rebuilds the
  grading library).  

  Similarly if you've added or changed any of the sample provided
  assignments within the Submitty repository, they need to be copied
  from the repository to the installation location.

  In either case, run:

  ```
  /usr/local/hss/INSTALL_SUBMITTY.sh clean
  ```

  And also re-run the BUILD_coursename.sh script for any courses that
  you're using for testing:

  ```
  /var/local/hss/courses/f15/csci1200/BUILD_csci1200.sh
  ```

  Or re-run the BUILD script for all courses:

  _FILL IN THESE INSTRUCTIONS_

  And see also [ Batch Regrade Homeworks ]
  (Batch-Regrade-Homework)

---

* If you've changed any php/website files, re-install:

   ```
   /usr/local/hss/INSTALL_SUBMITTY.sh
   ```
   
   _FIXME: This is doing more work (taking more time) than necessary
   right now.  The copying & rebuilding of the C++ grading library is
   repeated even though the files didn't change.  This needs an rsync
   and/or CMake tweaks.  Without "clean" the INSTALL_SUBMITTY.sh script
   should only change what's new._

---

* If you've changed a homework configuration that is not from the
  Submitty respository sample assignments, just rebuild the course
  that uses that homework:

   ```
   /var/local/hss/courses/f15/csci1200/BUILD_csci1200.sh
   ```
   
  See also [ Batch Regrade Homeworks ]
  (Batch-Regrade-Homework)

---

See also [ Local Test Suite ](Local-Test-Suite)

