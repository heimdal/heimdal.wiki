## Password changing

To allow users to change their passwords, you should run [`kpasswdd`aemon](../kpasswdd).
Kpasswdd is not run from `inetd`.

You might need to add `kpasswdd` to your `/etc/services` as `464/udp`.
If your realm is not setup to use DNS, you might also need to add a `kpasswd_server` entry to the realm configuration in `/etc/krb5.conf` on client machines:
```ini
[realms]
	MY.REALM = {
		kdc = my.kdc my.slave.kdc
		kpasswd_server = my.kdc
	}
```

## Password quality assurance

It is important that users have good passwords, both to make them harder to guess and to avoid off-line attacks although pre-authentication provides some defense against off-line attacks.
To ensure that your users choose good passwords, you can enable password quality controls in [`kpasswdd`](../kpasswd) and [`kadmind`](../kadmind).
The controls themselves are processed in a shared library or an external program that is used by `kpasswdd`.
To configure in these controls, add lines similar to the following to your `/etc/krb5.conf`:
```ini
[password_quality]
	policies = external-check builtin:minimum-length modulename:policyname
	external_program = /bin/false
	policy_libraries = library1.so library2.so
```

In `[password_quality]` `policies` the module name is optional if the policy name is unique in all modules (members of `policy_libraries`).
All built-in policies can be qualified with a module name of `builtin` to unambiguously specify the built-in policy and not a policy by the same name from a loaded module.

The built-in policies are

* `external-check`:
  Executes the program specified by `[password_quality]` `external_program`.
  
  A number of key/value pairs are passed as input to the program, one per line, ending with the string `end`.
  The key/value lines are of the form:
  ```
  principal: user_principal_here
  new-password: 5eCrEt
  ```
  where `5eCrEt` is the password to check for the preceding principal.
  
  If the external application approves the password, it should return `APPROVED` on standard out and exit with exit code `0`.
  Should it not approve the password, a one line error message explaining the problem should be returned on standard error and the application should exit with exit code `0`.
  In case of a fatal error the application should, if possible, print an error message on standard error and exit with a non-zero error code.
* `minimum-length`:
  The minimum length password quality check reads the configuration file stanza `[password_quality]` `min_length` and requires the password to be at least this length.
* `character-class`:
  The character-class password quality check reads the configuration file stanza `[password_quality]` `min_classes`.
  The policy requires the password to have characters from at least that many character classes.
  Default value if not given is `3`.
  
  The four different characters classes are `uppercase`, `lowercase`, `number`, `special characters`.
  
  If you want to write your own shared object to check password policies, see the manual page [`kadm5_pwcheck(3)`](../kadm5).
  
  Code for a password quality checking function that uses the `cracklib` library can be found in `lib/kadm5/sample_password_check.c` in the source code distribution.
  It requires that the `cracklib` library be built with the [patch available](ftp://ftp.pdc.kth.se/pub/krb/src/cracklib.patch).
  
  A sample policy external program is included in `lib/kadm5/check-cracklib.pl`.

If no password quality checking function is configured, the only check performed is that the password is at least six characters long.

To check the password policy settings, use the command `verify-password-quality` in [`kadmin`](../kadmin) program.
The password verification is only performed locally on the client.
It may be convenient to set the environment variable `KRB5_CONFIG` to point to a test version of [`krb5.conf`](../krb5.conf) while you are testing the `[password_quality]` stanza in that manner.