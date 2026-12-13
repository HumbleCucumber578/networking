# Skupinová konfigurace portů pomocí `interface range`

[English](README.md) | **Čeština**

Laboratorní úloha v Cisco Packet Tracer: dvanáct portů přepínače je přiřazeno do dvou VLAN oddělení najednou pomocí `interface range`, místo aby se každý port konfiguroval zvlášť.

## Cíl

Kancelář má dvě oddělení: **Účetnictví** (accounting, 5 PC) a **ICT** (7 notebooků). Všech dvanáct zařízení je připojeno do jednoho přepínače. Každé oddělení musí být ve své VLAN a porty se mají konfigurovat po skupinách, ne jednotlivě.

## Topologie

Zdroj schématu: [`topology.mmd`](topology.mmd)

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

## Adresace a přiřazení portů

| VLAN | Název      | Porty přepínače | Zařízení         | IP adresy                     | Maska         |
|------|------------|-----------------|------------------|-------------------------------|---------------|
| 2    | accounting | Fa0/1–5         | PC0–PC4          | 192.168.0.1 – 192.168.0.5     | 255.255.255.0 |
| 3    | ICT        | Fa0/6–12        | Laptop0–Laptop6  | 192.168.0.6 – 192.168.0.12    | 255.255.255.0 |

| Port  | Zařízení | IP adresa    | VLAN |
|-------|----------|--------------|------|
| Fa0/1 | PC0      | 192.168.0.1  | 2    |
| Fa0/2 | PC1      | 192.168.0.2  | 2    |
| Fa0/3 | PC2      | 192.168.0.3  | 2    |
| Fa0/4 | PC3      | 192.168.0.4  | 2    |
| Fa0/5 | PC4      | 192.168.0.5  | 2    |
| Fa0/6 | Laptop0  | 192.168.0.6  | 3    |
| Fa0/7 | Laptop1  | 192.168.0.7  | 3    |
| Fa0/8 | Laptop2  | 192.168.0.8  | 3    |
| Fa0/9 | Laptop3  | 192.168.0.9  | 3    |
| Fa0/10| Laptop4  | 192.168.0.10 | 3    |
| Fa0/11| Laptop5  | 192.168.0.11 | 3    |
| Fa0/12| Laptop6  | 192.168.0.12 | 3    |

Všechny kabely jsou měděné, přímé (straight-through). V úloze není router, takže výchozí brána není nastavena.

> **Poznámka k návrhu:** obě VLAN jsou záměrně ve stejné podsíti (192.168.0.0/24), takže oddělení od sebe odděluje pouze hranice VLAN na 2. vrstvě.

## Konfigurace

Příkazy použité na přepínači:

```
enable
configure terminal

! Vytvoření a pojmenování VLAN
vlan 2
 name accounting
vlan 3
 name ICT
exit

! Konfigurace skupiny portů jedním blokem příkazů
interface range FastEthernet0/1 - 5
 switchport mode access
 switchport access vlan 2
exit

interface range FastEthernet0/6 - 12
 switchport mode access
 switchport access vlan 3
end

! Uložení konfigurace
copy running-config startup-config
```

`interface range` použije stejné příkazy na všechny porty v rozsahu. Dva bloky nakonfigurují všech dvanáct portů místo dvanácti samostatných sekcí `interface`. V `show running-config` IOS přesto vypisuje každý port zvlášť; rozsah existuje jen při zadávání konfigurace.

Na straně zařízení: na každém počítači otevřete **Desktop → IP Configuration** a nastavte statickou IP adresu a masku podle tabulky výše.

Kompletní běžící konfigurace je v souboru [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt).

## Ověření

### Očekávané výsledky pingu

| Odkud → Kam        | Stejná VLAN? | Očekávaný výsledek |
|--------------------|--------------|--------------------|
| PC0 → PC1          | Ano (2)      | ✅ Úspěch          |
| PC0 → PC4          | Ano (2)      | ✅ Úspěch          |
| Laptop0 → Laptop2  | Ano (3)      | ✅ Úspěch          |
| Laptop5 → Laptop4  | Ano (3)      | ✅ Úspěch          |
| PC0 → Laptop0      | Ne           | ❌ Timeout         |
| PC1 → Laptop2      | Ne           | ❌ Timeout         |

Testovací pingy jsou uložené ve scénáři Packet Traceru uvnitř souboru `.pkt`.

### Příkazy show

| Příkaz | Co zkontrolovat |
|--------|-----------------|
| `show vlan brief` | VLAN 2 obsahuje Fa0/1–5, VLAN 3 obsahuje Fa0/6–12 |
| `show interfaces status` | Porty Fa0/1–12 jsou `connected` a ukazují správnou VLAN |
| `show interfaces fa0/6 switchport` | `Administrative Mode: static access` a `Access Mode VLAN: 3 (ICT)` |
| `show running-config` | Kompletní konfigurace |

## Řešení problémů

| Příznak | Pravděpodobná příčina | Řešení |
|---------|-----------------------|--------|
| Zařízení se nedostane ke svému oddělení | Port mimo rozsah nebo překlep v IP/masce | `show vlan brief`, poté zkontrolovat IP nastavení |
| Zařízení z různých oddělení si **pingnou** | Překlep v rozsahu nechal porty ve VLAN 1 | `show interfaces status`, poté znovu použít `interface range` |
| `% Invalid input` u `interface range` | Chybí mezery kolem pomlčky | Použít `fa0/1 - 5` (s mezerami) |
| Po restartu se ztratilo přiřazení portů | Konfigurace nebyla uložena | `copy running-config startup-config` |

## Co jsem se naučil

- Konfigurovat mnoho portů najednou pomocí `interface range`
- Že rozsah je jen zkratka při konfiguraci: uložená konfigurace stále ukazuje každý port zvlášť
- Rozdělit jeden přepínač na VLAN oddělení a ověřit členství portů

## Nástroje

- Cisco Packet Tracer 9.0
- Cisco Catalyst 2960-24TT (IOS 15.0)

## Soubory

| Soubor | Popis |
|--------|-------|
| `group-conf-of-ports.pkt` | Soubor úlohy pro Packet Tracer |
| `topology.mmd` | Schéma topologie (Mermaid) |
| `configs/Switch0-running-config.txt` | Běžící konfigurace přepínače |
