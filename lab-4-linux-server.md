# Lab 4: Adding a Server and Locking Down Patient Records

Date: 24 to 26 December 2026  |  Tools: Cisco Packet Tracer, Ubuntu in VirtualBox  |  Topics: VLANs, Linux users and groups, file permissions

**Skills demonstrated:** Linux user and group administration, file permissions, access testing, troubleshooting.

## Scenario and objective

The clinic needs a server for patient records that clinical staff can use and finance staff cannot. The objective was to protect the records at two levels, the network and the file system, and to test both.

## Network design

A server (192.168.10.20, mask 255.255.255.0) was connected to Fa0/6 of the clinic's Cisco 2960 switch, in CLINICAL VLAN 10. The accounts and permissions were built on an Ubuntu Linux virtual machine in VirtualBox, which stands in for the server's operating system. The two simulations are not connected to each other.

## Procedure and results

- Added the server to VLAN 10. The Doctor PC (VLAN 10) received 4 ping replies from it. The Accountant PC (VLAN 20) timed out.
- Created the users doctor, nurse and accountant with sudo adduser.
- Created the group clinical with sudo groupadd and added the doctor and nurse with sudo usermod -aG. getent group clinical listed both.
- Created /srv/records, gave it to the clinical group with sudo chgrp, and set its permissions with sudo chmod 770.
- Checked with ls -ld, which showed drwxrwx--- root clinical.
- Tested as the doctor: created the file patient1 and listed it.
- Tested as the accountant: listing the folder returned Permission denied.

## Analysis

**Why it works.** The folder is owned by the clinical group with permissions 770. The doctor is a member of that group, so has 7 (read, write and execute). The accountant is not, so falls under others, with 0, and is denied. This is role-based access control and least privilege.

**Defence in depth.** The VLAN blocks the finance PC on the network, and the permissions block the finance account on the server. If one control fails, the other still applies.

**Limitation.** A new file takes its creator's own group, not clinical, so colleagues may be unable to edit it. Setting the setgid bit (chmod 2770) would fix this and is a next step.

**Troubleshooting.** The virtual machine froze repeatedly with soft lockup messages. Switching Ubuntu to text mode let the work continue, although some stalls still occurred.

## Screenshots

![Figure 20](images/fig20.png)

*Figure 20: The folder's permissions (drwxrwx---), the accountant refused, and the doctor listing patient1. The kernel messages are from the virtual machine stalling.*

![Figure 21](images/fig21.png)

*Figure 21: The Doctor PC (VLAN 10) pings the server (192.168.10.20) and gets 4 replies.*

![Figure 22](images/fig22.png)

*Figure 22: The Accountant PC (VLAN 20) pings the same server and the requests time out.*
