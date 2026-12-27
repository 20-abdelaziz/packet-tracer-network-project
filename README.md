# HQ Campus Network – Cisco Packet Tracer

A multi-VLAN headquarters network built in Cisco Packet Tracer 8.2.2: one ISR4331 router, four 2960 switches and ten PCs. It applies the topics practised in my TMG internship networking labs.

## What it uses

- **VLANs and trunks** to separate departments
- **Router-on-a-stick** (802.1Q sub-interfaces) for inter-VLAN routing
- **DHCP** on the router, one pool per user VLAN
- **EtherChannel (LACP)** with three links between HQ and HQ_2
- **Port security** with sticky MAC addresses on every PC port
- **Management VLAN** for the switches

## Topology

![Network topology](images/topology.png)

## Addressing

| VLAN | Name (on HQ) | Network       | Gateway       |
|------|--------------|---------------|---------------|
| 20   | hr_1         | 10.10.20.0/24 | 10.10.20.254  |
| 40   | ALI          | 10.10.40.0/24 | 10.10.40.254  |
| 50   | Security     | 10.10.50.0/24 | 10.10.50.254  |
| 60   | Br           | 10.10.60.0/24 | 10.10.60.254  |
| 70   | Head         | 10.10.70.0/24 | 10.10.70.254  |
| 100  | IT (management) | 10.10.100.0/24 | 10.10.100.254 |

Switch management addresses: HQ `.1`, HQ_2 `.2`, HQ_3 `.3`, HQ_4 `.4` in VLAN 100.

## Improvements over the original lab

1. **Port security** on the ten PC ports: one sticky MAC per port, violation mode `restrict`.
2. **DHCP exclusions**: `.1`–`.10` and the `.254` gateway are never leased, which avoids address conflicts.
3. **HQ_3 trunk fixed**: it allowed only VLAN 20, so VLAN 100 management could not reach the switch. It now allows 20, 40 and 100.
4. **HQ_4 completed**: it had no hostname or management IP.

![Configuration changes](images/config-changes.png)

## Files

- `hq-campus-network.pkt` – the Packet Tracer project
- `configs/` – the configuration of each device as text
- `images/` – the topology diagram and the configuration changes

## Try it

1. Open the `.pkt` file in Packet Tracer 8.2.2 or later and wait for the links to turn green.
2. On any PC, open **Desktop > IP Configuration** and check that it received a DHCP address.
3. Ping a PC in another VLAN, then ping `10.10.100.3` and `10.10.100.4`.
4. Useful commands: `show etherchannel summary`, `show port-security`, `show interfaces trunk`, `show ip dhcp binding`.

> The passwords in this lab are simple placeholders. Do not reuse these configurations on real equipment.
