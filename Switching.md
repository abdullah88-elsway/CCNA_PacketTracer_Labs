# Switching Lab: VLANs, STP, Inter-VLAN Routing and HSRP

A hands-on Cisco Packet Tracer lab that builds a small switched network step by step:

1. VLANs and trunking between switches
2. Spanning Tree Protocol (PVST) with a chosen Root Bridge
3. Inter-VLAN routing using Router on a Stick
4. Gateway redundancy using HSRP with a second router

The Packet Tracer file is included as `VLAN.pkt`. All screenshots are in the `assets/` folder.

---

## Topology

![Base topology](assets/topology.png)

| Device | Role |
|---|---|
| Sw1 | Left access switch (Laptop4, Laptop5), later the STP Root Bridge |
| SW2 | Right access switch (Laptop6, Laptop7) |
| Switch5 | Third switch, added to create a loop and demonstrate STP |
| R1 | Primary router, HSRP Active |
| standby | Second router, HSRP Standby |

### Addressing

| Device | VLAN | IP address | Default gateway |
|---|---|---|---|
| Laptop4 | 10 | 10.0.0.2/24 | 10.0.0.4 (HSRP virtual IP) |
| Laptop6 | 10 | 10.0.0.3/24 | 10.0.0.4 |
| Laptop5 | 20 | 20.0.0.2/24 | 20.0.0.4 (HSRP virtual IP) |
| Laptop7 | 20 | 20.0.0.3/24 | 20.0.0.4 |

| Router | Interface | IP address | HSRP group | Priority |
|---|---|---|---|---|
| R1 | g0/0.10 | 10.0.0.1/24 | 10 (virtual IP 10.0.0.4) | 110 |
| R1 | g0/0.20 | 20.0.0.1/24 | 20 (virtual IP 20.0.0.4) | 110 |
| standby | g0/0.10 | 10.0.0.5/24 | 10 (virtual IP 10.0.0.4) | 100 |
| standby | g0/0.20 | 20.0.0.5/24 | 20 (virtual IP 20.0.0.4) | 100 |

---

## Part 1: VLANs and Trunking

Two VLANs are created on both switches. Laptop4 and Laptop6 belong to VLAN 10, Laptop5 and Laptop7 belong to VLAN 20.

### Create the VLANs

Sw1:

![Sw1 VLANs](assets/sw1.png)

SW2:

![SW2 VLANs](assets/sw2.png)

```
vlan 10
exit
vlan 20
exit
```

### Assign the access ports

Sw1:

![Sw1 access ports](assets/sw1%20s2.png)

SW2:

![SW2 access ports](assets/sw2%20s2.png)

```
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
```

### Configure the trunk between the switches

Sw1:

![Sw1 trunk](assets/sw1%20s3.png)

SW2:

![SW2 trunk](assets/sw2%20s3.png)

```
interface fa0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

### Verification

```
show vlan
show interfaces trunk
```

![show vlan](assets/show1.png)

![show interfaces trunk](assets/show2.png)

Laptops in the same VLAN can reach each other:

![Ping inside VLAN 10](assets/ping1.png)

Laptops in different VLANs cannot reach each other yet, because nothing routes between the VLANs:

![Ping between VLANs fails](assets/ping2.png)

---

## Part 2: Spanning Tree Protocol

Switch5 is added and connected to both switches. The three switches now form a triangle, which is a Layer 2 loop.

![Topology with Switch5](assets/topology%20spanning.png)

Cisco switches run PVST by default, so there is one spanning tree instance per VLAN and each VLAN elects its own Root Bridge. That is why the VLAN number is part of the command. STP blocks one port by itself to break the loop; the blocked link is shown with an orange marker on the diagram.

### Make Sw1 the Root Bridge

Priority 0 is the lowest possible value, so Sw1 wins the election in every VLAN listed.

```
spanning-tree vlan 1,10,20 priority 0
```

![Root bridge configuration](assets/config%20spanning.png)

### Verification

```
show spanning-tree
```

![show spanning-tree](assets/show%20spanning.png)

The output shows `This bridge is the root`, and every port on the root bridge is in the Designated role and Forwarding.

---

## Part 3: Inter-VLAN Routing (Router on a Stick)

One router link carries both VLANs as a trunk. The router has one subinterface per VLAN, and each subinterface is the default gateway of its VLAN.

![Topology with router](assets/topology%20router.png)

Router interfaces are shut down by default, so the physical interface must be brought up first. The physical interface gets no IP address; the subinterfaces carry the addresses.

```
interface g0/0
 no shutdown
