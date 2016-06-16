

*  **Schedule backups of production server data.**
   Specifically:

   ``` /var/local/hss/courses/ ```

   ``` /var/lib/svn/ ```


*  **Configure logging or emailing any STDERR output of the hwcron user** so
   that system errors can be reported and addressed.

   See [ INSTALL_SUBMITTY_template.sh ]
   (https://github.com/Submitty/Submitty/blob/master/bin/INSTALL_template.sh)



*  OPTIONAL: It is a good idea to create a dummy student account for
    each instructor for testing purposes (such as doej-stu)



* ** Configure log rotation **

   The defaults will work, but you may want to keep records around for
   longer and enable compression so that the logs don’t take up as
   much space edit /etc/logrotate.conf and edit log rotation,
   retention, and compression settings to suit your situation.  

   The comments in the file will tell you what each setting is for, or
   see http://www.linuxcommand.org/man_pages/logrotate8.html for more
   details.
