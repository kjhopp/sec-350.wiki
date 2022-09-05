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

## Architecture
![image](https://user-images.githubusercontent.com/56058382/188476887-fc9674a8-cb7b-4247-aaa8-9b2a63989212.png)

## Configuring rw01
* It is now vcenter02.cyber.local
* rw01 is a xubuntu machien that is going to test the firewall defenses
* connected on the WAN
* username: katie -- sudo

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



## Reflection
