
1.  To develop with a VM, it is imperative that your computer has at
    least 8GB of RAM and a 64-bit host OS.  AMD-V or Intel VT-x are
    also required (most computers have these).  HSS is RAM and I/O
    intensive, so more RAM and a fast disk is always better.


2.  _FIXME:  Add note about enable virtualization._


1. Download and install [Virtual Box](https://www.virtualbox.org/) and [Vagrant](https://www.vagrantup.com) if you do not have them installed on your computer.  

   These version combinations have been tested (preliminary)
  * On Windows 7 SP1:  Virtualbox 4.3.36 and Vagrant 1.8.1
  * On Windows 10 (*version?*): Virtualbox *FILLIN VERSION* and Vagrant *FILLIN VERSION*  Note: Make sure to enable virtualization on the host machine *FILLIN INSTRUCTIONS OR LINK TO INSTRUCTIONS*
  * On Mac 10.9.5:  VirtualBox 4.3.36 and Vagrant 1.8.1  
  * On Mac 10.11.3:  VirtualBox 5.0.3 and Vagrant 1.8.1
  * On Fedora 22:  VirtualBox 4.3 and Vagrant 1.7.2 (networking to host didn't work... might be conflict w/ vmware?)

2. Clone [the repository](https://github.com/Submitty/Submitty) to somewhere on your computer.

3. Navigate to that directory on your computer in a shell/terminal

4. Type `vagrant up` into the terminal window.  Vagrant will build your VM.  Allow this to run for some amount of time (maybe 30 minutes to a few hours depending on your Internet connection speed).

   When this command finishes, your VM is ready to use.

5. To stop and restart the VM:
  * When you are finished working, type `vagrant suspend` ("save state", a little faster restart) or `vagrant halt` (complete VM shutdown, a little slower to restart).
  * To resume working, type `vagrant up --no-provision`.  The `--no-provision` argument is required so that Vagrant doesn't try to rebuild the whole VM from scratch, which is not needed in most cases.
  * NOTE: when resuming work, you may see this warning several times, `default: Warning: Remote connection disconnect. Retrying...`  These warnings are not harmful and can be ignored.

6. Type `vagrant destroy` if you want to discard the whole VM (and then start over with a fresh from scratch VM with another `vagrant up`).  

7. When the VM is "up", you can type `vagrant ssh` (from the repository directory) to connect to the VM. You will connect to the VM as user `vagrant` initially.  Windows users will need additional SSH software.

8. When the VM is "up", the following urls can be used to access the system:

      * https://192.168.56.101 (submission)  
      * https://192.168.56.102 (svn)  
      * https://192.168.56.103 (grading)

   For the submission url, you need to specify a semester and course while for the grading url you just need to specify a course. To access the CSCI1100 course the two urls would be:

      * https://192.168.56.101/index.php?semester=f15&course=csci1100  
      * https://192.168.56.103/index.php?course=csci1100

   Note, you will probably be warned that this is a security risk.

   On Chrome it will say something like "Your connection is not private".  You can override this check by clicking on "Advanced" and then "Proceed to 192.168.0.101(unsafe)".

   On Firefox, it will say something like "Your connection is untrusted".  You can override this check by clicking on "I understand the risks" and then "Add Exception" and "Confirm Security Exception".

   Sample files for submission to the sample homework configurations are located in this directory:

   https://github.com/Submitty/Submitty/tree/master/sample_files/sample_submissions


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