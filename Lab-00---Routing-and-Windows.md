# Computers
* ad01
* fw01
* mgm01
* web01
* wks01
# Commands
* `sconfig`: _windows server core_ network settings
* `Get-ADCOmputer -Filter *`: Displays computers within the domain
* `Get-DnsClientSeerverAddress`: Shows DNS server address
* `Get-DnsServerResourceRecord -ZoneName DOMAIN -ComputerName COMPUTERNAMME -RRType TYPE`: Prints records depending on which type is selected aka A or PTR
* `Test-NetConnection WEBSITE -TraceRoute -Hops HOPS`: test net work through trace route.
# Notes
* In this lab we are working on setting up a server environment. We have a firewall(fw01), a server core and 3 workstations
* Our first step is to establish our firewall. Located one fw01, we are using pfSense. First step is to ensure that since fw01 is a router, it has an appropriate network config. In this case we are connecting too our WAN and LAN network. On fw01 we will through option 1 and 2 to set our networks names and its appropriate ip address, respectively. Don't forget to set an upstream gateway(in this case for our WAN)
* Then we begin setting up wks-01. This machine is running windows 10. First step is too create a administrative account in lusrmgr.msc. Then we need to set our static ip's by going to network settings and editing out IPv4. Will still on wks-01 we will want to log onto our firewall by using a browser to enter the firewalls ip and then walking through the pfSense setup. Dont forget to change hostname, domain, DNS server and unblock RFC1918 private networks.
* Our next step is our server core setup on AD01. Using `sconfig` we can change our ip, netmaks, gateway, dns, and name. Then we will want to install AD by using `install-windowsfeature ad-doman-services -IncludeManagementTools` and to install the forest we use `Install-ADDsForest -DomainName andrew.local`
* Next up is MGMT01 a server with gui. Once again we will be using `sconfig` to set our ip, gateway, dns and hostname. After rebooting assure that you've logged into the domain and then install Remote Server Administration Tools, including AD DA and AD LDS tools, DHCP server tools, DNS server tools, and file service tools. Then we create our named users on the Active Directory Users and Computers. We create a normal and named domain admin. Then we need to create a reverse lookup zone for our 10.0.5 network. This is all done with the DNS manager including an A record and PTR record for our FW01. Then we need to manually add PTR records for ad01 and mgmt01. After re-logging in as our admin account we just need to join wks01 to our domain.
* To join wks01 to the domain you need to go into your network settings and add the domain. On mgmt01 you can assure all comps are connected by using `Get-ADCOmputer -Filter*`.