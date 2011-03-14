##Configuring Windows to use a Heimdal KDC

You will need a command line program called [[ksetup.exe|ksetup.exe]]. This program comes with the Windows Support Tools and is available from either the installation CD-ROM (SUPPORT/TOOLS/SUPPORT.CAB) or from Microsoft web site. Starting with Windows 2008 it comes pre-installed. This program is used to configure the Kerberos settings on a Workstation.

Ksetup stores the domain information under the registry key: _HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\LSA\Kerberos\Domains_.

Use [[kadmin|kadmin]] program in Heimdal to create a host principal in the Kerberos realm.

     unix% kadmin
     kadmin> ank --password=password host/datan.example.com

The name '_datan.example.com_' should be replaced with DNS name of the workstation.

You must configure the workstation as a member of a workgroup, as opposed to a member in an NT domain, and specify the KDC server of the realm as follows:

     C:> ksetup /setdomain EXAMPLE.COM
     C:> ksetup /addkdc EXAMPLE.COM kdc.example.com

Set the machine password, i.e. create the local keytab:

     C:> ksetup /SetComputerPassword password

The password used in _ksetup /setmachpassword_ must be the same as the password used in the _kadmin [[ank|kadmin]]_ command.

The workstation must now be rebooted.

A mapping between local NT users and Kerberos principals must be specified. You have two choices:

     C:> ksetup /mapuser user@MY.REALM nt_user

This will map a user to a specific principal; this allows you to have other usernames in the realm than in your NT user database. (Don't ask me why on earth you would want that....)

or you could do:

     C:> ksetup /mapuser * *

The Windows machine will now map any user to the corresponding principal, for example '_nisse_' to the principal '_nisse@MY.REALM_'. (This is most likely what you want.) 