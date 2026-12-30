# Build Guide

This guide records how the final Cisco Packet Tracer topology for the RIP v2 and OSPF comparison was built and tested.

## 1. Devices

- 3 x Cisco 2911 routers, named R1, R2 and R3
- 2 PCs, named PC1 and PC2

## 2. Cabling

The final topology uses the following connections:

- PC1 to R1 G0/0
- R1 G0/1 to R2 G0/0
- R1 G0/2 to R3 G0/0
- R2 G0/1 to R3 G0/1
- R3 G0/2 to PC2

The finished layout is shown in [screenshots/topology.jpg](../screenshots/topology.jpg).

Ports were chosen manually on each device so that they match the list above.

## 3. PC configuration

PC1:

- IP address: `192.168.10.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`

PC2:

- IP address: `192.168.30.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.30.1`

## 4. Router interfaces

Interfaces were addressed according to [ip-addressing.md](ip-addressing.md) and checked on each router with:

```cisco
show ip interface brief
```

All interfaces used in the topology show `up/up`.

The final R3 interface assignments are:

```text
R3 G0/0 = 10.0.13.2/30    (link to R1)
R3 G0/1 = 10.0.23.2/30    (link to R2)
R3 G0/2 = 192.168.30.1/24 (LAN connection to PC2)
```

## 5. RIP v2

RIP v2 was configured on R1, R2 and R3 using the files in [configs/rip/](../configs/rip/).

It was verified with:

```cisco
show ip route
show ip protocols
```

RIP-learned routes appear with the route code `R`.

## 6. RIP connectivity test

From PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

The normal path uses the direct R1-R3 link:

```text
PC1 -> R1 -> R3 -> PC2
```

Evidence is in [screenshots/rip/](../screenshots/rip/): `rip-ping-success.JPG`, `rip-traceroute-normal.JPG` and `rip-r1-routing-table.jpg`.

The working RIP topology is saved as `packet-tracer/rip-network.pkt`.

## 7. RIP link-failure test

The direct R1-R3 connection uses R1 G0/2. It was disabled on R1:

```cisco
configure terminal
interface gigabitEthernet0/2
shutdown
end
```

The failure was checked with:

```cisco
show ip interface brief
show ip route
```

The test was then repeated from PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

After RIP updated its routing information, the path became:

```text
PC1 -> R1 -> R2 -> R3 -> PC2
```

Evidence: `rip-link-failure.jpg` and `rip-tracert-failover.JPG`.

The link was then restored:

```cisco
configure terminal
interface gigabitEthernet0/2
no shutdown
end
```

The failure-test topology, saved before the link was restored, is `packet-tracer/rip-failure-test.pkt`.

## 8. OSPF version

The OSPF version uses the same topology and addressing. RIP was removed from each router:

```cisco
configure terminal
no router rip
end
```

and the OSPF configurations in [configs/ospf/](../configs/ospf/) were applied.

The working OSPF topology is saved as `packet-tracer/ospf-network.pkt`.

## 9. OSPF verification

OSPF was verified with:

```cisco
show ip route
show ip ospf neighbor
show ip protocols
```

The neighbour relationships reach the `FULL` state, and OSPF-learned routes appear with the route code `O`.

The end-to-end tests from PC1 were repeated:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

Evidence is in [screenshots/ospf/](../screenshots/ospf/): `ospf-neighbors.JPG`, `ospf-r1-routing-tables.JPG`, `ospf-ping-success.JPG` and `ospf-traceroute-normal.JPG`.

## 10. OSPF link-failure test

The direct R1-R3 link was disabled again with the same commands as in the RIP test:

```cisco
configure terminal
interface gigabitEthernet0/2
shutdown
end
```

The result was checked with:

```cisco
show ip route
show ip ospf neighbor
```

and from PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

The alternative path is again:

```text
PC1 -> R1 -> R2 -> R3 -> PC2
```

Evidence: `ospf-link-failure.JPG` and `ospf-tracert-failover.JPG`.

The failure-test topology is saved with R1 G0/2 still shut down, as `packet-tracer/ospf-failure-test.pkt`.

## 11. Results

Observations are recorded in [results/test-plan.md](../results/test-plan.md) and [results/comparison.md](../results/comparison.md).

Only behaviour observed during the Packet Tracer tests is recorded. Convergence times were not measured, so the comparison describes behaviour qualitatively and gives no numerical timings.
