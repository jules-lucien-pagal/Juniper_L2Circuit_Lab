# Title : 
--- L2Circuit Pseudowire Project Between 2 Sites --- Juniper
#
# Level: Beginner
The objective of this lab is to deploy and configure an L2Circuit Pseudowire between two sites.
#
# Technical Context
* IS-IS is used as the IGP within the MPLS Backbone.
* Within the Backbone, the ge-0/0/* and lo0.0 interfaces are configured for LDP and MPLS.
* IS-IS peering is established through the lo0.0 interfaces of the different PEs within the Backbone.
* IS-IS is used as the IGP between PEs within the Backbone to ensure inter-PE connectivity.
* OSPF is used between the sites (Site 1 and Site 2) to ensure connectivity between CEs.
* Virtual Pseudowire links are established between the PEs (PE1, PE2, PE3, PE4).
* Pseudowires : CE1->PE1->PE2->CE2  || Pseudowires : CE1->PE3->PE4->CE2
#
# Lab Objectives
* LAN and Backbone Routing.
* Configure the L2Circuit protocol on the PE interfaces connected to the CEs.
* Ensure traffic forwarding between sites through the Backbone.
* Verification and Testing.
#
