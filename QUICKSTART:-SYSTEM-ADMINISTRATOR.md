## ADMIN: SETUP/INSTALLATION INSTRUCTIONS

The Homework Submission Server is currently supported _only_ on Ubuntu 14.04 (Trusty Tahr) Server.
Some Linux server experience will be helpful in utilizing this wiki. 

1. Virtual Machine (VM) Setup  
  * [Automated Using Vagrant With Virtual Box](https://github.com/RCOS-Grading-Server/HWserver/wiki/VM-Install-Using-Vagrant)  
    OR  
  * [Manually Using Virtual Box](https://docs.google.com/document/d/198CYDic6g3Wxofnr67toRETvSrSXXyePbWjxWEc_Qeo/edit?usp=sharing)  

2. [Installing Ubuntu 14.04 Server Edition] (https://github.com/RCOS-Grading-Server/HWserver/wiki/Installing-Ubuntu-14.04-server-edition)

3. [Optional: Using SFTP With a Virtual Machine](https://docs.google.com/document/d/1vPGXimPvjxG0tZHwIPmVj_Jn-ro17EU8uVvIfmRU39I/edit?usp=sharing)

4. Server install  
   * [Semi-automated Instructions](https://github.com/RCOS-Grading-Server/HWserver/wiki/Semi-automated-install)  
    OR  
   * [Fully Manual Instructions](https://docs.google.com/document/d/1IUJY4Six-EH28YFoqtN4Rsx1bHFYx9FuPyUVRraHspU/edit?usp=sharing)

   _NOTE: The above documentation is in progress by Labstaff.  It is currently read-only, but when the initial version is complete, maintenance of this document will be handed off to the authorized developers of this repository.  Contact labstaff AT cs.rpi.edu with questions/feedback on this document._  

5. Clone the [GitHub HSS repository](https://github.com/RCOS-Grading-Server/HWserver) to a directory on your local machine.  Checkout the desired branch/commit.
  _NOTE: We suggest placing it in ``` /usr/local/hss/GIT_CHECKOUT_HWserver ```, but this is not required if you cutomize the paths in the install scripts._

  `sudo git clone https://github.com/RCOS-Grading-Server/HWserver.git`

6. In the top level of the checkout, you'll find the [CONFIGURE.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/CONFIGURE.sh) script.  Run this script.  You must be root/sudo to run this script.

 ```sudo ./CONFIGURE.sh ```

  This script is interactive and will ask for the password for the special database user ```hsdbu``` for the postgres database that stores the TA grades. 

  We suggest you browse this script to see the different key HSS system variables and the hard-coded default values.  The written documentation for this project may assume you are using these default directory paths and names for special users & groups.   _NOTE: Options for customization of these variables through this script will be available in future releases.  The CONFIGURE.sh script creates an INSTALL.sh script, in the same directory._


7. As root/sudo, run the INSTALL.sh script.  _NOTE: This is a copy of the [bin/INSTALL_template.sh] (https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/INSTALL_template.sh) script, with the key HSS system variables filled in.  IMPORTANT:  This script is only readable by sudo/root because it stores in the database password._

 ``` sudo ./INSTALL.sh ```

  To first clean out any previous installation (code only, leaves data directory with all course and assignment configurations and all student submissions intact), run

 ``` sudo ./INSTALL.sh clean ```

  _NOTE: The ```INSTALL.sh``` script copies code from the repository to the appropriate locations on the system.  As necessary HSS system variables are replaced within these files.  After installation is complete, the git repository may be deleted (but we recommend you leave it around so system upgrades are incremental and fast!)._

8. ` sudo ./bin/setcsvfields W X Y Z `

  Professors and TAs will upload either an XLSX or CSV spreadsheet of their student classlist.  This command will set what fields from the spreadsheet represent students' `first name (W)`, `last name (X)`, `campus e-mail (Y)`, and `lab Section ID (Z)`.  __Be careful that campus my change this format between semesters, and in that case, this command will need to be re-run.__

  _For example:  If the students' first name is column 13, last name is column 12, e-mail is column 15, and section ID is column 7, then the command is_

  ` sudo ./bin/setcsvfields 13 12 15 7 `

9. Customize paths in Docs/sample_bin/admin_scripts_setup if you are not using the defaults and then run ```Docs/sample_bin/admin_scripts_setup``` to install the scripts used in account creation and apache configuration updates

10. Edit /root/bin/top.txt and /root/bin/bottom.txt to make sure they are pointed at the right path, using the right SSL keys, and have any customizations you need.  (edit SSLCertificateFile, SSLCertificateKeyFile, and comment out SSLCertificatChainFile in bottom.txt if you are using a snakeoil certificate)

11. Edit /root/bin/gen.middle to make sure $dir is set correctly, the AuthName reflects what you use, and that the "require group" line has the right group name for your course.  

12. From checked out GIT repository:  
  ```cp Docs/sample_apache_config /etc/apache2/sites-available/submit-ssl.conf```  
  ```cp Docs/hwgrading.conf /etc/apache2/sites-available/hwgrading.conf```  
and update the ip address for the VirtualHost, ServerAdmin, ServerName, DocumentRoot, paths, and SSL key locations as needed.  Use  
```a2ensite submit-ssl```  
```a2ensite hwgrading```  
to enable the configurations.

13. Test apache config with:  
`apache2ctl -t`

14. If everything looks ok, restart apache with:  
`service apache2 restart`

15. If there are existing courses in the data directory, it's a good idea to re-build all courses and all assignments.  Note: This does not delete any previously submitted assignments.

   _FIXME: FILLIN THIS INFORMATION_

16.  Let the instructors know when the system updates in case they need to regrade any previously submitted assignments or want to use new features for future homeworks.

   _FIXME: FILLIN THIS INFORMATION_

17. OPTIONAL: It is a good idea to create a dummy student account for each instructor for testing purposes (such as doej-stu)

## ADMIN: CREATE THE CRON JOB  

The system requires a background process that starts automatically and runs continuously, checking for new submissions and promptly grading them in chronological order.   This script must be run as the ```hwcron``` user.
The INSTALL.sh script automatically creates the cron jobs, but if they do not suit your needs, you may need to modify them.  

Note that standard (non error) output of this script is discarded.  You will want to verify that the standard error output is logged and/or emailed to the appropriate admin/developer, so problems can be promptly addressed.


## ADMIN: COURSE CREATION INSTRUCTIONS 

1. First, locate the [create_course.sh script](https://github.com/RCOS-Grading-Server/HWserver/blob/master/bin/create_course.sh) in the ```bin``` directory of the installation (```/usr/local/hss/bin/create_course.sh``` by default).  _NOTE: This is a copy of the file in the git repository with several key HSS system variables replaced during installation._

2.  Now, as root/sudo, run this script to create a few courses.  For example:

   ```sudo ./create_course.sh f15 csci1200 smithj course_csci1200_tas_www```

   This creates a course for the Fall 2015 semester, with course ID ```csci1200```, head instructor ```smithj``` and TA group ```course_csci1200_tas_www```.  _Note: The TA group must contain the head instructor, any other instructors or head TAs who will help with configuration or builds of the homework, and the special users ```hwphp``` and ```hwcron```.  Also the instructor must be part of the ``course_builders`` group._  

3.  You can confirm that a directory has been created and populated with initial files in the data directory.  For this example (if you chose the default data directory location) the directory files will be here:

  ```/var/local/hss/courses/f15/csci1200/ ```  

## ADMIN: PREPARE DATABASE FOR TA GRADING  
Become a DB superuser: ```sudo su postgres```  
Enter PostgreSQL: ```psql```  
If this is a new install and hsdbu does not exist yet, ```create user hsdbu;```  
If you need to wipe out the old course data drop the old database(s) with something like: ```drop database hss_csci1200_s15;```  

For Each course:  

1.  Create database using the standard prefix, ```hss_```, followed by the course id and term.  
    E.g.,  (e.g. ```hss_csci1200_f15```).

    ```sql
    create database hss_csci1200_f15 with owner hsdbu;  
    ```
2.  Run the sql file for that course (replace ```{DATABASE_HOST}``` with database's hostname.  e.g. ```localhost```, ```csdb3.cs.rpi.edu```)

   [sql file with database schema](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/tables.sql) (in /usr/local/hss/GIT_CHECKOUT_HWserver/TAGradingServer/data by default)  
    ```
    psql -h {DATABASE_HOST} hss_csci1200_f15 -U hsdbu -f tables.sql
    ```
   [sql file with database inserts](https://github.com/RCOS-Grading-Server/HWserver/blob/master/TAGradingServer/data/inserts.sql) (in /usr/local/hss/GIT_CHECKOUT_HWserver/TAGradingServer/data by default)  
    ```
    psql -h {DATABASE_HOST} hss_csci1200_f15 -U hsdbu -f inserts.sql  
    ```
      
3.  Populate the users table

    insert a row for instructor & each TA...  (instructor & head TA should be admin)

    For an admin user:  
    ```sql
    insert into users (user_firstname,user_lastname,user_rcs,user_email,user_is_administrator)
    values ('First','Last','userid','email@domain',1);
    ``` 

    NOTE:  The admin user has extra options from the web interface, to create homework rubrics and prepare labs/tests/quizzes/other gradeables for data entry.  It is recommended to have just one person doing this.  Either an instructor or a head TA.  Admin users see all students for data entry to it can be more confusing for routine grading.

    For a non-admin user:  
    ```sql
    insert into users (user_firstname,user_lastname,user_rcs,user_email,user_is_administrator)
    values ('First','Last','userid','email@domain',0);
    ```
        
    NOTE: Most TAs should be non-admin users. 

4.  Populate the sections table.  Add the appropriate number of sections, one per lab, 
        plus an extra section or two for students who drop as needed.

    active example:  
    ```sql
    insert into sections (section_title,section_is_enabled)
    values ('Section 1',1);
    ```

    inactive example:  
    ```sql
    insert into sections (section_title,section_is_enabled)
    values ('Section 2',0);
    ```

5.  Populate the relationships_users table

    FIXME: add sql commands...

    each non admin user has one line for each lab section they are assigned to.

    for lab data entry (and also test/quiz/other data entry?) non admin users are only shown the students in their sections 


    _Note: The instructions for database management continue on the [QUICKSTART: INSTRUCTOR or COURSE MANAGER](https://github.com/RCOS-Grading-Server/HWserver/wiki/QUICKSTART:-INSTRUCTOR--or-COURSE-MANAGER) page._
   

## ADMIN: SCHEDULE BACKUPS

On the production server it is important to backup the data directory regularly.  Be sure to back up the student submissions (under ```/var/local/hss/courses/``` by default) and the subversion repository (under ```/var/lib/svn/``` by default).