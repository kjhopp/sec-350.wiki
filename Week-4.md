# Lab 4.1 - Network Firewalls 1

## Before Starting the Lab
* rw01 should be able to ping web01 and rw01 should be able to browse to web01
* web01 should be able to ping wks01 -- go into wks01 and allow ICMP in through firewall settings
* web01 should be able to ping log01
* log01 should be able to ping wks01 and web01

## Updating the Firewall
* Go to vyos builds and install the most recent image -- at this time it is 202209130217
* Use the following command to do so: `add system image https://s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202209130217-amd.64.iso` on fw01
* Accept all defaults and then `reboot` vyos

## Configuring fw01
* Create firewall zones to interface eth0, eth1, and eth2
  * `set zone-policy zone WAN interface eth0`
  * `set zone-policy zone DMZ interface eth1` 
  * `set zone-policy zone LAN interface eth2`

## Creating Default Drop Rules across fw01

## WAN and DMZ
* Create firewall for WAN to DMZ and DMZ to WAZ
* They will have a default drop directive and it will log any violations of that firewall
* On fw01 use the following commands:
  * `set firewall name WAN-to-DMZ default-action drop`
  * `set firewall name WAN-to-DMZ enable-default-log`
  * `set firewall name DMZ-to-Wan default action drop`
  * `set firewall name DMZ-to-WAN enable-default-log`
* Set the zone policy accordingly: 
  * `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ` 
  * `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN`
* It will mess things up if you do not set the zones
* Commit and save
* Now when you try to c connect to web01 from rw01 it should fail (both a ping and curl to 172.16.50.3 should fail)
* On fw01 you can monitor the firewall logs with this command: `tail -f /var/log/messages | grep WAN`
* You should now see the failed message in those logs
* This shows that the WAN-to-DMZ via eth0 was invoked

## Configuring fw-mgmt
* Using the above techniques we will configure fw-01
* mgmt01 should be able to ping log01 (172.16.200.10)

## Create LAN and MGMT zones on fw-mgmt
* Create zones and assign correct interfaces with the following commands: 
* zones: 
  * `set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'` 
  * `set zone-policy zone LAN interface 'eth0'` 
  * `set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'` 
  * `set zone-policy zone MGMT interface 'eth1'`
* interfaces: 
  * `set interfaces ethernet eth0 address '172.16.150.3/24'` 
  * `set interfaces ethernet eth0 description 'KATIE-LAN'` 
  * `set interfaces ethernet eth1 address '172.16.200.2/28'` 
  * `set interfaces ethernet eth1 description 'KATIE-MGMT'`
* Create a LAN-to-MGMT firewall that will allow 514/udp from LAN to log01, 1514/tcp to from LAN to log01, 443/tcp from mgmt01 on LAN to log01,  all ICMP to log01 from LAN, allows traffic back through the related firewall
* Use the following commands to do so: 
  * `set firewall name LAN-to-MGMT default-action 'drop'`
  * `set firewall name LAN-to-MGMT enable-default-log`
  * `set firewall name LAN-to-MGMT rule 1 action 'accept'`
  * `set firewall name LAN-to-MGMT rule 1 state established 'enable'`
  * `set firewall name LAN-to-MGMT rule 10 action 'accept'`
  * `set firewall name LAN-to-MGMT rule 10 description 'SYSLOG to log01'`
  * `set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'`
  * `set firewall name LAN-to-MGMT rule 10 destination port '514'`
  * `set firewall name LAN-to-MGMT rule 10 protocol 'udp'`
  * `set firewall name LAN-to-MGMT rule 20 action 'accept'`
  * `set firewall name LAN-to-MGMT rule 20 description 'wazuh-agent to log01'`
  * `set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'`
  * `set firewall name LAN-to-MGMT rule 20 destination port '1514'`
  * `set firewall name LAN-to-MGMT rule 20 protocol 'tcp'`
  * `set firewall name LAN-to-MGMT rule 30 action 'accept'`
  * `set firewall name LAN-to-MGMT rule 30 description 'https to log01 from mgmt01'`
  * `set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.10'`
  * `set firewall name LAN-to-MGMT rule 30 destination port '443'`
  * `set firewall name LAN-to-MGMT rule 30 protocol 'tcp'`
  * `set firewall name LAN-to-MGMT rule 40 action 'accept'`
  * `set firewall name LAN-to-MGMT rule 40 description 'ping log01 from mgmt01'`
  * `set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.10'`
  * `set firewall name LAN-to-MGMT rule 40 protocol 'icmp'`
* Now you want to create a MGMT-to-LAn firewall that will allow MGMT to initiate any connection
* Use the following commands: 
  * `set firewall name MGMT-to-LAN default-action 'drop'`
  * `set firewall name MGMT-to-LAN enable-default-log`
  * `set firewall name MGMT-to-LAN rule 1 action 'accept'`

## Reflection
> In this lab I got very familiar with setting up a firewall within vyos using different ports and protocols. Most of the troubles with this lab included me either having some typos, which are common in the command line or missing a part of firewall configuration like the zones. I now feel fairly confident setting up firewalls within vyos and I think that as I keep doing more and more labs within this environment I am getting to the point where I don't need to look at the configuration diagram I made previously. 
> I also had to refresh a bit about where the apache welcome file should be (put the index.html in /var/www/html and not /etc/httpd/conf which is a configuration)


 
