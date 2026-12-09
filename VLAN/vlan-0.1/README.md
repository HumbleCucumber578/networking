# VLAN Practice v0.1: Department Isolation on a Single Switch

**English** | [Čeština](README.cs.md)

A Cisco Packet Tracer lab that splits one flat network into three isolated departments using VLANs on a single Catalyst 2960 switch.

## Goal

An office has three departments: **Accounting**, **ICT** and **Audit**. Each has two hosts. All six hosts plug into the same switch, but hosts may only talk to their own department. Traffic between departments must be blocked at Layer 2.

## Topology

Diagram source: [`topology.mmd`](topology.mmd)

```mermaid
graph TD
    SW["Switch0<br/>Cisco 2960-24TT"]
    subgraph VLAN2["VLAN 2: accounting"]
        PC1["PC1<br/>192.168.0.2"]
        PC0["PC0<br/>192.168.0.1"]
    end
    subgraph VLAN3["VLAN 3: ICT"]
        L0["Laptop0<br/>192.168.0.3"]
        L1["Laptop1<br/>192.168.0.4"]
    end
    subgraph VLAN4["VLAN 4: audit"]
        L2["Laptop2<br/>192.168.0.5"]
        L3["Laptop3<br/>192.168.0.6"]
    end
    SW ---|Fa0/1| PC1
    SW ---|Fa0/2| PC0
    SW ---|Fa0/3| L0
    SW ---|Fa0/4| L1
    SW ---|Fa0/5| L2
    SW ---|Fa0/6| L3
```

<!-- Optional: add a screenshot from Packet Tracer as topology.png and uncomment:
![Topology](topology.png)
-->

## Addressing and port plan

| VLAN | Name       | Switch port | Host    | IP address  | Mask          |
|------|------------|-------------|---------|-------------|---------------|
| 2    | accounting | Fa0/1       | PC1     | 192.168.0.2 | 255.255.255.0 |
| 2    | accounting | Fa0/2       | PC0     | 192.168.0.1 | 255.255.255.0 |
| 3    | ICT        | Fa0/3       | Laptop0 | 192.168.0.3 | 255.255.255.0 |
| 3    | ICT        | Fa0/4       | Laptop1 | 192.168.0.4 | 255.255.255.0 |
| 4    | audit      | Fa0/5       | Laptop2 | 192.168.0.5 | 255.255.255.0 |
| 4    | audit      | Fa0/6       | Laptop3 | 192.168.0.6 | 255.255.255.0 |

All cables are copper straight-through. No default gateway is set on the hosts because there is no router in this lab.

> **Design note:** all hosts share **one** subnet (192.168.0.0/24) on purpose. Their IPs alone would let any two hosts talk, so the only thing blocking inter-department traffic is the VLAN separation. This shows that VLANs create separate broadcast domains at Layer 2: ARP requests from one VLAN never reach another, so cross-VLAN pings fail.

## Configuration

Commands used on the switch:

```
enable
configure terminal

! Privileged EXEC passwords (lab values)
enable password 1
enable secret 111
! When both are set, enable secret takes precedence,
! so the working password is 111

! Create and name the VLANs
vlan 2
 name accounting
vlan 3
 name ICT
vlan 4
 name audit
exit

! Assign access ports to departments
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 2
interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 3
interface range FastEthernet0/5 - 6
 switchport mode access
 switchport access vlan 4
end

! Save the configuration
copy running-config startup-config
```

Host side: on each host, open **Desktop → IP Configuration** and set the static IP and mask from the table above.

The full running configuration is in [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt).

## Verification

### Expected ping results

| From → To                | Same VLAN? | Expected result |
|--------------------------|------------|-----------------|
| PC0 → PC1                | Yes (2)    | ✅ Success      |
| Laptop0 → Laptop1        | Yes (3)    | ✅ Success      |
| Laptop2 → Laptop3        | Yes (4)    | ✅ Success      |
| PC0 → Laptop0            | No         | ❌ Timeout      |
| PC1 → Laptop3            | No         | ❌ Timeout      |
| Laptop1 → Laptop2        | No         | ❌ Timeout      |

All results above were confirmed in Packet Tracer simulation.

### Show commands

| Command | What to check |
|---------|---------------|
| `show vlan brief` | VLANs 2, 3 and 4 exist with the correct names, and Fa0/1–6 are listed under the right VLAN |
| `show interfaces status` | Ports Fa0/1–6 are `connected` and show VLAN 2/3/4 |
| `show interfaces fa0/1 switchport` | `Administrative Mode: static access` and `Access Mode VLAN: 2 (accounting)` |
| `show mac address-table` | Each host's MAC is learned in its own VLAN |
| `show running-config` | Full configuration |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Two hosts in the same department can't ping | A port is in the wrong VLAN, or an IP/mask typo | `show vlan brief`, then check host IP settings |
| Hosts in different departments **can** ping | Ports left in VLAN 1 (the default) | `show interfaces status`, then reassign with `switchport access vlan X` |
| Port assignments lost after switch reload | Configuration not saved | `copy running-config startup-config` |
| First ping shows 1 lost packet | Normal: the first packet waits for ARP resolution | Ping again |

To inspect the switch: open Switch0 → CLI → `enable` → password `111`.

> Both `enable password 1` and `enable secret 111` are configured. IOS always uses `enable secret` when it exists, so `1` will **not** work. Only `111` does. `enable password` is stored in plain text, while `enable secret` is stored as an MD5 hash, which is why `secret` is the recommended option.

## What I learned

- How to create and name VLANs on a Cisco switch
- How to configure access ports and assign them to VLANs
- That VLANs isolate broadcast domains, so hosts in different VLANs cannot reach each other even when they share an IP subnet
- How to verify VLAN membership with `show vlan brief` and `show interfaces` commands

## Next steps (v0.2 ideas)

- Give each VLAN its own subnet (e.g. 192.168.2.0/24, 192.168.3.0/24, 192.168.4.0/24)
- Add inter-VLAN routing (router-on-a-stick or a Layer 3 switch) with ACLs to control which departments may talk
- Add a second switch connected by an 802.1Q trunk
- Harden the switch: hostname, console/VTY passwords, SSH, `shutdown` on unused ports, move them to an unused VLAN

## Tools

- Cisco Packet Tracer 9.0
- Cisco Catalyst 2960-24TT (IOS 15.0)

## Files

| File | Description |
|------|-------------|
| `VLAN-practice.pkt` | Packet Tracer lab file |
| `topology.mmd` | Topology diagram (Mermaid) |
| `README.cs.md` | Czech version of this document |
| `configs/Switch0-running-config.txt` | Switch running configuration |
