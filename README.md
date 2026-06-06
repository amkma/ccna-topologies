# Enterprise Network Engineering & CCNA Implementations
A comprehensive hands-on networking course covering advanced enterprise routing, switching, and security using Cisco Packet Tracer.

## Skills demonstrated
- Network segmentation and IP addressing using Class B subnetting
- Dynamic host configuration via router-based DHCP server deployment
- Dynamic routing implementation using OSPF and EIGRP protocols
- First Hop Redundancy Protocol (FHRP) configuration with HSRP
- Traffic filtering and security enforcement via Standard and Extended ACLs
- IPv4 address conservation using Static NAT, Dynamic NAT, and PAT
- Secure remote device management using SSH and Router Security practices
- Layer 2 network segmentation with VLANs, VTP, and Inter-VLAN routing
- Network loop prevention and link aggregation using STP and EtherChannel
- Layer 2 security hardening with Port Security and DHCP Snooping
- Next-generation IP addressing and routing using IPv6 and OSPFv3
- Wireless network configuration and secure device integration

## Tech stack
Simulation: Cisco Packet Tracer
Routing: OSPF, EIGRP, Static Routing, Inter-VLAN Routing
Switching: STP, VTP, EtherChannel
Redundancy: HSRP
Security: ACL, Port Security, DHCP Snooping
Network Services: DHCP, NAT, PAT, NTP
Administration: SSH, CDP, LLDP

## Project overview
This repository serves as a practical record of comprehensive network engineering exercises, systematically covering CCNA-level concepts. It progresses logically from foundational subnetting and basic router configuration to advanced multi-area routing, robust redundancy protocols, and Layer 2 security hardening. Upon completing these labs, a network engineer can confidently design, configure, and troubleshoot complex, multi-layered enterprise network topologies.

## Course structure
```text
.
├── 001_first_emad.pkt                      # Initialises the foundational network topology and connects basic devices
├── 002_Subnetting_B_Class.pkt              # Implements Class B IP addressing for structured network segmentation
├── 003_Router_01.pkt                       # Configures basic router interfaces to enable cross-network connectivity
├── 003_Router_DHCPd.pkt                    # Deploys a DHCP server directly on a router for automated IP assignment
├── 004_Static_Routing.pkt                  # Establishes manual routing paths to direct traffic between disparate networks
├── 005_Confifgured_Network_Template.pkt    # Creates a reusable baseline template for rapid network topology deployment
├── 006_ EIGRP.pkt                          # Implements the EIGRP dynamic routing protocol for fast-converging networks
├── 007_OSPF.pkt                            # Configures OSPF to route traffic dynamically across multiple network segments
├── 008_OSPF_Broadcast_Multiaccess.pkt      # Optimises OSPF operations in a broadcast multi-access environment
├── 009_Hotel_Topology.pkt                  # Designs a real-world multi-floor hotel network with isolated guest traffic
├── 010_SSH.pkt                             # Secures administrative access to network devices using encrypted SSH sessions
├── 011_HSRP_Redundancy_Protocol.pkt        # Establishes gateway redundancy using HSRP to ensure high availability
├── 012_Access_Control_List_Standard.pkt    # Enforces basic traffic filtering using Standard Access Control Lists
├── 013_ACL_Extended.pkt                    # Implements granular traffic control based on protocols and ports via Extended ACLs
├── 014_Template_For_NAT.pkt                # Sets up a foundational topology specifically prepared for NAT implementations
├── 015_Static_NAT.pkt                      # Maps internal private IPs to public IPs one-to-one using Static NAT
├── 016_Dynamic_NAT.pkt                     # Allocates public IPs from a dynamic pool for internal network access
├── 017_PAT_Port_Address_Translation.pkt    # Multiplexes multiple private IPs to a single public IP using PAT
├── 018_Netwrok_Time_Protocol.pkt           # Synchronises device clocks across the network using NTP
├── 019_Router_Security.pkt                 # Hardens router configurations against common management plane vulnerabilities
├── 020_Backup_and_Restoring.pkt            # Performs vital IOS and configuration backup and restoration procedures
├── 021_VLAN_Start.pkt                      # Segments broadcast domains at Layer 2 using Virtual LANs
├── 022_VLAN_Trunking_Protocol.pkt          # Automates VLAN propagation across multiple switches using VTP
├── 023_VLAN_Types_andwhatnot.pkt           # Configures distinct VLAN roles including voice, data, and native VLANs
├── 024_InterVLAN_RouterOnAStick.pkt        # Routes traffic between VLANs using a single physical router interface
├── 025_InterVLAN_Multilayer_Switch.pkt     # Achieves high-speed Inter-VLAN routing using a Layer 3 switch
├── 026_Port_Security.pkt                   # Restricts switch port access based on authorised MAC addresses
├── 027_STP.pkt                             # Prevents Layer 2 bridging loops using the Spanning Tree Protocol
├── 028_More_STP.pkt                        # Manipulates STP priorities to engineer optimal Layer 2 traffic paths
├── 029_IPvd_01.pkt                         # Configures fundamental IPv6 addressing and basic connectivity
├── 030_IPv6_Routing_OSPF.pkt               # Implements OSPFv3 to route IPv6 traffic across multiple segments
├── 031_Wireless.pkt                        # Integrates wireless access points and secures wireless client communication
├── 032_EtherChannel.pkt                    # Aggregates multiple physical links into a single logical high-bandwidth trunk
├── 033_DHCP_Snooping.pkt                   # Mitigates rogue DHCP server attacks by configuring trusted switch ports
├── 034_CDP_LLDP.pkt                        # Discovers directly connected network devices using CDP and LLDP
├── 035_STP_02.pkt                          # Refines STP configurations for complex multi-switch environments
├── DEPI/
│   ├── 001_VLAN.pkt                        # Reinforces VLAN segmentation and tagging concepts
│   └── 002_VLAN.pkt                        # Explores advanced VLAN configurations and troubleshooting
└── saves/
    ├── 01_Static_Route.pkt                 # Provides an alternative topology for practicing static routing
    ├── 02_ospf.pkt                         # Contains an additional OSPF multi-area practice scenario
    ├── BigOne.pkt                          # Integrates all learned protocols into a massive, comprehensive capstone topology
    └── a7a.pkt                             # Contains experimental scratchpad configurations and testing topologies
```

## Highlights
- **Comprehensive Capstone Topology (`BigOne.pkt`)**: Synthesises routing, switching, and security concepts into a single massive network deployment demonstrating end-to-end integration.
- **Real-World Use Cases (`009_Hotel_Topology.pkt`)**: Models an authentic hospitality network architecture with segmented guest, administration, and services traffic.
- **Advanced Layer 2 Hardening**: Combines DHCP Snooping and Port Security to mitigate common local area network attacks and secure access at the edge.
- **High Availability Design**: Implements HSRP for gateway redundancy alongside EtherChannel link aggregation to eliminate single points of failure in the infrastructure.

