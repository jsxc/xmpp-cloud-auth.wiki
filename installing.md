# Installing the software

This installation uses *SQLite* as the default database, for sake of installation simplicity.
You can easily convert to a more powerful database at any later stage, install the appropriate database and PHP module,
and follow the [instructions for the `occ db:convert-type` command](https://docs.nextcloud.com/server/12/admin_manual/configuration_database/db_conversion.html).

```sh
echo "deb [arch=amd64] https://repo.morph027.de/nextcloud jessie main" > /etc/apt/sources.list.d/morph027-nextcloud.list
wget -q -O - https://repo.morph027.de/gpg.key | apt-key add -
apt update
apt install nextcloud-files prosody lua-zlib lua-lpty letsencrypt prosody-letsencrypt-apache git mercurial apache2 libapache2-mod-php php-gd php-json php-curl php-mbstring php-intl php-mcrypt php-imagick php-xml php-zip php-sqlite3
cd /opt
git clone https://github.com/jsxc/xmpp-cloud-auth
hg clone https://hg.prosody.im/prosody-modules/
```

Next: [Setting up DNS entries](dns)
