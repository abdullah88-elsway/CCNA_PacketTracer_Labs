# SSH and Syslog Lab (Cisco Packet Tracer)

A hands-on lab that secures remote access to a Cisco router with **SSH** and configures **Syslog** logging.

## Topology

![SSH and Syslog topology](assets/SSH,SYSLOG%20TOPOLOGY.png)

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router0 (R0) | Gi0/0 | 10.0.0.1 | 255.255.255.0 |
| Router0 (R0) | Gi0/1 | 1.1.1.1 | 255.255.255.252 |
| Router2 | Gi0/0 | 1.1.1.2 | 255.255.255.252 |

Laptop0 is connected to R0 `Gi0/0`.

## Step 1: Configure Router2 and Static Routing

```
Router(config)# interface gi0/0
Router(config-if)# ip address 1.1.1.2 255.255.255.252
Router(config-if)# no shutdown
```

![Router2 interface configuration](assets/ssh%20r2%20config.png)

At first, Router2 only knows its directly connected network:

![Routing table before the static route](assets/ssh%20router2%20show%20route.png)

Add a static route to the network behind R0:

```
Router(config)# ip route 10.0.0.0 255.255.255.0 1.1.1.1
```

![Routing table after the static route](assets/ssh%20router2%20ip%20route.png)

## Step 2: Configure SSH on R0

```
Router(config)# hostname R0
R0(config)# ip domain-name lab.local
R0(config)# crypto key generate rsa
R0(config)# username abdullah privilege 15 secret <password>
R0(config)# line vty 0 3
R0(config-line)# transport input ssh
R0(config-line)# login local
```

A hostname and a domain name are required before generating the RSA keys.

![RSA key generation and user](assets/router0%20ssh.png)

![VTY lines configuration](assets/ssh1.png)

## Step 3: Test SSH

From Laptop0:

```
C:\> ssh -l abdullah 10.0.0.1
```

![SSH from Laptop0](assets/SSH%20ping%20lab.png)

From Router2:

```
Router# ssh -l abdullah 1.1.1.1
```

![SSH from Router2](assets/r2%20ssh.png)

## Step 4: Configure Syslog

```
R0# show logging
```

![show logging output](assets/syslog%20show%20logging.png)

Set the syslog server address and the trap level:

```
R0(config)# logging 10.0.0.10
R0(config)# logging trap debugging
```

![Trap level configuration](assets/syslog%20trap.png)

**Packet Tracer note:** it does not accept the level number (`logging trap 5` returns `Invalid input`). The level name must be used, such as `debugging`. Real Cisco IOS accepts both numbers and names.

The topology has no syslog server yet, so this lab covers the router configuration only.

## Notes and Improvements

- The RSA key in this lab is 512 bits, so the router enabled **SSH 1.5**. SSH version 2 needs at least 768 bits. Use 2048 (or at least 1024), then run `ip ssh version 2`.
- Use `line vty 0 4` to secure all five default VTY lines.

## Files

- `assets/`: screenshots used in this README
