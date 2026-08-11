# VLAN and Inter-VLAN Routing Lab

## Overview

This project demonstrates the design and configuration of a small
enterprise network using Cisco Packet Tracer. The network separates
users into three VLANs and uses Router-on-a-Stick to provide
communication between VLANs.

## Objectives

- Create and configure VLANs
- Configure access ports
- Configure an 802.1Q trunk
- Configure Router-on-a-Stick
- Configure IP addressing
- Implement inter-VLAN routing
- Test network connectivity
- Troubleshoot network connectivity issues

## Network Topology

![Network Topology](topology.png)

## Network Design

 VLAN  Department  Network 
---------
 10  ADMIN  192.168.10.024 
 20  IT  192.168.20.024 
 30  GUEST  192.168.30.024 

## Devices

- Cisco 2911 Router
- Cisco 2960 Switch
- 3 PCs
- Cisco Packet Tracer

## Configuration

### Switch

VLANs were created for ADMIN, IT, and GUEST.

Access ports were assigned to their respective VLANs.

The connection between the switch and router was configured as an
802.1Q trunk.

### Router

Router-on-a-Stick was implemented using subinterfaces

- G00.10
- G00.20
- G00.30

Each subinterface was assigned as the default gateway for its VLAN.

## Testing

Connectivity was tested between

- PCs and their default gateways
- PCs in different VLANs
- Router and end devices

## Troubleshooting

During testing, PC1 was unable to communicate with its default gateway.

The issue was identified using

show interfaces status

Fa01 was found to be in a notconnect state.

PC1 was connected to the wrong switch port. After reconnecting PC1
to Fa01, connectivity was restored.

## Skills Demonstrated

- VLAN configuration
- 802.1Q trunking
- Inter-VLAN routing
- IP addressing
- Cisco IOS CLI
- Network troubleshooting
- Connectivity testing
- Network documentation