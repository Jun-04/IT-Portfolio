Cisco Network Lab 01

&#x20;VLAN, Trunking and Router-on-a-Stick



Date:\*\* 15 December 2026  

Tool:\*\* Cisco Packet Tracer  

Project Type:\*\* Personal Network Lab



&#x20;1. Objective

Build a small network using two Cisco switches, one router, and four PCs.



The objective was to configure VLANs, trunk links, and inter-VLAN routing using Router-on-a-Stick.



&#x20;2. Network Topology

\- 1 Router (Cisco 2911)

\- 2 Switches (Cisco 2960)

\- 4 PCs



&#x20;3. VLAN Configuration



| VLAN | Name | Network |

|---|---|---|

| 10 | SALES | 192.168.10.0/24 |

| 20 | ADMIN | 192.168.20.0/24 |

| 500 | NATIVE | N/A |



&#x20;4. IP Addressing



| Device | IP Address | Default Gateway |

|---|---|---|

| PC1 | 192.168.10.11 | 192.168.10.1 |

| PC2 | 192.168.20.11 | 192.168.20.1 |

| PC3 | 192.168.10.12 | 192.168.10.1 |

| PC4 | 192.168.20.12 | 192.168.20.1 |



Subnet Mask: 255.255.255.0



&#x20;5. Tasks Completed

\- Created VLAN 10, VLAN 20, and VLAN 500.

\- Configured access ports on SW1 and SW2.

\- Configured 802.1Q trunk links.

\- Set Native VLAN to VLAN 500.

\- Configured allowed VLANs: 10, 20, and 500.

\- Configured router subinterfaces on R1.

\- Assigned IP addresses and default gateways to all PCs.



&#x20;6. Troubleshooting



Problem: PC1 could not communicate with PC4.



Initial connectivity tests:

\- PC1 to 192.168.10.1: Successful

\- PC1 to 192.168.20.1: Failed

\- PC4 to 192.168.20.1: Failed



Investigation:

\- Checked VLAN membership.

\- Checked trunk allowed VLANs.

\- Checked router subinterface status.

\- Inspected PC IP configuration.



Root Cause:

The PCs had an incorrect Default Gateway configuration (0.0.0.0).



Solution:

Configured the correct default gateways:

\- VLAN 10 PCs: 192.168.10.1

\- VLAN 20 PCs: 192.168.20.1



Final Result:

Ping tests succeeded after correcting the default gateway settings.



7\. Verification Commands



```cisco

show vlan brief

show interfaces trunk

show ip interface brief

show running-config

show mac address-table dynamic

```



&#x20;8. Key Learnings

\- Understood the difference between access ports and trunk ports.

\- Learned how 802.1Q tagging works in a trunk connection.

\- Practiced Router-on-a-Stick configuration.

\- Understood the role of a default gateway.

\- Practiced troubleshooting using ping and show commands.



&#x20;9. Next Steps

\- Practice VLAN troubleshooting.

\- Practice trunk configuration troubleshooting.

\- Practice router subinterface troubleshooting.

\- Learn inter-VLAN routing verification in more detail.



Note:

This is a personal lab project, not professional work experience.

