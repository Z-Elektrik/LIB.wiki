# Konvencia názvov puzdier

Táto stránka opisuje pravidlá pomenovania puzdier používaných v knižniciach ZElektrik.

Názvy vychádzajú z odporúčaní IPC, ktoré boli rozšírené o ďalšie informácie potrebné pre moderný návrh elektroniky.

IPC normy vznikli v období, keď puzdro predstavovalo najmä návrh medených plôch. Moderné návrhové nástroje však používajú puzdro aj ako nositeľa informácie o:

- mechanickom vyhotovení komponentu,
- spôsobe montáže,
- väzbe na 3D model,
- zdrojových parametrických dátach.
---


## Všeobecné názvoslovie
Názvoslovie každého puzdra vychádza z formátu:

        '<Predpona><Parametre><PrimárnyRozmer>-<PočetVývodov><Hustota>_<VlastnostiNávrhu><SpôsobMontáže>_<Výrobca>'

---

### Predpona puzdra

Určuje základnú kategóriu komponentu prípadne aj podkategóriu daného prvku.

Napríklad: **CAP**C1608, **RES**AH60W768P250D630L, **CONHDR**VF64W254P1200X508Y780H-12N, ...

Zoznam je na stránke [[Základné predpony puzdier]]
---


### Parametre

Parametre sú doplnkové informácie k typom puzdier, špecifické pre každú kategóriu.

Napríklad: Typ puzdra, rozmer vývodov, rozteč vývodov, orientácia (horizontal, vertical), Typ (Male, Female, Genderless), atď...

Napríklad: CAP**C**1608, RES**AH60W768P**250D630L, CONHDR**VF64W254P**1200X508Y780H-12N, ...


**Typ puzdra**

Tokeny: **C, M, P, AE, B, ...**

Chip, Molded, Polarised, Aluminum Electrolytic, Button, ...



**Orientácia vývodov**

Tokeny: **A, R**

Viac: [[Puzdrá ‐ Všeobecná definícia orientácie vývodov]]



**Rozmer vývodov**

Token: **W**

Viac: [[Puzdrá - Všeobecný rozmer vývodov]]



**Rozteč vývodov**

Token: **P**

Viac: [[Puzdrá - Všeobecná rozteč vývodov]]
---



### Primárny rozmer

Tokeny: **X, Y, H, D, L**

Rozmer X a Y, výška, priemer, dĺžka

Primárny rozmer určuje fyzické rozmery tela komponentu bez spájkovacích vývodov.

Napríklad: CAPC**1608**, RESAH60W768P**250D630L**, CONHDRVF64W254P**1200X508Y780H**-12N, ...

Viac: [[Puzdrá - Všeobecný primárny rozmer]]
---


### Počet vývodov

Udáva celkový počet vývodov puzdra, alebo pri symetrických počet radov X počet vývodov v rade (napr. niektoré konektory)

Napríklad: CAPC1608, RESAH60W768P250D630L, CONHDRVF64W254P1200X508Y780H**-12**N, ...

Viac: [[Puzdrá ‐ Všeobecný počet vývodov]]
---


### Hustota

Hustota určuje požadovanú úroveň zhustenia vývodov a spájkovacích plôch vzhľadom na mechanické rozmery komponentu.

Napríklad: CAPC1608, RESAH60W768P250D630L, CONHDRVF64W254P1200X508Y780H-12**N**, ...

Viac: [[Puzdrá ‐ Všeobecná definícia hustoty]]
---


### Vlastnosti Návrhu
---


### SpôsobMontáže
---


### Výrobca



Názvoslovie, ktoré svoje špecifické definície je detailnejšie popísané nižšie.
---
[[Puzdrá ‐ konvencia názvov pre konektory]]