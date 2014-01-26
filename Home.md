# HOMEWORK SERVER AUTOGRADING & UX/UI
## BACKGROUND
The homework server started out as a simple server for uploading student assignments for courses like Data Structures (CSCI 1200) and Computer Science I (CSCI 1100). Over time, the server has evolved and gained features for submission and grading which are used today for supporting more than 500 students at times for weekly homework. Because of the way the server is currently designed, creating scripts for grading homework and regrading homework are possible but require a significant amount of time for instructors. The server is currently managed by RPI lab staff and Professor Cutler from the Computer Science department. The goal of the project is to research and create algorithms to effectively grade different types of homework based on student output on submission. We will accomplish this by creating a modularized system for grading that improves the ability to create homework assignments on the server and by reducing the number of custom scripts required. Improvements to the server’s user interface will also be made to the student side to allow student to more effectively view their grades on assignment and improve the ability to submit homework.
## LICENSING
The current homework server is not open source and parts of the server for security reasons may continue to be closed source however, changes to the autograding system will be released under the LGPLv2.1 License. A duplicate server will be created for development to allow students involved to work freely without disrupting the students currently enrolled in Data Structures and CS I.
## TECHNOLOGIES USED
The following technologies will be used in the project:
•	Perl (Server, Security, Majority of Legacy Code)
•	C, C++ (Autograding algorithms portion and Security)
•	HTML, CSS, PHP (Frontend)
## GOALS
•	Establish a test server for running previous homework submissions on new algorithms
•	Clean out bloat-code, tidy up existing code, and comment
•	Develop a set of algorithms that can become modules for the instructor to use without having to write custom scripts
•	Improve UX for the Instructor when creating homework assignments.
•	Improve the UX for students when reviewing past homework submissions and homework submission workflow

## RESEARCH REQUIRED
When designing the components of the system, we will be attempting to research systems like the ones available by Coursera and EdX to see if they have any insight to what we would like to accomplish. We will also spend a considerable time on analyzing homework from previous students to determine methods for grading that are fair and can be written in an efficient algorithm.
## CONSIDERED FEATURES
•	### SECURITY: check on existing submission/compile/run
[concern: malicious student/non-student ]

•	### SECURITY: check on hw grades distribution (and display of lab & exam
grades) through submission site 
[ concern: student grade privacy ]

•	### USABILITY: make hw submission customization setup more efficient
[ concern: setting the server up for a new hw is time consuming, I
frequently add new features and scripts are messy & bloated ]

•	### USABILITY: make autograder setup more efficient
[ concern: setting the server up for a new hw is time consuming, I
frequently add new features and scripts are messy & bloated ]

•	### USABILITY: autograder re-run on existing submission (when an error
in the autograder is detected...)
[ requires big re-thinking of submission scripts code structure ]
## TIMELINE
1.	Weeks 1-3:
a.	Research past homework
b.	Go over current design/look at code
c.	Get test server up & running
d.	Propose new design for instructor side, TA side, student side
e.	Discuss features with Students
2.	Weeks 4-8:
a.	Implement rerunning existing submissions & test
b.	Implement prototype grading algorithms in C++ to test in server
c.	Resolve any issues with Perl/C++ interactions, if any
d.	Update student UX for submission
3.	Weeks 9-14:
a.	Create grading modules, Test extensively
b.	Integrate grading modules into instructor UX
c.	Meet with a member of RPI SEC and address potential security threats
