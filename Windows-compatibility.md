Microsoft Windows, starting from version 2000 (formerly known as Windows NT 5), implements Kerberos 5. Their implementation, however, has some quirks, peculiarities, and bugs. This chapter is a short summary of the compatibility issues between Heimdal and various Windows versions.

The big problem with the Kerberos implementation in Windows is that the available documentation is more focused on getting things to work rather than how they work, and not that useful in figuring out how things really work. It is of course subject to change at any time and mostly consists of our not so inspired guesses. Hopefully its still somewhat useful. 

* [[Configuring Windows to use a Heimdal KDC|Windows Heimdal Configuration]]
* [[Inter-Realm keys (trust) between Windows and a Heimdal KDC|Windows Interrealm]]
* [[Create account mappings[[Windows account mapping]]
* [[Encryption types|Windows encryption types]]
* [[Authorization data|Authorization data]]
* [[Quirks of Windows 2000 KDC[Windows 2000 quirks]]
* [[Useful links when reading about the Windows|Helpful Windows links]] 