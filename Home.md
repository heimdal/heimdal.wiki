#Welcome to the Heimdal wiki!

## What is Heimdal/Kerberos?

Heimdal is a free implementation of the [[Kerberos V|https://tools.ietf.org/html/rfc4120]] network authentication protocol, which is a system for authenticating users and services on a network. 

It is built upon the assumption that the network is “unsafe”. For example, data sent over the network can be eavesdropped and altered, and addresses can also be faked. Therefore they cannot be used for authentication purposes. Kerberos is a trusted third-party service. That means that there is a third party (the kerberos server) that is trusted by all the entities on the network (users and services, usually called principals). All principals share a secret password (or key) with the kerberos server and this enables principals to verify that the messages from the kerberos server are authentic. Thus trusting the kerberos server, users and services can authenticate each other. 

The name Kerberos comes from Κέρϐερος in Greek or Cerberus in Latin, it describes the fierce three-headed dog with the tail of a dragon, and the heads of multiple snakes along his back who stands vigilantly in place to prevent the passage of unauthorized persons. -Apollodorus II. v. xi-xii.

[[Read a more technical explanation on Kerberos, attacks, and strategies.| what is kerberos]]

 The goals of Heimdal are to: 

* Have an implementation that can be freely used by anyone 
* Be protocol compatible with existing implementations and, if not in conflict, with RFC 4120 (and any future updated RFC). RFC 4120 replaced RFC 1510. 
* Be reasonably compatible with the M.I.T Kerberos V5 API 
* Have support for Kerberos V5 over GSS-API (RFC1964) 
* Include the most important and useful application programs (rsh, telnet, popper, etc.) 

Other free versions of Kerberos are available from [[MIT|http://web.mit.edu/kerberos/www/]] and [[Shishi|http://josefsson.org/shishi/]]. Microsoft Windows and Sun's Java come with implementations of Kerberos. 

## Code/Download

The code is currently at release [[7.7|https://heimdal.software/heimdal/releases/tag/heimdal-7.7.0]] and is available at [[heimdal.software/heimdal/releases/|https://heimdal.software/heimdal/releases]].  You can browse the source code using [[https://heimdal.software/heimdal|https://heimdal.software/heimdal/]].

**Heimdal git repository**

To pull down the Heimdal git repository use the following commands. To read more about git, read the [[Git Community book|http://book.git-scm.com/]]. 

`git clone https://heimdal.software/heimdal.git`

`cd heimdal`

`autoreconf -f -i`

**Heimdal 1.5 release branch**

`git clone https://heimdal.software/heimdal.git`

`cd heimdal`

`git checkout -b heimdal-1-5-branch origin/heimdal-1-5-branch`

`autoreconf -f -i`
      

All code is signed with Heimdal's [[signing key|https://heimdal.software/h5lweb/blob/master/pgp-signing.txt]]. 

Project [[Acknowledgements|Acknowledgements]]  
Heimdal / Kerberos [[Copyrights and Licenses information|Copyrights-and-Licenses]] 

## Bug reports, Project Status, Contributions, and Mailing list

There are several ways you can contribute to the Heimdal Project, follow the projects status, submit bug reports or subscribe to the mailing lists. 

[[Bug reports, Project Status, and Mailing list]]

