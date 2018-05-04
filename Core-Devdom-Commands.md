**Create a Domain**

Generates a local TLD, adds hosts support and generates a hosts modifier automatically.
```bash
devdom domain createthis.test
```

**Update Hosts File (after upgrading hosts for adblocking)**

This command is only needed if you utilize hosts blocking.  If you rely solely on something like uBlock Origin, you can ignore this command.
```bash
devdom hosts
```

**Remove Devdom from Your System**

Removes all installed files and unsets the devdom function.
```bash
apt remove devdom
```