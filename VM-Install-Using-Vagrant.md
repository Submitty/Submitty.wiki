1. Download and install [Virtual Box 4.3](https://www.virtualbox.org/wiki/Download_Old_Builds_4_3) and [Vagrant](https://www.vagrantup.com/downloads.html) if you do not have them in your package management system.  

2. Clone [the repository](https://github.com/RCOS-Grading-Server/HWserver) to somewhere on your OS.

3. Navigate to that directory on your computer via Terminal

4. Type `vagrant up` into the terminal window. Allow this to run for some amount of time (~30 minutes generally).

5. The VM is ready to use in an isolated development environment. Type `vagrant ssh` when in the repository to connect to the VM. See .setup/install_system.sh for details of userid and password combinations.  
