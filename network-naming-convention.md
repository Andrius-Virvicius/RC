# Tinklo įrenginių pavadinimų konvencija

## Fizinės įrangos pavadinimų struktūra

### Bendras formatas
```
[fizinė lokacija]-[paskirtis]-[rolė][klasterio ID]-[įrenginio ID]
```

### Komponentų aprašymas

- **Fizinė lokacija**: Duomenų centro ar vietos identifikatorius (pvz., VDC4)
- **Paskirtis**: Įrenginio funkcijos kategorija (pvz., FABRIC, OOB)
- **Rolė**: Specifinė funkcija tinkle (pvz., LEAF, SPINE, BGW, AGG, ACC)
- **Klasterio ID**: vPC ar kito klasterio numeris (jei taikoma)
- **Įrenginio ID**: Unikalus įrenginio numeris klasteryje ar grupėje

### Pavyzdys su paaiškinimais
```
VDC4-FABRIC-LEAF01-01
│    │      │   │   │
│    │      │   │   └── Pirmas komutatorius vPC klasteryje
│    │      │   └────── vPC klasteris 01
│    │      └────────── Rolė fabrike - LEAF
│    └───────────────── Fabriko komutatorius
└────────────────────── Ketvirtas duomenų centras
```

## Specifinės įrenginių kategorijos

### Fabriko įrenginiai (FABRIC)

#### Border Gateway komutatoriai
- **Formatas**: `VDC4-FABRIC-BGW[klasterio_ID]-[įrenginio_ID]`
- **Pavyzdžiai**:
  - `VDC4-FABRIC-BGW01-01`
  - `VDC4-FABRIC-BGW01-02`

#### LEAF komutatoriai
- **Formatas**: `VDC4-FABRIC-LEAF[klasterio_ID]-[įrenginio_ID]`
- **Pavyzdžiai**:
  - `VDC4-FABRIC-LEAF01-01`
  - `VDC4-FABRIC-LEAF01-02`
  - `VDC4-FABRIC-LEAF02-01`
  - `VDC4-FABRIC-LEAF02-02`
  - `VDC4-FABRIC-LEAF03-01`
  - `VDC4-FABRIC-LEAF03-02`

#### SPINE komutatoriai
- **Formatas**: `VDC4-FABRIC-SPINE[įrenginio_ID]`
- **Pastaba**: SPINE komutatoriai nėra klasterizuojami, todėl klasterio ID praleidžiamas
- **Pavyzdžiai**:
  - `VDC4-FABRIC-SPINE01`
  - `VDC4-FABRIC-SPINE02`

### Out-of-Band (OOB) komutatoriai

#### Agregaciniai komutatoriai
- **Formatas**: `VDC4-OOB-AGG[įrenginio_ID]`
- **Pavyzdys**: `VDC4-OOB-AGG01`

#### Accesiniai komutatoriai
- **Formatas**: `VDC4-OOB-ACC[įrenginio_ID]`
- **Pavyzdžiai**:
  - `VDC4-OOB-ACC01`
  - `VDC4-OOB-ACC02`
  - `VDC4-OOB-ACC03`

## Portų aprašymų (Description) konvencija

### Bendras formatas
```
-[įrenginio_tipas]-[[įrenginio_HW_vardas].[įrenginio_portas]]-[komentaras]
```

### Komponentų aprašymas
- **Įrenginio tipas**: Switch, Server, Router, Firewall ir t.t.
- **Įrenginio HW vardas**: Tikslus įrenginio pavadinimas
- **Įrenginio portas**: Fizinis arba loginis porto identifikatorius
- **Komentaras**: Laisvos formos papildoma informacija (pvz., MNG, DATA)

### Pavyzdžiai

#### Komutatorių tarpusavio sujungimai
**Sujungimas**: VDC4-FABRIC-BGW01-01 Ethernet1/49 ↔ VDC4-FABRIC-SPINE01 Ethernet1/1

**BGW pusėje**:
```
-Switch-[VDC4-FABRIC-SPINE01.Eth1/1]
```

**SPINE pusėje**:
```
-Switch-[VDC4-FABRIC-BGW01-01.Eth1/49]
```

#### Serverių pajungimai
**Serveris**: "esxa bigdata2"

**Fiziniai portai**:
```
-Server-[esxa bigdata2.vmnic4]-MNG
-Server-[esxa bigdata2.vmnic5]-DATA
```

**Agreguotas loginis linkas**:
```
-Server-[esxa bigdata2.LACP]-MNG
```

## Papildomos taisyklės

### Klasterizavimas
- **vPC klasteriai**: Naudojami LEAF ir BGW komutatorių poroms
- **Neklasterizuojami**: SPINE komutatoriai veikia atskirai
- **Numeracija**: Klasterio ID prasideda nuo 01

### Portų numeracija
- **Fiziniai portai**: Naudojamas tikslus gamintojo formato pavadinimas (pvz., Ethernet1/49, Eth1/1)
- **Loginiai portai**: Naudojami standartiniai pavadinimai (pvz., LACP, vPC)

### Komentarų standartai
- **MNG**: Management/valdymo srautas
- **DATA**: Duomenų srautas
- **STOR**: Storage/saugyklos srautas
- **REPL**: Replikacijos srautas

## Naudojimo gairės

1. **Konsistentumas**: Visada laikykitės nustatyto formato
2. **Didžiosios raidės**: Naudokite didžiąsias raides identifikatoriams
3. **Numeracija**: Naudokite dviženklius numerius su pirminiu nuliu (01, 02, 03...)
4. **Dokumentavimas**: Visada dokumentuokite portų aprašymus
5. **Validacija**: Patikrinkite pavadinimų unikalumą prieš diegimą

---

*Dokumentas sukurtas: 2024*  
*Versija: 1.0*