## Checking the setup

There are two tools that can check the consistency of the Kerberos configuration file and the Kerberos database. 

*  [[verify_krb5_conf|verify_krb5_conf]]


The Kerberos configuration file can be checked using the verify_krb5_conf tool which checks for common errors. There are several uncommon configuration entries that are never added to the tool and thus generate some “unknown entry” warnings. This is usually nothing to worry about. 

*    [[kadmin|kadmin]] *syntax*


kadmin has a built in database checker which will check for common configuration errors that will cause later problems. Common checks  are for the existence and presence of flags on important principals. The database check by run by the following command :  `kadmin -l check REALM.EXAMPLE.ORG`