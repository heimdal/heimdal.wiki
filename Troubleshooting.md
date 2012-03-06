
# P: Problem
# S: Solution


P: Unable to find realm of host (computer name) 
S: Set the default_realm in the [libdefaults] stanza


P: Unable to reach any KDC in realm (realm name)
S: Ensure your [libdefaults] section has default_realm in uppercase.

P: No KDC found for realm
S: Check the /etc/hosts file to ensure the FQDN matches the realm. 
   'getent hosts kerberos MY.REALM'
