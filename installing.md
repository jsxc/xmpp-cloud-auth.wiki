# Installing the software

```sh
echo "deb [arch=amd64] https://repo.morph027.de/nextcloud jessie main" > /etc/apt/sources.list.d/morph027-nextcloud.list
wget -q -O - https://repo.morph027.de/gpg.key | apt-key add -
apt update
apt install nextcloud-files prosody prosody-modules letsencrypt prosody-letsencrypt-apache git apache2
cd /opt
git clone https://github.com/jsxc/xmpp-cloud-auth
```

Next: [Setting up DNS entries](dns)
