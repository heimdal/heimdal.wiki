##Quirks of Windows 2000 KDC

There are some issues with salts and Windows 2000. Using an empty salt —which was the only one that Kerberos 4 supported and was therefore known as a Kerberos 4 compatible salt —does not work as far as we can tell from out experiments and users' reports. Therefore, you have to make sure you keep the keys around with all of the different types of salts that are required. Microsoft **has** fixed this issue post Windows 2003.

Microsoft seems also to have forgotten to implement the checksum algorithms `rsa-md4-des' and '_rsa-md5-des_'. This can make Name mapping (see [[Create account mappings|Windows-account-mapping]]) fail if a '_des-cbc-md5_' key is used. To make the KDC return only '_des-cbc-crc_' you must delete the '_des-cbc-md5_' key from the kdc using the _[[kadmin del_enctype|kadmin]]_ command.

     kadmin del_enctype lha des-cbc-md5

You should also add the following entries to the [[krb5.conf|krb5.conf]] file:

     [libdefaults]
     	default_etypes = des-cbc-crc
     	default_etypes_des = des-cbc-crc

These configuration options will make sure that no checksums for unsupported types are generated. 