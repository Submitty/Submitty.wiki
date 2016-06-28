### Users and Groups

1. Make sure that `/var/local/instructors/valid` is up to date

2. Create users for the instructor and TAs for this course:
 
3. Create a new groups for this course:

   _FIXME: add these instructions._

   _FIXME: We need to revisit & discuss & decide what our policy for
   course groups is...  Then explain that design here in the
   documentation._


4. Add the instructors and TAs into the course group:

   ```
   adduser instructor course01
   adduser instructor course01_tas_www
   ```

   _FIXME: might need to update this_

5. Add special users `hwphp` and `hwcron` to the `course01_tas_www` group:

   ```
   adduser hwphp course01_tas_www
   adduser hwcron course01_tas_www
   ```

6. Add the instructor (and head TA) to the course_builders group:

   ```
   adduser instructor course_builders
   ```

   _FIXME: document what access is allowed to people in this group._


7. Give limited sudo to instructors and head TAs.  Update the sudoers file using
   `visudo` and add an entry at the end:

   ```
   %course_builders	ALL=(ALL:ALL) /var/local/submitty/bin/new.svnuser.pl,/var/local/submitty/bin/rcsonly.pl,/usr/sbin/apache2ctl,/var/local/submitty/bin/validate.svn.pl,/var/local/submitty/bin/validate.rcs.pl
   ```

   _FIXME: document what access/operations are allowed to these people.


8. OPTIONAL: It has been helpful to create a dummy student account for
   each instructor for testing purposes (e.g. `doej-stu`).

   _FIXME: fill in these instructions._


### Prepare the directory and initial files for each course


1. Run the [create_course.sh script]
   (../blob/master/bin/create_course.sh)
   to create each new course.  For example:

   ``` 
   sudo /usr/local/submitty/bin/create_course.sh s16 csci1200 smithj course_csci1200_tas_www 
   ```

   This creates a course for the Fall 2015 semester, with course ID
   `csci1200`, head instructor `smithj` and TA group
   `course_csci1200_tas_www`.  

   _Note: The TA group must contain the head instructor, any other
   instructors or head TAs who will help with configuration or builds
   of the homework, and the special users `hwphp` and `hwcron`.  Also
   the instructor must be part of the `course_builders` group._


2. You can confirm that a directory has been created and populated
   with initial files in the data directory.  For this example (if you
   chose the default data directory location) the directory files will
   be here:
 
   ``` 
   /var/local/submitty/courses/s16/csci1200/ 
   ```  


### Prepare the database for each course ###


The database for your course will be named `submitty_s16_csci1200`
(replace `s16` and `csci1200` with the term and your course id).


1. Become a DB superuser: 

   ``` 
   sudo su postgres 
   ```  


2. Enter PostgreSQL: 

   ``` 
   psql 
   ```  


3. If this is a new install and hsdbu does not exist yet, 

   ``` 
   create user hsdbu; 
   ```  


4. If you need to wipe out the old course data, make a backup of the database server in case of error and then drop the old database(s) with something like: 

   ``` 
   drop database submitty_s16_csci1200;
   ```  


5. Create database using the standard prefix, ```submitty_```, followed by
   the course id and term.  E.g., (e.g. ```submitty_s16_csci1200```).

   ``` 
   sql create database submitty_s16_csci1200 with owner hsdbu; 
   ```


6. Run the sql file for that course (replace `{DATABASE_HOST}`
   with database's hostname.  e.g. `localhost`,
   `csdb3.cs.rpi.edu`)

   [sql file with database schema] 
   (../blob/master/TAGradingServer/data/tables.sql) 

   (in /usr/local/submitty/GIT_CHECKOUT_HWserver/TAGradingServer/data by default)  

   ``` 
   psql -h {DATABASE_HOST} submitty_s16_csci1200 -U hsdbu -f tables.sql
   ```

   [sql file with database inserts]
   (../blob/master/TAGradingServer/data/inserts.sql)
   _FIXME: is the above path actually used anywhere?

   (in /usr/local/submitty/GIT_CHECKOUT_HWserver/TAGradingServer/data by
   default)

    ``` 
    psql -h {DATABASE_HOST} submitty_s16_csci1200 -U hsdbu -f inserts.sql 
    ```
    
  
7.  Populate the users table.  Insert a row for instructor & each
    TA...  (instructor & head TA should be admin)

    For an admin user:  

    ``` 
    sql insert into users
      (user_firstname,user_lastname,user_rcs,user_email,user_is_administrator)
      values ('First','Last','userid','email@domain',1); 
    ```

    NOTE: The admin user has extra options from the web interface, to
    create homework rubrics and prepare labs/tests/quizzes/other
    gradeables for data entry.  It is recommended to have just one
    person doing this.  Either an instructor or a head TA.  Admin
    users see all students for data entry to it can be more confusing
    for routine grading.

    For a non-admin user:  

    ```
    sql insert into users 
      (user_firstname,user_lastname,user_rcs,user_email,user_is_administrator)
      values ('First','Last','userid','email@domain',0);
    ```
        
    NOTE: Most TAs should be non-admin users. 


8.  Populate the sections table.  Add the appropriate number of
    sections, one per lab, plus an extra section or two for students
    who drop as needed.

    active example:  
    ```
    sql insert into sections 
      (section_title,section_is_enabled)
      values ('Section 1',1);
    ```

    inactive example:  
    ```
    sql insert into sections 
      (section_title,section_is_enabled)
      values ('Section 2',0);
    ```


9.  Populate the relationships_users table

    _FIXME: add sql commands..._

    each non-admin user has one line for each lab section they are assigned to.

    for lab data entry (and also test/quiz/other data entry?) non
    admin users are only shown the students in their sections

