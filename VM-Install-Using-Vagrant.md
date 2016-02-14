1. Download and install [Virtual Box](https://www.virtualbox.org/) and [Vagrant](https://www.vagrantup.com) if you do not have them installed on your computer.  

2. Clone [the repository](https://github.com/RCOS-Grading-Server/HWserver) to somewhere on your OS.

3. Navigate to that directory on your computer in a shell/terminal

4. Type `vagrant up` into the terminal window. Allow this to run for some amount of time (~30 minutes generally).

   When this command finishes, your VM is ready to use.

   Type `vagrant suspend` (to RAM, faster restart) or `vagrant down` (to disk, slower restart) when you're finished working.  

   Type `vagrant destroy` if you want to discard the whole VM (and then start over with a fresh from scratch VM with another `vagrant up`).  

5. When the VM is "up", you can  Type `vagrant ssh` (from the repository directory) to connect to the VM. You will connect to the VM as user `vagrant` initially.

6. When the VM is "up", the following urls can be used to access the system:

      * https://192.168.56.101 (submission)  
      * https://192.168.56.102 (svn)  
      * https://192.168.56.103 (grading)

   From a a web browser on the host machine go to this url:

      https://192.168.56.101/index.php?semester=f15&course=csci1100  (submit to this specific semester/course)   

   Note, you will probably be warned that this is a security risk, that "Your connection is not private".
   On Chrome, you will override this check by clicking on "Advanced" and then "Proceed to 192.168.0.101(unsafe).

   Sample files for submission are located in this directory:

   https://github.com/RCOS-Grading-Server/HWserver/tree/master/sample_files/sample_submissions


7.  The following additional users exist on the VM:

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


7.  The VM has the following three courses by default and they are all part of semester `f15`:

    * csci1100
    * csci1200
    * csci2600


8. Things that currently need to be done manually on Vagrant VM:

    * Setup SVN for one of the courses
    * Add users to the grading database for the courses
    * Add additional students to both the submission and grading areas