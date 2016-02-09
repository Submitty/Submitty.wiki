The Homework Submission Server (HSS) is an open source endeavor from the [ Rensselaer Center for Open Source Software (RCOS) ] (http://rcos.rpi.edu/), hosted by the
[ Department of Computer Science](http://www.cs.rpi.edu/) at [Rensselaer Polytechnic Institute](http://www.rpi.edu/).  System administration support and documentation is provided by the [Department of Computer Science Labstaff](http://www.cs.rpi.edu/foswiki/bin/view/LabstaffWeb/WebHome).

The Homework Submission Server system allows students to electronically submit programming assignments, and then automatically test the submitted assignment against test cases set by the professor.  An automatic grade is assigned based on the number of test cases that passed.

# Developer / Contributor

As a developer, you'll need to setup the full system on your own computer.  You can do this either as a native install on a dedicated Ubuntu GNU/Linux computer or within a virtual machine on a computer (any operating system) that you use for other purposes.  You will need sudo/root access to setup the system. Below are the steps needed to install and configure the system as necessary on a server (whether an actual machine or a VM). If you want to quickly spin up a VM, look into the instructions for using our [Vagrantfile](https://github.com/RCOS-Grading-Server/HWserver/wiki/VM Install Using Vagrant).

1.  First, follow the instructions in the:

     [QUICKSTART: SYSTEM ADMINISTRATOR](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-SYSTEM-ADMINISTRATOR)

2.  Then, follow the instructions for each instructor to configure the course and configure and build the assignments:

    [QUICKSTART: INSTRUCTOR or COURSE MANAGER](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-INSTRUCTOR--or-COURSE-MANAGER)

3.  To see how things work, or manually test the system:

    [QUICKSTART: STUDENT SUBMITTER](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-STUDENT-HOMEWORK-SUBMITTER)

    [QUICKSTART: GRADUATE TA](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-GRADUATE-TA)

4.  Find a bug fix or new feature you would like to work on.  Check out the 

    [ISSUES list](https://github.com/RCOS-Grading-Server/HWserver/issues)

5.  After making a change to the code, you'll need to repeat some or all of the configuration, installation, and course/assignment configuration & build instructions above (as needed).   

6.  After some manual testing to confirm that your change is working, run the full test suite:

    _FILLIN INSTRUCTIONS_

7.  To contribute your changes back to this open-source project, follow these steps:

    _FILLIN INSTRUCTIONS_