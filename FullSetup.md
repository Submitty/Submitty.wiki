###Detailed instructions for installation on an Ubuntu 14.04 machine (or virtual machine)
1.  Create virtual network interfaces for hwgrading and subversion corresponding to DNS entries if needed

1.  Set up apache to run with suphp in pre-fork mode since not all code is thread safe
* `apt-get install apache2 php5`
* `apt-get install libapache2-mod-suphp`

1.  Add packages

`apt-get install clang autoconf automake autotools-dev clisp diffstat emacs finger gdb git git-man hardening-includes krb5-user krb5-config libpam-krb5 python p7zip-full patchutils  postgresql-client postgresql-client-9.3 postgresql-client-common unzip valgrind zip libmagic-ocaml-dev common-lisp-controller libboost-all-dev javascript-common apache2-suexec-custom libapache2-mod-bw libapache2-mod-authnz-external libapache2-mod-authz-unixgroup libfile-mmagic-perl libgnupg-interface-perl php5-pgsql libbsd-resource-perl libarchive-zip-perl gcc g++ g++-multilib jq libseccomp-dev libseccomp2 seccomp`

1.  Enable Apache modules

`a2enmod include actions suexec bw authnz_external headers ssl`

1.  Create Apache configs

1.  edit submit-ssl.conf
`<IfModule mod_ssl.c>`
`SSLUseStapling On`
`SSLStaplingCache "shmcb:logs/stapling-cache(150000)"`
`<VirtualHost 128.113.126.21:443>`
	`suPHP_ConfigPath /local/scratch0/submit3/`
	`AddDefaultCharset utf-8`
	`AddExternalAuth pwauth /usr/sbin/pwauth`
	`SetExternalAuthMethod pwauth pipe`
	`ServerAdmin labstaff@cs.rpi.edu`
	`ServerName hss.cs.rpi.edu`

	`DocumentRoot /local/scratch0/submit3/website/public`

	`DirectoryIndex index.html index.php index.htm index.cgi`

	`<Files .*>`
		`Order allow,deny`
		`Deny from all`
	`</Files>`
	
	`<Files *~>`
		`Order allow,deny`
		`Deny from all`
	`</Files>`

	`<Files #*>`
		`Order allow,deny`
		`Deny from all`
	`</Files>`

	`<Directory />`
		`Options FollowSymLinks`
		`AllowOverride None`
	`</Directory>`


	`ErrorLog ${APACHE_LOG_DIR}/submiterror.log`

	`# Possible values include: debug, info, notice, warn, error, crit,`
	`# alert, emerg.`
	`LogLevel error`

	`CustomLog ${APACHE_LOG_DIR}/submit.log combined`

	`<Directory /local/scratch0/submit3/website/public>`
		`Options ExecCGI FollowSymLinks Includes`
		`BandWidthModule On`
		`ForceBandWidthModule On`
		`Bandwidth 128.213.0.0/16 80000000`
		`Bandwidth 128.113.0.0/16 60000000`
		`Bandwidth all 40000000`
		`AuthType Basic`
		`AuthName "Please log in with your RCS credentials"`
		`AllowOverride None`
		`AuthBasicProvider external`
		`AuthExternal pwauth`
		`require valid-user`
		`AddHandler cgi-script .cgi .pl .py .sh`
		`AddOutputFilter Includes shtml html htm php ssi`
		`Allow from all`
	`</Directory>`

	`#   SSL Engine Switch:`
	`#   Enable/Disable SSL for this virtual host.`
	`SSLEngine on`
	`SSLHonorCipherOrder On`
	`SSLProtocol +ALL -SSLv2 -SSLv3 +TLSv1`
	`SSLCipherSuite ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA:DHE-RSA-DES-CBC3-SHA`

	`SSLCertificateFile    /etc/apache2/ssl/hss.cer`
	`SSLCertificateKeyFile /etc/apache2/ssl/hss.key`
	`SSLCertificateChainFile /etc/apache2/ssl/chain.cer`
	`<FilesMatch "\.(cgi|shtml|phtml|php)$">`
		`SSLOptions +StdEnvVars`
	`</FilesMatch>`
	`<Directory /usr/lib/cgi-bin>`
		`SSLOptions +StdEnvVars`
	`</Directory>`

	`#   Notice: Most problems of broken clients are also related to the HTTP`
	`#   keep-alive facility, so you usually additionally want to disable`
	`#   keep-alive for those clients, too. Use variable "nokeepalive" for this.`
	`#   Similarly, one has to force some clients to use HTTP/1.0 to workaround`
	`#   their broken HTTP/1.1 implementation. Use variables "downgrade-1.0" and`
	`#   "force-response-1.0" for this.`
	`BrowserMatch "MSIE [2-6]" \`
		`nokeepalive ssl-unclean-shutdown \`
		`downgrade-1.0 force-response-1.0`
	`# MSIE 7 and newer should be able to use keepalive`
	`BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown`

`</VirtualHost>`
`</IfModule>`


For manual setup, go to [the manual setup page](https://github.com/RCOS-Grading-Server/HWserver/wiki/Manual-Setup).

###Setting up

1.  Make a directory in your home directory called _hwserver_ or something similar for quick reference, then use  `cd` to change into that new folder.
 * sudo chgrp -R www-data _hwserver_ (all web content is now group www-data for linux, for mac use www_)
 * sudo chmod -R go-rwx _hwserver_
 * sudo chmod -R g+rx _hwserver_
 * sudo chmod g+s _hwserver_
1.  Download this file [setup.sh](https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh) into that directory
1.  Now, you should have a file called ```setup.sh```. Give ```setup.sh``` the correct permissions by typing in: ```chmod +x setup.sh```
1.  In your terminal, type in: ```$./setup.sh```
1.  You will now be prompted by several choices.  Follow the next few steps closely:
1.  It will ask you whether or not you want to clone develop.  If you wish to develop for the homework server, type _y_.  Otherwise, then type _n_.
1.  Next, type 0 if you’re using a Linux machine or 1 if you’re using a Mac.
1. Name your class.  Call it: csci1200
1. Enter your semester.  Call it: s15
1. This next question is important.  Make sure you choose copy by typing in _c_ and not any of the other choices.
13. Type _y_ for moving previous directories
14. Now just enter in your password, and the setup script should run.
15. When asked to add a symlink, just type _n_.
16. Type _n_ to not enter the bash grader script

Now you will have to configure apache to run your own local version of the homework server.  Go to the [Local Server Setup](https://github.com/RCOS-Grading-Server/HWserver/wiki/Local-Server-Setup) to follow the steps to configuring apache.

Once you have set this up, you can access your course by appending `?course=<your course name>` to the end of the url, i.e. `http://hwserver.local/?course=csci1200`.

Download the most up to date version of this gist at (for develop): [Setup.sh](https://raw.githubusercontent.com/RCOS-Grading-Server/HWserver/develop/setup.sh)

Some references on getting Apache permissions set up:
Mac OSX: http://stackoverflow.com/questions/2001881/correct-owner-group-permissions-for-apache-2-site-files-folders-under-mac-os-x

http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/#sthash.OSlhzlRC.dpuf

Linux: http://serverfault.com/questions/357108/what-permissions-should-my-website-files-folders-have-on-a-linux-webserver

http://articles.slicehost.com/2007/9/18/apache-virtual-hosts-permissions

http://serverfault.com/questions/124800/how-to-setup-linux-permissions-for-the-www-folder