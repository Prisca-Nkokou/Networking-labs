# Lab 2: Segmenting a Clinic Network with VLANs

Date: 21 December 2026  |  Tool: Cisco Packet Tracer  |  Topics: VLANs, access ports, network segmentation

**Skills demonstrated:** VLAN creation and port assignment on a Cisco switch, network segmentation to protect confidential data, Cisco IOS command line, testing and troubleshooting with ping, saving configurations.

## Scenario and objective

The clinic hired an accountant and a billing clerk who work on the second floor but share the clinic's one switch. Management's rule was that finance staff must not be able to reach the clinical PCs that handle patient data, and no second switch would be bought. The objective was to split the one switch into two separate virtual networks: CLINICAL for the Doctor, Nurse and Reception PCs, and FINANCE for the Accountant and Billing PCs.

## Network design

Five PCs connect to one Cisco 2960 switch in a star topology, all addressed in 192.168.10.0/24 with mask 255.255.255.0. Switch ports are assigned to VLANs as shown below. The port-to-VLAN assignment, not the IP addressing, is what separates the two groups.

| Device | Switch port | VLAN |
|---|---|---|
| Doctor PC | Fa0/1 | VLAN 10 (CLINICAL) |
| Nurse PC | Fa0/2 | VLAN 10 (CLINICAL) |
| Reception PC | Fa0/3 | VLAN 10 (CLINICAL) |
| Accountant PC | Fa0/4 | VLAN 20 (FINANCE) |
| Billing PC | Fa0/5 | VLAN 20 (FINANCE) |

## Procedure and results

- Before any configuration, pinged the Doctor PC (192.168.10.11) from the Accountant PC. It replied, so a finance PC could reach a clinical PC and the manager's rule was broken (Figure 4).
- Checked the switch's MAC address table. Every learned device was in VLAN 1, the default VLAN (Figure 5).
- Created VLAN 10 named CLINICAL and VLAN 20 named FINANCE. Assigned ports Fa0/4 and Fa0/5 to VLAN 20 with interface range fa0/4 - 5, switchport mode access and switchport access vlan 20. One mistyped command was rejected by the switch and re-entered correctly (Figure 6).
- Verified with show vlan brief and saved with copy running-config startup-config. At this stage CLINICAL had no ports, so the Doctor, Nurse and Reception PCs were still in the default VLAN (Figure 7).
- Assigned ports Fa0/1 to Fa0/3 to VLAN 10 with interface range fa0/1 - 3, switchport mode access and switchport access vlan 10. show vlan brief then listed Fa0/1 to Fa0/3 in CLINICAL and Fa0/4 and Fa0/5 in FINANCE. Saved the configuration again (Figure 8).
- Tested across VLANs: the Accountant PC's ping to the Doctor PC now got Request timed out with 100% packet loss (Figures 9 and 10).
- Tested within each VLAN: the Accountant PC reached the Billing PC, and the Doctor PC reached the Nurse PC, both with 0% packet loss (Figures 10 and 11).

## Analysis

**Why it works.** A VLAN is a separate Layer 2 broadcast domain. The switch only forwards a frame between ports in the same VLAN, so the Accountant PC's requests, including the ARP broadcast it needs to find the Doctor PC's MAC address, never reach the Doctor PC. Even though all PCs share one IP network, they cannot communicate across VLANs.

**Security value.** Segmentation limits who can reach systems that hold patient data and reduces the damage if a finance PC is compromised. VLANs are one layer of defence and do not replace firewalls, access control or strong authentication.

**Lesson learned.** After the first round of configuration, the clinical PCs were still in the default VLAN 1, which would have left them unprotected by design. Running show vlan brief after every change caught it. Real devices should not be left in VLAN 1.

**Next step.** If finance and clinical staff ever need controlled communication, traffic between VLANs would have to pass through a router or Layer 3 switch.

## Screenshots

![Figure 4](images/fig4.png)

*Figure 4: Before the VLAN configuration, the Accountant PC pings the Doctor PC (192.168.10.11) and gets 4 replies with 0% loss.*

![Figure 5](images/fig5.png)

*Figure 5: Before the VLAN configuration, the switch's MAC address table lists the three learned devices, all in VLAN 1 on ports Fa0/1 to Fa0/3.*

![Figure 6](images/fig6.png)

*Figure 6: Creating VLAN 10 (CLINICAL) and VLAN 20 (FINANCE) and assigning Fa0/4 and Fa0/5 to FINANCE. One mistyped command was rejected as invalid, then the corrected command was accepted.*

![Figure 7](images/fig7.png)

*Figure 7: The same session after saving the configuration ([OK]). CLINICAL still has no ports at this point; Fa0/1 to Fa0/3 remain in the default VLAN.*

![Figure 8](images/fig8.png)

*Figure 8: Assigning Fa0/1 to Fa0/3 to VLAN 10. show vlan brief now lists Fa0/1 to Fa0/3 in CLINICAL and Fa0/4 and Fa0/5 in FINANCE, and the configuration is saved.*

![Figure 9](images/fig9.png)

*Figure 9: Accountant PC pings the Doctor PC. The first ping (before the VLAN split) gets replies; the second ping (after the split) gets Request timed out.*

![Figure 10](images/fig10.png)

*Figure 10: After the VLAN split, the Accountant PC loses 100% of its pings to the Doctor PC, but its pings to 192.168.10.15 (the Billing PC, in the same FINANCE VLAN) get replies with 0% loss.*

![Figure 11](images/fig11.png)

*Figure 11: The Doctor PC (192.168.10.11, no default gateway) pings 192.168.10.13 (the Nurse PC) successfully, because both are in the CLINICAL VLAN.*
