#5.1.2 IRIX

The IRIX support is a module that is compatible with Transarc's _afskauthlib.so_. It should work with all programs that use this library. This should include _login_ and _xdm_.

The interface is not very documented but it seems that you have to copy _libkafs.so_, _libkrb.so_, and _libdes.so_ to _/usr/lib_, or build your _afskauthlib.so_ statically.

The _afskauthlib.so_ itself is able to reside in _/usr/vice/etc_, _/usr/afsws/lib_, or the current directory (wherever that is).

IRIX 6.4 and newer seem to have all programs (including _xdm_ and _login_) in the **N32** object format, whereas in older versions they were **O32**. For it to work, the _afskauthlib.so_ library has to be in the same object format as the program that tries to load it. This may require you to configure and build for O32 in addition to the default N32.

Apart from this it should “just work”; there are no configuration files.

Note that recent Irix 6.5 versions (at least 6.5.22) have PAM, including a _pam_krb5.so module_. Not all relevant programs use PAM, though, e.g. _ssh_. In particular, for console graphical login you need to turn off _'visuallogin'_ and turn on _`xdm'_ with _chkconfig_. 