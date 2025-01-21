This lab focuses on building a realistic server environment with a routed network (LAN and WAN) and introduces Server 2019 Desktop and Core. 

The goal is to configure a firewall (pfSense), set up a Windows 10 workstation, configure a Server Core machine, and manage the environment using a Server 2019 GUI machine.


***
## Configuring FW01 (pfSense Firewall)

Make sure to configure both networks in VMware 

Remember the WAN(em0) will be connected to the public network and the LAN(em1) will be connected to the private network. 

Set the WAN IP to the assigned public IP and the LAN to 10.0.5.2/24

Why? The firewall acts as the gateway between the private LAN and the public WAN. It routes traffic, provides security, and ensures proper communication between networks. The WAN IP allows the firewall to communicate with the internet, while the LAN IP serves as the default gateway for devices on the private network.


***
## Configuring WKS01 (Windows 10 Workstation)

Be sure to connected WKS01 to the SYS265-LAN network.

Create a new Local Named Administrator account.

Set a static IP for WKS01:

    IP: 10.0.5.100

    Netmask: 255.255.255.0

    Gateway: 10.0.5.2

    DNS: 10.0.5.2 (pfSense LAN interface).

Why? A static IP ensures consistent network configuration, and using the firewall as the DNS server allows WKS01 to resolve domain names.

***
## Configuring AD01 (Server Core)

Ensure AD01 is connected to the SYS265-LAN network.

OS Configuration:
Use `sconfig` to configure the following:

        Set static IP: 10.0.5.5

        Netmask: 255.255.255.0

        Gateway: 10.0.5.2

        Preferred DNS: 10.0.5.2

        Hostname: ad01-yourname

Change the administrator password!!!

### Installing Active Directory:

Use PowerShell to install AD and create a new forest:
```
powershell

Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "yourname.local"

```
Creating a new forest establishes the root of the domain.

**VERIFY** **VERIFY** **VERIFY** !!!!

Log in as the Domain Admin account (yourname\Administrator).
Why? This confirms that the domain is active and that you have administrative control.


***
## Configuring MGMT01 (Server 2019 GUI)

Ensure MGMT01 is connected to the SYS265-LAN network.

Use `sconfig` to configure the following:

    Set static IP: 10.0.5.10

    Netmask: 255.255.255.0

    Gateway: 10.0.5.2

    DNS: 10.0.5.2 (AD01's IP).

    Hostname: mgmt01-yourname.


### Join MGMT01 to the domain 

Open Powershell and use the following command to join MGMT01 to the domain 

```Add-Computer -DomainName "yourname.local" -Credential "yourname\Administrator" -Restart```

After running the command, you will be prompted to enter the password for the domain admin account.

Now you can install features like Remote Server Admin Tools to remotely manage other servers like AD01. 
This can be found in Server Manager on the top right drop down menu.


***
## Creating Domain Users and Configuring DNS
   
Create a Reverse Lookup Zone for the 10.0.5.0/24 network and add A records and PTR records for FW01 AD01 and MGMT01. A reverse lookup zone allows DNS to resolve IP addresses to hostnames.


On MGMT01, open Server Manager.

Go to Tools > DNS to open the DNS Manager.

### Create a Reverse Lookup Zone

In DNS Manager, right-click Reverse Lookup Zones and select New Zone.

Follow the wizard:

* Zone Type: Primary Zone.
* Zone Name: Enter 5.0.10.in-addr.arpa (for the 10.0.5.0/24 network).
* Zone File: Accept the default.
* Dynamic Updates: Select Do not allow dynamic updates.

### Add A Records
 A records map hostnames to IP addresses, enabling name resolution.

In DNS Manager, expand Forward Lookup Zones and select your domain (e.g., yourname.local).

Right-click the domain and select New Host (A or AAAA).

Add the following A records:
* FW01: IP 10.0.5.2.
* AD01: IP 10.0.5.5.
* MGMT01: IP 10.0.5.10.

### Add PTR Records

PTR records map IP addresses to hostnames, enabling reverse DNS lookups.

Expand Reverse Lookup Zones and select the zone you created (e.g., 5.0.10.in-addr.arpa).

Right-click the zone and select New Pointer (PTR).

Add the following PTR records:

    FW01: IP 10.0.5.2 → Hostname fw01.yourname.local.

    AD01: IP 10.0.5.5 → Hostname ad01.yourname.local.

    MGMT01: IP 10.0.5.10 → Hostname mgmt01.yourname.local

***
## Verification

That's it! Now all that's left is to do the best part **Verification**!!
MAKE SURE YOU ARE USING POWERSHELL

**Run the following command to list domain users:**

`Get-ADUser -Filter {Name -like "first.lastname*"} `

**Run the following command to list A records:**

`Get-DnsServerResourceRecord -ZoneName "yourname.local" -RRType A`

**Run the following command to list PTR records:**

`Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -Computername ad01-louis -RRTy`


***
## Things I discovered during this lab. 

At first I could not ping google.com on my WKS-01 machine but I was able to ping 8.8.8.8 this allowed me to know that there was a DNS issues since I could ping the IP but not name.

I found some shortcuts that make doing configs and troubleshooting faster. 

`WIN + R   Sysdm.cpl` this allows you to add a computer to a domain but you need to ensure that the DNS is set correctly 

`WIN + R Ncpa.cpl` this pulls up the network adapter menu to quickly find problems in the network or make changes.


