# Enterprise Network Operations Center (NOC) Monitoring Lab

## Project Overview

Designed and implemented a centralized infrastructure
monitoring environment using Zabbix 7.0 LTS on Proxmox VE.

The lab demonstrates multi-platform monitoring, network
device availability, performance analysis, SNMP polling,
incident detection and infrastructure troubleshooting.

The objective was to simulate practical Network Operations
Center workflows within a virtualized homelab.

![NOC Dashboard](screenshots/17-noc-dashboard.png)

## Project Highlights

- Three monitored infrastructure devices
- Over 320 monitoring items observed
- Windows and Linux agent-based monitoring
- Agentless pfSense monitoring using SNMPv2c
- ICMP availability and latency monitoring
- Source-restricted firewall rules
- Automatic monitoring item discovery
- Centralized incident management
- Controlled monitoring outage simulation
- Custom NOC dashboard

## Technologies Used

| Technology | Purpose |
|---|---|
| Proxmox VE 9.2.2 | Virtualization platform |
| Ubuntu Server 26.04 LTS | Monitoring server |
| Zabbix 7.0.33 LTS | Infrastructure monitoring |
| MySQL 8.4 | Monitoring database |
| Apache | Web server |
| PHP-FPM | Web application processing |
| Zabbix Agent 2 | Windows and Linux monitoring |
| pfSense 2.8.1 | Virtual firewall and router |
| SNMPv2c | Agentless network monitoring |
| ICMP | Availability and latency checks |
| SSH | Remote Linux administration |

## Network Architecture

```mermaid
flowchart TD
    LAN["Home Network - 192.168.2.0/24"]

    LAN --- Windows["Windows Workstation<br/>192.168.2.15"]
    LAN --- Zabbix["Zabbix Server<br/>192.168.2.48"]
    LAN --- pfSense["pfSense WAN<br/>192.168.2.51"]

    Zabbix -->|"TCP 10050"| Windows
    Zabbix -->|"UDP 161 - SNMP"| pfSense
    Zabbix -->|"ICMP"| pfSense

    Zabbix --- Agent["Local Linux Agent"]
    Zabbix --- DB["MySQL Database"]
    Zabbix --- Web["Apache / PHP-FPM"]

    pfSense --- LabLAN["Isolated LAN<br/>10.0.0.0/24"]
    pfSense --- OPT["OPT1 Network<br/>172.16.99.0/30"]
```

## Monitored Infrastructure

| Device | IP Address | Monitoring Method |
|---|---|---|
| Zabbix Server | 192.168.2.48 | Local Zabbix Agent 2 |
| Windows Workstation | 192.168.2.15 | Zabbix Agent 2 |
| pfSense Firewall | 192.168.2.51 | SNMPv2c and ICMP |

![Host Availability](screenshots/13-pfsense-host-availability.png)

## Implementation

### 1. Infrastructure Deployment

Deployed a dedicated Ubuntu Server virtual machine on
Proxmox with VirtIO networking. Verified IP addressing,
routing, DNS resolution and internet connectivity.

![Ubuntu Networking](screenshots/02-ubuntu-network.png)

Configured SSH for remote server administration.

![SSH Connectivity](screenshots/03-ssh-connectivity.png)

### 2. Zabbix Server Deployment

Configured the official Zabbix package repository and
installed Zabbix Server, MySQL, Apache, PHP-FPM and
Zabbix Agent 2.

Created a dedicated MySQL database and imported the
Zabbix database schema.

Verified service availability and completed the web
frontend configuration.

![Service Verification](screenshots/05-zabbix-services.png)

### 3. Linux Monitoring

Configured monitoring of the Ubuntu server itself
using Zabbix Agent 2 and Linux monitoring templates.

Collected system performance and availability metrics.

![Linux Monitoring](screenshots/08-linux-monitoring.png)

### 4. Windows Endpoint Monitoring

Deployed Zabbix Agent 2 on a Windows workstation
and registered it with the centralized monitoring server.

Monitored CPU utilization, memory, disk capacity,
network interfaces and Windows services.

![Windows CPU Monitoring](screenshots/10-windows-cpu-monitoring.png)

![Windows Memory Monitoring](screenshots/11-windows-memory-monitoring.png)

### 5. pfSense SNMP Monitoring

Enabled the pfSense SNMP daemon and configured
source-restricted firewall rules allowing monitoring
traffic from the Zabbix server.

Validated SNMP communication using snmpwalk and
registered pfSense using the generic SNMP network
device monitoring template.

![Firewall Rules](screenshots/12b-pfsense-firewall-rules.png)

![SNMP Verification](screenshots/12c-pfsense-snmp-verification.png)

### 6. Incident Detection and Management

Simulated a monitoring outage by temporarily stopping
the Windows Zabbix Agent 2 service.

Verified that Zabbix detected the agent availability
failure and generated a problem event.

Restored the agent service following the test.

Also investigated existing Windows service alerts
and acknowledged an observed problem.

![Incident Detection](screenshots/15-incident-detection.png)

## Troubleshooting and Resolution

| Issue | Diagnosis | Resolution |
|---|---|---|
| Zabbix packages unavailable | Official repository not configured | Added the correct Ubuntu repository |
| Apache startup failure | ProxyTimeout directive unsupported by loaded modules | Enabled Apache proxy modules |
| Zabbix database authentication failure | Backend database credentials did not match | Corrected database configuration |
| Zabbix server unavailable | TCP 10051 not listening due to database connection failure | Restored database connectivity and restarted service |
| pfSense ICMP unavailable | WAN firewall filtering suspected after successful ARP resolution | Configured source-restricted monitoring rules |
| SNMP availability initially unknown | Monitoring template configuration required | Linked the generic SNMP template and verified polling |

## Security Considerations

- Source-restricted SNMP and ICMP firewall rules
- Dedicated database account for Zabbix
- No intentional internet exposure of monitoring services
- Credentials excluded from project documentation

This is a homelab implementation, not a production
deployment. Current limitations include unencrypted
SNMPv2c monitoring, unencrypted agent connections
and HTTP frontend access.

Future hardening would include TLS/PSK agent
communication, HTTPS, stable IP assignments and
SNMPv3 where supported.

## Future Enhancements

- Python automation using the Zabbix API
- AI-assisted incident analysis
- Automated incident reporting
- Event correlation and root cause hypotheses
- Notification and escalation workflows
- Additional network devices and monitoring endpoints

## Skills Demonstrated

Infrastructure Monitoring | Network Operations |
Linux Administration | Virtualization | SNMP |
ICMP | TCP/IP | Firewall Configuration |
Incident Management | Database Configuration |
Technical Troubleshooting

## Author

Abdul Rafay Hassan

CCNA | CompTIA Security+ | CompTIA Network+

Computer Engineering Technology Graduate
