# Group Port Configuration with `interface range`

**English** | [Čeština](README.cs.md)

A Cisco Packet Tracer lab that assigns twelve switch ports to two departmental VLANs at once using `interface range` instead of configuring each port separately.

## Goal

An office has two departments: **Accounting** (5 PCs) and **ICT** (7 laptops). All twelve hosts connect to one switch. Each department must sit in its own VLAN, and the ports should be configured in groups rather than one by one.

## Topology

Diagram source: [`topology.mmd`](topology.mmd)

```mermaid
graph TD
    SW["Switch0<br/>Cisco 2960-24TT"]

    subgraph VLAN2["VLAN 2: accounting (Fa0/1–5)"]
        PC0["PC0<br/>192.168.0.1"]
        PC1["PC1<br/>192.168.0.2"]
        PC2["PC2<br/>192.168.0.3"]
        PC3["PC3<br/>192.168.0.4"]
        PC4["PC4<br/>192.168.0.5"]
    end

    subgraph VLAN3["VLAN 3: ICT (Fa0/6–12)"]
        L0["Laptop0<br/>192.168.0.6"]
        L1["Laptop1<br/>192.168.0.7"]
        L2["Laptop2<br/>192.168.0.8"]
        L3["Laptop3<br/>192.168.0.9"]
        L4["Laptop4<br/>192.168.0.10"]
        L5["Laptop5<br/>192.168.0.11"]
        L6["Laptop6<br/>192.168.0.12"]
    end

    SW ---|Fa0/1| PC0
    SW ---|Fa0/2| PC1
    SW ---|Fa0/3| PC2
    SW ---|Fa0/4| PC3
    SW ---|Fa0/5| PC4
    SW ---|Fa0/6| L0
    SW ---|Fa0/7| L1
    SW ---|Fa0/8| L2
    SW ---|Fa0/9| L3
    SW ---|Fa0/10| L4
    SW ---|Fa0/11| L5
    SW ---|Fa0/12| L6

    classDef acc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ict fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef sw fill:#e5e7eb,stroke:#374151,color:#111827
    class PC0,PC1,PC2,PC3,PC4 acc
    class L0,L1,L2,L3,L4,L5,L6 ict
    class SW sw
```

## Addressing and port plan

| VLAN | Name       | Switch ports | Hosts             | IP addresses                  | Mask          |
|------|------------|--------------|-------------------|-------------------------------|---------------|
| 2    | accounting | Fa0/1–5      | PC0–PC4           | 192.168.0.1 – 192.168.0.5     | 255.255.255.0 |
| 3    | ICT        | Fa0/6–12     | Laptop0–Laptop6   | 192.168.0.6 – 192.168.0.12    | 255.255.255.0 |

| Port  | Host    | IP address   | VLAN |
|-------|---------|--------------|------|
| Fa0/1 | PC0     | 192.168.0.1  | 2    |
| Fa0/2 | PC1     | 192.168.0.2  | 2    |
| Fa0/3 | PC2     | 192.168.0.3  | 2    |
| Fa0/4 | PC3     | 192.168.0.4  | 2    |
| Fa0/5 | PC4     | 192.168.0.5  | 2    |
| Fa0/6 | Laptop0 | 192.168.0.6  | 3    |
| Fa0/7 | Laptop1 | 192.168.0.7  | 3    |
| Fa0/8 | Laptop2 | 192.168.0.8  | 3    |
| Fa0/9 | Laptop3 | 192.168.0.9  | 3    |
| Fa0/10| Laptop4 | 192.168.0.10 | 3    |
| Fa0/11| Laptop5 | 192.168.0.11 | 3    |
| Fa0/12| Laptop6 | 192.168.0.12 | 3    |

All cables are copper straight-through. There is no router, so no default gateway is set.

> **Design note:** both VLANs share one subnet (192.168.0.0/24) on purpose, so the only thing separating the departments is the VLAN boundary at Layer 2.

## Configuration

Commands used on the switch:

```
enable
configure terminal

! Create and name the VLANs
vlan 2
 name accounting
vlan 3
 name ICT
exit

! Configure a group of ports with one block of commands
interface range FastEthernet0/1 - 5
 switchport mode access
 switchport access vlan 2
exit

interface range FastEthernet0/6 - 12
 switchport mode access
 switchport access vlan 3
end

! Save the configuration
copy running-config startup-config
```

`interface range` applies the same commands to every port in the range. Two blocks configure all twelve ports instead of twelve separate `interface` sections. In `show running-config`, IOS still lists each port individually; the range exists only at configuration time.

Host side: on each host, open **Desktop → IP Configuration** and set the static IP and mask from the table above.

The full running configuration is in [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt).

## Verification

### Expected ping results

| From → To          | Same VLAN? | Expected result |
|--------------------|------------|-----------------|
| PC0 → PC1          | Yes (2)    | ✅ Success      |
| PC0 → PC4          | Yes (2)    | ✅ Success      |
| Laptop0 → Laptop2  | Yes (3)    | ✅ Success      |
| Laptop5 → Laptop4  | Yes (3)    | ✅ Success      |
| PC0 → Laptop0      | No         | ❌ Timeout      |
| PC1 → Laptop2      | No         | ❌ Timeout      |

The test pings are saved in the Packet Tracer scenario inside the `.pkt` file.

### Show commands

| Command | What to check |
|---------|---------------|
| `show vlan brief` | VLAN 2 lists Fa0/1–5, VLAN 3 lists Fa0/6–12 |
| `show interfaces status` | Ports Fa0/1–12 are `connected` and show the right VLAN |
| `show interfaces fa0/6 switchport` | `Administrative Mode: static access` and `Access Mode VLAN: 3 (ICT)` |
| `show running-config` | Full configuration |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| One host can't reach its own department | Port outside the range, or an IP/mask typo | `show vlan brief`, then check host IP settings |
| Hosts in different departments **can** ping | Range typo left ports in VLAN 1 | `show interfaces status`, then reapply `interface range` |
| `% Invalid input` on `interface range` | Missing spaces around the dash | Use `fa0/1 - 5` (with spaces) |
| Port assignments lost after reload | Configuration not saved | `copy running-config startup-config` |

## What I learned

- How to configure many ports at once with `interface range`
- That the range is only a configuration shortcut: the saved config still shows every port separately
- How to split a single switch into departmental VLANs and verify port membership

## Tools

- Cisco Packet Tracer 9.0
- Cisco Catalyst 2960-24TT (IOS 15.0)

## Files

| File | Description |
|------|-------------|
| `group-conf-of-ports.pkt` | Packet Tracer lab file |
| `topology.mmd` | Topology diagram (Mermaid) |
| `configs/Switch0-running-config.txt` | Switch running configuration |
| `README.cs.md` | Czech version of this document |
