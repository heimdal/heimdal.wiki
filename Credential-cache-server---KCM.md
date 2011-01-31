#Credential cache server - KCM

With [[KCM|KCM]] running it is easy for users to switch between different kerberos principals using [[kswitch|kswtich]] or built in application support like OpenSSH's GSSAPIClientIdentity.

Another advantage to using KCM is to avoid losing unsaved long term credentials that are not written to disk and are lost at reboot.

Configure the system startup script to start the kcm process, _/usr/heimdal/libexec/kcm_ and then configure the system to use [[kcm|kcm]] in [[krb5.conf|krb5.conf]].

     [libdefaults]
     	default_cc_type = KCM

Now when you run _kinit_ it doesn't overwrite your existing credentials but rather just adds them to the set of credentials. _klist -l_ lists the credentials with an asterisk marking the default credential.

     $ kinit lha@KTH.SE
     lha@KTH.SE's Password:
     $ klist -l
       Name         Cache name               Expires
     lha@KTH.SE   0                        Nov 22 23:09:40   *
     lha@SU.SE    Initial default ccache   Nov 22 14:14:24

When switching between credentials you can use [[kswitch|kswitch]].

     $ kswitch -i
          Principal
     1    lha@KTH.SE
     2    lha@SU.SE
     Select number: 2

After switching, a new set of credentials are used as default.

     $ klist -l
       Name         Cache name               Expires
     lha@SU.SE    Initial default ccache   Nov 22 14:14:24   *
     lha@KTH.SE   0                        Nov 22 23:09:40

Some applications, like openssh with Simon Wilkinsons patch applied, support specifiying that credential to use. The example below will login to the host computer.kth.se using lha@KTH.SE (not the current default credential).

     $ ssh \
        -o GSSAPIAuthentication=yes \
        -o GSSAPIKeyExchange=yes \
        -o GSSAPIClientIdentity=lha@KTH.SE \
        computer.kth.se
