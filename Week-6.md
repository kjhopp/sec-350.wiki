# Lab 6.1 Port Forwarding and Jump Boxes

## Remove static route from rw01
* Do this by going to the GUI in network connections settings -- under routes -- remove only route

## Port Forwarding
* Set nat destination rule 10 on fw01 with the following configuration:
>  ![image](https://user-images.githubusercontent.com/56058382/193603729-456e6689-2ebd-4c09-9b8f-6fd488425d7c.png)
* rw01 should now be able to `curl http://172.16.50.114/index.html` (web01)

## The Jump Box
* Configure jump with the following configurations: 
  * network: DMZ Network
  * ip address: 172.16.50.4/29
    * To configure the ip and network go to `/etc/netplan` -- `sudo nano 00-installer-config.yaml` -- update with the following syntax:
    * > ![image](https://user-images.githubusercontent.com/56058382/193611846-fffd1e4e-fc67-4ade-b377-86b6f9a918fa.png)
    * Apply changes with `sudo netplan apply`
  * hostname: jump -- `cd /etc` -- `sudo nano hostname` -- change hostname

## Firewalls and SSH
* Change firewall LAN-to-DMZ so that mgmt01 can ssh into any server on the DMZ
* firewall configuration should now look like this:
> ![image](https://user-images.githubusercontent.com/56058382/193616346-26984bc4-f597-4d89-a8bf-559def9e9a2b.png)
* Also make sure that fw01 is only listening for ssh on the LAN interface  (172.16.150.2) and not all interfaces (0.0.0.0/0)
* ssh should service should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/193616571-0b0982ec-7071-4fe8-a8d1-b045ea5bbc14.png)

## Key Generation on rw01
* Create keypair that will be used only for ssh access to jump
* Go to `/home/katie` -- `mkdir keys` -- `keygen` -- put key pair in that keys directory
* Key generation should now look like this:
> ![image](https://user-images.githubusercontent.com/56058382/193616977-33011acb-cead-438c-aa6c-5dae689463db.png)

## Passwordless user on jump
* To create a passwordless user on jump you need to use the following command: `adduser `
* Need to have the key pair on rw01 transferred over to jump 

## Reflection
> The only major hiccup I had with the lab was an issue with the keypair. I learned how to remove the static route on rw01 in order to do port forwarding which was very informative to do. Then after that I had to update the firewall rules, zones and other applicable configurations. This lab required a bit of troubleshooting with some misconfigured networks within the vcenter, but overall did not have too many roadblocks. 



