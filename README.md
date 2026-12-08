# Secure Site-to-Site & Remote Access VPN

## Project Overview

This project demonstrates the design and implementation of a secure network infrastructure using **Cisco Packet Tracer**.

It connects an Office Headquarters (R1) and a Remote Site (R2) through a Site-to-Site IPsec VPN tunnel, allowing secure communication between internal networks. It also covers Remote Access VPN configuration for remote users.

## Objectives

- Establish secure communication between two office networks.
- Configure a Site-to-Site IPsec VPN tunnel.
- Implement Remote Access VPN.
- Configure static routing between networks.
- Improve router security through SSH and password encryption.
- Verify network connectivity and VPN functionality.

## Network Topology

The network consists of:

- Office Headquarters (R1)
- Remote Site (R2)
- Office LAN: `192.168.1.0/24`
- Remote LAN: `192.168.2.0/24`
- WAN Link: `10.0.0.0/30`
- VPN Client Pool: `192.168.3.0/24`

## Technologies Used

- Cisco Packet Tracer
- IPsec VPN
- ISAKMP / IKE
- AES Encryption
- SHA Hashing
- Static Routing
- SSH
- Access Control Lists (ACLs)

## Implementation Details

### 1. Site-to-Site IPsec VPN
Configured an IPsec tunnel between Office-R1 and Remote-R2 to secure communication across the WAN.

### 2. Remote Access VPN
Configured Client-to-Site VPN functionality to support remote user connectivity.

### 3. Static Routing
Configured static routes to enable communication between the Office and Remote LANs.

### 4. Device Hardening
Implemented basic router security measures:
- SSH for secure remote management.
- Password encryption.
- MOTD security banner.

## Verification & Testing

The project report documents the following tests:

- Connectivity testing using ping.
- VPN tunnel verification using `show crypto isakmp sa`.
- IPsec packet verification using `show crypto ipsec sa`.
- SSH access verification.

## Project Documentation

The complete project report includes:

- Network topology diagram.
- IP addressing scheme.
- Router configuration screenshots.
- VPN configuration details.
- Connectivity testing screenshots.

**Documentation:** `Network_Project_Report.docx`

## Project Status

Completed as a Cisco Packet Tracer networking project. Refer to the documentation for implementation details and testing evidence.

## Author

**Kewal Kolhi**

Cyber Security Student | Cybersecurity Enthusiast

GitHub: [KewalKolhi](https://github.com/KewalKolhi)

---

*This project was developed for educational and practical learning purposes.*
