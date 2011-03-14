##Authorisation data

The Windows 2000 KDC adds extra authorization data in tickets. It is at this point unclear what triggers it to do this. The format of this data is only available under a “secret” license from Microsoft, which prohibits you implementing it.

However a simple way of getting hold of the data in an effort to better understand it is described here.

   1. Find the client example on using the SSPI in the SDK documentation.
   2. Change “AuthSamp” in the source code to lowercase.
   3. Build the program.
   4. Add the “authsamp” principal with a known password to the database. Make sure it has a DES key.
   5. Run _[[ktutil|ktutil]] add_ to add the key for that principal to a keytab.
   6. Run _appl/test/nt_gss_server -p 2000 -s authsamp --dump-auth=_**file** where **file** is an appropriate file.
   7. It should authenticate and dump for you the authorisation data in the file.
   8. The tool _lib/asn1/asn1_print_ is somewhat useful for analyzing the data. 