# Trunk Port: VLANs Across Two Switches

**English** | [Čeština](README.cs.md)

A Cisco Packet Tracer lab that extends two departmental VLANs across two Catalyst 2960 switches connected by an 802.1Q trunk.

## Goal

A building has two floors, each with its own switch. Both **Accounting** and **ICT** have staff on both floors. Users of one department must share a VLAN no matter which floor they sit on, while the two departments stay isolated from each other. One link between the switches carries both VLANs.

## Topology

Diagram source: [`topology.mmd`](topology.mmd)

```mermaid
graph TD
    subgraph F1["Floor 1"]
        SW0["Switch0<br/>Cisco 2960-24TT"]
        PC0["PC0<br/>192.168.0.1<br/>VLAN 2"]
        PC1["PC1<br/>192.168.0.2<br/>VLAN 2"]
        PC2["PC2<br/>192.168.0.3<br/>VLAN 2"]
        L0["Laptop0<br/>192.168.0.4<br/>VLAN 3"]
        L1["Laptop1<br/>192.168.0.5<br/>VLAN 3"]
        L2["Laptop2<br/>192.168.0.6<br/>VLAN 3"]
    end

    subgraph F2["Floor 2"]
        SW1["Switch1<br/>Cisco 2960-24TT"]
        PC3["PC3<br/>192.168.0.7<br/>VLAN 2"]
        PC4["PC4<br/>192.168.0.8<br/>VLAN 2"]
        L3["Laptop3<br/>192.168.0.9<br/>VLAN 3"]
        L4["Laptop4<br/>192.168.0.10<br/>VLAN 3"]
    end

    SW0 ===|"Gi0/1 ⇄ Gi0/1<br/>802.1Q trunk<br/>allowed VLAN 2-3"| SW1

    SW0 ---|Fa0/1| PC0
    SW0 ---|Fa0/2| PC1
    SW0 ---|Fa0/3| PC2
    SW0 ---|Fa0/4| L0
    SW0 ---|Fa0/5| L1
    SW0 ---|Fa0/6| L2

    SW1 ---|Fa0/1| PC3
    SW1 ---|Fa0/2| PC4
    SW1 ---|Fa0/3| L3
    SW1 ---|Fa0/4| L4

    classDef acc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ict fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef sw fill:#e5e7eb,stroke:#374151,color:#111827
    class PC0,PC1,PC2,PC3,PC4 acc
    class L0,L1,L2,L3,L4 ict
    class SW0,SW1 sw
```

## Addressing and port plan

| Switch  | Port  | Host    | IP address   | VLAN | Name       |
|---------|-------|---------|--------------|------|------------|
| Switch0 | Fa0/1 | PC0     | 192.168.0.1  | 2    | accounting |
| Switch0 | Fa0/2 | PC1     | 192.168.0.2  | 2    | accounting |
| Switch0 | Fa0/3 | PC2     | 192.168.0.3  | 2    | accounting |
| Switch0 | Fa0/4 | Laptop0 | 192.168.0.4  | 3    | ICT        |
| Switch0 | Fa0/5 | Laptop1 | 192.168.0.5  | 3    | ICT        |
| Switch0 | Fa0/6 | Laptop2 | 192.168.0.6  | 3    | ICT        |
| Switch1 | Fa0/1 | PC3     | 192.168.0.7  | 2    | accounting |
| Switch1 | Fa0/2 | PC4     | 192.168.0.8  | 2    | accounting |
| Switch1 | Fa0/3 | Laptop3 | 192.168.0.9  | 3    | ICT        |
| Switch1 | Fa0/4 | Laptop4 | 192.168.0.10 | 3    | ICT        |

All hosts use mask 255.255.255.0 and no default gateway (there is no router).

| Link | Cable | Mode | Allowed VLANs |
|------|-------|------|---------------|
| Switch0 Gi0/1 ⇄ Switch1 Gi0/1 | Copper crossover | 802.1Q trunk | 2, 3 |

## Configuration

The same VLANs must exist on **both** switches. On Switch0:

