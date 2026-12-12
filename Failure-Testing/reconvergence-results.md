# OSPF Failure Testing & Recovery

## Project: NetResilience

Two router-link failure scenarios were tested in Cisco Packet Tracer to verify OSPF route recalculation and alternate-path connectivity.

### Test 1 – HO-R1 to DC-R2 Link Failure
- Failed interface: HO-R1 GigabitEthernet0/1
- Action: Interface shutdown.
- Result: Traffic used the alternate path through DC-R3, BR1-R5 and BR1-R4.
- Recovery: Interface restored using `no shutdown`.

### Test 2 – DC-R3 to BR1-R5 Link Failure
- Failed interface: DC-R3 GigabitEthernet0/1
- Action: Interface shutdown.
- Result: Traffic used the alternate path through DC-R2 and BR1-R4.
- Recovery: Interface restored using `no shutdown`.

### Verification
- Traceroute was used to observe the forwarding path.
- OSPF neighbor adjacency was checked after link restoration.
- Network connectivity was tested after recovery.

**Conclusion:** Both failure scenarios demonstrated OSPF's ability to recalculate routes and use an available alternate path in this Packet Tracer network simulation.