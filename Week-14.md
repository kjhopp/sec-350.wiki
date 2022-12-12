# Sysmon Research

## What is Sysmon?

> Sysmon stands for System Monitor and is a system service that can be installed on Windows systems and logs system activity to the Windows event log. Some of the information that Sysmon is collecting includes process creations, network connections, file changes and creation

## Install Sysmon

Browse to: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon on wks1 and click on “Download Sysmon”  
![image](https://user-images.githubusercontent.com/56058382/205696173-4d0c7360-0f44-408b-a099-0e514a5eab67.png)  


Use the following command: `./sysmon64.exe -i`  
  
This should prompt an install screen – accept all  
![image](https://user-images.githubusercontent.com/56058382/205696384-0d2831b8-872f-4b08-9083-2c06a80c65f8.png)  

Create a file name sysconfig.xml with the following [information](https://github.com/kjhopp/sec-350/blob/main/sysconfig.xml)  

Use the following command to install the sysconfig.xml file:  
![image](https://user-images.githubusercontent.com/56058382/205696667-81ac71ae-8b94-4312-928e-de83ff384b44.png)  
  
## Configure Wazuh to Detect and Collect Sysmon Events

Edit the ossec.conf file:  
![image](https://user-images.githubusercontent.com/56058382/205696823-40f70d48-494f-4546-a78b-0d7dfc128431.png)  
  
Add the following lines the file:  
![image](https://user-images.githubusercontent.com/56058382/205696911-17365a45-5efb-451e-b420-02d26e768ae0.png)  
  
Restart the agent:  
![image](https://user-images.githubusercontent.com/56058382/205697054-5e3c16d9-c6d0-4513-bb74-1b7753cec911.png)  
  
Add the following to local_rule.xml:  
![image](https://user-images.githubusercontent.com/56058382/207098914-87382432-8fbb-4624-b684-eba947fc2b78.png)  
  
Restart manager:  
![image](https://user-images.githubusercontent.com/56058382/205697387-702d51cf-2e2a-409d-a781-8b7c58c6c4c4.png)  

## Generating a Sysmon Event
> I installed and used PsExec to generate a Sysmon event – You can use PuTTy or filezilla as well  
  
Install PsExec on this [website](http://learn.microsoft.com/en-us/sysinternals/downloads/psexec):  
![image](https://user-images.githubusercontent.com/56058382/205705541-5a7e5ed1-8a76-43b5-af80-832a41266df7.png)  
  
Start the PsExec Application:  
![image](https://user-images.githubusercontent.com/56058382/205705670-c75cabb5-09de-41a4-a12b-9c701f79ba2c.png)  
  
Once that is installed use the following command to open up a command prompt:
![image](https://user-images.githubusercontent.com/56058382/205705867-c84acee9-2070-4a25-a6a0-bc0e58562846.png)  
  
That event should show up in the Windows event on wks1:  
![image](https://user-images.githubusercontent.com/56058382/205705980-60901134-cd5e-4718-809a-2edde9bf22ea.png)  
![image](https://user-images.githubusercontent.com/56058382/205706022-7f8b25f9-9d7b-45a0-82db-30f3e9d31d0c.png)  
  
That same event should show up on wazuh and you should be getting sysmon alerts:
![image](https://user-images.githubusercontent.com/56058382/205706059-40e1dcad-e81d-4070-ab1a-cdd1d695aeff.png)  

# Wazuh Syslog/Agent Research
> Extract Firewall Drop Messages from vyos to syslog on Wazuh

Install a wazuh agent on zeek-katie  
![image](https://user-images.githubusercontent.com/56058382/207129718-ca913f86-612f-4348-9977-2243ad8670dc.png)

Edit /etc/rsyslog.conf (this was on log01 and need to do on zeek) 
![image](https://user-images.githubusercontent.com/56058382/207129928-98a026ec-57d4-4ec0-b51f-af40bd0fe84b.png)

Edit /var/ossec/etc/ossec.conf on zeek and add the following:  
![image](https://user-images.githubusercontent.com/56058382/207130254-fc71640e-26cf-4c81-b04b-85bb18786d58.png)

Create a file /etc/rsyslog.d/wazuh.conf on zeek with the following:  
![image](https://user-images.githubusercontent.com/56058382/207130375-9617dfdb-81de-412d-9229-1dfc85471410.png)

## Getting logs from vyos (edge01) to a Wazuh agent with rsyslog