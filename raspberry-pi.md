# Dein eigener autonomer und föderierter Server für Dokumente, Kalender und Kommunikation

[:gb: This article is also available in English](raspberry-pi-en)

# Auch bekannt als: Aufsetzen von Nextcloud+JSXC+ejabberd auf dem Raspberry Pi

…oder einem anderen Rechner mit [Debian](https://www.debian.org) *Stretch* oder [Ubuntu](https://www.ubuntu.com) *18.04 LTS* (*bionic*). Für sonstige Setups gibt es [die allgemeine Installationsanweisung](Home).

:warning: Wenn Sie eine ältere Distribution verwenden, installieren Sie bitte statt der *ejabberd*-Version aus der Distribution [die neueste *ejabberd*-Version von Hand](https://ejabberd.im).

## Erste Schritte

* Auf dem Router:
  - Dem Raspberry Pi eine (interne) fixe Adresse zuweisen
  - Ports 80, 443, 5222, 5223, 5269 und 7777 vom Router auf den Raspberry Pi weiterleiten
  - DynDNS-Provider aktivieren (bei dynamischer IP-Adresse)
  - Wenn möglich zusätzliche [DNS-Einträge dafür aktivieren](https://github.com/jsxc/xmpp-cloud-auth/wiki/dns).
    Auch ohne diese ist Text- und Videochat 1:1 möglich; Einschränkungen existieren bei:
    * Gruppenchats: Sind nur zwischen den lokalen Nutzern möglich; Mitglieder aus der Föderation können nicht teilnehmen.
    * Auf XMPP aufbauende soziale Netzwerkfunktionen wie sie z.B. von
      [Movim](https://netfuture.ch/2016/10/federated-xmpp-chat-and-more-with-movim-a-success-story/)
      zur Verfügung gestellet werden, können nicht
      genutzt werden (die Chatfunktionen von Movim sind davon nicht betroffen).
* Auf dem Raspberry Pi (oder einem sonstigen Rechner):
  - [Raspbian](http://raspbian.org/) *Stretch* installieren.
  - Optional: Grössere externe Platte anhängen und in `/var/www/nextcloud/data` einbinden

In allen folgenden Texten soll das gross geschriebene `SERVERNAME` durch den beim DynDNS-Provider registrierten Servernamen ersetzt werden.

## Installieren der Software

* Wenn du `ssh` noch nicht aktiviert hast, dann [nutze bitte `raspi-config` um es zu aktivieren](https://www.raspberrypi.org/documentation/remote-access/ssh/)
* Login mit `ssh` aus einem Terminalfenster (oder auf Windows: [`putty`](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))  
  Username: "pi"
  Passwort: "raspberry"
* Solltest du es noch nicht gemacht haben ändere dein Passwort (`passwd`), bevor jemand anders die Kontrolle über das Gerät übernimmt
* Die folgenden Tätigkeiten als Superuser ausführen: `sudo -s`

* Softwarepakete installieren (Apache+PHP, Let's Encrypt/CertBot, ejabberd und git)
```
apt update && apt upgrade
apt install dirmngr
echo deb http://http.debian.net/debian stretch-backports main > /etc/apt/sources.list.d/backports.list
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B48AD6246925553
echo deb https://dl.jsxc.org nightly main > /etc/apt/sources.list.d/jsxc.list
wget -qO - https://dl.jsxc.org/archive.key | apt-key add -
apt update
apt install apache2 libapache2-mod-php php-gd php-json php-sqlite3 php-curl php-mbstring php-intl php-imagick php-xml php-zip
apt install python-certbot-apache ejabberd xcauth
```
:warning: Bei Problemen mit den PHP-Modulen [hilft die Nextcloud-Installationsanleitung weiter](https://docs.nextcloud.com/server/14/admin_manual/installation/source_installation.html#prerequisites-for-manual-installation)

* [Automatische Sicherheitsupdates aktivieren](https://wiki.debian.org/UnattendedUpgrades): `apt install unattended-upgrades`

* Download von Nextcloud:
```
cd /var/www
wget https://download.nextcloud.com/server/releases/latest.tar.bz2
tar xfj latest.tar.bz2
chown -R www-data:www-data nextcloud
rm latest.tar.bz2
```

## Konfiguration von Apache inklusive HTTPS

Diesen Inhalt in `/etc/apache2/sites-available/000-default.conf` kopieren
(angepasst aus der [Nextcloud-Admin-Doku](https://docs.nextcloud.com/server/14/admin_manual/installation/source_installation.html#apache-web-server-configuration)):
```apache
<VirtualHost *:80>
  ServerName SERVERNAME

  DocumentRoot /var/www/nextcloud
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined

  ProxyPass /http-bind/ http://localhost:5280/http-bind/
  ProxyPassReverse /http-bind/ http://localhost:5280/http-bind/
  ProxyPreserveHost On
</VirtualHost>

<Directory /var/www/nextcloud/>
  Options +FollowSymlinks
  AllowOverride All

 <IfModule mod_dav.c>
  Dav off
 </IfModule>

 SetEnv HOME /var/www/nextcloud
 SetEnv HTTP_HOME /var/www/nextcloud
</Directory>
```
Diesen Inhalt in `/etc/apache2/sites-available/userdata.conf` kopieren:
```apache
<VirtualHost *:80>
  ServerName userdata.SERVERNAME
  # Mostly to satisfy certbot
  ServerAlias conference.SERVERNAME pubsub.SERVERNAME
  # This DocumentRoot is irrelevant, but match ejabberd.conf anyway
  DocumentRoot /var/www/userdata
  ErrorLog ${APACHE_LOG_DIR}/userdata_error.log
  CustomLog ${APACHE_LOG_DIR}/userdata_access.log combined
  ProxyPass / http://localhost:5288/
  ProxyPassReverse / http://localhost:5288/
  ProxyPreserveHost On
</VirtualHost>
```

Die Konfiguration fertigstellen:

```sh
mkdir --mode=660 /var/www/userdata
chown ejabberd:ejabberd /var/www/userdata
a2enmod headers env dir mime proxy proxy_http
a2ensite userdata
```

HTTPS-Verschlüsselung (und Zertifikatserneuerung) aktivieren:

(wenn die zusätzlichen DNS-Einträge nicht gemacht wurden, dann lautet `certbot`-Zeile stattdessen `certbot run --authenticator standalone --installer apache --redirect --uir --hsts --staple-ocsp -d $S`)

```
S=SERVERNAME
apache2ctl stop
certbot run --authenticator standalone --installer apache --redirect --uir --hsts --staple-ocsp -d $S -d userdata.$S -d conference.$S -d pubsub.$S
chgrp -R ssl-cert /etc/letsencrypt/{archive,live}
chmod -R g+rX /etc/letsencrypt/{archive,live}
apache2ctl start
```

## Nextcloud konfigurieren

* Mit dem Webbrowser auf den Hostnamen verbinden und Nextcloud konfigurieren (`sqlite` als Datenbank nutzen; kann später [jederzeit geändert werden](https://docs.nextcloud.com/server/13/admin_manual/configuration_database/db_conversion.html)) und die `JSXC`-App (*JavaScript XMPP Client* in *social*) installieren.

* (Mindestens) zwei Benutzer anlegen.

* Beide Benutzer in eine Gruppe geben (z.B. 'Vorreiter').

## :eyes: Ausprobieren: Internen Chat

Zwei User anmelden und Nachrichten schicken bzw. Videochat starten.

Dazu am besten zwei verschiedene Rechner verwenden (später notwendig zum Test von Videochat). Textnachrichten können auch ausgetauscht werden zwischen zwei unterschiedlichen Browsern (z.B. Firefox und Chrome oder zwischen verschiedenen Containern im selben Browser).

:cry: Geschlossenes System: Nur innerhalb von Nextcloud, funktioniert nicht zwischen verschiedenen Servern (Instanzen).

## Föderierten Chat aktivieren

`Nextcloud`→`Einstellungen`→`JavaScript XMPP Client`: Managed Chat aktivieren

## :eyes: Ausprobieren: Föderierten Chat

Zwischen zwei Nextcloud/JSXC-Instanzen chatten (Text und/oder Videochat). Z.B. zwischen `user1@SERVERNAME.jsxc.ch` und `user2@ANDERER-SERVERNAME.jsxc.ch` (:warning: JSXC-Domains für Nutzer, die den Managed Server benutzen!)

## :eyes: Ausprobieren: Föderiertes File Sharing

:pushpin: *Die Anweisungen in diesem Kapitel können übersprungen werden, wenn kein anderer User mit Nextcloud+JSXC+XMPP verfügbar ist. Lesen des Kapitels reicht, um die Motivation für das nächste Kapitel zu kennen.*

Zwischen zwei Nextcloud/JSXC-Usern Dateien/Verzeichnisse teilen. Z.B. zwischen `user1@SERVERNAME` und `user2@ANDERER-SERVERNAME`

:cry: Kein einheitlicher Domainname, da Server unter unterschiedlichem Management; Chatverkehr geht über "fremden" Server (welcher auf `jsxc.ch` endet)

## Eigenen XMPP-Server auf dem Raspberry Pi unter der eigenen Domain aufsetzen

Dieses Setup ergibt einen Server mit 100% Kompatibilität in der [Conversations Compliance Chart](https://compliance.conversations.im/).

`/etc/ejabberd/ejabberd.yml` wie folgt füllen:
```yaml
define_macro:
  'CIPHERS': "ECDH:DH:!3DES:!aNULL:!eNULL:!MEDIUM@STRENGTH:!AES128"
  'TLSOPTS':
    - "no_sslv3"
  # generated with: openssl dhparam -out dhparams.pem 2048
  'DHFILE': "/etc/ejabberd/dhparams.pem" 

certfiles:
  - "/etc/letsencrypt/live/*/fullchain.pem"
  - "/etc/letsencrypt/live/*/privkey.pem"
s2s_use_starttls: required
s2s_protocol_options: 'TLSOPTS'
s2s_ciphers: 'CIPHERS'
s2s_dhfile: 'DHFILE'
c2s_dhfile: 'DHFILE'

hosts:
  - "SERVERNAME"

loglevel: 4
log_rotate_size: 10485760
log_rotate_date: ""
log_rotate_count: 1
log_rate_limit: 100
trusted_proxies:
  - "127.0.0.1"
  - "::1"
  - "localhost"
  - "::FFFF:127.0.0.1" # This is the one which works here, but others might catch in other environments
auth_method: external
extauth_program: "/usr/bin/socket localhost 23662"
auth_use_cache: false

shaper:
  normal: 1000
  fast: 50000
  proxy: 1000000
max_fsm_queue: 1000
acl:
  admin:
    user:
# Replace with the server admins you want
#      - "admin1@SERVERNAME"
#      - "admin2@SERVERNAME"
  local:
    user_regexp: ""
  loopback:
    ip:
      - "127.0.0.0/8"
  proxy65_access:
    local: allow
    all: deny
  proxy65_shaper:
    admin: none
    proxy_users: proxyrate

shaper_rules:
  ## Maximum number of simultaneous sessions allowed for a single user:
  max_user_sessions: 10
  ## Maximum number of offline messages that users can have:
  max_user_offline_messages:
    - 5000: admin
    - 500
  ## For C2S connections, all users except admins use the "normal" shaper
  c2s_shaper:
    - none: admin
    - normal
  ## All S2S connections use the "fast" shaper
  s2s_shaper: fast
access_rules:
  ## This rule allows access only for local users:
  local:
    - allow: local
  ## Only non-blocked users can use c2s connections:
  c2s:
    - deny: blocked
    - allow
  ## Only admins can send announcement messages:
  announce:
    - allow: admin
  ## Only admins can use the configuration interface:
  configure:
    - allow: admin
  ## Only accounts of the local ejabberd server can create rooms:
  muc_create:
    - allow: local
  ## Only accounts on the local ejabberd server can create Pubsub nodes:
  pubsub_createnode:
    - allow: local
  ## In-band registration allows registration of any possible username.
  ## To disable in-band registration, replace 'allow' with 'deny'.
  register:
    - deny
  ## Only allow to register from localhost
  trusted_network:
    - allow: loopback
api_permissions:
  "console commands":
    from:
      - ejabberd_ctl
    who: all
    what: "*"
  "admin access":
    who:
      - access:
          - allow:
            - ip: "127.0.0.1/8"
            - acl: admin
      - oauth:
        - scope: "ejabberd:admin"
        - access:
          - allow:
              - ip: "127.0.0.1/8"
              - acl: admin
    what:
      - "*"
      - "!stop"
      - "!start"
  "public commands":
    who:
      - ip: "127.0.0.1/8"
    what:
      - "status"
      - "connected_users_number"
language: "en"

modules: # See manual
  # Ad-Hoc Commands (XEP-0050)
  mod_adhoc: {}
  # Additional ejabberdctl commands
  mod_admin_extra: {}
  # Send global announcements
  mod_announce: # recommends mod_adhoc
    access: announce
  # Transparently convert between vcard and pubsub avatars
  mod_avatar: {} # Requires ejabberd >= 17.09, mod_vcard, mod_vcard_xupdate, mod_pusub
  # Simple Communications Blocking (XEP-0191)
  mod_blocking: {} # requires mod_privacy
  # Exchange entity (client) capabilities, e.g. Jingle (XEP-0115)
  mod_caps: {}
  # Send messages to all clients of a user (XEP-0280)
  mod_carboncopy: {}
  # Queue and filter stanzas for inactive clients (improves mobile client battery life, XEP-0352)
  mod_client_state: {}
  # Server configuration with Ad-Hoc commands
  mod_configure: {} # requires mod_adhoc
  # Service discovery, e.g. for MUC, Pub/Sub, HTTP Upload (XEP-0030)
  # (and, announcing an abuse contact)
  mod_disco:
    server_info:
    -
      modules: all
      name: "abuse-address"
      urls: ["mailto:abuse@SERVERNAME"]
  # (XMPP over) BOSH: HTTP tunneling for web clients such as JSXC (XEP-0124, XEP-0206)
  mod_bosh: {}
  # Last activity (XEP-0012)
  mod_last: {}
  # Message Archive Management (XEP-0313): Allows clients to catch up
  mod_mam:
    default: roster
  # Queue messages for offline users (XEP-0160)
  mod_offline:
    access_max_user_messages: max_user_offline_messages
  # XMPP Ping and periodic keepalives (XEP-0199)
  mod_ping: {}
  # Limit status spam (a full presence authorization requires 4 messages)
  # See also Anti-Spam Workshop
  mod_pres_counter:
    count: 50
    interval: 600
  # Block some senders (XEP-0016)
  mod_privacy: {}
  # Private XML storage (XEP-0049)
  mod_private: {}
  # Allow direct file transfer (obsoleted by HTTP upload, but required by the XMPP Compliance Suite)
  # Needs restart, not just reload when changing ip/port
  mod_proxy65:
    host: "proxy.@HOST@"
    name: "File Transfer Proxy"
    ip: "::"
    port: 7777
    max_connections: 10
    auth_type: plain
    access: local
    shaper: proxy65_shaper
  # Allows clients to request push notifications
  mod_push: {} # Requires ejabberd >= 17.08
  # The roster. You want this. With versioning.
  mod_roster:
    versioning: true
    store_current_id: true
  # If you want to pre-configure rosters for workgroups
  mod_shared_roster: {}
  # Allow users to create a vcard, visible to authorized peers (XEP-0054)
  mod_vcard:
    search: false # Privacy
  # vcard-based Avatars (XEP-0153)
  mod_vcard_xupdate: {}
  # Return version information
  mod_version: {}
  # Stream management (XEP-0198): Continuity after network interruptions
  mod_stream_mgmt: {}
  # Ask for a dialback, if the certificate does not match (XEP-0220)
  mod_s2s_dialback: {}

  # Additional services

  # Publish/subscribe, e.g. for Movim
  mod_pubsub:
    host: "pubsub.@HOST@" # "hosts:" for multiple pubsub services
    access_createnode: local
    ignore_pep_from_offline: false
    last_item_cache: false
    max_items_node: 1000
    default_node_config:
      max_items: 1000
    plugins:
      - "flat"
      - "pep" # Requires mod_caps.
  # Multi-User (group) Chat
  mod_muc:
    host: "conference.@HOST@"
    access:
      - allow
    access_admin:
      - allow: admin
    access_create: muc_create
    access_persistent: muc_create
  # File transfer via HTTP Upload
  mod_http_upload:
    host: "userdata.@HOST@"
    docroot: "/var/www/userdata/" # Or wherever you would like to have them stored
    put_url: "https://userdata.@HOST@/ud"
    custom_headers:
      "Access-Control-Allow-Origin": "*"
      "Access-Control-Allow-Methods": "OPTIONS, HEAD, GET, PUT"
      "Access-Control-Allow-Headers": "Content-Type"
  # Expire files on server after specified period
  mod_http_upload_quota:
    max_days: 30

listen:
  -
    port: 5222
    ip: "::"
    module: ejabberd_c2s
    starttls_required: true
    protocol_options: 'TLSOPTS'
    dhfile: 'DHFILE'
    ciphers: 'CIPHERS'
    max_stanza_size: 65536
    shaper: c2s_shaper
    access: c2s
  -
    port: 5223
    ip: "::"
    module: ejabberd_c2s
    tls: true
    protocol_options: 'TLSOPTS'
    dhfile: 'DHFILE'
    ciphers: 'CIPHERS'
    max_stanza_size: 65536
    shaper: c2s_shaper
    access: c2s
  - 
    port: 5269
    ip: "::"
    module: ejabberd_s2s_in
    max_stanza_size: 131072
    shaper: s2s_shaper
  -
    port: 5280
    ip: "::"
    module: ejabberd_http
    http_bind: true # Will map to "/http-bind"
  -
    port: 5288
    ip: "::"
    module: ejabberd_http
    request_handlers:
      "": mod_http_upload
```
Zu einem späteren Zeitpunkt willst du vielleicht `loglevel` (weniger Output mit 3) und `acl`→`admin`→`user` (die Liste derer, welche administrative Kommandos versenden dürfen) anpassen.

Passe `/etc/xcauth.conf` auf folgenden Inhalt an:
```tcl
# Example xcauth.py configuration file
#
# Preferably put this in /etc,
# and make it readable only for the user the XMPP server is running under
#
# Config files are only supported if ConfigArgParse python module
# is installed. Install e.g. using "pip install ConfigArgParse".
# If "xcauth.py -h" shows the "-c" option, it is installed.

# Type: ejabberd or prosody
#
type=ejabberd

# URL: Where JSXC for Nextcloud (>=3.2.0) can be queried
# Shown in the Nextcloud JSXC administration settings
#
url=https://SERVERNAME/index.php/apps/ojsxc/ajax/externalApi.php

# Secret: Secure API token
# Shown in the Nextcloud JSXC administration settings
# :warning: Should not fall into the wrong hands!
#
#secret=0123456789ABCDEF
secret=XXX-HIER-DAS-GEHEIMNIS-EINTRAGEN-XXX

# Log: Log directory
# In this directory, extauth.{log,err} will be created
#
log=/var/log/xcauth

# Debug: Log more
#
#debug
```

Und führe folgende Kommandi aus:

```
service xcauth restart
adduser ejabberd ssl-cert
openssl dhparam -out /etc/ejabberd/dhparams.pem 2048
```

*Wem das `openssl dhparam`-Kommand zu lange dauert, kann es auch mit `^C` abbrechen und den Inhalt eines [vorgenerierten `dhparams.pem`](./etc-ejabberd-dhparams-pem) nach `/etc/ejabberd/dhaparams.pem` kopieren.*

```
chown xcauth:xcauth /etc/xcauth.conf
chmod 640 /etc/xcauth.conf
service ejabberd restart
```

Jetzt in den Nextcloud-JSXC-Einstellungen noch folgendes ändern:
* XMPP-Domain: Trage hier dein DynDNS Namen (SERVERNAME) ein
* BOSH-URL: Auf `https://SERVERNAMEN/http-bind/` ändern
* External Services: Löschen, dafür `userdata.SERVERNAME`
Der Rest ist von der Nutzung mit dem Managed Server schon richtig gesetzt.

:cry: Für Videochat ist ein STUN-, besser TURN-Server notwendig, der zwischen Nutzern hinter NAT vermittelt. Der lässt sich aber nicht einfach hinter einer dynamischen IP-Adresse aufsetzen. Deshalb bleibt der auf `turn.jsxc.ch` gesetzt.


## :eyes: Ausprobieren: Chat mit der eigenen Domain

Jetzt heissen die User `user1@SERVERNAME`, sowohl für XMPP als auch für Nextcloud. Jetzt fehlen nur noch die Mailadressen…

## Anwendungen

* Nextcloud: Files
  - [Nextcloud App (iOS, Android)](https://nextcloud.com/install/#install-clients)
  - [Nextcloud Desktop Sync (Linux, MacOS X, Windows)](https://nextcloud.com/install/#install-clients)
  - Web browser
* Nextcloud: Kontakte, Kalender
  - DAVdroid (Android)
  - Nativ, in den Einstellungen (iOS)
  - Thunderbird mit Add-Ons
  - Evolution
  - Alle Software mit CalDAV- bzw. CardDAV-Unterstützung
* XMPP:
  - Conversations (Android; günstig im Store, gratis in F-Droid)
  - ChatSecure (iOS)
  - [Dino (Linux)](https://github.com/dino/dino/wiki/Distribution-Packages) (bald MacOS X und Windows)
  - [Monal (iOS, MacOS X)](https://monal.im)
  - [Gajim (Linux, Windows)](https://gajim.org/)

:sunglasses: Den eigenen Server geniessen!


## Referenzen

Dieses How-To basiert unter Anderem auf folgenden Informationen:

* Diverse [JSXC](https://www.jsxc.org)-Dokumentation, insbesondere [diesem Wiki](https://github.com/jsxc/xmpp-cloud-auth/wiki/)
* [*ejabberd*-Konfigurationsinformation](https://netfuture.ch/2017/09/modern-ejabberd-configuration/)
* [Installationsanweisungen für Nextcloud 13 unter Linux](https://docs.nextcloud.com/server/13/admin_manual/installation/source_installation.html)
