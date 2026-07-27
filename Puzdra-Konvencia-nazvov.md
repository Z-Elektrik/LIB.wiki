# Konvencia názvov puzdier

Táto stránka opisuje pravidlá pomenovania puzdier používaných v knižniciach ZElektrik.

Názvy vychádzajú z odporúčaní IPC, ktoré boli rozšírené o ďalšie informácie potrebné pre moderný návrh elektroniky.

IPC normy vznikli v období, ked puzdro predstavovalo najmä návrh medených plôch. Moderné návrhové nástroje však používajú puzdro aj ako nositeľa informácie o:

- mechanickom vyhotovení komponentu,
- spôsobe montáže,
- väzbe na 3D model,
- zdrojových parametrických dátach.

## Základná štruktúra názvu
<PredponaPuzdra><Parametre><PrimárnyRozmer><Geometria>-<PocetVývodov><Hustota><VlastnostiNávrhu><SpôsobMontáže>_<Výrobca>


Nie všetky časti názvu sú povinné.

Jednotlivé časti sa používajú iba vtedy, ak poskytujú jednoznačnú a užitočnú informáciu o danom puzdre.

Podrobné vysvetlenie jednotlivých častí je uvedené v samostatných kapitolách.




## Predpony puzdier

### Konektory

Prefix začína "CON" a pokračuje kategóriou konektora

| Prefix | Popis kategórie| 
|---|---|
|CONHDR | PCB pin/socket headers (male/female), breakaway alebo pevné, bez mechanického západkového systému.|
|CONIDC | IDC box headers určené pre ploché káble.|
|CONWTB | PCB konektory určené pre krimpované vodiče v plastovom housingu (Wire-to-Board).|
|CONB2B | Konektory určené výhradne na spojenie dvoch PCB.|
|CONFFC | FFC/FPC konektory pre ploché flexibilné káble.|
|CONFST | Faston konektory a kontakty.|
|CONUSB | USB konektory všetkých štandardov.|
|CONRJ | Modulárne telekomunikačné konektory RJxx.|
|CONJCK | Audio a DC jack konektory.|
|CONRF | Koaxiálne RF konektory.|
|CONTRM | Svorkovnice, kde sa vodič upína priamo skrutkou alebo pružinou.|
|CONDSB | D-Sub konektory.|
|CONCRC | Kruhové konektory (XLR, DIN, M8, M12, GX...).|
|CONCRD | Konektory pre pamäťové alebo identifikačné karty (SD, microSD, SIM...).|
|CONPWR | Napájacie konektory, ktoré nespadajú do iných kategórií (XT60, Anderson, IEC, barrel...).|

## Parametre

### Parametre konektorov

Prvým parametrom je orientácie majoritných vývodov
- H - Horizontálna orientácia
- V - Vertikálna orientácia

Príklad: _CONHDR**V**F64W254P1250X508H780-12V - konektor header s vertikálne orientovanými vývodmi_


Ďalším parametrom je typ konektora 
- F - samica (female) - dutinky
- M - samec (male) - kolíky

Príklad: _CONHDRV**F**64W254P1250X508H780-12V - konektor header s dutinkami_


Nasleduje parameter rozmery vývodu

xxW - označujúce priemer majoritných vývodov (platí len pre THD!)


Ďalším parametrom je 

xxP - označujúce rozteč (Pitch) majoritných vývodov.




### Primárny rozmer konektorov

Primárny rozmer konektora určuje veľkosť tela samotného, bez spájkovacích vývodov (ak sú) v osi X a Y

Príklad: _CONHDRVF64W254P**1250X508**H780-12V - konektor header s veľkosťou tela 12,5 x 5,08mm_