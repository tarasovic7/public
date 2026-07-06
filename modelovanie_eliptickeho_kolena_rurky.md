# Projekt: Modulárne odsávanie na brúsku (Kameň)
**Zadanie pre 3D modelovanie a tlač**

Tento dokument slúži ako technická špecifikácia pre vytvorenie 3D modelu a následnú tlač flexibilného, modulárneho adaptéra na odsávanie kamenného prachu. Systém je navrhnutý s ohľadom na vysokofrekvenčné vibrácie, plynulú aerodynamiku prúdenia vzduchu a odolnosť voči extrémnemu podtlaku z priemyselného/popolového vysávača.

## 🛠️ Všeobecné technické požiadavky
- **Materiál:** Flexibilné TPU (tvrdosť 90A, prípadne 95A).
- **Technológia:** FDM (tolerancie sú prispôsobené pre frikčné nasúvanie gumených dielov).
- **Aerodynamika:** Všetky oblúky a zákruty musia mať plynulý rádius (polomer cca 45–50 mm) s **G2 spojitosťou (Curvature)** na zamedzenie odtrhnutia hraničnej vrstvy prúdiaceho vzduchu a vzniku turbulencií.

---

## 📐 Špecifikácia dielov

### DIEL 1: Základné koleno (Zvod priamo dole)
Tento diel slúži ako hlavný adaptér pre praváka (zapája sa medzi brúsku a vysávač).
- **Vstupná strana (nasúva sa na brúsku):** Vnútorný priemer presne **30.5 mm**. Hrúbka steny v tejto časti **2.5 mm** (aby bola guma flexibilná na natiahnutie). Dĺžka tejto rovnej flexi časti cca 25 mm.
- **Telo kolena (Zákruta):** Plynulý aerodynamický oblúk 90° (G2 Curvature). V tejto časti musí byť hrúbka steny plynule zosilnená (loftovaná) na **5 mm**, aby odolala silnému podtlaku z priemyselného vysávača a nevtiahlo ju dovnútra.
- **Výstupná strana (nasúva sa na vysávač):** Vnútorný priemer presne **33.5 mm**. Hrúbka steny opäť zúžená na **2.5 mm**. Dĺžka rovnej flexi časti cca 25 mm.

### DIEL 2: Nadstavec (Predlžovacie rameno 200 mm do strany)
Tento diel slúži na ergonómiu (ľavácka úprava, práca na stene). Nasadí sa na brúsku a na jeho koniec sa nasadí Diel 1.
- **Vstupná strana (nasúva sa na brúsku):** Vnútorný priemer **30.5 mm**. Hrúbka steny **2.5 mm**, dĺžka flexi časti cca 25 mm.
- **Telo (Zákruta + Rovná trubka):** Plynulý oblúk 90°, ktorý okamžite prechádza do rovnej trubky v dĺžke **200 mm**. Celá táto časť (oblúk aj trubka) musí mať konštantne hrubú stenu **5 mm**, aby neprevísala vlastnou váhou.
- **Výstupná strana (Tu sa bude nasúvať Diel 1):** Táto koncová časť musí mať vonkajší priemer presne **31.5 mm** a dĺžku cca **30 mm**, aby mal Diel 1 dostatočnú plochu na pevné uchytenie (frikčný spoj).
- **Aerodynamický detail (Zamedzenie schodu):** Keďže Diel 1 sa nasúva NA tento diel, nesmie vo vnútri vzniknúť zúženie/schod. Na týchto posledných 30 mm sa musí hrubá 5 mm stena zvnútra plynule stenčovať (tzv. internal taper / chamfer). Na úplnom konci (na hrane výstupu) nech je hrúbka steny len cca **0.8 - 1.0 mm**. Vzduch z Dielu 2 tak plynule prejde do stien Dielu 1 bez turbulencií a vzniku bodu pre hromadenie prachu.

Na dosiahnutie plynulej aerodynamiky (G2 Curvature) a premenlivej hrúbky steny (aby konce zostali flexibilné, ale stred odolal podtlaku), prosím, nepoužívajte základný nástroj `Shell` ani `Pipe`. Ideálny prístup je vytvoriť vnútorný "vzduch", vonkajšiu "gumu" a odpočítať ich od seba.

