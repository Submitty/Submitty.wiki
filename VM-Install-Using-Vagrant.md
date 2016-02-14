1. Download and install [Virtual Box](https://www.virtualbox.org/) and [Vagrant](https://www.vagrantup.com) if you do not have them installed on your computer.  

2. Clone [the repository](https://github.com/RCOS-Grading-Server/HWserver) to somewhere on your OS.

3. Navigate to that directory on your computer in a shell/terminal

4. Type `vagrant up` into the terminal window. Allow this to run for some amount of time (~30 minutes generally).

5. The VM is ready to use in an isolated development environment. Type `vagrant ssh` when in the repository to connect to the VM. You will connect to the VM as user `vagrant`.

The following additional users exist on the VM:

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

vagrant, postgres, and hsdbu all have database accounts (using same passwords as above).

The following urls can be used to access the system:

1. https://192.168.56.101 (submission)    
2. https://192.168.56.102 (svn)  
3. https://192.168.56.103 (grading)

The VM has the following three courses by default and they are all part of semester `f15`:

1. csci1100  
https://192.168.56.101/index.php?course=csci1100&semester=f15
https://192.168.56.103/index.php?course=csci1100
2. csci1200
3. csci2600

Things that currently need to be done manually on Vagrant VM:

* Setup SVN for one of the courses
* Add users to the grading database for the courses
* Add additional students to both the submission and grading areas