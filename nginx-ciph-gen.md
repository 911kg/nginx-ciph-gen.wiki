* The script that generates a configuration string "ssl_ciphers" for nginx.
* For the data source is taken the output cipher list (Cipher Suites) with ssllabs.com site. 



1. Copy output from site sslabs.com (table "Configuration - Cipher Suites") to file inet_ci.txt

1. run ./ssl_ciphers_generate.sh

1. PROFIT!

