# Setting up *Apache* with a *Let's Encrypt* certificate

## Add the following files
### /etc/apache/sites-available/example-org.conf
```apache
<VirtualHost *:80>
    ServerName example.org
    ServerAdmin webmaster@example.org

    DocumentRoot /var/www/nextcloud
    ErrorLog ${APACHE_LOG_DIR}/nc_error.log
    CustomLog ${APACHE_LOG_DIR}/nc_access.log combined
</VirtualHost>
```

### /etc/apache/sites-available/www-example-org.conf
```apache
<VirtualHost *:80>
   ServerName www.example.org
   ServerAdmin webmaster@example.org

   DocumentRoot /var/www/nextcloud
   ErrorLog ${APACHE_LOG_DIR}/nc_error.log
   CustomLog ${APACHE_LOG_DIR}/nc_access.log combined

   Redirect permanent / https://example.org
</VirtualHost>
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
