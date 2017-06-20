# Setting up *Apache* with a *Let's Encrypt* certificate

Apply this manually or with `cd /; patch -p1 < /wherever/you/put/this.diff`. Or copy the [files below](#the-files-without-diff).

```diff
--- a/etc/apache/sites-available/000-default.conf	2017-06-19 14:37:25.983133568 +0000
+++ b/etc/apache/sites-available/000-default.conf	2017-06-19 14:55:10.360456046 +0000
@@ -6,9 +6,9 @@
 	# match this virtual host. For the default virtual host (this file) this
 	# value is not decisive as it is used as a last resort host regardless.
 	# However, you must set it for any further virtual host explicitly.
-	#ServerName www.example.com
+	ServerName www.example.org
 
-	ServerAdmin webmaster@localhost
+	ServerAdmin webmaster@example.org
 	DocumentRoot /var/www/html
 
 	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
--- a/etc/apache/sites-available/www-example-org.conf	1970-01-01 00:00:00.000000000 +0000
+++ b/etc/apache/sites-available/www-example-org.conf	2017-06-19 14:46:04.177833361 +0000
@@ -0,0 +1,11 @@
+<VirtualHost *:80>
+	ServerName www.example.org
+
+	ServerAdmin webmaster@example.org
+	DocumentRoot /var/www/html
+
+	ErrorLog ${APACHE_LOG_DIR}/error.log
+	CustomLog ${APACHE_LOG_DIR}/access.log combined
+</VirtualHost>
+
+# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

## Activate the site
```sh
a2ensite www-example-org
```

## Obtain the certificate and make HTTPS default.
And fix some permissions.
```sh
letsencrypt -d example.org -d www.example.org -m webmaster@example.org --redirect --hsts
chgrp -R ssl-cert /etc/letsencrypt
chmod -R g+rX /etc/letsencrypt
```

## Activate changes and certificate
```sh
service apache2 reload
```

Next: [Configuring *Prosody*](prosody)

# The files (without diff)

## /etc/apache/sites-available/000-default.conf
```apache
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	ServerName example.org

	ServerAdmin webmaster@example.org
	DocumentRoot /var/www/html

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
RewriteEngine on
RewriteCond %{SERVER_NAME} =example.org
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,QSA,R=permanent]
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

## /etc/apache/sites-available/www-example-org.conf
```apache
<VirtualHost *:80>
       ServerName www.example.org

       ServerAdmin webmaster@example.org
       DocumentRoot /var/www/html

       ErrorLog ${APACHE_LOG_DIR}/error.log
       CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