1. **Vodiaca krivka (Centerline):** Nakreslite trasu prúdenia. Rohy nespojujte bežným zaoblením, ale použite `Fit Point Spline` a aplikujte väzbu **Curvature (G2)**, ALEBO použite nástroj `Fillet` s Continuity nastaveným na **Curvature**.
2. **Vnútorné jadro (Vzduch):** Pomocou nástroja `Loft` (po G2 krivke) vytvorte plné teleso s presnými vnútornými priemermi. Bude to reprezentovať prúdiaci vzduch (hladký tunel).
3. **Vonkajší plášť (Guma):** Pomocou nástroja `Loft` vytvorte vonkajšie teleso, ktoré je na začiatku a na konci užšie (hrúbka steny 2.5 mm) a v strede zákruty je plynule zosilnené na hrúbku steny 5 mm.
4. **Finálny rez (Boolean Cut):** Použite nástroj `Combine` -> `Cut`, a odpočítajte vnútorné jadro od vonkajšieho plášťa. Vznikne dokonalá trubka s konštantným vnútorným prierezom a zosilnenou vonkajšou stenou.

## 🖥️ Fusion 360 Workflow: Postup pre dizajnéra (Ako to vymodelovať)

Na dosiahnutie plynulej aerodynamiky (G2 Curvature), premenlivej hrúbky steny a vnútorných nábehov, prosím, nepoužívajte základný nástroj `Shell` ani `Pipe`. Ideálny prístup je vytvoriť vnútorný "vzduch", vonkajšiu "gumu" a odpočítať ich od seba.

### KROK 1: Vodiaca krivka (Centerline Path)
1. Vytvorte `Sketch` a nakreslite trasu prúdenia vzduchu (os).
2. Nakreslite rovné úseky (pre nasúvacie konce a 200 mm predĺženie pri Diele 2).
3. Rohy nespojujte bežným zaoblením, ale použite `Fit Point Spline` a aplikujte na ňu väzbu **Curvature** (G2) voči rovným čiaram, ALEBO použite nástroj `Fillet` a v jeho menu prepnite Continuity na **Curvature (G2)**. Polomer ohybu udržujte na cca 45 - 50 mm.

### KROK 2: Vnútorné jadro (Vzduchový tunel)
*Toto bude reprezentovať prúdiaci vzduch (prázdny priestor).*
1. Na začiatku, v kľúčových bodoch a na konci vodiacej krivky vytvorte konštrukčné roviny (`Plane Along Path`).
2. Nakreslite profily (kružnice) s presnými vnútornými priemermi.
3. **ŠPECIFIKUM PRE DIEL 2 (Internal Taper):** Aby nevznikol aerodynamický schod, jadro sa nesmie na konci zúžiť. Vytvorte rovinu 30 mm pred koncom výstupu (tu bude vnútorný priemer stále konštantný) a na úplnom konci výstupu vytvorte profil, kde sa jadro plynule rozšíri tak, aby z vonkajšej steny zostalo len 0.8 - 1.0 mm materiálu.
4. Použite nástroj **Loft**. Ako profily zvoľte nakreslené kružnice a ako `Centerline` (Vodiacu čiaru) zvoľte vašu G2 krivku z Kroku 1.
5. Výsledok: Plné teleso, ktoré má dokonale hladký a aerodynamický tvar (s lievikovitým rozšírením na konci pri Diele 2). Teleso zatiaľ skryte.

### KROK 3: Vonkajší plášť (TPU Guma s premenlivou hrúbkou)
*Toto bude samotný materiál adaptéra.*
1. Vytvorte konštrukčné roviny (`Plane Along Path`) na rovnakých miestach ako v Kroku 2.
2. Nakreslite nové profily (kružnice):
   - **Začiatky / Konce (Flexi časti):** Priemer jadra + 5 mm (hrúbka steny 2.5 mm).
   - **Stred zákruty / Nosné trubky:** Priemer jadra + 10 mm (hrúbka steny zosilnená na 5 mm).
   - **ŠPECIFIKUM PRE DIEL 2 (Výstup na Diel 1):** Posledných 30 mm vonkajšieho plášťa musí byť konštantný, rovný valec s presným vonkajším priemerom **31.5 mm**.
3. Použite znova nástroj **Loft**, spojte tieto profily a opäť použite pôvodnú G2 krivku ako `Centerline`. 
4. Výsledok: Vznikne "napumpované" teleso, ktoré je na koncoch tenké, v strede oblúka plynule zhrubne, a pri Diele 2 má na konci presný upínací valec.

### KROK 4: Finálny rez (Boolean Cut)
1. Zobrazte obe telesá (Jadro aj Plášť).
2. Vyberte nástroj **Combine** (Modify -> Combine).
3. **Target Body:** Zvoľte vonkajší plášť (hrubá guma).
4. **Tool Body:** Zvoľte vnútorné jadro (vzduch).
5. **Operation:** Nastavte na **Cut**.
6. Výsledok: Program presne "vyžerie" vzduchový tunel z gumy. Vznikne dokonalá trubka s konštantným vnútorným prierezom, G2 aerodynamikou a zosilnenou 5 mm stenou (s vytvoreným plynulým vnútorným stenčením/lievikom na výstupe Dielu 2).


