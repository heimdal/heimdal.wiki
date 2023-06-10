## Useful links about Windows

See also our paper presented at the 2001 Usenix Annual Technical Conference, available in the proceedings or at [http://www.usenix.org/publications/library/proceedings/usenix01/freenix01/westerlund.html](http://www.usenix.org/publications/library/proceedings/usenix01/freenix01/westerlund.html).

There are lots of text documents about Kerberos on Microsoft’s web site, here is a short list of the interesting documents that we have managed to find.

* [Step-by-Step Guide to Kerberos 5 (krb5 1.0) Interoperability](http://www.microsoft.com/technet/prodtechnol/windows2000serv/howto/kerbstep.mspx).
  Kerberos GSS-API (in Windows-eze SSPI), Windows as a client in a non-Windows KDC realm, adding unix clients to a Windows 2000 KDC, and adding cross-realm trust (see [Inter-Realm keys (trust) between Windows and a Heimdal KDC](../Windows-interrealm)).
* [Windows 2000 Kerberos Authentication](ttp://www.microsoft.com/technet/prodtechnol/windows2000serv/deploy/confeat/kerberos.mspx).
  White paper that describes how Kerberos is used in Windows 2000.
* [Overview of Kerberos](http://support.microsoft.com/support/kb/articles/Q248/7/58.ASP).
  Links to useful other links.  
* [Event logging for Kerberos](http://support.microsoft.com/support/kb/articles/Q262/1/77.ASP).
  Basically it tells you that you can add a registry key `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters\LogLevel` with value `DWORD` equal to `1`, and then you will get logging in the Event Logger.

Another useful program is:

* [`pwdump2`](http://www.bindview.com/Support/RAZOR/Utilities/Windows/pwdump2_readme.cfm)