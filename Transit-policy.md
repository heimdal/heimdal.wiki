#Transit policy

Under some circumstances, you may not wish to set up direct cross-realm trust with every realm to which you wish to authenticate or from which you wish to accept authentications. Kerberos supports multi-hop cross-realm trust where a client principal in realm A authenticates to a service in realm C through a realm B with which both A and C have cross-realm trust relationships. In this situation, A and C need not set up cross-realm principals between each other.

If you want to use cross-realm authentication through an intermediate realm, it must be explicitly allowed by either the KDCs for the realm to which the client is authenticating (in this case, realm C), or the server receiving the request. This is done in krb5.conf in the [capaths] section.

In addition, the client in realm A need to be configured to know how to reach realm C via realm B. This can be done either on the client or via KDC configuration in the KDC for realm A. 

###Allowing cross-realm transits

When the ticket transits through a realm to another realm, the destination realm adds its peer to the "transited-realms" field in the ticket. The field is unordered, since there is no way to know if know if one of the transited-realms changed the order of the list. For the authentication to be accepted by the final destination realm, all of the transited realms must be listed as trusted in the `[capaths]` configuration, either in the [[KDC|KDC]] for the destination realm or on the server receiving the authentication.

The syntax for [capaths] section is:

     [capaths]
             CLIENT-REALM = {
                     SERVER-REALM = PERMITTED-CROSS-REALMS ...
             }

In the following example, the realm _STACKEN.KTH.SE_ only has direct cross-realm set up with _KTH.SE_. _KTH.SE_ has direct cross-realm set up with _STACKEN.KTH.SE_ and _SU.SE_. _DSV.SU.SE_ only has direct cross-realm set up with _SU.SE_.  


The goal is to allow principals in the _DSV.SU.SE_ or _SU.SE_ realms to authenticate to services in _STACKEN.KTH.SE_. This is done with the following [capaths] entry on either the server accepting authentication or on the KDC for _STACKEN.KTH.SE_.  



     [capaths]
     	SU.SE = {
                         STACKEN.KTH.SE = KTH.SE
     	}
     	DSV.SU.SE = {
                         STACKEN.KTH.SE = SU.SE KTH.SE
     	}

The first entry allows cross-realm authentication from clients in _SU.SE_ transiting through _KTH.SE_ to _STACKEN.KTH.SE_. The second entry allows cross-realm authentication from clients in _DSV.SU.SE_ transiting through both _SU.SE_ and _KTH.SE_ to _STACKEN.KTH.SE_.

Be careful of which realm goes where; it's easy to put realms in the wrong place. The block is tagged with the client realm (the realm of the principal authenticating), and the realm before the equal sign is the final destination realm: the realm to which the client is authenticating. After the equal sign go all the realms that the client transits through.

**The order of the PERMITTED-CROSS-REALMS is not important when doing transit cross realm verification.**  

###Configuring client cross-realm transits

The [capaths] section is also used for another purpose: to tell clients which realm to transit through to reach a realm with which their local realm does not have cross-realm trust. This can be done by either putting a [capaths] entry in the configuration of the client or by putting the entry in the configuration of the KDC for the client's local realm. In the latter case, the KDC will then hand back a referral to the client when the client requests a cross-realm ticket to the destination realm, telling the client to try to go through an intermediate realm.  

**For client configuration, the order of PERMITTED-CROSS-REALMS is significant**, since only the first realm in this section (after the equal sign) is used by the client.

For example, again consider the [capaths] entry above for the case of a client in the _SU.SE_ realm, and assume that the client or the _SU.SE KDC_ has that [capaths] entry. If the client attempts to authenticate to a service in the _STACKEN.KTH.SE_ realm, that entry says to first authenticate cross-realm to the _KTH.SE_ realm (the first realm listed in the _PERMITTED-CROSS-REALMS_ section), and then from there to _STACKEN.KTH.SE_.

Each entry in [capaths] can only give the next hop, since only the first realm in _PERMITTED-CROSS-REALMS_ is used. If, for instance, a client in _DSV.SU.SE_ had a [capaths] configuration as above but without the first block for _SU.SE_, they would not be able to reach _STACKEN.KTH.SE_. They would get as far as _SU.SE_ based on the _DSV.SU.SE_ entry in [capaths] and then attempt to go directly from there to _STACKEN.KTH.SE_ and get stuck (unless, of course, the _SU.SE_ KDC had the additional entry required to tell the client to go through _KTH.SE_). 


###Active Directory forest example

One common place where a [capaths] configuration is desirable is with Windows Active Directory forests. One common Active Directory configuration is to have one top-level Active Directory realm but then divide systems, services, and users into child realms (perhaps based on organizational unit). One generally establishes cross-realm trust only with the top-level realm, and then uses transit policy to permit authentications to and from the child realms.

For example, suppose an organization has a Heimdal realm _EXAMPLE.COM_, a Windows Active Directory realm _WIN.EXAMPLE.COM_, and then child Active Directory realms _ENGR.WIN.EXAMPLE.COM_ and _SALES.WIN.EXAMPLE.COM_. The goal is to allow users in any of these realms to authenticate to services in any of these realms. The _EXAMPLE.COM_ KDC (and possibly client) configuration should therefore contain a [capaths] section as follows:

     [capaths]
     	ENGR.WIN.EXAMPLE.COM = {
     		EXAMPLE.COM = WIN.EXAMPLE.COM
     	}
     	SALES.WIN.EXAMPLE.COM = {
     		EXAMPLE.COM = WIN.EXAMPLE.COM
     	}
     	EXAMPLE.COM = {
     		ENGR.WIN.EXAMPLE.COM = WIN.EXAMPLE.COM
     		SALES.WIN.EXAMPLE.COM = WIN.EXAMPLE.COM
     	}

The first two blocks allow clients in the _ENGR.WIN.EXAMPLE.COM_ and _SALES.WIN.EXAMPLE.COM_ realms to authenticate to services in the _EXAMPLE.COM_ realm. The third block tells the client (or tells the KDC to tell the client via referrals) to transit through _WIN.EXAMPLE.COM_ to reach these realms. Both sides of the configuration are needed for bi-directional transited cross-realm authentication. 