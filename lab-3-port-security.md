# Lab 3: Securing a Switch Port Against an Intruder

Date: 22 to 23 December 2026  |  Tool: Cisco Packet Tracer  |  Topics: port security, sticky MAC addresses, violation response

**Skills demonstrated:** Switch port hardening, attack simulation, reading security logs and port status, recovering a disabled port.

## Scenario and objective

Anyone who can reach a network socket in the clinic could unplug a staff PC, plug in their own laptop and reach other devices. The objective was to make the Doctor's port accept only the Doctor's PC, then attack it to prove the control works.

## Network design

The Lab 2 network (one Cisco 2960 switch, CLINICAL VLAN 10 and FINANCE VLAN 20) plus an intruder laptop (192.168.10.99). The protected port is Fa0/1, the Doctor PC's port, set to allow one MAC address, learned as sticky, with violation mode shutdown.

## Procedure and results

- Connected the intruder laptop to Fa0/6 in VLAN 10 and confirmed it could reach the Doctor PC.
- Enabled port security on Fa0/1 with switchport mode access, switchport port-security and switchport port-security mac-address sticky.
- Pinged from the Doctor PC so the switch learned its MAC address. The port showed Secure-up with 1 sticky address and 0 violations.
- Moved the intruder laptop to Fa0/1 and pinged. All packets were lost and the switch shut the port down.
- Checked the evidence with show port-security interface fa0/1: Secure-shutdown, violation count 1, intruder MAC 0001.648C.498E.
- Reconnected the Doctor PC, ran shutdown then no shutdown on Fa0/1, and confirmed connectivity with a ping.

## Analysis

**Why it works.** The switch reads the source MAC address of each frame. A second address on a port limited to one is a violation, so the port is disabled.

**Why the port stays down.** It does not reopen on its own, which forces an administrator to investigate before restoring service.

**Limitation.** A MAC address can be spoofed, so port security is one layer of defence. 802.1X authentication, disabling unused ports, physical security and log monitoring add further layers.

## Screenshots

![Figure 12](images/fig12.png)

*Figure 12: Before port security. The intruder's ping to the Doctor PC fails at first, then succeeds once its port is in VLAN 10.*

![Figure 13](images/fig13.png)

*Figure 13: Fa0/6 is added to VLAN 10 (CLINICAL). The MAC address table shows the intruder on Fa0/6 and the Doctor PC on Fa0/1.*

![Figure 14](images/fig14.png)

*Figure 14: Enabling port security on Fa0/1. The port learns one sticky MAC address (the Doctor PC, 0005.5E98.0E3D). The errors show my typing mistakes and corrections.*

![Figure 15](images/fig15.png)

*Figure 15: Attack with port security on. From the Doctor's port, the intruder (192.168.10.99) loses 100% of its pings to 192.168.10.12.*

![Figure 16](images/fig16.png)

*Figure 16: Topology after the attack. The intruder laptop is on the Doctor's port and the link is red (shut down).*

![Figure 17](images/fig17.png)

*Figure 17: The violation. Fa0/1 is Secure-shutdown, the violation count is 1 and the intruder's MAC address (0001.648C.498E) is logged.*

![Figure 18](images/fig18.png)

*Figure 18: Recovery. shutdown then no shutdown on Fa0/1 brings the port back up.*

![Figure 19](images/fig19.png)

*Figure 19: Recovery confirmed. The Reception PC pings the Doctor PC (192.168.10.11) and gets 4 replies.*
