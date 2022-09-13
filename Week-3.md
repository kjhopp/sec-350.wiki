## Lab 3.1: Standardizing on Time

### RW01
* Currently the date/time on logs is not very specific
* It is important to have detailed logs that are consistent on all of your systems for a more secure network
* When we use the command `date` and it currently shows it in this format: `SEP 10 08:13:19`
* To get that more specific we need to enable more detailed timestamps
* Edit the /etc/rsyslog.conf file and comment out `$ActionFileDefaultTemplate RSYSLOG_Tradtional File Format`
* `sudo systemctl restart rsyslog` before testing out a log
* Log time format should look like: `2022-09-10T08:15:08.185993-04:00`

### Apply Changes to web01 and log01
* Edit the same file as rw01 and log01
* On the test log it should now have that more detailed timestamps

### Security Event on web01 - Wazuh
* Create two failed login attempts with an unknown user
* Now on Wazuh under Security Events there should be a log for an failed login with the detailed timestamp information

## Lab 3.2: Lab 3.2 - Segmentation
> Firewall Configuration