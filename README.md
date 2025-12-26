Enterprise Campus Network – GNS3

This project simulates a real-world enterprise campus network using GNS3.
It is designed as a hands-on learning project to demonstrate enterprise
network design principles, redundancy, dynamic routing, and basic automation.

Project Scope
- Headquarters (HQ) campus network
- Two branch offices connected over a simulated WAN
- Layered network design (Core, Distribution, Access)
- Redundancy and high availability
- Dynamic routing using OSPF
- VLAN segmentation and inter-VLAN routing
- Basic network automation

Topology Overview
- Core Layer: Redundant core routers with HSRP
- Distribution Layer: Inter-VLAN routing and policy enforcement
- Access Layer: VLAN-based user access
- Branch Offices: OSPF-connected remote sites
- Services: DHCP and DNS via a Linux server

Technologies Used
- GNS3
- Cisco IOSv / IOSvL2 (images not included)
- OSPF
- VLAN, HSRP, ACL
- Python (Netmiko) for automation

Repository Structure
- gns3-project/   : GNS3 project files
- configs/        : Device configurations
- automation/     : Network automation scripts
- diagrams/       : Network topology diagrams
- tests/          : Validation and test scenarios

Notes
Cisco IOS images are not included in this repository due to licensing
restrictions. You must provide your own compatible images.

Status
Project initialization and physical topology setup in progress.
