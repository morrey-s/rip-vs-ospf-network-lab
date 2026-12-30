# Test Plan

This test plan records the checks performed on both the RIP v2 and OSPF versions of the Cisco Packet Tracer lab.

| Test | RIP v2 result | OSPF result |
|---|---|---|
| Links up in the topology | Pass | Pass |
| PC1 can ping PC2 | Pass (first packet timed out) | Pass |
| PC2 can ping PC1 | Pass | Not run |
| R1 learns `192.168.30.0/24` dynamically | Pass | Pass |
| R1 removes the direct route when G0/2 is shut down | Pass | Pass |
| First ping after the failure | 100% loss | 0% loss |
| Alternative R1-R2-R3 path used | Pass | Pass |
| Direct route returns after restoration | Not tested | Not tested |

## Baseline Verification

Before testing a link failure, the following commands were used to confirm interface state and routing information.

On R1:

```cisco
show ip route
```

For OSPF:

```cisco
show ip ospf neighbor
```

From PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

The normal path between the two LANs was:

```text
PC1 -> R1 -> R3 -> PC2
```

## Failure Procedure

The direct R1-R3 link was disabled on R1:

```cisco
configure terminal
interface gigabitEthernet0/2
shutdown
end
```

The routing table was then checked:

```cisco
show ip route
```

For OSPF:

```cisco
show ip ospf neighbor
```

A new test was performed from PC1:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

After the routing protocol updated, the alternative path was:

```text
PC1 -> R1 -> R2 -> R3 -> PC2
```

This confirmed that the network could continue forwarding traffic using the redundant path.

## RIP v2 Failure Result

The first ping after the failure lost all four packets. RIP then installed a route through R2 with a metric of 2.

The failover traceroute showed the additional hop through R2.

The exact convergence time was not measured, so the test records the result as a successful route change rather than assigning a numerical convergence value.

## OSPF Failure Result

OSPF detected the topology change after the R1-R3 link was disabled.

The direct OSPF neighbour relationship on the failed link was lost, and OSPF recalculated the route using R2.

The failover traceroute confirmed:

```text
R1 -> R2 -> R3
```

The first ping after the failure succeeded with no loss. Exact convergence timing was not measured.

## Recovery Procedure

The direct link can be restored with the commands below. Return to the direct path was not verified in this run.

```cisco
configure terminal
interface gigabitEthernet0/2
no shutdown
end
```

## Overall Result

Both RIP v2 and OSPF successfully provided dynamic routing between the two LANs and both were able to use the redundant R1-R2-R3 path when the direct R1-R3 connection was unavailable.
