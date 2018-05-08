**Create a Domain**

Generates a TLD, adds hosts support and generates a hosts modifier (depending on *config* setting) automatically.
```bash
devdom domain createthis.local
```

**Update Hosts File (after upgrading hosts for adblocking)**

This command is only needed if you utilize hosts blocking.  If you rely solely on something like uBlock Origin, you can ignore this command.
```bash
devdom hosts
```

**Modify Working Environment**

If you intend to use Devdom on a production machine, you can switch off the hosts modifier.  By default, Devdom installs in a development environment.

*(Devdom in a production environment has NOT been fully tested!)*
```bash
devdom config
```


**Remove Devdom from Your System**

Removes all installed files and unsets the devdom function.
```bash
apt remove devdom --purge
```