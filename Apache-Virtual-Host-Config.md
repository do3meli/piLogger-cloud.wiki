#Apache Virtual Host Config
In order to have a virtual host that handles all requests to the web server correctly you will have to use some special configuration parameters. The below example file can be used as references for the setup:

**piLogger-cloud.conf**
```
<VirtualHost *:80>

        ServerName pilogger.net
        ServerAlias www.pilogger.net
        ServerAlias api.pilogger.net

        ServerAdmin webmaster@dominicschlegel.ch
        DocumentRoot /home/ubuntu/piLogger-cloud/src/www

        Alias /img /home/ubuntu/piLogger-cloud/public/img/
        Alias /js /home/ubuntu/piLogger-cloud/public/js/
        Alias /api /home/ubuntu/piLogger-cloud/src/api

        <Directory "/home/ubuntu/piLogger-cloud/src/www">
                Options FollowSymLinks
                AllowOverride All
                Require all granted
                RewriteEngine On
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteRule ^ index.php [QSA,L]
        </Directory>

        <Directory "/home/ubuntu/piLogger-cloud/src/api">
                Options FollowSymLinks
                Header set Access-Control-Allow-Origin "*"
                Header set Cache-Control "no-cache"
                AllowOverride All
                Require all granted
                RewriteEngine On
                RewriteBase /api/
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteRule ^ index.php [QSA,L]
        </Directory>

        <Directory "/home/ubuntu/piLogger-cloud/public/img/">
                Require all granted
        </Directory> 

        <Directory "/home/ubuntu/piLogger-cloud/public/js/">
                Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/%{SERVER_NAME}-error.log
        CustomLog ${APACHE_LOG_DIR}/%{SERVER_NAME}-access.log combined

</VirtualHost>
```