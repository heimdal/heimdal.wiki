#Encryption types and salting

The default encryption types that the KDC assigns are modifiable by the administrator. As the keys used for user authentication are salted the encryption types are described here with the salt strings.  

Salting is used to make it harder to pre-calculate all possible keys. Using a salt increases the search space to make it almost impossible to pre-calculate all keys. Salting is the process of mixing a public string (the salt) with the password, then sending it through an encryption type specific string-to-key function that will output the fixed size encryption key.

* _Kerberos 5_ uses the salt determined by the encryption type, except in some special cases.  
* _Des_ uses the Kerberos 4 salt, which is, none at all, or the `afs-salt` (using the cell (realm in AFS lingo)).  
* _Arcfour_ (the encryption type that Microsoft Windows 2000 uses) uses no salt. This is done for compatibility with NTLM keys in Windows NT 4.  
  
  
  
`[kadmin]default_keys` in [[krb5.conf|krb5.conf]] controls which salting to use.  
              
##### The syntax of `[kadmin]default_keys` is _[etype:]salt-type[:salt-string]_. 

>_[[etype|Encryption-types-and-salting]]_ is the encryption type:  

 >**_des-cbc-crc_**:     DES Cipher - CBC mode - CRC HMAC - 56 bit key length  

 >**_des-cbc-md4_**:   DES Ciper - CBC mode - MD4 HMAC - 56 bit key length  

 >**_des-cbc-crc_**:      DES Cipher -CBC mode -CRC HMAC - 3 56 bit key lengths  

 >**_des3-cbc-sha1_**: DES Cipher -CBC mode -SHA1 96 bits -  3 56 bit key lengths  

 >**_aes256-cts-hmac-sha1-96_**: AES Cipher – CBC+CTS mode – SHA1-96 bits – 256 bit key length    
 

>_[[salt-type|Encryption-types-and-salting]]_ is the type of salt: _pw-salt_ or _afs3-salt_, and the salt-string is the string that will be used as salt (remember that if the salt is appended/prepended, the empty salt "" is the same thing as no salt at all). Common types of salting include:

>**v4** (or des:pw-salt:)
 The Kerberos 4 salting uses no salt at all, because there is colon at the end of the salt string that causes the salt to show as an empty string (same as no salt).

>** v5** (or pw-salt)

 >**_pw-salt_** uses the default salt for each encryption type it is specified for. If the encryption type _etype_ isn't given, default encryptions will be used.

>** afs3-salt **
 _afs3-salt_ is the salt that is used with Transarc kaserver. It is the cell name appended to the password. 