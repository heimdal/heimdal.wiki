## Basic mechanism

**Note: This discussion is about Kerberos version 4, but version 5 works similarly.**

In Kerberos, principals use _tickets_ to prove that they are who they claim to be.
In the following example, A is the initiator of the authentication exchange, usually a user, and B is the service that A wishes to use.

To obtain a ticket for a specific service, A sends a ticket request to the Kerberos server.
The request contains A’s and B’s names (along with some other fields).
The kerberos server checks that both A and B are valid principals.

Having verified the validity of the principals, it creates a packet containing A’s and B’s names, A’s network address (A<sub>addr</sub>), the current time (t<sub>issue</sub>), the lifetime of the ticket (`life`), and a secret session key (K<sub>AB</sub>).
This packet is encrypted with B’s secret key (K<sub>B</sub>). The actual ticket (T<sub>AB</sub>) looks like this:

> ({A, B, A<sub>addr</sub>, t<sub>issue</sub>, life, K<sub>AB</sub>}K<sub>B</sub>)

The reply to A consists of the ticket (T<sub>AB</sub>), B’s name, the current time, the lifetime of the ticket, and the session key, all encrypted in A’s secret key

> ({B, t<sub>issue</sub>, life, K<sub>AB</sub>, T<sub>AB</sub>}K<sub>A</sub>)

A decrypts the reply and retains it for later use.

Before sending a message to B, A creates an authenticator consisting of A’s name, A’s address, the current time, and a “checksum” chosen by A, all encrypted with the secret session key

> ({A, A<sub>addr</sub>, t<sub>current</sub>, checksum}K<sub>AB</sub>)  

This is sent together with the ticket received from the Kerberos server to B.
Upon reception, B decrypts the ticket using B’s secret key.
Since the ticket contains the session key that the authenticator was encrypted with, B can now also decrypt the authenticator.
To verify that A really is A, B now has to compare the contents of the ticket with that of the authenticator.
If everything matches, B now considers A as properly authenticated.

## Different attacks

### Impersonating A

An impostor, C could steal the authenticator and the ticket as it is transmitted across the network, and use them to impersonate A.
The address in the ticket and the authenticator was added to make it more difficult to perform this attack.
To succeed C will have to either use the same machine as A or fake the source addresses of the packets.
By including the time stamp in the authenticator, C does not have much time in which to mount the attack.

### Impersonating B

C can hijack B’s network address, and when A sends her credentials, C just pretends to verify them.
C cannot be sure that she is talking to A.

## Defense strategies

It would be possible to add a _replay cache_ to the server side.
The idea is to save the authenticators sent during the last few minutes, so that B can detect when someone is trying to retransmit an already used message.
This is somewhat impractical (mostly regarding efficiency), and is not part of Kerberos 4; MIT Kerberos 5 contains it.

To authenticate B, A might request that B sends something back that proves that B has access to the session key.
An example of this is the checksum that A sent as part of the authenticator.
One typical procedure is to add one to the checksum, encrypt it with the session key and send it back to A.
This is called _mutual authentication_.

The session key can also be used to add cryptographic checksums to the messages sent between A and B (known as _message integrity_).
Encryption can also be added (_message confidentiality_). This is probably the best approach in all cases.

### Further reading

The original paper on Kerberos from 1988 is Kerberos:
* _An Authentication Service for Open Network Systems_, by Jennifer Steiner, Clifford Neuman and Jeffrey I. Schiller.

A less technical description can be found in
* _Designing an Authentication System: a Dialogue in Four Scenes_ by Bill Bryant, also from 1988.

These documents can be found on our web-page at [http://www.pdc.kth.se/kth-krb/](http://www.pdc.kth.se/kth-krb/).