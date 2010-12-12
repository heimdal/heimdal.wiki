**Bug reports**

If you find bugs in this software, make sure it is a genuine bug and not just a part of the code that isn't implemented.

Bug reports should be sent to heimdal-bugs@h5l.org. Please include information on what machine and operating system (including version) you are running, what you are trying to do, what happens, what you think should have happened, an example for us to repeat, the output you get when trying the example, and a patch for the problem if you have one. Please make any patches with diff -u or diff -c.

Suggestions, comments and other non bug reports are also welcome.

**Mailing list**

There are two mailing lists with talk about Heimdal. heimdal-announce@sics.se is a low-volume announcement list, while heimdal-discuss@sics.se is for general discussion. Send a message to majordomo@sics.se to subscribe or use the web interface for [[heimdal-announce|https://list.sics.se/sympa/info/heimdal-announce]] and [[heimdal-discuss|https://list.sics.se/sympa/info/heimdal-discuss]].

**Status**

Heimdal is active at this time and has the following features (this does not mean any of this works):

    * a stub generator and a library to encode/decode/whatever ASN.1/DER stuff
    * a libkrb5 library that should be possible to get to work with simple applications
    * a GSS-API library
    * kinit, klist, kdestroy
    * telnet, telnetd
    * rsh, rshd
    * popper, push (a movemail equivalent)
    * ftp, and ftpd
    * a library libkafs for authenticating to AFS and a program afslog that uses it
    * some simple test programs
    * a KDC that supports most things; optionally, it may also support Kerberos V4 and kaserver,
    * simple programs for distributing databases between a KDC master and slaves
    * a password changing daemon kpasswdd, library functions for changing passwords and a simple client
    * some kind of administration system
    * Kerberos V4 support in many of the applications. 