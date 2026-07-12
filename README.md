# Active Directory Home Lab

## Overview

This project demonstrates the deployment of a Windows Server 2022 Active Directory environment using Oracle VirtualBox. The lab simulates a small enterprise network by configuring:

- Active Directory Domain Services (AD DS)
- DNS
- Organizational Units (OUs)
- Users and Security Groups
- Windows 11 Domain-Joined Client
- Group Policy

## Lab Environment

| Component | Technology |
|-----------|------------|
| Hypervisor | Oracle VirtualBox |
| Server | Windows Server 2022 |
| Client | Windows 11 Enterprise |
| Directory Services | Active Directory Domain Services |
| DNS | Windows DNS |
| Networking | Internal Virtual Network |

---
## Network Diagram

```mermaid
graph LR

A[Ubuntu Linux Host]

A --> B[Oracle VirtualBox]

B --> C[DC01<br/>Windows Server 2022<br/>192.168.10.10]

B --> D[CLIENT01<br/>Windows 11 Enterprise<br/>192.168.10.20]

C --> E[Active Directory Domain Services]

C --> F[DNS Server]

D <-->|Authentication| E

D <-->|DNS Queries| F
```

---
# Project Screenshots

## 1. Virtual Lab Environment

![Lab Overview](images/01-lab-overview.png)

**Figure 1:** Oracle VirtualBox environment containing the Domain Controller (DC01) and Windows 11 client (CLIENT01).

---

## 2. Windows Server Dashboard

![Server Manager](images/02-server-manager-dashboard.png)

**Figure 2:** Windows Server 2022 configured with Active Directory and DNS.

---

## 3. Active Directory Structure

![Active Directory](images/03-active-directory-structure.png)

**Figure 3:** Organizational Units created to organize users, servers, workstations, and departments.

---

## 4. Security Groups

![Security Groups](images/04-security-groups-rbac.png)

**Figure 4:** Security groups used to simulate enterprise Role-Based Access Control (RBAC).

---

## 5. DNS Configuration

![DNS](images/05-dns-manager.png)

**Figure 5:** Forward Lookup Zone configured for the hoodie.local Active Directory domain.

---

## 6. Network Validation

![Network Validation](images/06-network-validation.png)

**Figure 6:** CLIENT01 successfully resolving and communicating with the Domain Controller.

---

## 7. Domain Authentication

![Domain Authentication](images/07-domain-authentication.png)

**Figure 7:** Windows 11 client authenticated against Active Directory.

---

## 8. Client IP Configuration

![IP Configuration](images/08-ipconfig.png)

**Figure 8:** Static IPv4 configuration with DNS pointing to the Domain Controller.

---

# Skills Demonstrated

- Active Directory Administration
- Windows Server 2022
- DNS Configuration
- Organizational Units
- Security Groups
- User Administration
- Windows Authentication
- Domain Joins
- Group Policy
- Virtualization
- Windows Networking
- IT Troubleshooting

---

# Future Improvements

- DHCP
- File Server
- NTFS Permissions
- Advanced Group Policy
- PowerShell Automation
- Windows Event Forwarding
- Wazuh SIEM Integration

---

## Author

**Seth Barr**

CompTIA Security+ | CompTIA Network+

Aspiring IT Support & Cybersecurity Professional
