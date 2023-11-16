## Introduction
After upgrading to Mac OS 12.7.1, my hackintosh was unable to go into sleep mode. Every time it goes to sleep, will be wake immediately. After checking the power management log by `pmset -g log |grep -e "Sleep.*due to" -e "Wake.*due to"`, I saw the message 

**2023-11-03 23:09:38 +0100 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 0 secs    
2023-11-03 23:09:38 +0100 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=active Using AC (Charge:0%) 29 secs**. 

It indicates that config **TCPKeepAlive=active** stops the machine to sleep.

## Solution

Check the power management configuration by `pmset -g`, and I saw the value for row **tcpkeepalive** is **1**. I run `sudo pmset -a tcpkeepalive 0` to disable the **tcpkeepalive** option, and my machine can go to sleep in normal.