

* Configure logging or emailing any STDERR output of the hwcron user so
  that system errors can be reported and addressed.

  See [ INSTALL_SUBMITTY_template.sh ]
  (https://github.com/Submitty/Submitty/blob/master/bin/INSTALL_template.sh)



* On the production server it is important to backup the data
  directory regularly.  Be sure to back up the student submissions
  (under ```/var/local/hss/courses/``` by default) and the subversion
  repository (under ```/var/lib/svn/``` by default).