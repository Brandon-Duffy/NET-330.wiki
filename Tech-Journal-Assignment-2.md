Lab 3-3 DHCP Server in PT

How to create pools

Select the services tab, select DHCP, allows you to type in specific pools for DHCP you are using. 

Working with serverPool

serverPool is a default and cannot be moved. For this lab we used VLAN 1 Management as the pool. 

Assigning ip helper addresses

On the MLS switch enter the CLI. In Config mode you'll type "interface vlan 'vlan#'" then "IP helper-address 'IPaddr-DHCP-Server ip'", all done, now exit. 

Any issues you encountered
I encountered no issues.




Lab 4-1:

Console access to Cisco MLS

To access Cisco MLS - open Device Manager and find the COM number. For us, it was COM4. We use PuTTy to SSH into the switch using a serial connection with COM4. 

Clear configuration from Cisco Catalyst

To clear the switches previous config, enter 'no' if prompted to run setup wizard. Enter privileged mode with 'enable'. To erase the NVRAM file system enter 'write erase' and confirm at the prompt to erase all files. 
Once this is done, use 'reload' and enter 'no' when prompted to save the configuration. Once rebooted, enter 'no' if prompted to run a setup wizard again. 

Lab 5-1: Network in PT

Include any notes on using Packet Tracer

Did not need notes for this lab. 

Identify any issues your ran into and how you resolved- including commands to review configuration and status

I did not run into any big issues other than Subnets defaulting to incorrect notations which is an easy fix. 