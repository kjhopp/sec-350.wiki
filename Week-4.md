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
* Create firewall for WAN to DMZ and DMZ to WAZ
* They will have a default drop directive and it will log any violations of that firewall
* On fw01 use the following commands `set firewall name WAN-to-DMZ default-action drop` `set firewall name WAN-to-DMZ enable-default-log` `set firewall name DMZ-to-Wan default action drop` `set firewall name DMZ-to-WAN enable-default-log`
* Set the zone policy accordingly: `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ` `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN`
* It will mess things up if you do not set the zones
* Commit and save
* Now when you try to c connect to web01 from rw01 it should fail (both a ping and curl to 172.16.50.3 should fail)
* On fw01 you can monitor the firewall logs with this command: `tail -f /var/log/messages | grep WAN`
* You should now see the failed message in those logs
* This shows that the WAN-to-DMZ vai eth0 was invoked

