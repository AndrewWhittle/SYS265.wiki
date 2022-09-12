# Overview
* For this lab we are configuring SNMP on fw01, web01, and ad01. We also set up a network monitoring system, nmon01
# Commands
* `snmpwalk -Os -c COMMUNITYSTRING -v2c HOSTNAME system`: run a snmpwalk
# Notes
* First we will want to enable SNMP on our pfsense. Don't forget the community string. The SNMP should also binded to LAN. Then restart SNMP.
# Next step is configuring nmon01 with an IP, DNS, domain, hostname, as well as appropriate records for DNS. We also plan to only usually this computer through ssh on mgmt01. Then we need to install snmp on nmon01.
* Then we need to install snmp on web01 using `yum install net-snmp-utils newt-snmp`. However the default snmpd.conf doesn't fix our needs. We need to delete it and replaced it with our own. THen enable and start snmpd. Then we just need to allow port 161 through the firewall. Afterwards make sure to install SNMP service feature on AD01 and tools remote administration on MGMT01 using the server manager on mgmt01. We then enable remote management for ad01. for ad01 under snmp service properties and then security check accept snmp packets from hosts and enter nmon01. Dont forget to restart.