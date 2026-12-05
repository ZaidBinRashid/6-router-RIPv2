# RIP v2 Lab (6 Routers)

Six routers (R1-R6) connected over serial links. **RIP version 2** is enabled on all routers so every router can learn routes dynamically and ping every other router.
<img width="1579" height="711" alt="topology" src="https://github.com/user-attachments/assets/e5852f3f-9263-4ff2-9ba1-7664738e993c" />

## What is RIP v2?

RIP (Routing Information Protocol) is a **distance-vector** routing protocol. Routers share their routing tables with their neighbors every 30 seconds and choose the path with the fewest **hops** (maximum 15; 16 means unreachable).

RIP v2 improves on RIP v1:
- Sends the **subnet mask** with routes (supports VLSM/CIDR)
- Uses **multicast** (224.0.0.9) instead of broadcast
- Supports **authentication**

## Syntax

```
router rip
 version 2
 no auto-summary
 network <classful-network-address>
```

Example: on R1, enable RIP v2 for its connected networks 1.0.0.0 and 100.0.0.0:

```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
R1(config-router)# network 1.0.0.0
R1(config-router)# network 100.0.0.0
```

- `version 2` turns on RIP v2.
- `no auto-summary` stops summarizing at classful boundaries, so all subnets are advertised correctly.
- `network` lists each directly connected network that should run RIP.

## Verify

```
show ip route rip
show ip protocols
ping <ip-address>
```

## Pros and Cons

| Pros                                    | Cons                                        |
|-----------------------------------------|---------------------------------------------|
| Easy to configure                       | Max 15 hops, not for large networks         |
| Automatic route learning and updates    | Slow convergence                            |
| Supports VLSM, multicast and auth       | Uses hop count only (ignores bandwidth)     |
| Adapts to link failures automatically   | Periodic updates use extra bandwidth        |
