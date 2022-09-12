# Current Configuration

[9_11 Technical Drawing.pdf](https://github.com/kjhopp/sec-350/files/9544320/9_11.Technical.Drawing.pdf)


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