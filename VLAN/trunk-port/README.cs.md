# Trunk port: VLAN přes dva přepínače

[English](README.md) | **Čeština**

Laboratorní úloha v Cisco Packet Tracer: dvě VLAN oddělení jsou rozšířeny přes dva přepínače Catalyst 2960 propojené trunkem 802.1Q.

## Cíl

Budova má dvě patra, každé se svým přepínačem. Účetnictví i ICT mají zaměstnance na obou patrech. Uživatelé jednoho oddělení musí být ve stejné VLAN bez ohledu na patro, ale obě oddělení zůstávají od sebe izolovaná. Jedna linka mezi přepínači přenáší obě VLAN.

## Topologie

Zdroj schématu: [`topology.mmd`](topology.mmd)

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

## Adresace a přiřazení portů

| Přepínač | Port  | Zařízení | IP adresa    | VLAN | Název      |
|----------|-------|----------|--------------|------|------------|
| Switch0  | Fa0/1 | PC0      | 192.168.0.1  | 2    | accounting |
| Switch0  | Fa0/2 | PC1      | 192.168.0.2  | 2    | accounting |
| Switch0  | Fa0/3 | PC2      | 192.168.0.3  | 2    | accounting |
| Switch0  | Fa0/4 | Laptop0  | 192.168.0.4  | 3    | ICT        |
| Switch0  | Fa0/5 | Laptop1  | 192.168.0.5  | 3    | ICT        |
| Switch0  | Fa0/6 | Laptop2  | 192.168.0.6  | 3    | ICT        |
| Switch1  | Fa0/1 | PC3      | 192.168.0.7  | 2    | accounting |
| Switch1  | Fa0/2 | PC4      | 192.168.0.8  | 2    | accounting |
| Switch1  | Fa0/3 | Laptop3  | 192.168.0.9  | 3    | ICT        |
| Switch1  | Fa0/4 | Laptop4  | 192.168.0.10 | 3    | ICT        |

Všechna zařízení používají masku 255.255.255.0 a nemají výchozí bránu (v úloze není router).

| Linka | Kabel | Režim | Povolené VLAN |
|-------|-------|-------|---------------|
| Switch0 Gi0/1 ⇄ Switch1 Gi0/1 | Měděný, křížený (crossover) | Trunk 802.1Q | 2, 3 |

## Konfigurace

Stejné VLAN musí existovat na **obou** přepínačích. Na Switch0:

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

! Trunk ke Switch1
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 2-3
end

copy running-config startup-config
```

Na Switch1:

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

! Trunk ke Switch0
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 2-3
end

copy running-config startup-config
```

Jak trunk funguje: access port patří do jedné VLAN a rámce na něm nemají žádný tag. Trunk port přenáší více VLAN jedním kabelem a každý rámec dostane **tag 802.1Q** s číslem své VLAN. Přijímající přepínač tag přečte a doručí rámec jen na porty v dané VLAN. `switchport trunk allowed vlan 2-3` omezuje trunk jen na VLAN, které se skutečně používají.

Kompletní běžící konfigurace:
- [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt)
- [`configs/Switch1-running-config.txt`](configs/Switch1-running-config.txt)

## Ověření

### Očekávané výsledky pingu

| Odkud → Kam        | Cesta               | Stejná VLAN? | Očekávaný výsledek |
|--------------------|---------------------|--------------|--------------------|
| PC0 → PC1          | Jen Switch0         | Ano (2)      | ✅ Úspěch          |
| PC3 → PC4          | Jen Switch1         | Ano (2)      | ✅ Úspěch          |
| PC0 → PC4          | Přes trunk          | Ano (2)      | ✅ Úspěch          |
| Laptop0 → Laptop4  | Přes trunk          | Ano (3)      | ✅ Úspěch          |
| PC0 → Laptop0      | Jen Switch0         | Ne           | ❌ Timeout         |
| PC1 → Laptop3      | Přes trunk          | Ne           | ❌ Timeout         |

Testovací pingy jsou uložené ve scénáři Packet Traceru uvnitř souboru `.pkt`.

### Příkazy show

| Příkaz | Co zkontrolovat |
|--------|-----------------|
| `show interfaces trunk` | Gi0/1 v režimu `on`, stav `trunking`, povolené VLAN: `2-3` |
| `show vlan brief` | VLAN 2 a 3 existují na obou přepínačích se stejnými názvy; Gi0/1 není uveden (trunk porty se zde nezobrazují) |
| `show interfaces gi0/1 switchport` | `Administrative Mode: trunk`, `Operational Mode: trunk` |
| `show mac address-table` | MAC adresy zařízení z druhého přepínače jsou naučené na Gi0/1 |
| `show running-config` | Kompletní konfigurace |

## Řešení problémů

| Příznak | Pravděpodobná příčina | Řešení |
|---------|-----------------------|--------|
| Stejná VLAN funguje na jednom přepínači, ale ne přes trunk | Trunk neběží nebo VLAN chybí na druhém přepínači | `show interfaces trunk` na obou přepínačích; vytvořit VLAN na obou |
| `show interfaces trunk` nic neukazuje | Trunk je nastaven jen na jedné straně nebo je špatný kabel | `switchport mode trunk` na obou koncích; zkontrolovat stav linky |
| Některá VLAN neprochází trunkem | Není v seznamu povolených | `switchport trunk allowed vlan add X` |
| Jedno zařízení nepingne nikoho, ani ve své VLAN | Překlep v IP (např. `192.169.0.2` místo `192.168.0.2`) | Zkontrolovat **Desktop → IP Configuration** na zařízení |
| Po restartu se ztratilo přiřazení portů | Konfigurace nebyla uložena | `copy running-config startup-config` na obou přepínačích |

## Co jsem se naučil

- Co je trunk port a čím se liší od access portu
- Jak tagování 802.1Q umožňuje přenášet více VLAN jedním kabelem mezi přepínači
- Že každá VLAN musí být vytvořena na každém přepínači, přes který prochází
- Omezit trunk na konkrétní VLAN pomocí `switchport trunk allowed vlan`
- Ověřit trunk pomocí `show interfaces trunk` a `show mac address-table`
- Najít nefunkční zařízení kontrolou jeho IP nastavení (našel jsem a opravil překlep v adrese PC1)

## Nástroje

- Cisco Packet Tracer 9.0
- 2× Cisco Catalyst 2960-24TT (IOS 15.0)

## Soubory

| Soubor | Popis |
|--------|-------|
| `trunk-port.pkt` | Soubor úlohy pro Packet Tracer |
| `topology.mmd` | Schéma topologie (Mermaid) |
| `configs/Switch0-running-config.txt` | Běžící konfigurace Switch0 |
| `configs/Switch1-running-config.txt` | Běžící konfigurace Switch1 |
