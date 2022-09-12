## Current Configuration

[9_11 Technical Drawing.pdf](https://github.com/kjhopp/sec-350/files/9544320/9_11.Technical.Drawing.pdf)

# Lab 2.1: Syslog Organization on log01

## mgmt01 

* xubuntu machine
* Install Chrome Remote Desktop -- add extension, allow all permissions, add device on champlain GMail, can connect on any device logged into my Google account 
* [Tutorial on GRD](https://drive.google.com/file/d/1ZARElhYJCxz4RzmMm5wVCmv82wpvYjz4/view)
* NAT Source Rule on fw01 -- use the same as last lab -- this one has the LAN pointing to the WAN
* Updated: `set nat source rule 15 source address 172.16.150.0/24`
* DNS Forwarding on fw01 -- UPDATES: `set service dns forwarding listen-address` `set service dns forwarding allow-from 172.16.150.0/24`
* add sudo user `katie`

## log01: Log Organization
* Switch to sudo user `sudo -i`
* Change directories `cd /etc/rsyslog.d`
* wget the file on gmcyber's GitHub `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`

## Restart rsyslog and test
* **REMEMBER TO RESTART rsyslog**
* Stay in the /etc/rsyslog.d directory
* Restart rsyslog on log01 `systemctl restart rsyslog`
* On web01 send the following via logger: `logger -t SEC350 Testing web01->log01 custom rsyslog configuration`
* That should now show up under `cat /var/log/remote-syslog/localhost/FILENAME'
* The file name above can be found via `ls -lR --color /var/remote-syslog/

## web01: Logging Authorization Events
* Modify the `/etc/rsyslog.d/sec350.conf` file and add `authpriv.* @172.16.50.2` underneath the current user notice
* Restart rsyslog web01 service after you modify the file

## rw01 -- ssh -- web01
* ssh from mgmt01 to web01 (172.16.50.3) and make three failed attempts to create a log
* On log01, go to /var/log/remote-syslog/localhost
* Find the file sshd.log created by web01 and the failed attempts should be under that file

## fw01: Logging Authorization Events
* Here we will adjust the vyos configuration to sned authentication messages from fw01 to log01
* On fw01: `set system syslog host 172.16.50.5 facility authpriv level info` `commit` `save`
* Exit out of vyos until the login screen appears -- have some failed logins
* Install tree on log01 `yum install tree`
* On log01 you can see the logs easier if you type in `tree /var/log/remote-syslog/`
* When you cat the login file on fw01 you should see the failed login and successful login on fw01

## Troubleshooting/Reflection
> In this lab I only had one major hiccup that set me back and that was an issue with my configuration on the fw01 UDP configuration. I had the firewall allowing a port connection to port 3000 and not port 514. Another reflection on this lab would be to carefully check my configurations and reference my network diagram when it gets confusing what network each machine or service is on. 

# Lab 2.2: Wazuh

## Installation
* Wazuh -- ELk based SIEMS
* Install Wazuh on log01: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`

## Firewall
* Open ports on log01: 1515/tcp, 1514/tcp, 514/tcp, 514/udp, 55000/tcp, 443/tcp
* `firewall-cmd --addport=PORT/TYPE`
* You should now be able to access wazuh via 172.16.50.5

## Move log01 from DMZ to LAN
Now we will change log01 from the DMZ (not secure) to the LAN
* Change log01 to LAN on vcenter
* Change IP using nmtui on log to 172.16.**150**.5
* Change IPs on /etc/rsyslog.d/sec350.conf
* On fw01 set syslog host `set system syslog host 172.16.150.5 facility authpriv level info`
* Remove current syslog host with `delete system syslog host 172.16.50.5`

## Wazuh/OSSEC Agent on web01
* Go to https://172.16.150.5 now for Wazuh
* Configure a new agent with the following: Redhat/CentoS, CentOS 6 or higher, x86_64, 172.16.150.5, default, Run this command on your web01 server, Start the Wazuh agent on web01
* Try an a failed ssh attempt from mgmt01 to web01
* Under Security events on Wazuh the log of that ssh should be at the bottom of the screen


