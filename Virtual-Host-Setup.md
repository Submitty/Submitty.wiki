https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts

/etc/hosts : Add ```127.0.0.1 hwserver.local``` at the end

/etc/apache2/sites-avalible : ```sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/hwservel.local.conf```

inside add 
<VirtualHost *:80>
    DocumentRoot "project_dir/public"
    ServerName hwserver.local
    ServerAlias www.hwserver.local
    ErrorLog "/private/var/log/apache2/hwserver.local-error_log"
    CustomLog "/private/var/log/apache2/hwserver.local-access_log" common
    <Directory "/Users/kiana/GIT/HWserver-site">
        AllowOverride All
        Order allow,deny
        Allow from all
        Options Indexes FollowSymLinks Includes ExecCGI
    </Directory>
</VirtualHost>
