#Digital SIA

Installing the SIA module depends on which OS version you're running. Tru64 5.0 has a new command: _siacfg_ which makes this process quite simple. If you have this program, you should just be able to run:

     siacfg -a KRB5 /usr/athena/lib/libsia_krb5.so

On older versions, or if you wish to do it manually, require the following(not tested by us on Tru64 5.0):

* Make sure _libsia_krb5.so_ is available in _/usr/athena/lib_. If _/usr/athena_ is not on local disk, you may want to put it in _/usr/shlib_ or elsewhere. If you do, you'll have to edit [[krb5_matrix.conf|krb5_matric.conf]] to reflect the new location (you will also have to do this if you installed in some other directory than _/usr/athena)_. If you build with shared libraries you will have to copy the shared _libkrb.so_, _libdes.so_, _libkadm.so_, and _libkafs.so_ to a location where the loader can find them (such as _/usr/shlib)_.
* Copy (your possibly edited) _krb5_matrix.conf_ to _/etc/sia_.
* Apply _security.patch_ to _/sbin/init.d/security_.
* Turn on KRB5 security by issuing _rcmgr set SECURITY KRB5_ and _rcmgr set KRB5_MATRIX_CONF krb5_matrix.conf_.
* Digital thinks you should reboot your machine, but that really shouldn't be necessary. It's usually sufficient just to run _/sbin/init.d/security start_ (and restart any applications that use SIA, like xdm.) 

Users with local passwords (like 'root') should be able to login safely.

When using Digital's xdm the `KRB5CCNAME' environment variable isn't passed along as it should (since xdm zaps the environment). Instead you have to set 'KRB5CCNAME' to the correct value in _/usr/lib/X11/xdm/Xsession_. Add a line similar to

     KRB5CCNAME=FILE:/tmp/krb5cc`id -u`_`ps -o ppid= -p $$`; export KRB5CCNAME

If you use CDE, _dtlogin_ allows you to specify which additional environment variables it should export. To add `KRB5CCNAME' to this list, edit _/usr/dt/config/Xconfig_, and look for the definition of _'exportList'_. You want to add something like:

     Dtlogin.exportList:     KRB5CCNAME

**Notes for users with Enhanced security**

Digital's 'ENHANCED' (C2) security, and Kerberos solve two different problems. C2 deals with local security, adds better control of who can do what, adds auditing and similar things. Kerberos deals with network security.

To make C2 security work with Kerberos you will have to do the following.

* Replace all occurrences of _krb5_matrix.conf_ with _krb5+c2_matrix.conf_ in the directions above.
* You must enable “vouching” in the _'default'_ database. This will cause the OSFC2 module to trust other SIA modules so that you can login without giving your C2 password. To do this use _'edauth'_ to edit the default entry _/usr/tcb/bin/edauth -dd default_, and add _'d_accept_alternate_vouching'_ capability, if it is not already present.
* For each user who does **not** have a local C2 password, you should set the password expiration field to zero. You can do this for each user or set it in the _'default'_ table. To do this use _'edauth'_ to set (or change) the _'u_exp'_ capability to _'u_exp#0'_.
* You also need to be aware that the shipped _login_, _rcp_, and _rshd_ do not do any particular C2 magic (such as checking for various forms of disabled accounts), so if you rely on those features you should not use those programs. If you configured with _'--enable-osfc2'_, those programs will, however, set the login UID. **Regardless: use at your own risk. **

At present _'su'_ does not accept the vouching flag so it will not work as expected.

Also, kerberised ftp will not work with C2 passwords. You can solve this by using both Digital's ftpd and our on different ports.

**Remember**, if you do these changes you will get a system that most certainly does **not** fulfil the requirements of a C2 system. If C2 is what you want, for instance if someone else is forcing you to use it, you're out of luck. If you use enhanced security because you want a system that is more secure than it would otherwise be you probably got an even more secure system. Passwords will not be sent in the clear, for instance. 