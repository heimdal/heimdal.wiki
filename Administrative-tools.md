#Administrative and User Tools  
##Programs

__Administrative tools:__  
[[kadmin|kadmin]]  
[[kstash|kstash]]  
[[verify_krb5_conf|verify-krb5-conf]]  
[[kpasswdd|kpasswdd]]  
[[ktutil|ktutil]]  
[[hprop|hprop]]  

__User tools:__  
kinit
ktutil

##Debugging Kerberos problems  
To debug Kerberos client and server problems you can enable debug tracing by adding the following to /etc/krb5,conf. Note that the trace logging is sparse at the moment, but will continue to improve.

     [logging]
             libkrb5 = 0-/SYSLOG:
