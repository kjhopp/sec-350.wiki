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
* `set zone-policy zone WAN interface eth0` `set zone-policy zone DMZ interface eth1` `set zone-policy zone LAN interface eth2`

## Creating Default Drop Rules across fw01

## WAN and DMZ
