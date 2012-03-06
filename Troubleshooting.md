### Some common and easily remedied solutions. 





**Unable to find realm of host (computer name)**

_Set the default_realm in the [libdefaults] stanza_


**Unable to reach any KDC in realm (realm name)**

_Ensure your [libdefaults] section has default_realm in uppercase._

**No KDC found for realm**

_Check the /etc/hosts file to ensure the FQDN matches the realm._
 
   _'getent hosts kerberos MY.REALM'_
