## Some common and easily remedied solutions

### Unable to find realm of host (computer name)

Set the `default_realm` in the `[libdefaults]` stanza

### Unable to reach any KDC in realm (realm name)

Ensure your `[libdefaults]` section has `default_realm` in uppercase.

### No KDC found for realm

Check the `/etc/hosts` file to ensure the FQDN matches the realm.
```shell
getent hosts kerberos MY.REALM
```