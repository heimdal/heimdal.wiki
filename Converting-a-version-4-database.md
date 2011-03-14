#Converting a version 4 database

If you want to convert an existing version 4 database, the [[principal conversion issue|Principal-conversion-issues]] arises as well.

If you decide to convert your database once and for all, you will only have to do this conversion once. It is also possible to run a version 5 KDC as a slave to a version 4 KDC. In this case this conversion will happen every time the database is propagated. When doing this conversion, there are a few things to look out for. If you have stale entries in the database, these entries will not be converted. This might be because these principals are not used anymore, or it might be just because the principal couldn't be converted.

You may also see problems with a many-to-one mapping of principals. For instance, if you are using DNS lookups and you have two principals '_rcmd.foo_' and '_rcmd.bar_', where 'foo' is a CNAME for 'bar', the resulting principals will be the same. Since the conversion function can't tell which is correct, these conflicts will have to be resolved manually. 

##Conversion example

Given the following set of hosts and services:

     foo.se          rcmd
     mail.foo.se     rcmd, pop
     ftp.bar.se      rcmd, ftp

you have a database that consists of the following principals:

'_rcmd.foo_', '_rcmd.mail', '_pop.mail_', '_rcmd.ftp_', and '_ftp.ftp_'.

Lets say you also have these extra principals: '_rcmd.gone_', '_rcmd.old-mail_', where '_gone.foo.se_' was a machine that has passed away, and '_old-mail.foo.se_' was an old mail machine that is now a CNAME for '_mail.foo.se_'.

When you convert this database you want the following conversions to be done:

     rcmd.foo         host/foo.se
     rcmd.mail        host/mail.foo.se
     pop.mail         pop/mail.foo.se
     rcmd.ftp         host/ftp.bar.se
     ftp.ftp          ftp/ftp.bar.se
     rcmd.gone        removed
     rcmd.old-mail    removed

The [[krb5.conf|krb5.conf]] should look like this:

     [realms]
             FOO.SE = {
                     v4_name_convert = {
                             host = {
                                     ftp = ftp
                                     pop = pop
                                     rcmd = host
                             }
                     }
                     v4_instance_convert = {
                             foo = foo.se
                             ftp = ftp.bar.se
                     }
                     default_domain = foo.se
             }

The '_v4_name_convert_' section states which names should be considered having an instance consisting of a hostname, and it also states how the names should be converted (for instance '_rcmd_' should be converted to '_host_'). The '_v4_instance_convert_' section says how a hostname should be qualified (it is simply a hosts-file in disguise). Host-instances that aren't covered by '_v4_instance_convert_' are qualified by appending the contents of the '_default_domain_'.

_**Actually, this example doesn't work.**_ Or rather, it works too well. Since it has no way of knowing which hostnames are valid and which are not, it will happily convert '_rcmd.gone_' to '_host/gone.foo.se_'. This isn't a big problem, but if you have run your Kerberos realm for a few years, chances are that you have quite a few 'junk' principals.

If you don't want this to occur you can remove the '_default_domain_' statement, but then you will have to add entries for all your hosts in the '_v4_instance_convert_' section.

Instead of doing this you can use DNS to convert instances. This however is not a solution without problems but it is probably easier than adding lots of static host entries.

To enable DNS lookup you should turn on '_v4_instance_resolve_' in the '_[libdefaults]_' section.

##Converting a database

The database conversion is done with '_[[hprop|hprop]]_'. You can run this command to propagate the database to the machine called '_slave-server_' (which should be running a '_[[hpropd|hpropd]]').

     hprop --source=krb4-db --master-key=/.m slave-server

This command can also be to use for converting the v4 database on the server:

     hprop -n --source=krb4-db -d /var/kerberos/principal --master-key=/.m | hpropd -n
