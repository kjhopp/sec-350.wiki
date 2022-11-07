# Lab 9.1 - Remote Access

## Install Windows Wireguard Client on traveler
* On traveler go to https://wireguard.com/install/ and install wireguard
* Create a tunnel on Wireguard called _mgmt-vpn_
* Copy traveler's public key -- we will be using this later

## Configure wg0 on edge01
* Create wireguard interface on edge01 called wg0
  * `configure`
  * `run generate pki wireguard key-pair install interface wg0`
* Copy edge01's public key for later
  * `set interfaces wireguard wg0 address '10.0.99.1/24'`
  * `set interfaces wireguard wg0 peer traveler-katie allowed-ips '10.0.99.100/32'`
  * `set interfaces wireguard wg0 peer traveler-yourname public-key "public key from traveler"`
  * `set interfaces wireguard wg0 port '51820'`
  * `commit`
  * `save`

## Complete Wireguard configuration on traveler
* In wireguard on traveler, edit the tunnel configuration to the following:
![image](https://user-images.githubusercontent.com/56058382/200230763-993390d4-1f2c-484c-8915-cb0ed7aa68de.png)


## Activate and Ping
* Activate the tunnel on traveler and now you should be able to ping both the server end of the wireguard tunnel (10.0.99.1) and traveler (10.0.99.100)

## Create Firewall Rules

### VPN-to-LAN
* `set firewall name VPN-to-LAN default-action drop`
* `set firewall name VPN-to-LAN rule 1 action accept`
* `set firewall name VPN-to-LAN rule 1 state established enable`
* `set firewall name VPN-to-LAN rule 10 description "traveler to mgmt02 tcp 3389"`
* `set firewall name VPN-to-LAN rule 10 action accept`
* `set firewall name VPN-to-LAN rule 10 source address 10.0.99.100`
* `set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11`
* `set firewall name VPN-to-LAN rule 10 protocol tcp`
* `set firewall name VPN-to-LAN rule 10 destination port 3389`

### LAN-to-VPN
* `set firewall name LAN-to-VPN default-action drop`
* `set firewall name LAN-to-VPN rule 1 action accept`
* `set firewall name LAN-to-VPN rule 1 state established enable`

### VPN Zone
* `set zone-policy zone VPN interface wg0`
* `set zone-policy zone VPN from LAN firewall name LAN-to-VPN`

### LAN Zone
* `set zone-policy zone LAN from VPN firewall name VPN-to-LAN`

### FW-MGMT LAN-to-MGMT
* `set firewall name LAN-to-MGMT rule 30 action accept `
* `set firewall name LAN-to-MGMT rule 30 description "Allow Traveler->mgmt02 via tcp/3389"`
* `set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11`
* `set firewall name LAN-to-MGMT rule 30 destination port 3389`
* `set firewall name LAN-to-MGMT rule 30 protocol tcp`
* `set firewall name LAN-to-MGMT rule 30 source address 10.0.99.100`

### RDP
* On traveler allow for RDP connections in the Control Panel
* In the Control Panel go to System and Security and then Allow Remote Access
* Under the properties allow remote connections and apply