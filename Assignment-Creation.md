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

NOTE: HW is used as the name of the binaries. CONFIG is used as the location of the "config.h" assignment configuration file used to construct the homework binaries. Once the make file is run, it generates the assugment_config.json for that assignment and generates the binaries in the bin folder of the course's directory.

The Directory structure for the instructor source and this repository in relation to csci1200 is shown below. This diagram does not show the directories for submissions and results:
```
csci1200  
 ├── bin  
 │  
 └── code  
     ├── hwconfig  
     │   └── HW1  
     │       ├── assignment_config.json  
     │       ├── config.h  
     │       └── Makefile  
     └── rcos  
         ├── bashScript  
         │   └── grade_students  
         ├── modules  
         │   ├── clean.h  
         │   ├── difference.h  
         │   ├── diffNaive.h  
         │   ├── metaData.h  
         │   ├── modules.h  
         │   ├── myersDiff.h  
         │   ├── runDiff.h  
         │   ├── STRutil.h  
         │   ├── textMasking.h  
         │   └── tokenSearch.h  
         └── SCRIPTS  
             ├── config.cpp  
             ├── runner.cpp  
             ├── TestCase.h  
             └── Validator.cpp  
```