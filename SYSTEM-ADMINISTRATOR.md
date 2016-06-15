To create a production server, follow the [Semi-Automated Installation
Instructions]
(https://github.com/Submitty/Submitty/wiki/Semi-automated-install)




8. ` sudo ./bin/setcsvfields W X Y Z `

   Professors and TAs will upload either an XLSX or CSV spreadsheet of
   their student classlist.  This command will set what fields from
   the spreadsheet represent students' `first name (W)`, `last name
   (X)`, `campus e-mail (Y)`, and `lab Section ID (Z)`.  __Be careful
   that campus my change this format between semesters, and in that
   case, this command will need to be re-run.__

   _For example: If the students' first name is column 13, last name
   is column 12, e-mail is column 15, and section ID is column 7, then
   the command is_

   ` sudo ./bin/setcsvfields 13 12 15 7 `


9. Customize paths in Docs/sample_bin/admin_scripts_setup if you are
   not using the defaults and then run
   ```Docs/sample_bin/admin_scripts_setup``` to install the scripts
   used in account creation and apache configuration updates


10. Edit /root/bin/top.txt and /root/bin/bottom.txt to make sure they
    are pointed at the right path, using the right SSL keys, and have
    any customizations you need.  (edit SSLCertificateFile,
    SSLCertificateKeyFile, and comment out SSLCertificatChainFile in
    bottom.txt if you are using a snakeoil certificate)


11. Edit /root/bin/gen.middle to make sure $dir is set correctly, the
    AuthName reflects what you use, and that the "require group" line
    has the right group name for your course.


12. From checked out GIT repository:  
  
    ```cp Docs/sample_apache_config /etc/apache2/sites-available/submit-ssl.conf```  

    ```cp Docs/hwgrading.conf /etc/apache2/sites-available/hwgrading.conf```  

    and update the ip address for the VirtualHost, ServerAdmin,
    ServerName, DocumentRoot, paths, and SSL key locations as needed.
    Use

    ```a2ensite submit-ssl```  
    ```a2ensite hwgrading```  

    to enable the configurations.


13. Test apache config with:  `apache2ctl -t`

14. If everything looks ok, restart apache with:  `service apache2 restart`



