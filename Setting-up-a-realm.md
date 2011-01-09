Setting up a realm

A realm is an administrative domain. The name of a Kerberos realm is usually the Internet domain name in uppercase. Call your realm the same as your Internet domain name if you do not have strong reasons for not doing so. It will make life easier for you and everyone else.

To setup a realm you will first have to create a configuration file: /etc/krb5.conf. The krb5.conf file can contain many configuration options, some of which are described in greater detail in the [[Configuration|Configuration-file]] file.  


[[Configuration file]]

* Detailed information on the /etc/krb5.conf file.

[[Creating the database]]

[[Modifying the database]]

[[Checking the setup]]

[[Keytabs]]

[[Serving Kerberos 4/524/kaserver]]

[[Remote administration]]

[[Password changing]]

[[Testing clients and servers]]

[[Slave-servers-and-incremental-propagation|Slave Servers and incremental propagation]]

[[Incremental propagation]]

[[Encryption types and salting]]

[[Cross realm]]

[[Transit policy]]

[[Setting up DNS]]

[[Using LDAP to store the database]]

[[Providing Kerberos credentials to servers and programs]]

[[Setting up PK-INIT]] 