## Overview
This week's lab focused on configuring and managing SNMP (Simple Network Management Protocol) across multiple systems, including `fw01`, `web01`, `ad01`, and `nmon01`. The goal was to set up SNMP services, query SNMP properties, and analyze SNMP traffic. Below are the key topics and findings from the lab.

***
### 1. **SNMP Basics**
   - **What is SNMP?**
     SNMP is a protocol used for managing and monitoring network devices. It allows network administrators to collect information about devices, such as performance metrics, and configure them remotely.
   - **SNMP Components**:
     - **Manager**: The system that queries SNMP agents (e.g., `nmon01`).
     - **Agent**: The SNMP service running on a device (e.g., `fw01`, `web01`, `ad01`).
     - **MIB (Management Information Base)**: A database of SNMP objects that can be queried.
     - **Community String**: A password-like string used for authentication (e.g., `public` or `SYS265`).

   **Research**:
   - SNMP operates over UDP port 161 for queries and UDP port 162 for traps (notifications).
   - SNMPv1 and SNMPv2c use community strings for authentication, while SNMPv3 supports encryption and stronger security.

---

## NMON SERVER

do initial setup on nmon server

install snmp client: `sudo yum install net-snmp-utils `

test snmp: `snmpwalk -Os -c SYS265 -v2c fw01-louis system`



***
## WEB SERVER

same command to install:` sudo yum install net-snmp-utils net-snmp`

backup snmp configuration file:` cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak`

edit the config file:` nano /etc/snmp/snmpd.conf`

replace everything with the following:
```com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```

enable the service:` systemctl enable --now snmpd`

allow through the firewall:` firewall-cmd --add-port=161 --permanent`

Test with the same snmpwalk command again (on nmon, targeting web server)


***