---
## 📜 Licencia a Autorstvo
Tento dokument, ako aj v ňom popísaný technický koncept a dizajn, je chránený licenciou **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. 
Znamená to, že tento materiál môžete voľne zdieľať a upravovať, ale **musíte uviesť autora, nesmiete ho použiť na komerčné účely** (môžte ho použiť ) a akékoľvek vaše úpravy musia byť šírené pod touto istou licenciou.

**✅ Výnimka pre modelárov (Explicit Permission):**
Použitie tohto dokumentu na vytvorenie 3D modelu (či už pre vašu osobnú potrebu, alebo ako služba v rámci platenej zákazky pre autora tohto textu) je úplne bezplatné a legitímne. Nehrozia za to žiadne poplatky ani právny postih. Nekomerčná doložka (NC) slúži výhradne na ochranu pred tým, aby tretia strana tento dizajn sériovo vyrábala a predávala ako svoj vlastný komerčný produkt.

**Autor konceptu a dizajnu:** [Martin Tarasovič]
**Technická textová formulácia:** Gemini (AI Asistent)
**Výhrada TDM:** „Všetky práva týkajúce sa ťaženia textu a dát sú vyhradené v zmysle článku 4 ods. 3 smernice EÚ o autorskom práve na digitálnom jednotnom trhu (2019/790).“

### 🧠 Autorský prínos (Moje originálne myšlienky a riešenia v tomto dizajne):
Tento projekt nie je len obyčajná redukcia, ale premyslený systém. Do dizajnu som navrhol a zakomponoval tieto kľúčové riešenia:
* **Materiálová a rozmerová definícia:** Identifikácia problému s vysokofrekvenčnými vibráciami pri brúsení kameňa a určenie presných tolerancií (31 mm a 34 mm) pre frikčné spojenie s TPU (90A).
* **Modulárna ergonómia (Pravák/Ľavák):** Koncept rozdelenia odsávania na dva samostatné kĺbové diely s 200 mm predlžovacím ramenom pre zabezpečenie pohodlnej manipulácie pri práci na stene.
* **Aerodynamická optimalizácia:** Rozhodnutie nahradiť ostré 90° kolená a lomené 2x45° spoje plynulým vnútorným rádiusom, aby sa zabránilo stratám ťahu pri použití vysávača na popol.
* **Aplikácia tlakovej fyziky:** Použitie princípu klenutých dien (ako pri bojleroch) a eliptickej dráhy pre bezpečné rozloženie konštrukčného napätia.
* **Štrukturálna integrita materiálu:** Zadefinovanie požiadavky na plynule variabilnú hrúbku steny (od 2.5 mm na koncoch po 5 mm v zákrute), čím sa predchádza vzniku koncentrátorov napätia a natrhnutiu TPU pri nasádzaní


## 📜 License and Authorship

This document, as well as the technical concept and design described within, is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. 
This means you are free to share and adapt this material, but **you must give appropriate credit, you may not use the material for commercial purposes**, and any modifications must be distributed under this exact same license.

**✅ Explicit Exemption for 3D Modelers:**
Using this document to create a 3D model (whether for personal use or as a commissioned paid service for the author of this text) is completely free and carries no legal risk. The NonCommercial (NC) clause exists solely to prevent the mass production and retail sale of this design by third parties as their own commercial product.

**Author of the concept and design:** [Martin Tarasovič]
**Technical text formulation:** Gemini (AI Assistant)
TDM-Reservation: "All rights regarding Text and Data Mining reserved under Article 4(3) of EU DSM Directive (2019/790)."

### 🧠 Author's Contribution (My original ideas and solutions in this design):
This project is not just a simple adapter, but a carefully engineered system. I have designed and incorporated the following key solutions:
* **Material and dimensional definition:** Identifying the issue with high-frequency vibrations during stone grinding and determining precise tolerances (31 mm and 34 mm) for a friction fit connection using TPU (90A).
* **Modular ergonomics (Right/Left-handed):** The concept of splitting the extraction system into two separate articulated joints with a 200 mm extension arm to ensure comfortable handling when operating on a wall.
* **Aerodynamic optimization:** The decision to replace sharp 90° elbows and angled 2x45° joints with a continuous internal radius (G2 curvature) to prevent suction loss when using an ash vacuum cleaner.
* **Application of pressure physics:** Utilizing the principle of dished ends (as seen in pressure vessels/boilers) and an elliptical path for the safe distribution of structural stress.
* **Structural integrity of the material:** Defining the requirement for a continuously variable wall thickness (from 2.5 mm at the flexible ends to 5 mm in the curve) via lofting, thereby preventing stress concentration points and TPU tearing during installation.
---
