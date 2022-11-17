# Lab 10.1 Enterprise
> Dealing with CA's is not an uncommon activity for Networking, Cyber Security and System Administration professionals.  You've been given a new Rocky Linux system called ca.
Your job is to install a certificate authority on this system so that certificates can be signed and issued to nginx and http services can be migrated to https/tls.

## CA Machine
### Configuration
* Rocky -- use nmtui
* On the MGMT network with IP: 172.16.200.12/28
* Change name of system to be ca-katie
* Reset root password
* Create sudo user
* Put it on the DNS

### Firewall Rules
> This system should only be accessed from mgmt01 using ssh 
Enable Firewall: `systemctl enable firewalld`  
Reload Firewall: `firewall-cmd -- reload`  
Remove SSH Service: `firewall-cmd --zone=public --remove-service=ssh
`  
Create a rich rule that only allows mgmt to be able to ssh into ca: `firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11/28" service name="ssh" accept'`
Reload Firewall: `firewall-cmd --reload`

### Certificate Authority
Install epel-realease and easy-rsa: `sudo yum install epel-release` `sudo yum install easy-rsa`  



## AD/DNS
### Configure mgmt02 to be a Windows Domain Controller (yourname.local)


* Configure forward and reverse dns records for all your hosts except for traveler and wks1
* For edge01, use the LAN IP
* for fw-mgmt, use the MGMT IP
* join wks1 to the domain.
* This will require an initially permissive set of LAN-to-MGMT rules such that the 172.16.150.0/24 subnet can initiate connections to the DC.

## ca 
* Note, rocky has a root user with the default champlain credentials.
* This system goes on the MGMT Network with the IP address of 172.16.200.12/28
* This system should be called ca-yourname
* reset the root password
* create a named sudo user
* put it in DNS
* You should only be able to access this system from mgmt01 using ssh, this will require host firewall changes on ca  and on fw-mgmt to include host-rich firewall rules that restrict by source address and destination port/protocol.
* a LAN-to-MGMT rule for CA management from mgmt01

## Linux Certificate Authority
Create a linux certificate authority, there are several different ways to do this.  Rocky Linux is not mainstream yet but it is very similar to CentOS 8 and RHEL 8.  One package to explore would be easy-rsa.

The certificate for your ca should have the following defaults:

COUNTRY    "US"  
PROVINCE   "Vermont"  
CITY       "Burlington"  
ORG        "Champlain College"  
EMAIL      "admin@sec350.net"  
OU         "SEC350"  

## nginx
* create a key and certificate signing request on nginx
* transfer the csr from nginx to ca
* sign the nginx certificate
* return the signed certificate to nginx
* configure nginx for ssl
* on wks1, import your ca.crt and make sure your ca's public certificate is trusted as a Root Certificate Authority.
* make sure that nginx's "Common name" matches the the name in DNS


## Reflection



