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