# Lab 1: Connecting a Clinic's PCs with a Switch

Date: 20 December 2026  |  Tool: Cisco Packet Tracer  |  Topics: switching, MAC address learning, star topology

**Skills demonstrated:** Layer 2 switching, MAC address learning, static IP addressing, troubleshooting with ping, network documentation, basic risk analysis (single point of failure).

## Scenario and objective

A small clinic in Gaborone has reception, doctor and nurse PCs that are not connected, so staff cannot share the patient appointment list. The objective is to put all three PCs on one network so each can reach the others. The tool used is Cisco Packet Tracer, with a 2960 switch (Layer 2) and three PCs.

## Network design

All three PCs connect to the switch with copper straight-through cables, forming a star topology. Each PC has a static address in 192.168.10.0/24 (mask 255.255.255.0). The default gateway is left empty because no traffic leaves the network.

| Device | Connected to | MAC address |
|---|---|---|
| Doctor's PC | Switch port Fa0/1 | 0005.5E98.0E3D |
| Nurse's PC | Switch port Fa0/2 | 0007.EC15.C7C6 |
| Reception PC | Switch port Fa0/3 | 0060.3E13.42A3 |

## Procedure and results

- Placed a 2960 switch and three PCs, then connected each PC to the switch with a copper straight-through cable.
- Set a static IP address and subnet mask on each PC under Desktop > IP Configuration.
- Ran show mac address-table on the switch before sending traffic. The table was empty, so a new switch knows no MAC addresses.
- Pinged between the PCs from the command prompt. Replies came back in under 1 ms (TTL=128).
- Ran show mac address-table again. The switch had learned all three MAC addresses as DYNAMIC entries, one per port, as listed in the table above.
- Observed that after a few minutes of silence, entries age out of the table. A later check showed only two entries, because the reception PC had sent no traffic since.

## Analysis

**Why it works.** All three PCs are in the same network, so no router is needed. A switch works at Layer 2: it reads the source MAC address of each frame to learn which port a device is on, then forwards frames only out the port of the destination MAC. A MAC it has not learned yet is flooded to all ports until the owner replies.

**Hub comparison.** A hub works at Layer 1 and repeats every signal out of every port. With a hub, the nurse's PC would also receive traffic meant for the doctor, which lets anyone running a sniffer read patient-related traffic. The switch avoids this.

**Topology and risk.** The star topology isolates a cable fault to one PC, but the central switch is a single point of failure: if it fails, all three PCs lose connectivity. Mitigations are a redundant second switch, a pre-configured spare, and monitoring that alerts when a device goes down.

**Troubleshooting order.** When a ping times out, check the physical link first (link light or green dot), then check that both devices are in the same network with the correct IP address and mask.

## Screenshots

![Figure 1](images/fig1.png)

*Figure 1: Packet Tracer topology. The Doctor, Nurse and Reception PCs each connect to Switch1 (star topology).*

![Figure 2](images/fig2.png)

*Figure 2: Switch CLI. show mac address-table is empty before any traffic, then lists three DYNAMIC entries on Fa0/1, Fa0/2 and Fa0/3 after the pings.*

![Figure 3](images/fig3.png)

*Figure 3: Nurse's PC command prompt. ipconfig shows 192.168.10.13, mask 255.255.255.0 and no default gateway. Pings to 192.168.10.11 and 192.168.10.12 get replies with 0% loss.*
