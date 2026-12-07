# OSPF Packet Tracer Lab

My practical OSPF learning project using Cisco Packet Tracer. This repository documents what I learned, the configurations in my simulation, and the checks needed to validate routing behaviour.

## What I learned

- OSPF neighbour discovery and adjacency formation
- Loopback interfaces and router ID selection
- Reference bandwidth and interface cost calculations
- Equal-cost routing and load balancing
- Single-area and multi-area OSPF
- Area Border Routers and route summarisation
- Static default routes and OSPF default-route injection
- DR/BDR elections and interface priorities

## Network design

The main topology uses five routers:

| Router | Role |
| --- | --- |
| R1 | Internal router in Area 1 |
| R2 | Area Border Router connecting Areas 0 and 1 |
| R3 | Internal router in Area 0 |
| R4 | Area 0 router with a simulated provider connection |
| R5 | Area Border Router providing an alternative path |

R6–R9 share an Ethernet segment for the DR/BDR exercise.

## Configurations included

I configured the following in my uploaded simulation:

- OSPF process 1 and loopback interfaces on R1–R6.
- A reference bandwidth of 100000 Mbps on routers running OSPF.
- Area 0 and Area 1 assignments across the main topology.
- Manual interface costs for the equal-cost routing exercise.
- Summary routes for `10.0.0.0/16` and `10.1.0.0/16` on R2 and R5.
- A static default route on R4 towards `203.0.113.2`.
- Default-route advertisement using `default-information originate`.
- A passive provider-facing interface on R4.
- OSPF interface priority 100 on R6.

## Repository contents

| Location | Description |
| --- | --- |
| [Learning report](docs/OSPF-Learning-Portfolio.pdf) | Topology, addressing, configuration explanations and learning outcomes |
| [Packet Tracer file](packet-tracer/OSPF-Configuration.pkt) | Uploaded simulation |
| [Device configurations](configs/) | Extracted running and startup configurations |
| [Configuration review](docs/CONFIGURATION-REVIEW.md) | Current status and remaining verification steps |

## How to open the project

1. Download or clone this repository.
2. Open `packet-tracer/OSPF-Configuration.pkt` in Cisco Packet Tracer.
3. The file was saved with Packet Tracer version **9.0.1.0858**.
4. Allow time for routing convergence.
5. Inspect the devices using the commands below.

## Useful verification commands

~~~text
show ip interface brief
show ip ospf
show ip ospf neighbor
show ip ospf interface brief
show ip ospf database summary
show ip protocols
show ip route
show running-config
show startup-config
~~~

## Current project status

The uploaded file contains the main multi-area OSPF configuration.

The DR/BDR exercise is partially configured: R6 has OSPF and interface priority configured, while R7–R9 still need OSPF and loopback configuration.

Running and startup configurations differ on R2–R9. These differences should be reviewed and saved before reloading devices.

The report documents stored configuration and explains expected behaviour. Live neighbour states, installed routes, load balancing and connectivity require verification inside Packet Tracer.

## Tools used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 addressing and subnetting
- OSPFv2

## Source acknowledgement

The training topology and exercise sequence are based on Flackbox’s **20-1 OSPF Configuration Lab Exercise**.

This repository presents my own configuration work and rewritten learning report. The original worksheet and promotional material are not republished.
