Installing the SIA module depends on which OS version you are running.
Tru64 5.0 has a new command:
`siacfg` which makes this process quite simple.
If you have this program, you should just be able to run:
```shell
siacfg -a KRB5 /usr/athena/lib/libsia_krb5.so
```

On older versions, or if you wish to do it manually, require the following (not tested by us on Tru64 5.0):

* Make sure `libsia_krb5.so` is available in `/usr/athena/lib`.
  If `/usr/athena` is not on local disk, you may want to put it in `/usr/shlib` or elsewhere.
  If you do, you willl have to edit [`krb5_matrix.conf`](../krb5-matrix.conf) to reflect the new location (you will also have to do this if you installed in some other directory than `/usr/athena`).
  If you build with shared libraries you will have to copy the shared `libkrb.so`, `libdes.so`, `libkadm.so`, and `libkafs.so` to a location where the loader can find them (such as `/usr/shlib`).
* Copy (your possibly edited) `krb5_matrix.conf` to `/etc/sia`.
* Apply `security.patch` to `/sbin/init.d/security`.
* Turn on KRB5 security by issuing
  ```shell
  rcmgr set SECURITY KRB5
  ```
  and
  ```shell
  rcmgr set KRB5_MATRIX_CONF krb5_matrix.conf
  ```
* Digital thinks you should reboot your machine, but that really should not be necessary.
  It is usually sufficient just to run
  ```shell
  /sbin/init.d/security start
  ```
  (and restart any applications that use SIA, like `xdm`).

Users with local passwords (like `root`) should be able to login safely.

When using Digital’s `xdm` the `KRB5CCNAME` environment variable is not passed along as it should (since `xdm` zaps the environment).
Instead you have to set `KRB5CCNAME` to the correct value in `/usr/lib/X11/xdm/Xsession`.
Add a line similar to
```shell
KRB5CCNAME=FILE:/tmp/krb5cc`id -u`_`ps -o ppid= -p $$`; export KRB5CCNAME
```

If you use CDE, `dtlogin` allows you to specify which additional environment variables it should export.
To add `KRB5CCNAME` to this list, edit `/usr/dt/config/Xconfig`, and look for the definition of `exportList`.
You want to add something like:
```
Dtlogin.exportList:     KRB5CCNAME
```

## Notes for users with Enhanced security

Digital’s `ENHANCED` (C2) security, and Kerberos solve two different problems.
C2 deals with local security, adds better control of who can do what, adds auditing and similar things.
Kerberos deals with network security.

To make C2 security work with Kerberos you will have to do the following.

* Replace all occurrences of `krb5_matrix.conf` with `krb5+c2_matrix.conf` in the directions above.
* You must enable “vouching” in the `default` database.
  This will cause the OSFC2 module to trust other SIA modules so that you can login without giving your C2 password.
  To do this use `edauth` to edit the default entry
  ```shell
  /usr/tcb/bin/edauth -dd default
  ```
  and add `d_accept_alternate_vouching` capability, if it is not already present.
* For each user who does _not_ have a local C2 password, you should set the password expiration field to zero.
  You can do this for each user or set it in the `default` table.
  To do this use `edauth` to set (or change) the `u_exp` capability to `u_exp#0`.
* You also need to be aware that the shipped `login`, `rcp`, and `rshd` do not do any particular C2 magic (such as checking for various forms of disabled accounts), so if you rely on those features you should not use those programs.
  If you configured with `--enable-osfc2`, those programs will, however, set the login UID.
  **Regardless: use at your own risk.**

At present `su` does not accept the vouching flag so it will not work as expected.

Also, kerberized FTP will not work with C2 passwords.
You can solve this by using both Digital’s `ftpd` and our on different ports.

**Remember**, if you do these changes you will get a system that most certainly does _not_ fulfil the requirements of a C2 system.
If C2 is what you want, for instance if someone else is forcing you to use it, you are out of luck.
If you use enhanced security because you want a system that is more secure than it would otherwise be you probably got an even more secure system.
Passwords will not be sent in the clear, for instance.