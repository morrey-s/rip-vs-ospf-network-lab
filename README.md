# RIP v2 vs OSPF Network Lab

## Overview

This project is a Cisco Packet Tracer lab comparing RIP v2 and OSPF in the same three-router network.

It was adapted from work completed during my BSc (Hons) Computing and IT (Networking) degree and is presented here as a practical portfolio project focused on configuration, verification, fault testing and troubleshooting.

The lab uses a redundant triangular router topology so that a link can be deliberately disabled and the behaviour of each routing protocol can be observed.

## Objectives

- Build a three-router Cisco Packet Tracer network.
- Configure IPv4 addressing on routers and end devices.
- Configure and verify RIP version 2.
- Configure and verify OSPF area 0.
- Test end-to-end connectivity.
- Inspect routing tables and protocol-specific information.
- Simulate a link failure.
- Confirm that an alternative route is learned and used.
- Compare RIP v2 and OSPF from a practical troubleshooting perspective.

## Technologies Used

- Cisco Packet Tracer
- Cisco 2911 routers
- Cisco IOS
- IPv4
- RIP version 2
- OSPF
- ICMP
- Cisco IOS troubleshooting commands

## Topology

![Packet Tracer topology](screenshots/topology.jpg)

| Link | Network | Connected interfaces |
|---|---|---|
| R1 - R2 | 10.0.12.0/30 | R1 G0/1 - R2 G0/0 |
| R1 - R3 | 10.0.13.0/30 | R1 G0/2 - R3 G0/0 |
| R2 - R3 | 10.0.23.0/30 | R2 G0/1 - R3 G0/1 |
| LAN 1 | 192.168.10.0/24 | PC1 - R1 G0/0 |
| LAN 2 | 192.168.30.0/24 | PC2 - R3 G0/2 |

The direct R1-R3 link is normally the shortest path between the two LANs. During failure testing, that link is disabled so traffic must travel through R2.

## Addressing Plan

| Device | Interface | IP address | Subnet mask | Purpose |
|---|---|---:|---:|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | LAN 1 gateway |
| R1 | G0/1 | 10.0.12.1 | 255.255.255.252 | Link to R2 |
| R1 | G0/2 | 10.0.13.1 | 255.255.255.252 | Link to R3 |
| R2 | G0/0 | 10.0.12.2 | 255.255.255.252 | Link to R1 |
| R2 | G0/1 | 10.0.23.1 | 255.255.255.252 | Link to R3 |
| R3 | G0/0 | 10.0.13.2 | 255.255.255.252 | Link to R1 |
| R3 | G0/1 | 10.0.23.2 | 255.255.255.252 | Link to R2 |
| R3 | G0/2 | 192.168.30.1 | 255.255.255.0 | LAN 2 gateway |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | Test host |
| PC2 | NIC | 192.168.30.10 | 255.255.255.0 | Test host |

Default gateway for PC1: `192.168.10.1`

Default gateway for PC2: `192.168.30.1`

## Repository Structure

```text
rip-vs-ospf-network-lab/
├── README.md
├── docs/
│   ├── build-guide.md
│   └── ip-addressing.md
├── packet-tracer/
│   ├── rip-network.pkt
│   ├── rip-failure-test.pkt
│   ├── ospf-network.pkt
│   └── ospf-failure-test.pkt
├── configs/
│   ├── rip/
│   │   ├── R1.txt
│   │   ├── R2.txt
│   │   └── R3.txt
│   └── ospf/
│       ├── R1.txt
│       ├── R2.txt
│       └── R3.txt
├── screenshots/
│   ├── topology.jpg
│   ├── rip/
│   └── ospf/
└── results/
    ├── comparison.md
    └── test-plan.md
```

- [Build guide](docs/build-guide.md) and [IP addressing](docs/ip-addressing.md)
- [Test plan](results/test-plan.md) and [RIP v2 vs OSPF comparison](results/comparison.md)
- Packet Tracer files in [packet-tracer/](packet-tracer/); screenshots in [screenshots/rip/](screenshots/rip/) and [screenshots/ospf/](screenshots/ospf/)

## RIP v2

The RIP configuration uses version 2 and disables automatic summarisation.

Example:

```cisco
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.10.0
```

Useful verification commands:

```cisco
show ip route
show ip protocols
show ip interface brief
```

RIP-learned routes are identified by `R` in the routing table.

Full device configurations are in `configs/rip/`.

## OSPF

All router-to-router and LAN networks are placed in OSPF area 0.

Example:

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
```

Useful verification commands:

```cisco
show ip route
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
```

OSPF-learned routes are identified by `O` in the routing table.

Full device configurations are in `configs/ospf/`.

## Connectivity Testing

From PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

From PC2:

```text
ping 192.168.10.10
tracert 192.168.10.10
```

Successful tests confirm that the routers are learning remote networks and forwarding traffic correctly.

## Failure Test

The main resilience test disables the direct R1-R3 connection.

On R1:

```cisco
enable
configure terminal
interface gigabitEthernet0/2
shutdown
end
```

Then repeat:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

The routing table should also be checked:

```cisco
show ip route
```

Traffic should eventually use the alternative path:

```text
R1 -> R2 -> R3
```

Restore the interface using:

```cisco
configure terminal
interface gigabitEthernet0/2
no shutdown
end
```

The same test can be performed once with RIP v2 and once with OSPF.

## Troubleshooting Approach

The following commands are used throughout the project:

```cisco
show ip interface brief
show ip route
show running-config
show ip protocols
show ip ospf neighbor
ping
traceroute
```

When connectivity fails, the troubleshooting order is:

1. Check interface status.
2. Check IPv4 addresses and subnet masks.
3. Check end-device default gateways.
4. Check directly connected routes.
5. Check whether dynamic routes have been learned.
6. Check protocol configuration.
7. Check OSPF neighbour relationships where applicable.
8. Use ping and traceroute to locate the failure.

## RIP v2 vs OSPF

| Feature | RIP v2 | OSPF |
|---|---|---|
| Routing approach | Distance-vector | Link-state |
| Metric | Hop count | Cost |
| Maximum hop count | 15 | Not based on a hop-count limit |
| Configuration | Simpler | More detailed |
| Topology awareness | Limited | Builds a link-state database |
| Scalability | Smaller networks | Better suited to larger networks |
| Route code | R | O |

The practical results from the lab are in [results/comparison.md](results/comparison.md) and [results/test-plan.md](results/test-plan.md).

## Skills Demonstrated

- Cisco router configuration
- IPv4 addressing and subnetting
- Dynamic routing
- RIP v2
- OSPF
- Routing-table analysis
- Connectivity testing
- Fault simulation
- Network troubleshooting
- Technical documentation
- Problem solving

## Results Summary

| R1 check | RIP v2 | OSPF |
|---|---|---|
| Route to 192.168.30.0/24, normal | [120/1] via 10.0.13.2 | [110/2] via 10.0.13.2 |
| First ping after shutting R1 G0/2 | 100% loss | 0% loss |
| Route after failover | [120/2] via 10.0.12.2 | [110/3] via 10.0.12.2 |

This is from a single run. Convergence time was not measured.

## Future Improvements

- Measure convergence more precisely.
- Add VLANs and inter-VLAN routing.
- Add DHCP.
- Add ACLs.
- Use `passive-interface` on the LAN-facing interfaces.
- Expand the topology.
- Test multiple OSPF areas.
- Add packet captures or Packet Tracer simulation-mode screenshots.

## Author

**Sam Morrey**

BSc (Hons) Computing and IT (Networking)

Interested in networking, IT support, troubleshooting and cybersecurity.
