# OSPF Multi-Branch Network – Head Office & Branch Connectivity

## Project Overview

This project demonstrates a multi-branch enterprise network designed and configured in **Cisco Packet Tracer**.

The network consists of one Head Office located in Lahore and two remote branch offices connected through WAN links. OSPF (Open Shortest Path First) is implemented as the dynamic routing protocol to provide communication between all three locations.

## Network Topology

The network includes:

- **Head Office:** Lahore
- **Branch Office 1:** Branch 1
- **Branch Office 2:** Branch 2

### Network Architecture

| Location | Network Address |
|---|---|
| Head Office Lahore | 192.168.10.0/24 |
| Branch Office 1 | 192.168.20.0/24 |
| Branch Office 2 | 192.168.30.0/24 |

## Technologies & Devices Used

- Cisco Packet Tracer
- Cisco 2811 Routers
- Cisco 2960 Switches
- End Devices (PCs)
- Central Server
- Serial WAN Connections
- OSPF Dynamic Routing Protocol
- IPv4 Addressing and Subnetting

## Routing Protocol

**OSPF (Open Shortest Path First)**

OSPF is configured to enable dynamic routing between the Head Office and both branch offices.

Key configurations include:

- OSPF process configuration
- Router-to-router WAN connectivity
- OSPF neighbor adjacency
- Dynamic route advertisement
- Inter-branch communication

## Configuration & Verification

The following commands were used to configure and verify the network:

```cisco
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show controllers serial
ping
traceroute
```

## Testing & Results

The following connectivity tests were performed:

- Verified WAN connectivity between routers.
- Verified OSPF neighbor relationships.
- Checked dynamically learned routes.
- Tested communication between different branch networks.
- Successfully tested connectivity to a remote branch PC.

## Project Objectives

1. Design a multi-branch enterprise network.
2. Establish WAN connectivity between three locations.
3. Configure OSPF for dynamic routing.
4. Enable communication between Head Office and branch networks.
5. Practice real-world CCNA routing and troubleshooting.

## Conclusion

This project demonstrates practical knowledge of Cisco router configuration, WAN connectivity, IPv4 addressing, OSPF dynamic routing, and multi-branch network communication.

**Protocol Used:** OSPF  
**Platform:** Cisco Packet Tracer  
**Project Level:** CCNA

---

**Author:** Shah Fahad  
**GitHub:** https://github.com/shahfadbaloch045-art
