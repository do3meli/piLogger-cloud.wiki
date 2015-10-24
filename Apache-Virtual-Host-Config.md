#Apache Virtual Host Config
In order to have a virtual host for the backend and one for the rest api you will need to configure two different Apache virtual hosts. The below two example files can be used as references for the setup:

**piLogger-cloud-frontend.conf**
```
<VirtualHost *:80>

	ServerName pilogger.net
	ServerAlias www.pilogger.net
	ServerAdmin webmaster@dominicschlegel.ch
	DocumentRoot /var/www/piLogger-cloud-frontend

	Alias /img /home/ubuntu/piLogger-cloud/public/img/
	Alias /js /home/ubuntu/piLogger-cloud/public/js/

	<Directory "/var/www/piLogger-cloud-frontend">
		Options FollowSymLinks
		AllowOverride All
		Order allow,deny
		Allow from all
		RewriteEngine On
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteRule ^ index.php [QSA,L]
	</Directory>

	<Directory "/home/ubuntu/piLogger-cloud/public/img/">
		Require all granted
	</Directory> 

	<Directory "/home/ubuntu/piLogger-cloud/public/js/">
		Require all granted
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/www.pilogger.net-error.log
	CustomLog ${APACHE_LOG_DIR}/www.pilogger.net-access.log combined

</VirtualHost>

```

**piLogger-cloud-rest.conf**
```
<VirtualHost *:80>

	ServerName api.pilogger.net
	ServerAlias api.pilogger.net
	ServerAdmin webmaster@dominicschlegel.ch
	DocumentRoot /var/www/piLogger-cloud-rest

	<Directory "/var/www/piLogger-cloud-rest">
		Options FollowSymLinks
		Header set Access-Control-Allow-Origin "*"
		Header set Cache-Control "no-cache"
		AllowOverride All
		Order allow,deny
		Allow from all
		RewriteEngine On
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteRule ^ index.php [QSA,L]
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/api.pilogger.net-error.log
	CustomLog ${APACHE_LOG_DIR}/api.pilogger.net-access.log combined

</VirtualHost>
```