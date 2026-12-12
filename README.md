# Gaming-Center-Network
Design and Implementation of a Gaming Center Network Using Cisco Packet Tracer.

## 1. Project Introduction

The Gaming Center Network is a Computer Networks semester project designed and implemented using Cisco Packet Tracer.

The main purpose of this project is to design a structured and secure network for a gaming center where Gaming and Admin sections operate on separate networks.

The project also includes a central server, network security configurations, and a gaming website hosted on the server.

## 2. Project Objectives

- Design a complete gaming center network.
- Connect Gaming and Admin sections.
- Provide communication between different networks.
- Configure automatic IP address assignment using DHCP.
- Configure DNS for domain name resolution.
- Host a gaming website on a central server.
- Implement network security using ACLs and Port Security.
- Enable secure remote device management using SSH.

## 3. Technologies and Devices Used

| Technology / Device | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco 2911 Router | Connect different networks |
| Cisco 2960 Switches | Connect network devices |
| PCs | Gaming and Admin computers |
| Server | Host network services and website |
| DHCP | Automatic IP assignment |
| DNS | Domain name resolution |
| HTTP | Website hosting |
| FTP | File transfer |
| ACL | Control network traffic |
| Port Security | Control switch port access |
| SSH | Secure remote management |
| HTML, CSS, JavaScript | Gaming website development |

## 4. Network Topology

The network consists of two main sections:

**Gaming Section:**
- Gaming computers.
- Gaming switch.
- Gaming network connectivity.

**Admin Section:**
- Admin computers.
- Admin switch.
- Central server.

A Cisco 2911 router connects both networks and enables communication between them.

## 5. IP Addressing Configuration

The project uses two separate networks.

| Network | Network Address | Gateway |
|---|---|---|
| Gaming | 192.168.10.0/24 | 192.168.10.1 |
| Admin | 192.168.20.0/24 | 192.168.20.1 |

**Server IP Address:** 192.168.20.10

## 6. Network Services

### DHCP (Dynamic Host Configuration Protocol)
DHCP automatically assigns IP addresses and other network settings to connected computers.

### DNS (Domain Name System)
DNS converts domain names into IP addresses.

The domain name `gaming.local` is configured to point to the server IP address `192.168.20.10`.

### HTTP (Hypertext Transfer Protocol)
HTTP is used to host and access the gaming website through the central server.

### FTP (File Transfer Protocol)
FTP provides file transfer functionality between network devices.

## 7. Network Security

Security is an important part of this project. Different security features are used to control network access and protect connected devices.

### 7.1 Access Control List (ACL)

ACL stands for Access Control List.

ACL is configured on the router to control network traffic through predefined rules.

It allows or denies specific traffic according to the configured security policies.

**Purpose:**
- Control communication between networks.
- Restrict unauthorized traffic.
- Improve network access management.

### 7.2 Port Security

Port Security is a switch security feature that controls which devices can connect through switch ports.

It can use MAC addresses to identify authorized devices.

**Purpose:**
- Restrict unauthorized device connections.
- Control access to switch ports.
- Improve local network security.

### 7.3 SSH (Secure Shell)

SSH is used for secure remote access and management of networking devices.

It provides encrypted communication between the administrator and the network device.

**Purpose:**
- Secure remote router management.
- Secure switch administration.
- Protect remote management communication.

### 7.4 Website Password-Based Login

The gaming website includes a password-based login demonstration.

It provides a basic user authentication interface for accessing the website's gaming features.

## 8. Gaming Website – GameVerse

The project also includes a gaming website named **GameVerse – Beyond Gaming**.

The website is developed using:

- HTML
- CSS
- JavaScript

### Website Features

- Login screen.
- 12 mini-games.
- Player profile.
- XP points.
- Leaderboard.
- Achievements.
- Game search.
- Game categories.

The website is hosted on the central server using its HTTP service and can be accessed through the configured domain name.

## 9. Installation and Setup Guide

1. Install Cisco Packet Tracer.
2. Download this GitHub repository.
3. Extract the project folder.
4. Open the `.pkt` file in Cisco Packet Tracer.
5. Explore the network topology.
6. Check router and switch configurations.
7. Verify IP addressing and DHCP settings.
8. Check DNS and HTTP services on the server.
9. Open the gaming website using the configured domain name.

## 10. Network Testing

The following tests are used to verify the project:

- Ping command to check network connectivity.
- DHCP testing to verify automatic IP assignment.
- DNS testing to verify domain name resolution.
- HTTP testing to access the gaming website.
- ACL testing to verify traffic control.
- Port Security testing to verify device access restrictions.
- SSH testing to verify secure remote management.

## 11. Project Benefits

- Organized network structure.
- Separate Gaming and Admin networks.
- Centralized server management.
- Automatic IP configuration.
- Controlled network communication.
- Improved network access security.
- Integrated web hosting.

## 12. Future Improvements

- Database integration.
- Advanced user authentication.
- Improved firewall policies.
- Additional gaming features.
- Enhanced network monitoring.
- More advanced security configurations.

  ## 13. Gaming Website – GameVerse

The GameVerse website is developed using HTML, CSS, and JavaScript in a single HTML file.

### Website Features
- Password-based login screen.
- 12 interactive mini-games.
- Player profile selection.
- XP points and player levels.
- Leaderboard.
- Achievements and rewards.
- Game search and category filters.
- Daily challenges.
- Game timer with pause and restart options.

### Source Code
The complete website source code is available in:

`Website/index.html`

### How to Run
1. Download the repository.
2. Open the Website folder.
3. Double-click `index.html`.
4. The website will open in your browser.

## 13. Conclusion

This project demonstrates the practical implementation of a Gaming Center Network using Cisco Packet Tracer.

It combines network designing, routing, switching, IP addressing, DHCP, DNS, web hosting, and network security.

Through this project, practical knowledge of networking and web development has been improved.

---

## 14. Project Information

**Project Name:** Gaming Center Network with Network Security and Web Hosting

**Student Name:** Sana Javeed

**Registration Number:** INFT251101016

**Program:** BS Information Technology

**Course:** Computer Networks

**Software:** Cisco Packet Tracer

**Website:** GameVerse – Beyond Gaming

**Student Signature:** Sana Javeed

**Developed as a semester project for academic learning and practical implementation of computer networking concepts.**
