## IP Address Configuration
### fw01
* **WAN/24** -- 10.0.17.114
* **DMZ/29** -- 172.16.50.2
* **LAN/24** -- 172.16.150.2
### web01
* **DMZ/29** -- 172.16.50.3
### log01
* **DMZ/29** -- 172.16.50.5
### rw01
* **WAN/24** -- 10.0.17.14

# Lab 1.1: Routing and DMZ

## Architecture
![image](https://user-images.githubusercontent.com/56058382/188476887-fc9674a8-cb7b-4247-aaa8-9b2a63989212.png)

## Configuring rw01
* It is now vcenter02.cyber.local
* rw01 is a xubuntu machien that is going to test the firewall defenses
* connected on the WAN
* username: katie -- sudo

# vyOS
* Remember to `commit` and `save`
* have to do command `configure` before editing anything

## Configuring Basic Routing on fw01
* vyOS
* DMZ is /29 -- remember during configuration
* fw01 should be on the WAN, DMZ, and LAN
* configure, commit save and exit **REMEMBER**
* delete DHCP interfaces on all ports
* `configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save, exit`
* Set hostname `configure, set system host-name fw1-katie, commit, save, exit`
* delete dhcp configuration from eth0 and eth1
* set interfaces to correct IP address -- `configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save`-- do the same for the other interfaces and it should look like this
* `set interfaces ethernet ethX address IPADDRESS/MASK`and should look like this:
* ![image](https://user-images.githubusercontent.com/56058382/188518300-a11cbcc8-c80e-469e-901c-047fce5dc2b0.png)
* for DMZ -- make sure to put the subnet as /29 not /24

## Gateway and DNS
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* `commit`
* `save`
* fw01 should now be able to ping google.com

## Configure web01
* web01 is a CentOS web server on the DMZ Network and network adapter should be on the SEC350-DMZ network
* set IP address using `nmtui`-- automatically connect 
* create sudo user
* fw01 should be pingable from web01 
* every system on the DMZ has a gateway and DNS of **172.16.50.2**
* web01 should not be able to ping google.com or 8.8.8.8 but be able to ping fw01

## Configuring fw01 for NAT and DNS Forwarding on fw01
* `configure`
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`
* this should look like:
* ![image](https://user-images.githubusercontent.com/56058382/188519135-3ee5bbd7-1637-4a0c-b8d3-753186f0c1f3.png)
* now web01 should be able to ping by IP but not hostname

## Configuring fw01 for DNS Forwarding
* tells fw01 to forward DNS requests from the interface on DMZ:
* ![image](https://user-images.githubusercontent.com/56058382/188519223-f74c5040-72b6-451d-b6f0-3ee04c46c573.png)
* now you should be able to ping google.com from web01

## Configuring log01
* initially putting the log server on the DMZ network but then it will be placed on a server in another segmented area of the network

## Configuring httpd on web01
* `sudo yum update httpd`
* `sudo firewall-cmd --permanent --add-service=http`
* `sudo firewall-cmd --reload`
* `sudo systemctl start httpd`

## Testing httpd on web01 from rw01
* Go under rw01 and edit the routes with an IP address of 172.16.50.2, /29 netmask, gateway 10.0.17.114
* Should be able to see Apache HTTP Test Page at 172.16.50.3

## Configuring rsysog services on log01
* allow UDP and TCP 514 traffic -- `sudo firewall-cmd --add-port TCP 514`
* modify etc/rsyslog.conf file
* ![image](https://user-images.githubusercontent.com/56058382/188520040-d238f599-3a1f-43c9-85ed-09008b6e26cf.png)
* restart rsyslog `systemctl restart rsyslog`

## Configuring rsyslog client on web01
* create file /etc/syslog.d/sec350.conf with the contents "user.notice @172.16.50.5"

## Reflection
