1. To develop with a Virtual Machine (VM), your computer should have
   at least 8GB of RAM and a 64-bit host OS.  AMD-V or Intel VT-x are
   also required (most computers have these).  Submitty is RAM and I/O
   intensive, so more RAM and a fast disk are better.


2. Enable [Virtualization](http://tinyurl.com/enable-virtualization)


3. Download and install [Virtual Box](https://www.virtualbox.org/), [Vagrant](https://www.vagrantup.com), and [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest) (optional, but helpful for guest additions).

   These versions and "host" operating system combinations have been
   tested:

   * On Windows 7 SP1:  Virtualbox 4.3.36 and Vagrant 1.8.1

   * On Windows 10 Education: Virtualbox 5.0.20 and
     Vagrant 1.8.1 Note: Make sure to [enable virtualization](http://tinyurl.com/enable-virtualization)
     on the host machine.

   * On Mac 10.9.5:  VirtualBox 4.3.36 and Vagrant 1.8.1  

   * On Mac 10.11.3:  VirtualBox 5.0.3 and Vagrant 1.8.1

   * On Fedora 22: VirtualBox 4.3 and Vagrant 1.7.2 (networking to
     host didn't work... might be conflict w/ vmware?)


   _FIXME ALL: Please add your system details to the above list, and
   any notes about installation that would be helpful to a newbie
   developer._


2. Clone [the Submitty repository]
   (https://github.com/Submitty/Submitty) to a location on
   your computer (the "host").


3. Navigate to that directory on your computer in a shell/terminal and
   type:

   ```
   vagrant up
   ```

   Vagrant will build your VM.  This will take maybe 30 minutes to a
   few hours depending on your Internet connection speed.  When this
   command finishes, your VM is ready to use.


5. To stop and restart the VM:

   * When you are finished working, you can suspend the virtual
     machine (save state, a little faster to restart):

     ```
     vagrant suspend
     ```
     
     or halt the virtual machine (complete VM shutdown, a little
     slower to restart):

     ```
     vagrant halt
     ```
   
   * To resume work on a VM that is suspended or halted:

     ```
     vagrant up --no-provision
     ```

   * If you just want to restart the VM (same as halt/up), type:
     ```
     vagrant reload
     ```

     The `--no-provision` argument is required so that Vagrant doesn't
     try to rebuild the whole VM from scratch (and may also cause
     problems with the networking configuration).

     If you wish to rebuild part of the VM (such as users, all courses,
     etc.), you should use the --provision flag. This is will be faster
     than using destroy/up combination.

     NOTE: when resuming work, you may see this warning several
     times, `default: Warning: Remote connection
     disconnect. Retrying..  .` These warnings are not harmful and can
     be ignored.

6. To completely delete the virtual machine (such as to start over from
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
   
   * From a web browser (Chrome, Firefox, IE, etc.) on your host
     computer, go to:  
     https://192.168.56.101/index.php?semester=f16&course=csci1100  
     Edit the semester and course url variables to access other courses.

     NEW URL:
     http://192.168.56.104/index.php?semester=f16&course=csci1100  


   * NOTE: You will probably be warned that this is a security risk.

     On Chrome it will say something like "Your connection is not
     private".  You can override this check by clicking on "Advanced"
     and then "Proceed to 192.168.0.101(unsafe)".

     On Firefox, it will say something like "Your connection is
     untrusted".  You can override this check by clicking on "I
     understand the risks" and then "Add Exception" and "Confirm
     Security Exception".

   * You can test the submission, autograding, and viewing of the
     grades details by uploading sample submissions from the Submitty
     repository, located in this directory:  
     https://github.com/Submitty/Submitty/tree/master/sample_files/sample_submissions

   * Similarly, the TA grading website can be accessed with this URL:  
     https://192.168.56.103/index.php?semester=f16&course=csci1100

   * These URLS are configured:  
     https://192.168.56.101 (submission)  
     https://192.168.56.103 (ta grading)  
     https://192.168.56.102 (svn)  


8. When the VM is "up", you can connect from your host computer to the
   virtual machine via ssh.  Windows users will need to install SSH
   software (e.g., Cygwin or Putty).  From a terminal in the
   repository directory type:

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
    | hwcgi | hwcgi |
    | hwphp | hwphp |
    | hwcron | hwcron |
    | instructor | instructor |
    | ta | ta |
    | developer | developer |
    | postgres | postgres |
    | student | student |


10. The VM has the following three courses by default and they are all part of semester `f16`:

    _FIXME:  This will change to "python course", "c++ course", "java course", etc._
    
    * csci1000
    * csci1100
    * csci1200
    * csci2600


11. Currently, there are four user accounts that can be used that have different permission levels within the system. Their password is the same as their username:
   
    * developer
    * instructor
    * ta
    * student

11. Things that currently need to be done manually on Vagrant VM:

    * Setup SVN for one of the courses
    * Add users to the grading database for the courses
    * Add additional students to both the submission and grading areas