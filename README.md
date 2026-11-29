# CAUS Tech – Office Network Infrastructure

A multi-department office network designed and implemented using **Cisco Packet Tracer**. This project demonstrates practical networking concepts, including VLAN segmentation, inter-VLAN routing, DHCP, DNS, internal web hosting, wireless connectivity, static routing, and primary/backup router failover.

## Project Overview

The goal of this project was to design a functional office network that supports multiple departments, centralized network services, employee wireless access, and redundant WAN connectivity.

The network separates departments into individual VLANs, provides centralized DHCP and DNS services, hosts an internal website, and uses two office routers for primary and backup connectivity.

## Network Topology
![Network Topology](network%20topology.png)

The office routers are connected to:
- The core switch.
- The ISP router.
- Each other through a direct router-to-router link.

## Devices Used

| Device | Model / Type | Purpose |
|---|---|---|
| R1-MAIN | Cisco 2911 | Primary office router |
| R2-BACKUP | Cisco 2911 | Backup office router |
| ISP-ROUTER | Cisco 2911 | Simulated ISP router |
| SW1-CORE | Catalyst 3560-24PS | Layer 3 core switch |
| SW2-ADMIN | Catalyst 2960-24TT | Admin department switch |
| SW3-IT | Catalyst 2960-24TT | IT department switch |
| SW4-HR | Catalyst 2960-24TT | HR department switch |
| SW5-FINANCE | Catalyst 2960-24TT | Finance department switch |
| SRV-DHCP | Server-PT | DHCP services |
| SRV-DNS | Server-PT | DNS services |
| SRV-WEB | Server-PT | Internal website |
| AP1-EMPLOYEE | Access Point | Employee wireless access |

Additional endpoints:
- 12 desktop PCs (3 per department).
- 3 employee laptops.
- 3 network printers.

## VLAN Configuration

Each department has its own VLAN and IP subnet.

| VLAN ID | VLAN Name | Network | Default Gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | FINANCE | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 |
| 60 | GUEST (Reserved) | 192.168.60.0/24 | 192.168.60.1 |
| 70 | EMPLOYEE-WIFI | 192.168.70.0/24 | 192.168.70.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

### VLAN 60 – Guest Network (Reserved)

VLAN 60 has been created and reserved for potential future guest network requirements.

The guest network is currently inactive and is not provided to visitors.

## IP Addressing

### Server Addressing

| Server | IP Address | Default Gateway | DNS |
|---|---|---|---|
| SRV-DHCP | 192.168.50.10 | 192.168.50.1 | 192.168.50.20 |
| SRV-DNS | 192.168.50.20 | 192.168.50.1 | 192.168.50.20 |
| SRV-WEB | 192.168.50.30 | 192.168.50.1 | 192.168.50.20 |

### Switch Management Addresses

| Switch | Management IP |
|---|---|
| SW1-CORE | 192.168.99.1 |
| SW2-ADMIN | 192.168.99.2 |
| SW3-IT | 192.168.99.3 |
| SW4-HR | 192.168.99.4 |
| SW5-FINANCE | 192.168.99.5 |

## WAN and Router Addressing

The routers use separate /30 point-to-point networks.

Subnet mask: `255.255.255.252`

| Connection | Device | Interface | IP Address |
|---|---|---|---|
| Core – R1 | SW1-CORE | G0/1 | 10.0.0.1 |
| Core – R1 | R1-MAIN | G0/1 | 10.0.0.2 |
| Core – R2 | SW1-CORE | G0/2 | 10.0.0.5 |
| Core – R2 | R2-BACKUP | G0/1 | 10.0.0.6 |
| R1 – ISP | R1-MAIN | G0/2 | 10.0.0.9 |
| R1 – ISP | ISP-ROUTER | G0/1 | 10.0.0.10 |
| R2 – ISP | R2-BACKUP | G0/2 | 10.0.0.13 |
| R2 – ISP | ISP-ROUTER | G0/2 | 10.0.0.14 |
| R1 – R2 | R1-MAIN | G0/0 | 10.0.0.17 |
| R1 – R2 | R2-BACKUP | G0/0 | 10.0.0.18 |

## Network Services

### 1. DHCP

A centralized DHCP server (192.168.50.10) dynamically assigns IP addresses to client devices.

