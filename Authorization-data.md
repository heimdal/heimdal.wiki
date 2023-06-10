The Windows 2000 KDC adds extra authorization data in tickets.
It is at this point unclear what triggers it to do this.
The format of this data is only available under a “secret” license from Microsoft, which prohibits you from implementing it.

However a simple way of getting hold of the data in an effort to better understand it is described here.

1. Find the client example on using the SSPI in the SDK documentation.
2. Change `AuthSamp` in the source code to lowercase.
3. Build the program.
4. Add the `authsamp` principal with a known password to the database. Make sure it has a DES key.
5. Run [`ktutil`](../ktutil)
   ```shell
   ktutil add
   ```
   to add the key for that principal to a `keytab`.
6. Run
   ```shell
   appl/test/nt_gss_server -p 2000 -s authsamp --dump-auth=FILENAME
   ```
   where `FILENAME` is an appropriate file.
7. It should authenticate and dump for you the authorisation data in the file.
8. The tool `lib/asn1/asn1_print` is somewhat useful for analyzing the data.