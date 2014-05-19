# Assigment Creation
1. Populate a config.h file with the values defined in the example found in this repository
2. Edit the Makefile arguments:
* ROOT - The root of the installation of the class directory structure
* COURSE - The name of the class (example: csci1200)
* RCOS - The location of the repository in the course structure (example: $(ROOT)/$(COURSE)/code/rcos
3. Calling the make file:

<code>make assignment HW=\<HW DIRECTORY NAME\> CONFIG=\<CONFIG.H LOCATION\></code>

Example:

<code>make assignment HW=hw1 CONFIG=.</code>

NOTE: HW is used as the name of the homework directory. CONFIG is used as the location of the "config.h" assignment configuration file used to construct the homework

The Directory structure for the instructor source and this repository in relation to csci1200 is shown below: