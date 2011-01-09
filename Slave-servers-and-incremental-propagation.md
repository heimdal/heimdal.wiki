##Slave servers & Incremental propagation

It is desirable to have at least one backup (slave) server in case the master server fails. It is possible to have any number of such slave servers but more than three usually doesn't buy much more redundancy.

All Kerberos servers for a realm must have the same database so that they present the same service to the users. The `[[hprop|hprop]]` program, running on the master server, will propagate the database to the slave server(s) running hpropd processes.

Each slave server needs a database directory, the master key (if it was used for the database) and a keytab with the principal `hprop/hostname`. Add the principal with the `[[ktutil|ktutil]]` command and start `hpropd`, as follows: 

  slave# ktutil get -p foo/admin hprop/`hostname`
     slave# mkdir /var/heimdal
     slave# hpropd

The master server will use the principal `kadmin/hprop` to authenticate to the slave servers. This principal should be added when running `[[kadmin|kadmin]] -l init`, if you do not have it in your database for whatever reason, please add it with `kadmin -l add`. 

Then run *hprop* on the master:

     master# hprop slave

This was just an hands-on example to make sure that everything was working properly. Doing it manually is of course the wrong way.To automate this process you will want to start `hpropd` from `inetd` on the slave server(s) and regularly run `hprop` on the master to regularly propagate the database. 

Starting the propagation once an hour from `cron` is probably a good idea. 