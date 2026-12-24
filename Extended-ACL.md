# Extended ACL Lab (Cisco Packet Tracer)

A hands-on lab that uses a **named extended ACL** to control which hosts in one network can be reached from another. PC0 and Laptop0 are allowed to reach Laptop1 (`20.0.0.3`), while access to Laptop2 (`20.0.0.4`) is blocked.

## Topology

![Network topology](ASSETS/extended%20acl.png)

- 1 x Cisco 2911 router
- 2 x Cisco 2960-24TT switches
- 1 x PC and 3 x laptops

## IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | Gi0/0 | 10.0.0.1 | 255.0.0.0 | N/A |
| Router0 | Gi0/1 | 20.0.0.1 | 255.0.0.0 | N/A |
| PC0 | NIC | 10.0.0.2 | 255.0.0.0 | 10.0.0.1 |
| Laptop0 | NIC | 10.0.0.3 | 255.0.0.0 | 10.0.0.1 |
| Laptop1 | NIC | 20.0.0.3 | 255.0.0.0 | 20.0.0.1 |
| Laptop2 | NIC | 20.0.0.4 | 255.0.0.0 | 20.0.0.1 |

## Step 1: Configure the Router Interfaces

```
Router(config)# interface gi0/0
Router(config-if)# ip address 10.0.0.1 255.0.0.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gi0/1
Router(config-if)# ip address 20.0.0.1 255.0.0.0
Router(config-if)# no shutdown
```

![Interface configuration](ASSETS/int%20acl%20r1.png)

## Step 2: Test Connectivity Before the ACL

Both `20.0.0.3` and `20.0.0.4` reply. The first request times out, which is normal while ARP resolves the address.

![Ping before applying the ACL](ASSETS/rep%20ping%20acl.png)

## Step 3: Create and Apply the Extended ACL

```
Router(config)# ip access-list extended blocked20.0.0.4
Router(config-ext-nacl)# permit ip host 10.0.0.2 host 20.0.0.3
Router(config-ext-nacl)# permit ip host 10.0.0.3 host 20.0.0.3
Router(config-ext-nacl)# exit
Router(config)# interface gi0/1
Router(config-if)# ip access-group blocked20.0.0.4 out
```

![ACL configuration](ASSETS/acl%20r%20config.png)

## Step 4: Verify the Result

The permitted host `20.0.0.3` still replies with 0% packet loss.

![Ping to the permitted host after applying the ACL](ASSETS/ping20.0.0.3.png)

Pinging `20.0.0.4` now fails, and the router (`10.0.0.1`) replies with **Destination host unreachable**.

![Ping after applying the ACL](ASSETS/acl%20ping.png)

## How It Works

- An **extended ACL** filters by source, destination and protocol.
- Rules are checked from top to bottom, and the first match wins.
- Every ACL ends with an **implicit deny**. There is no explicit `deny` line here: `20.0.0.4` is blocked because no `permit` rule matches it.
- The ACL is applied **outbound** on `Gi0/1`, so it filters traffic leaving the router toward the `20.0.0.0/8` network.

Because of the implicit deny, this ACL blocks **all** other traffic going out of `Gi0/1`, not only traffic to `20.0.0.4`. To block only that host and allow everything else:

```
ip access-list extended blocked20.0.0.4
 deny ip any host 20.0.0.4
 permit ip any any
```

## Useful Verification Commands

```
show access-lists
show ip interface gi0/1
```

#Think you
