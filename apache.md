# Setting up *Apache* with a *Let's Encrypt* certificate
Run this on the *Nextcloud* host, if you have two separate servers.

## Create the following files
### `/etc/apache/sites-available/example-org.conf`
```apache
<VirtualHost *:80>
    ServerName example.org
    ServerAdmin webmaster@example.org

    DocumentRoot /var/www/nextcloud
    ErrorLog ${APACHE_LOG_DIR}/nc_error.log
    CustomLog ${APACHE_LOG_DIR}/nc_access.log combined

    ProxyPass /http-bind/ https://xmpp.example.org:5281/http-bind/
    ProxyPassReverse /http-bind/ https://xmpp.example.org:5281/http-bind/
    ProxyPreserveHost On
    SSLProxyEngine On
</VirtualHost>
```
(Based on the [JSXC documentation](https://github.com/jsxc/jsxc/wiki/Prepare-apache).)

If *Nextcloud* and *Prosody* are on the same host, you can replace the Proxy URLs with
`http://localhost:5280/http-bind/` and remove `SSLProxyEngine On`. This can help improve
the performance.

### `/etc/apache/sites-available/www-example-org.conf`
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

## Activate the sites and modules
```sh
a2enmod proxy proxy_http
a2ensite www-example-org example-org
```

## Obtain the certificate and make HTTPS default
…and fix the strange permissions `letsencrypt` creates.
```sh
letsencrypt -d example.org -d www.example.org -m webmaster@example.org --redirect --hsts --uir
chgrp -R ssl-cert /etc/letsencrypt/{archive,live}
chmod -R g+rX /etc/letsencrypt/{archive,live}
```

## Make sure your certificate is renewed in time
Create the following file.
### `/usr/local/sbin/auto-renew-letsencrypt`
```sh
#!/bin/sh
# Renew all Let's Encrypt certificates which are due for renewal
t=`mktemp`
# Try to be quiet
letsencrypt renew > $t
r=$?
if [ $r -ne 0 ]; then
  cat $t
fi
# Hooks are not yet supported by `letsencrypt` shipping with Ubuntu 16.04 LTE
# Crudely emulate --renew-hook; breaks if diagnostic messages change
if grep -q "The following certs have been renewed" $t; then
  chgrp -R ssl-cert /etc/letsencrypt/{archive,live}
  chmod -R g+rX /etc/letsencrypt/{archive,live}
  service apache2 reload
  service prosody reload
fi
rm $t
```

Make the command executable and run it at a random time every night
between 00:00 and 05:59 (to be easy on the Let's Encrypt servers).

```sh
echo $(($RANDOM % 60)) $((RANDOM % 6)) "* * * root /usr/local/sbin/auto-renew-letsencrypt" > /etc/cron.d/auto-renew-letsencrypt
chmod 755 /usr/local/sbin/auto-renew-letsencrypt /etc/cron.d/auto-renew-letsencrypt
```
:warning: The above code assumes to be run from `bash` (this is the default shell, so you only have to care if you changed your default shell)

## Activate changes and certificate for *Apache*
…after giving *Apache* the permission read the private key associated with the certificate.
```sh
adduser www-data ssl-cert
service apache2 restart
```

## Separate *Nextcloud* and XMPP hosts
If you have two hosts, then at this point, you need to `rsync` (or similar) `/etc/letsencrypt` to the XMPP server. Also replace the `service prosody reload` line in the [cron job above](#usrlocalsbinauto-renew-letsencrypt) with a command that syncs the certificates and reloads them on the XMPP server.

Next: Either [Configuring *Prosody* (without authentication)](prosody) **or** [Configuring *ejabberd* (without authentication)](ejabberd)
