# Slave servers & Incremental propagation

It is desirable to have at least one backup (slave) server in case the master server fails.
It is possible to have any number of such slave servers but more than three usually does not buy much more redundancy.

All Kerberos servers for a realm must have the same database so that they present the same service to the users.
The [`hprop`](../hprop) program, running on the master server, will propagate the database to the slave server(s) running hpropd processes.

Each slave server needs a database directory, the master key (if it was used for the database) and a keytab with the principal `hprop/hostname`.
Add the principal with the [`ktutil`](../ktutil) command and start `hpropd`, as follows:
```shell-session
slave# ktutil get -p foo/admin hprop/`hostname`
slave# mkdir /var/heimdal
slave# hpropd
```

The master server will use the principal `kadmin/hprop` to authenticate to the slave servers.
This principal should be added when running
```shell
kadmin -l init
```
if you do not have it in your database for whatever reason, please add it with
```shell
kadmin -l add
```

Then run `hprop` on the master:
```shell-session
master# hprop slave
```

This was just an hands-on example to make sure that everything was working properly.
Doing it manually is of course the wrong way.
To automate this process you will want to start `hpropd` from `inetd` on the slave server(s) and regularly run `hprop` on the master to regularly propagate the database.

Starting the propagation once an hour from `cron` is probably a good idea.

## Incremental propagation

There is also a newer mechanism for doing incremental propagation in Heimdal.
Instead of sending the whole database regularly, it sends the changes as they happen on the master server to the slave server(s).
The master server keeps track of all the changes by assigning a version number to every change to the database.
The slave server(s) know which version was the last seen version and can determine if they are in sync or not.
A log of all the changes is kept on the master server, and when a slave server is at an older version than the oldest change in the log, the entire database will be sent.

Protocol-wise, all the slaves connect to the master and as a greeting tell it the latest version that they have (`IHAVE` message).
The master then responds by sending all the changes between that version and the current version at the master (a series of `FORYOU` messages) or the whole database in a `TELLYOUEVERYTHING` message.
There is also a keep-alive protocol that makes sure all slaves are up and running.

In addition to listening on the network for a connection from new slaves, the `ipropd-master` also listens on a status unix socket.
[`kadmind`](../kadmind) and [`kpasswdd`](../kpasswdd) both open that socket when a transaction is completed and write a notification to the socket.
This causes [`ipropd-master`](../ipropd-master) to check for a new version in the log file.
As a fallback, in case a notification is lost by the UNIX socket, the log file is checked after 30 seconds of no event.

## Configuring incremental propagation

The program that runs on the master is [`ipropd-master`](../ipropd-master) and all clients run [`ipropd-slave`](../ipropd-slave).

Create the file `/var/heimdal/slaves` on the master containing all the slaves that the database should be propagated to.
Each line contains the full name of the principal (for example `iprop/hemligare.foo.se@FOO.SE`).

You should already have `iprop/tcp` defined as `2121`, in your `/etc/services`.
Otherwise, or if you need to use a different port for some peculiar reason, you can use the `--port` option.
This is useful when you have multiple realms to distribute from one server.

Then you need to create those principals that you added in the configuration file.
Create one `iprop/hostname` for the master and for every slave.
```shell-session
master# /usr/heimdal/sbin/ktutil get iprop/`hostname`
```
```shell-session
slave# /usr/heimdal/sbin/ktutil get iprop/`hostname`
```

The next step is to start the [`ipropd-master`](../ipropd-master) process on the master server.
The `ipropd-master` listens on the UNIX domain socket `/var/heimdal/signal` to see when changes have been made to the database so that they can be propagated to the slaves.
There is also a safety feature of testing the version number regularly (every 30 seconds) to see if it has been modified by some means that do not raise this signal.

Then, start [`ipropd-slave`](../ipropd-slave) on all the slaves:
```shell-session
master# /usr/heimdal/libexec/ipropd-master &
```
```shell-session
slave#  /usr/heimdal/libexec/ipropd-slave master &
```

To manage the `iprop` log file you should use the [`ipropd-log`](../ipropd-log) command.
With it you can dump, truncate and replay the logfile.