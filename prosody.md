# Using *Prosody* with `xmpp-cloud-auth` and *Nextcloud*

The following instructions assume a fresh Debian/Ubuntu installation. Please replace `example.org`, `192.0.2.2`, and `2001:db8::2` with your real domain and IPv4/IPv6 addresses. (If you are unlucky enough to have a provider which still does not support IPv6, just leave out the `AAAA` lines in your DNS configuration.)

All operations are performed as root (after e.g. `sudo -s`) unless otherwise noted.

## Installing the software

```sh
echo "deb [arch=amd64] https://repo.morph027.de/nextcloud jessie main" > /etc/apt/sources.list.d/morph027-nextcloud.list
wget -q -O - https://repo.morph027.de/gpg.key | apt-key add -
apt update
apt install nextcloud-files prosody prosody-modules letsencrypt prosody-letsencrypt-apache git apache2
cd /opt
git clone https://github.com/jsxc/xmpp-cloud-auth
```

## Setting up DNS entries
Make sure the following entries are added to your DNS. Please note the terminal dots after `example.org.`.
```DNS Zone
example.org.                   A    192.0.2.2
example.org.                   AAAA 2001:db8::2
www.example.org.               A    192.0.2.2
www.example.org.               AAAA 2001:db8::2
_xmpp-client._tcp.example.org. SRV  10 1 5222 example.org.
_xmpp-server._tcp.example.org. SRV  10 1 5269 example.org.
```

## Setting up *Apache* with a *Let's Encrypt* certificate
Apply this manually or with `cd /; patch -p1 < /wherever/you/put/this.diff`:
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
@@ -0,0 +1,13 @@
+<VirtualHost *:80>
+	ServerName www.example.org
+
+	ServerAdmin webmaster@example.org
+	DocumentRoot /var/www/html
+
+	ErrorLog ${APACHE_LOG_DIR}/error.log
+	CustomLog ${APACHE_LOG_DIR}/access.log combined
+
+#	Redirect permanent / https://example.org
+</VirtualHost>
+
+# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

## Obtain the certificate and make HTTPS default.
```sh
letsencrypt -d example.org -d www.example.org -m webmaster@example.org --redirect --hsts
```

## Configuring Prosody
