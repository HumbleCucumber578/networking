# VLAN Practice v0.1: izolace oddělení na jednom přepínači

[English](README.md) | **Čeština**

Laboratorní úloha v Cisco Packet Tracer: jedna plochá síť je pomocí VLAN rozdělena na tři vzájemně izolovaná oddělení na jediném přepínači Catalyst 2960.

## Cíl

Kancelář má tři oddělení: **Účetnictví** (accounting), **ICT** a **Audit**. Každé oddělení má dva počítače. Všech šest zařízení je připojeno do stejného přepínače, ale komunikovat smějí jen v rámci svého oddělení. Provoz mezi odděleními musí být zablokován na 2. vrstvě (L2).

## Topologie

Zdroj schématu: [`topology.mmd`](topology.mmd)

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

<!-- Volitelně: přidejte snímek obrazovky z Packet Traceru jako topology.png a odkomentujte:
![Topologie](topology.png)
-->

## Adresace a přiřazení portů

| VLAN | Název      | Port přepínače | Zařízení | IP adresa   | Maska         |
|------|------------|----------------|----------|-------------|---------------|
| 2    | accounting | Fa0/1          | PC1      | 192.168.0.2 | 255.255.255.0 |
| 2    | accounting | Fa0/2          | PC0      | 192.168.0.1 | 255.255.255.0 |
| 3    | ICT        | Fa0/3          | Laptop0  | 192.168.0.3 | 255.255.255.0 |
| 3    | ICT        | Fa0/4          | Laptop1  | 192.168.0.4 | 255.255.255.0 |
| 4    | audit      | Fa0/5          | Laptop2  | 192.168.0.5 | 255.255.255.0 |
| 4    | audit      | Fa0/6          | Laptop3  | 192.168.0.6 | 255.255.255.0 |

Všechny kabely jsou měděné, přímé (straight-through). Na zařízeních není nastavena výchozí brána, protože v úloze není router.

> **Poznámka k návrhu:** všechna zařízení jsou záměrně v **jedné** podsíti (192.168.0.0/24). Podle IP adres by spolu mohla komunikovat libovolná dvě zařízení, takže provoz mezi odděleními blokuje pouze oddělení VLAN. Ukazuje to, že VLAN vytvářejí samostatné broadcastové domény na 2. vrstvě: ARP požadavky z jedné VLAN se do jiné nedostanou, a proto ping mezi VLAN selže.

## Konfigurace

Příkazy použité na přepínači:

```
enable
configure terminal

! Hesla pro privilegovaný režim (laboratorní hodnoty)
enable password 1
enable secret 111
! Pokud jsou nastavena obě, má přednost enable secret,
! takže platné heslo je 111

! Vytvoření a pojmenování VLAN
vlan 2
 name accounting
vlan 3
 name ICT
vlan 4
 name audit
exit

! Přiřazení access portů k oddělením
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

! Uložení konfigurace
copy running-config startup-config
```

Na straně zařízení: na každém počítači otevřete **Desktop → IP Configuration** a nastavte statickou IP adresu a masku podle tabulky výše.

Kompletní běžící konfigurace je v souboru [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt).

## Ověření

### Očekávané výsledky pingu

| Odkud → Kam         | Stejná VLAN? | Očekávaný výsledek |
|---------------------|--------------|--------------------|
| PC0 → PC1           | Ano (2)      | ✅ Úspěch          |
| Laptop0 → Laptop1   | Ano (3)      | ✅ Úspěch          |
| Laptop2 → Laptop3   | Ano (4)      | ✅ Úspěch          |
| PC0 → Laptop0       | Ne           | ❌ Timeout         |
| PC1 → Laptop3       | Ne           | ❌ Timeout         |
| Laptop1 → Laptop2   | Ne           | ❌ Timeout         |

Všechny výsledky byly ověřeny v simulaci Packet Tracer.

### Příkazy show

| Příkaz | Co zkontrolovat |
|--------|-----------------|
| `show vlan brief` | VLAN 2, 3 a 4 existují se správnými názvy a porty Fa0/1–6 jsou ve správné VLAN |
| `show interfaces status` | Porty Fa0/1–6 jsou ve stavu `connected` a ukazují VLAN 2/3/4 |
| `show interfaces fa0/1 switchport` | `Administrative Mode: static access` a `Access Mode VLAN: 2 (accounting)` |
| `show mac address-table` | MAC adresa každého zařízení je naučená ve své VLAN |
| `show running-config` | Kompletní konfigurace |

## Řešení problémů

| Příznak | Pravděpodobná příčina | Řešení |
|---------|-----------------------|--------|
| Dvě zařízení ze stejného oddělení si nepingnou | Port je ve špatné VLAN nebo překlep v IP/masce | `show vlan brief`, poté zkontrolovat IP nastavení zařízení |
| Zařízení z různých oddělení si **pingnou** | Porty zůstaly ve VLAN 1 (výchozí) | `show interfaces status`, poté přiřadit pomocí `switchport access vlan X` |
| Po restartu přepínače se ztratilo přiřazení portů | Konfigurace nebyla uložena | `copy running-config startup-config` |
| První ping ukáže 1 ztracený paket | Normální chování: první paket čeká na ARP | Pingnout znovu |

Kontrola přepínače: otevřete Switch0 → CLI → `enable` → heslo `111`.

> Nastaveno je `enable password 1` i `enable secret 111`. IOS vždy použije `enable secret`, pokud existuje, takže heslo `1` **nefunguje**, platí jen `111`. `enable password` se ukládá jako čistý text, zatímco `enable secret` jako MD5 hash, proto se doporučuje `secret`.

## Co jsem se naučil

- Vytvářet a pojmenovávat VLAN na přepínači Cisco
- Konfigurovat access porty a přiřazovat je do VLAN
- Že VLAN oddělují broadcastové domény, takže zařízení v různých VLAN spolu nekomunikují ani ve stejné IP podsíti
- Ověřovat členství ve VLAN pomocí příkazů `show vlan brief` a `show interfaces`

## Další kroky (nápady pro v0.2)

- Každé VLAN přidělit vlastní podsíť (např. 192.168.2.0/24, 192.168.3.0/24, 192.168.4.0/24)
- Přidat směrování mezi VLAN (router-on-a-stick nebo L3 přepínač) s ACL, které určí, která oddělení spolu smějí komunikovat
- Přidat druhý přepínač propojený trunkem 802.1Q
- Zabezpečit přepínač: hostname, hesla na console/VTY, SSH, `shutdown` na nepoužívaných portech a jejich přesun do nepoužívané VLAN

## Nástroje

- Cisco Packet Tracer 9.0
- Cisco Catalyst 2960-24TT (IOS 15.0)

## Soubory

| Soubor | Popis |
|--------|-------|
| `VLAN-practice.pkt` | Soubor úlohy pro Packet Tracer |
| `topology.mmd` | Schéma topologie (Mermaid) |
| `configs/Switch0-running-config.txt` | Běžící konfigurace přepínače |