```

![Bring the interface up](assets/no%20shutdown.png)

```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.0.0.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 20.0.0.1 255.255.255.0
```

`encapsulation dot1Q` has to be entered before `ip address`, and it only works under a subinterface.

![Subinterface for VLAN 10](assets/encap10.png)

![Subinterface for VLAN 20](assets/encap20.png)

The switch port facing the router must be a trunk:

```
interface fa0/5
 switchport mode trunk
```

### Verification

After routing is configured, a laptop in VLAN 10 can reach a laptop in VLAN 20. The TTL of 127 shows the packet passed through one router.

![Ping between VLANs after routing](assets/ping%20after%20routing.png)

---

## Part 4: Gateway Redundancy with HSRP

A single router is a single point of failure. A second router is added on the other switch, and both routers share a virtual IP address that the laptops use as their default gateway. If the Active router fails, the Standby router takes over without any change on the laptops.

![Topology with standby router](assets/topology%20standby.png)

Each router is connected to a different switch, so the loss of one switch or one router does not cut the network. The two routers exchange HSRP hello messages through the VLANs and the trunks, so no direct link between them is needed.

Each router needs its own real IP address. Only the virtual IP is shared. The router with the higher priority becomes Active, and `preempt` lets it take the role back after it recovers.

### R1 (Active, priority 110)

```
interface g0/0.10
 standby 10 ip 10.0.0.4
 standby 10 priority 110
 standby 10 preempt

interface g0/0.20
 standby 20 ip 20.0.0.4
 standby 20 priority 110
 standby 20 preempt
```

![R1 HSRP group 10](assets/R1%20priority10.png)

![R1 HSRP group 20](assets/R1%20priority20.png)

![R1 preempt, groups 10 and 20](assets/new2.png)

### Standby router (priority 100)

The configuration is the same as R1, except for the real IP address and the priority.

```
interface g0/0
 no shutdown

interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.0.0.5 255.255.255.0
 standby 10 ip 10.0.0.4
 standby 10 priority 100
 standby 10 preempt

interface g0/0.20
 encapsulation dot1Q 20
 ip address 20.0.0.5 255.255.255.0
 standby 20 ip 20.0.0.4
 standby 20 priority 100
 standby 20 preempt
```

![Standby HSRP group 10](assets/standby%20priority10.png)

![Standby HSRP group 20](assets/standby%20priority20.png)

![Standby real IP and preempt](assets/new.png)

The switch port facing this router (SW2 `fa0/5`) must also be a trunk.

### Verification

```
show standby brief
```

R1 is Active with priority 110, and the standby router is in the Standby state with priority 100. The `P` column confirms that preempt is configured.

R1:

![show standby brief on R1](assets/standby1.png)

Standby router:

![show standby brief on the standby router](assets/standby2.png)

### Failover test

1. Start a continuous ping from Laptop4 to the virtual IP 10.0.0.4.
2. Shut down `g0/0` on R1.
3. The ping drops for a few seconds and then recovers, and the standby router becomes Active.
4. Bring `g0/0` on R1 back up. R1 takes the Active role again because of `preempt`.

![Ping to the virtual IP while R1 is up](assets/failover1.png)

![After shutting down R1, the standby router is Active](assets/failover2.png)

---

## Key Takeaways

- Cisco switches run PVST by default: one spanning tree per VLAN, so the root is chosen per VLAN.
- The lowest priority wins the Root Bridge election, and the MAC address breaks ties.
- Router interfaces are shut down by default and need `no shutdown`.
- On a Router on a Stick, the physical interface has no IP; each VLAN gets a subinterface with `encapsulation dot1Q` followed by `ip address`.
- Two interfaces on the same router cannot share a subnet, so one trunk link with subinterfaces is used instead of one link per VLAN.
- With HSRP, each router needs its own real IP, only the virtual IP is shared, and the laptops use the virtual IP as their gateway.
- `preempt` lets the higher-priority router reclaim the Active role after a failure.

# Think you
