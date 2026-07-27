# Konvencia názvov puzdier

Táto stránka opisuje pravidlá pomenovania puzdier používaných v knižniciach ZElektrik.

Názvy vychádzajú z odporúčaní IPC, ktoré boli rozšírené o ďalšie informácie potrebné pre moderný návrh elektroniky.

IPC normy vznikli v období, keď puzdro predstavovalo najmä návrh medených plôch. Moderné návrhové nástroje však používajú puzdro aj ako nositeľa informácie o:

- mechanickom vyhotovení komponentu,
- spôsobe montáže,
- väzbe na 3D model,
- zdrojových parametrických dátach.

---

# Základná štruktúra názvu



**'<Predpona_Puzdra><Parametre><PrimárnyRozmer>-<PočetVývodov><Hustota>_<VlastnostiNávrhu><SpôsobMontáže>_<Výrobca>'**


Nie všetky časti názvu sú povinné.

Jednotlivé časti sa používajú iba vtedy, ak poskytujú jednoznačnú a užitočnú informáciu o danom puzdre.

Všetky číselné parametre používajú jednotný formát:

**<hodnota><token>**

Príklady:
* _64W_
* _254P_
* _1200D_
* _780H_

kde písmeno za hodnotou určuje význam parametra.

---

# Predpony puzdier

## Konektory

Prefix začína **CON** a pokračuje kategóriou konektora.

| Prefix | Popis kategórie |
|---|---|
| **CONHDR** | PCB pin/socket headers (male/female), breakaway alebo pevné, bez mechanického vedenia alebo polarizácie protikusu (unshrouded).<br>Príklad: _Pin Header, Female Header, Machine Pin Header_ |
| **CONIDC** | IDC box headers (shrouded headers) určené pre ploché káble.<br>Príklad: _IDC Box Header_ |
| **CONB2B** | Konektory určené výhradne na spojenie dvoch PCB.<br>Príklad: _Mezzanine connectors, Board stacking connectors (Samtec, Hirose DF12)_ |
| **CONWTB** | Wire-to-board konektory s vlastným párovacím systémom určené pre krimpované vodiče v plastovom housingu.<br>Príklad: _JST PH, JST XH, Molex PicoBlade, MicroFit_ |
| **CONFFC** | FFC/FPC konektory pre ploché flexibilné káble.<br>Príklad: _FFC, FPC ZIF_ |
| **CONFSTN** | Faston konektory a kontakty. |
| **CONUSB** | USB konektory všetkých štandardov. |
| **CONRJ** | Modulárne telekomunikačné konektory RJxx. |
| **CONJCK** | Audio a DC jack konektory pre zasúvacie cylindrické kontakty.<br>Príklad: _3.5 mm audio jack, DC barrel jack_ |
| **CONRF** | Koaxiálne RF konektory. |
| **CONTERM** | Svorkovnice, kde sa vodič upína priamo skrutkou alebo pružinou.<br>Príklad: _Phoenix Contact, Weidmüller, WAGO PCB Terminal_ |
| **CONDSUB** | D-Sub konektory. |
| **CONCIRC** | Kruhové konektory.<br>Príklad: _XLR, DIN, M8, M12, GX_ |
| **CONCARD** | Konektory pre pamäťové alebo identifikačné karty.<br>Príklad: _SD, microSD, SIM_ |
| **CONPWR** | Špecializované napájacie konektory, ktoré netvoria samostatnú mechanickú rodinu.<br>Príklad: _XT60, Anderson, IEC_ |
| **CONPCB** | Pripojovacie rozhrania vytvorené priamo na DPS bez dodatočne osadeného mechanického prvku. Elektrické a mechanické vlastnosti sú definované geometriou medených plôšok, otvorov, kontaktov alebo hranou DPS.<br>Príklad: _PCIe, M.2, ISA, SO-DIMM, Card Edge_ |

---

## Pravidlo určovania kategórie

Kategória sa určuje podľa **fyzického spôsobu spojenia**, nie podľa elektrickej funkcie.

Príklady:

| Nesprávne | Správne |
|---|---|
| JST napájanie → CONPWR | JST → CONWTB |
| USB-C PD → CONPWR | USB-C → CONUSB |
| Phoenix 2-pin pre 24 V → CONPWR | Phoenix → CONTERM |
| SWD pady → CONHDR | SWD pady → CONPCB |

---

# Parametre

## Parametre konektorov

Parametre nasledujú bez oddeľovačov.

Používajú sa iba vtedy, ak sú pre daný typ konektora relevantné.

---

## Orientácia vývodov
* **H** - horizontálna orientácia
* **V** - vertikálna orientácia


Príklad: _CONHDRVF64W254P..._

Význam: CONHDR
* **V** - vertikálna orientácia
* **F** - female

---


## Typ konektora
* **F** - female (dutinky)
* **M** - male (kolíky)
* **G** - neurčené, resp. hermafroditné

Príklad: _CONHDRVF64W254P..._
---

## Priemer vývodu

Token: **W**

označuje priemer majoritných vývodov.

Používa sa iba pre THD komponenty.

Príklad: _64W_ = vývod s priemerom 0,64 mm.

---


## Rozteč vývodov

Token: **P** označuje pitch (rozteč) majoritných vývodov.

Príklad: _254P_ = rozteč 2,54 mm.

---

# Primárny rozmer konektorov

Primárny rozmer určuje fyzické rozmery tela samotného konektora bez spájkovacích vývodov.

Rozmery sú zapisované ako kombinácia parametrov:

* **<hodnota><token>**


Použité tokeny:

| Token | Význam | Príklad |
|---|---|---|
| **X** | rozmer v osi X | 1250X |
| **Y** | rozmer v osi Y | 508Y |
| **D** | priemer kruhového tela | 1200D |
| **H** | výška komponentu | 780H |
| **L** | dĺžka komponentu | 2500L |

---

## Príklady

### Obdĺžnikové konektory

1250X508Y780H

znamená:
* šírka tela: 12,50 mm
* hĺbka tela: 5,08 mm
* výška tela: 7,80 mm

Príklad kompletného názvu: _CONHDRVF64W254P1250X508Y780H-2x20N_

---

### Kruhové konektory

Kruhové konektory nepoužívajú osové rozmery X/Y.

Používa sa priemer: 1200D a výška alebo dĺžka: 2500H

Príklad: _CONCIRCM254P1200D2500H-8V_


---
# Počet vývodov a hustota

Počet vývodov sa zapisuje spolu s počtom radov (nie pre kruhové, DC, USB a RJ konektory) a hustotou podľa IPC.

Formát: **<PocetRadov>x<PocetVyvodovNaRad><Hustota>**


Príklady:

| Formát | Význam |
|---|---|
| **1x44L** | jeden rad, 44 vývodov, nízka hustota |
| **2x6N** | dva rady, 6 vývodov v každom rade, normálna hustota |
| **2x10M** | dva rady, 10 vývodov v každom rade, vysoká hustota |
| **8N** | 8 vývodov, normálna hustota |

Použité označenie hustoty:

| Token | Význam |
|---|---|
| **L** | Low density |
| **N** | Normal density |
| **M** | Most density |

Počet vývodov preto nepredstavuje celkový počet kontaktov samostatne, ale vždy obsahuje informáciu o počte radov a rozložení kontaktov.






Ďalšie časti názvu:

- vlastnosti návrhu,
- spôsob montáže,
- výrobca

sú popísané v samostatných kapitolách.