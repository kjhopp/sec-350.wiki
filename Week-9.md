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
* 