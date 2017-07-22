# Installing the software

This installation uses *SQLite* as the default database, for sake of installation simplicity.
You can easily convert to a more powerful database at any later stage, install the appropriate database and PHP module,
and follow the [instructions for the `occ db:convert-type` command](https://docs.nextcloud.com/server/12/admin_manual/configuration_database/db_conversion.html).

## On the *Nextcloud* host

```sh
echo "deb [arch=amd64] https://repo.morph027.de/nextcloud jessie main" > /etc/apt/sources.list.d/morph027-nextcloud.list
wget -q -O - https://repo.morph027.de/gpg.key | apt-key add -
apt update
apt install nextcloud-files letsencrypt python-letsencrypt-apache apache2 libapache2-mod-php php-gd php-json php-curl php-mbstring php-intl php-mcrypt php-imagick php-xml php-zip php-sqlite3
```

## On the XMPP server: For *Prosody* installations
This might be the same machine as above.
If you prefer to run *ejabberd*, use the next section.
```sh
apt install prosody lua-lpty git python-bcrypt
cd /opt
git clone https://github.com/jsxc/xmpp-cloud-auth
```

## On the XMPP server: For *ejabberd* installations
```sh
apt install ejabberd git python-bcrypt
cd /opt
git clone https://github.com/jsxc/xmpp-cloud-auth
```

Next: [Setting up DNS entries](dns)