DHCP pools were configured for:
- ADMIN
- IT
- HR
- FINANCE
- EMPLOYEE-WIFI
- GUEST (reserved)

DHCP relay (`ip helper-address`) is configured on the core switch VLAN interfaces to forward DHCP requests to the server.

### 2. DNS

The DNS server uses the static IP address:

`192.168.50.20`

An internal DNS record was configured:

| Domain | IP Address |
|---|---|
| caustech.local | 192.168.50.30 |

This allows users to access the internal website using its domain name rather than its IP address.

### 3. Internal Web Server

The web server uses:

- IP address: `192.168.50.30`
- HTTP service: Enabled
- HTTPS service: Enabled, where supported

Internal website:

**http://caustech.local**

### 4. Employee Wireless Network

An employee wireless access point is connected to SW5-FINANCE.

- SSID: OFFICE-EMPLOYEE (planned name)
- VLAN: 70
- Network: 192.168.70.0/24
- Gateway: 192.168.70.1
- DHCP server: 192.168.50.10

Employee laptops successfully obtained IP addresses and accessed internal network resources.

## Routing and Redundancy

### Inter-VLAN Routing

Inter-VLAN routing is performed by SW1-CORE, a Cisco Catalyst 3560 Layer 3 switch.

The switch uses:
- `ip routing`
- VLAN interfaces (SVIs)
- DHCP relay configuration
- Static default routes

This allows devices in different departmental VLANs to communicate.

### Static Routing

Static routes were configured on the routers and core switch.

The core switch uses:
- Primary next hop: `10.0.0.2` (R1-MAIN)
- Backup next hop: `10.0.0.6` (R2-BACKUP)
- Backup administrative distance: `10`

Example configuration:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.2
ip route 0.0.0.0 0.0.0.0 10.0.0.6 10
```

The ISP router also has static routes back to the office networks.

### Router Failover

A floating static route was configured on the core switch.

During testing, the primary connection between SW1-CORE and R1-MAIN was temporarily disabled.

The core switch automatically selected the backup default route through R2-BACKUP.

After R1-MAIN was restored, the core switch returned to the primary route.

This confirms that static-route failover works for the tested primary core-link failure.

## Testing and Verification

The following tests were performed in Cisco Packet Tracer.

| Test | Expected Result | Result |
|---|---|---|
| DHCP assignment | Clients receive correct departmental IP addresses | Passed |
| Inter-VLAN routing | Different VLANs can communicate | Passed |
| Department connectivity | Department devices can reach network resources | Passed |
| DHCP server connectivity | Clients can reach DHCP server | Passed |
| DNS server connectivity | Clients can reach DNS server | Passed |
| DNS resolution | caustech.local resolves to 192.168.50.30 | Passed |
| Internal website | Website opens using its domain name | Passed |
| Employee Wi-Fi | Laptops receive VLAN 70 addresses | Passed |
| Wireless connectivity | Laptops reach internal resources | Passed |
| Backup router connectivity | R2-BACKUP reaches ISP-ROUTER | Passed |
| Primary route failure | Core switches to backup default route | Passed |
| Primary route restoration | Core returns to R1-MAIN | Passed |

**Note:** The failover test verified default-route switching when the R1-MAIN connection to the core switch was disabled. Full end-to-end Internet failover and public Internet access were not independently verified.

## Technologies and Concepts Learned

Through this project, I practiced:

- Cisco IOS command-line configuration
- VLAN creation and management
- Access ports and trunk ports
- Layer 2 and Layer 3 switching
- Inter-VLAN routing
- DHCP and DHCP relay
- DNS configuration
- Internal web hosting
- Wireless network configuration
- Static routing
- Floating static routes
- Router redundancy concepts
- Network troubleshooting and connectivity testing

## Future Improvements

Possible improvements for future versions include:

- Access Control Lists (ACLs) for departmental traffic restrictions.
- SSH management for network devices.
- Port security on access switches.
- Shutdown of unused switch ports.
- More advanced router failover monitoring.
- Complete Internet connectivity and NAT configuration.
- Network monitoring and documentation improvements.

These are future enhancements and are not claimed as completed features.

## Project Status

**Core network implementation and the documented connectivity tests are complete.**

This project was created as a practical networking learning exercise to develop foundational skills in Cisco networking, infrastructure design, routing, switching, and troubleshooting.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub for project documentation and version control

---

*Created as a student networking portfolio project.*
