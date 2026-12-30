# RIP v2 vs OSPF - Practical Comparison

This document records the results of practical testing carried out in Cisco Packet Tracer using the same three-router topology for both RIP v2 and OSPF.

## Baseline Connectivity

### RIP v2

After configuring RIP v2 on R1, R2 and R3, end-to-end connectivity was successfully established between PC1 on `192.168.10.0/24` and PC2 on `192.168.30.0/24`.

R1 dynamically learned the remote `192.168.30.0/24` network through RIP. Under normal conditions, traffic used the direct R1-R3 link because this provided the shortest path to the destination network.

The normal path was:

```text
PC1 -> R1 -> R3 -> PC2
```

The RIP route was visible in the routing table using:

```cisco
show ip route
```

RIP-learned routes were identified by the route code `R`.

### OSPF

After replacing RIP with OSPF and placing the relevant networks in area 0, end-to-end connectivity between PC1 and PC2 was again successful.

R1 dynamically learned the `192.168.30.0/24` network through OSPF. Under normal conditions, traffic again used the direct R1-R3 link.

The normal path was:

```text
PC1 -> R1 -> R3 -> PC2
```

The OSPF route was visible using:

```cisco
show ip route
```

OSPF-learned routes were identified by the route code `O`.

The OSPF neighbour relationships were also verified using:

```cisco
show ip ospf neighbor
```

## Link Failure

The resilience test simulated failure of the direct R1-R3 connection by shutting down R1 `GigabitEthernet0/2`.

```cisco
configure terminal
interface gigabitEthernet0/2
shutdown
end
```

This removed the normal direct path between R1 and R3 and forced the routing protocols to use the remaining path through R2.

### RIP v2 observations

When the direct R1-R3 link was disabled, RIP detected that the original route was no longer available.

The first ping from PC1 straight after the shutdown lost all four packets (`Destination host unreachable` from 192.168.10.1). A `tracert` run less than a minute later reached PC2 through R2, and R1 showed the new route as `[120/2] via 10.0.12.2`.

The failover path became:

```text
PC1 -> R1 -> R2 -> R3 -> PC2
```

The exact convergence time was not measured.

### OSPF observations

The same link-failure test was repeated using OSPF.

When R1 `GigabitEthernet0/2` was shut down, the OSPF topology changed and the direct adjacency across the R1-R3 link was lost.

OSPF recalculated the available path and traffic was able to use:

```text
PC1 -> R1 -> R2 -> R3 -> PC2
```

The first ping from PC1 after the shutdown received all four replies. R1 showed the new route as `[110/3] via 10.0.12.2`, only R2 remained in the neighbour table, and `tracert` confirmed forwarding through R2.

The exact convergence time was not measured. In this single run, OSPF had recovered by the first ping and RIP had not.

Restoration of the direct path was not tested for either protocol.

## Comparison

| Area | RIP v2 | OSPF |
|---|---|---|
| Initial configuration | Simpler | More detailed |
| Routing approach | Distance-vector | Link-state |
| Metric | Hop count | Cost |
| Route code | `R` | `O` |
| Neighbour visibility | Limited | Detailed with `show ip ospf neighbor` |
| Normal path | R1 -> R3 | R1 -> R3 |
| Failure path | R1 -> R2 -> R3 | R1 -> R2 -> R3 |
| First ping after failure | 100% loss | 0% loss |
| Practical troubleshooting visibility | Basic routing information | More detailed protocol and neighbour information |

## Conclusion

RIP v2 was easier to configure and provided a straightforward introduction to dynamic routing. OSPF required more configuration, including router IDs, wildcard masks and neighbour relationships, but it also provided more detailed information for verifying and troubleshooting the network.

The link-failure test demonstrated why redundant network paths are useful. When the direct R1-R3 connection was disabled, both routing protocols were able to use the alternative R1-R2-R3 path after updating their routing information. In this lab, OSPF reacted more quickly to the topology change, while RIP took longer to reconverge.
