# Setting up DNS entries
Make sure the following entries are added to your DNS. Please note the terminal dots after `example.org.`.
```DNS Zone
example.org.                   A    192.0.2.2
example.org.                   AAAA 2001:db8::2
www.example.org.               A    192.0.2.2
www.example.org.               AAAA 2001:db8::2
_xmpp-client._tcp.example.org. SRV  10 1 5222 example.org.
_xmpp-server._tcp.example.org. SRV  10 1 5269 example.org.
```

Next: [Configuring *Nextcloud*](nextcloud)
