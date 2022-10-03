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

## Firwalls and SSH
* 
