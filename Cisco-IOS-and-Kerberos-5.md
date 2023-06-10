Modern versions of Cisco IOS have some support for authenticating via Kerberos 5.
This can be used both by having the router get a ticket when you login (boring), and by using Kerberos authenticated telnet to access the router (less boring).
The following has been tested on IOS 11.2(12), things may be different with other versions.
_Older versions are known to have bugs_.

To make this work, you will first have to configure your router to use Kerberos (this is explained in the documentation).
A sample configuration looks like the following:
```
aaa new-model
aaa authentication login default krb5-telnet krb5 enable
aaa authorization exec krb5-instance
kerberos local-realm FOO.SE
kerberos srvtab entry host/router.foo.se 0 891725446 4 1 8 012345678901234567
kerberos server FOO.SE 10.0.0.1
kerberos instance map admin 15
```

This tells you (among other things) that when logging in, the router should try to authenticate with kerberized telnet, and if that fails to try to verify a plain text password via a Kerberos ticket exchange (as opposed to a local database, RADIUS or something similar), and if that fails to try the local enable password.
If you are not careful when you specify the `login default` authentication mechanism, you may not be able to login at all.
The `instance map` and `authorization exec` lines state that people with `admin` instances should be given `enabled` shells when logging in.

The numbers after the principal on the `srvtab` line are principal type, time stamp (in seconds since 1970), key version number (4), keytype (1 == des), key length (always 8 with des), and then the key.

To make the Heimdal KDC produce tickets that the Cisco can decode you might have to turn on the `encode_as_rep_as_tgs_rep` flag in the KDC.
You will also have to specify that the router cannot handle anything except `des-cbc-crc`. This can be done with the `del_enctype` command of [`kadmin`](../kadmin).

That is all fine and so but unless you have an IOS version with encryption (available only in the U.S) it does not really solve any problems.
Sure you do not have to send your password over the wire, but since the telnet connection is not protected it is still possible for someone to steal your session.
This will not be fixed until someone adds integrity to the telnet protocol.

A working solution would be to hook up a machine with a real operating system to the console of the Cisco and then use it as a backwards terminal server.