```
enable
configure terminal

vlan 2
 name accounting
vlan 3
 name ICT
exit

interface range FastEthernet0/1 - 3
 switchport mode access
 switchport access vlan 2
exit
interface range FastEthernet0/4 - 6
 switchport mode access
 switchport access vlan 3
exit

! Trunk link to Switch1
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 2-3
end

copy running-config startup-config
```

On Switch1:

```
enable
configure terminal

vlan 2
 name accounting
vlan 3
 name ICT
exit

interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 2
exit
interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 3
exit

! Trunk link to Switch0
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 2-3
end

copy running-config startup-config
```

How the trunk works: an access port belongs to one VLAN, and frames on it carry no tag. A trunk port carries several VLANs over one cable, and each frame gets an **802.1Q tag** with its VLAN number. The receiving switch reads the tag and delivers the frame only to ports in that VLAN. `switchport trunk allowed vlan 2-3` limits the trunk to the VLANs that are actually used.

Full running configurations:
- [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt)
- [`configs/Switch1-running-config.txt`](configs/Switch1-running-config.txt)

## Verification

### Expected ping results

| From → To          | Path                | Same VLAN? | Expected result |
|--------------------|---------------------|------------|-----------------|
| PC0 → PC1          | Switch0 only        | Yes (2)    | ✅ Success      |
| PC3 → PC4          | Switch1 only        | Yes (2)    | ✅ Success      |
| PC0 → PC4          | Across the trunk    | Yes (2)    | ✅ Success      |
| Laptop0 → Laptop4  | Across the trunk    | Yes (3)    | ✅ Success      |
| PC0 → Laptop0      | Switch0 only        | No         | ❌ Timeout      |
| PC1 → Laptop3      | Across the trunk    | No         | ❌ Timeout      |

The test pings are saved in the Packet Tracer scenario inside the `.pkt` file.

### Show commands

| Command | What to check |
|---------|---------------|
| `show interfaces trunk` | Gi0/1 is in mode `on`, status `trunking`, VLANs allowed: `2-3` |
| `show vlan brief` | VLANs 2 and 3 exist on both switches with the same names; Gi0/1 is not listed (trunk ports never are) |
| `show interfaces gi0/1 switchport` | `Administrative Mode: trunk`, `Operational Mode: trunk` |
| `show mac address-table` | MACs of hosts on the other switch are learned on Gi0/1 |
| `show running-config` | Full configuration |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Same VLAN works on one switch but not across the trunk | Trunk is not up, or the VLAN is missing on the other switch | `show interfaces trunk` on both switches; create the VLAN on both |
| `show interfaces trunk` shows nothing | Only one side is set to trunk, or the cable is wrong | Set `switchport mode trunk` on both ends; check the link light |
| A VLAN doesn't pass the trunk | Not in the allowed list | `switchport trunk allowed vlan add X` |
| One host can't ping anyone, even in its VLAN | IP typo (e.g. `192.169.0.2` instead of `192.168.0.2`) | Check **Desktop → IP Configuration** on the host |
| Port assignments lost after reload | Configuration not saved | `copy running-config startup-config` on both switches |

## What I learned

- What a trunk port is and how it differs from an access port
- How 802.1Q tagging lets one cable carry several VLANs between switches
- That every VLAN has to be created on every switch it passes through
- How to restrict a trunk to specific VLANs with `switchport trunk allowed vlan`
- How to verify a trunk with `show interfaces trunk` and `show mac address-table`
- How to find a broken host by checking its IP settings (I found and fixed a typo in PC1's address)

## Tools

- Cisco Packet Tracer 9.0
- 2× Cisco Catalyst 2960-24TT (IOS 15.0)

## Files

| File | Description |
|------|-------------|
| `trunk-port.pkt` | Packet Tracer lab file |
| `topology.mmd` | Topology diagram (Mermaid) |
| `configs/Switch0-running-config.txt` | Switch0 running configuration |
| `configs/Switch1-running-config.txt` | Switch1 running configuration |
| `README.cs.md` | Czech version of this document |
