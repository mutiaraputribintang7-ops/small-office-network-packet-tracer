# Small Office Network Infrastructure
**Cisco Packet Tracer 9.0.1**

## Objective
Small office network infrastructure designed for the HR, Finance, and IT departments.

## Devices
* 1x Cisco 2911 Router
* 3x Cisco 2960 Switches
* 6x PCs
* 3x Printers

## IP Addressing

| Department | Network Address |
| :--- | :--- |
| **HR** | `192.168.10.0/24` |
| **Finance** | `192.168.20.0/24` |
| **IT** | `192.168.30.0/24` |

## Features
* Static IP addressing for printers and default gateways
* DHCP configured on the router for all PCs
* Inter-network routing via directly connected networks (single router, no static routes)
* Extended ACLs: IT can access all printers, while HR and Finance are restricted to their respective departmental printers
* ![Topologi](screenshots/01-topologi.png)

## Testing & Verification
* `ping`
* `show ip interface brief`
* `show ip dhcp binding`
* `show access-lists`

## Limitations
* Inter-PC communication is not restricted yet
* Router passwords are not configured yet
* Printer access is verified via ping rather than actual document printing
