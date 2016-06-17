1. To develop with a Virtual Machine (VM), your computer should have
   at least 8GB of RAM and a 64-bit host OS.  AMD-V or Intel VT-x are
   also required (most computers have these).  Submitty is RAM and I/O
   intensive, so more RAM and a fast disk is better.


2. _FIXME ANYONE:  Add note about enable virtualization._


3. Download and install [Virtual Box](https://www.virtualbox.org/) and
   [Vagrant](https://www.vagrantup.com).

   These versions and "host" operating system combinations have been
   tested:

   * On Windows 7 SP1:  Virtualbox 4.3.36 and Vagrant 1.8.1

   * On Windows 10 (*version?*): Virtualbox *FILLIN VERSION* and
     Vagrant *FILLIN VERSION* Note: Make sure to enable virtualization
     on the host machine *FILLIN INSTRUCTIONS OR LINK TO INSTRUCTIONS*

   * On Mac 10.9.5:  VirtualBox 4.3.36 and Vagrant 1.8.1  

   * On Mac 10.11.3:  VirtualBox 5.0.3 and Vagrant 1.8.1

   * On Fedora 22: VirtualBox 4.3 and Vagrant 1.7.2 (networking to
     host didn't work... might be conflict w/ vmware?)


   _FIXME ALL: Please add your system details to the above list, and
   any notes about installation that would be helpful to a newbie
   developer._


2. Clone [the Submitty repository]
   (https://github.com/Submitty/Submitty) to a location on
   your your computer (the "host").


3. Navigate to that directory on your computer in a shell/terminal and
   type:

   ```
   vagrant up
   ```

   Vagrant will build your VM.  This will take maybe 30 minutes to a
   few hours depending on your Internet connection speed.  When this
   command finishes, your VM is ready to use.


5. To stop and restart the VM:

   * When you are finished working, you can suspend the virutal
     machine (save state, a little faster to restart):

     ```
     vagrant suspend
     ```
     
     or halt the virtual machine (complete VM shitdown, a little
     slower to restart):

     ```
     vagrant halt
     ```
   
   * To resume work on a VM that is suspended or halted:

     ```
     vagrant up --no-provision
     ```

     The `--no-provision` argument is required so that Vagrant doesn't
     try to rebuild the whole VM from scratch (and may also cause
     problems with the networking configuration).

     hello * NOTE: when resuming * work, you may see this warning several
     times, `default: Warning: Remote connection
     disconnect. Retrying..  .` These warnings are not harmful and can
     be ignored. *


6. To completely delete the virtual machine (and start over from
   scratch with a fresh VM), type:

   ```
   vagrant destroy
   ```

   And if desired:

   ```
   vagrant up
   ```




7. When the VM is "up", you can go visit the homework submission
   website.

   * From a web brower (Chrome, Firefox, IE, etc.) on your host
     computer, go to:

     https://192.168.56.101/index.php?semester=f15&course=csci1100  

     Edit the semester and course url variables to access other courses.

   * _NOTE: You will probably be warned that this is a security risk.

     On Chrome it will say something like "Your connection is not
     private".  You can override this check by clicking on "Advanced"
     and then "Proceed to 192.168.0.101(unsafe)".

     On Firefox, it will say something like "Your connection is
     untrusted".  You can override this check by clicking on "I
     understand the risks" and then "Add Exception" and "Confirm
     Security Exception"._

   * You can test the submission, autograding, and viewing of the
     grades details by uploading sample submissions from the Submitty
     repository, located in this directory:

     https://github.com/Submitty/Submitty/tree/master/sample_files/sample_submissions

   * The    

to the 


   For the submission url, you need to specify a semester and course while for the grading url you just need to specify a course. To access the CSCI1100 course the two urls would be:


      * https://192.168.56.103/index.php?course=csci1100


, the following urls can be used to access the system:

      * https://192.168.56.101 (submission)  
      * https://192.168.56.102 (svn)  
      * https://192.168.56.103 (grading)









7. When the VM is "up", you can connect from your host computer to the
   virtual machine via ssh.  Windows users will need to install SSH
   software (e.g., Cygwin or Putty).  From a terminal in the
   respository directory type:

   ```
   vagrant ssh
   ```

   You will connect to the VM as user `vagrant` initially. 




9.  The following additional users exist on the VM:

    | user | password |
    |------|----------|
    | vagrant | vagrant |
    | root | vagrant |
    | hsdbu | hsdbu |
    | hwphp | hwphp |
    | hwcron | hwcron |
    | instructor | instructor |
    | ta | ta |
    | developer | developer |
    | postgres | postgres |


10.  The VM has the following three courses by default and they are all part of semester `f15`:

    * csci1100
    * csci1200
    * csci2600


11. Things that currently need to be done manually on Vagrant VM:

    * Setup SVN for one of the courses
    * Add users to the grading database for the courses
    * Add additional students to both the submission and grading areas