---
## 📜 Licencia a Autorstvo
Tento dokument, ako aj v ňom popísaný technický koncept a dizajn, je chránený licenciou **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. 
Znamená to, že tento materiál môžete voľne zdieľať a upravovať, ale **musíte uviesť autora, nesmiete ho použiť na komerčné účely** a akékoľvek vaše úpravy musia byť šírené pod touto istou licenciou.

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

## 🖥️ Fusion 360 Workflow: Postup pre dizajnéra (Ako to vymodelovať)

Na dosiahnutie plynulej aerodynamiky (G2 Curvature) a premenlivej hrúbky steny (aby konce zostali flexibilné, ale stred odolal podtlaku), prosím, nepoužívajte základný nástroj `Shell` ani `Pipe`. Ideálny prístup je vytvoriť vnútorný "vzduch", vonkajšiu "gumu" a odpočítať ich od seba.

### KROK 1: Vodiaca krivka (Centerline Path)
1. Vytvorte `Sketch` a nakreslite trasu prúdenia vzduchu (os).
2. Nakreslite rovné úseky (pre nasúvacie konce a 200 mm predĺženie).
3. Rohy nespojujte bežným zaoblením, ale použite `Fit Point Spline` a aplikujte na ňu väzbu **Curvature** (G2) voči rovným čiaram, ALEBO použite nástroj `Fillet` a v jeho menu prepnite Continuity na **Curvature (G2)**. Polomer ohybu udržujte na cca 45 - 50 mm.

### KROK 2: Vnútorné jadro (Vzduchový tunel)
*Toto bude reprezentovať prúdiaci vzduch (prázdny priestor).*
1. Na začiatku a na konci vodiacej krivky vytvorte konštrukčné roviny (`Plane Along Path`).
2. Nakreslite profily (kružnice) s presnými vnútornými priemermi (napr. 30.5 mm a 33.5 mm).
3. Použite nástroj **Loft**. Ako profily zvoľte nakreslené kružnice a ako `Centerline` (Vodiacu čiaru) zvoľte vašu G2 krivku z Kroku 1.
4. Výsledok: Plné teleso, ktoré má dokonale hladký a aerodynamický tvar. (Teleso zatiaľ skryte).

### KROK 3: Vonkajší plášť (TPU Guma s premenlivou hrúbkou)
*Toto bude samotný materiál adaptéra.*
1. Vytvorte tri konštrukčné roviny (`Plane Along Path`): Na začiatku, v strede zákruty a na konci.
2. Nakreslite 3 nové profily (kružnice):
   - **Začiatok:** Priemer jadra + 5 mm (hrúbka steny 2.5 mm).
   - **Stred zákruty:** Priemer jadra + 10 mm (hrúbka steny zosilnená na 5 mm).
   - **Koniec:** Priemer jadra + 5 mm (hrúbka steny 2.5 mm).
3. Použite znova nástroj **Loft**, spojte tieto 3 profily a opäť použite pôvodnú G2 krivku ako `Centerline`. 
4. Výsledok: Vznikne "napumpované" teleso, ktoré je na koncoch tenké a v strede oblúka plynule zhrubne.

### KROK 4: Finálny rez (Boolean Cut)
1. Zobrazte obe telesá (Jadro aj Plášť).
2. Vyberte nástroj **Combine** (Modify -> Combine).
3. **Target Body:** Zvoľte vonkajší plášť (hrubá guma).
4. **Tool Body:** Zvoľte vnútorné jadro (vzduch).
5. **Operation:** Nastavte na **Cut**.
6. Výsledok: Program presne "vyžerie" vzduchový tunel z gumy. Vznikne dokonalá trubka s konštantným vnútorným prierezom, G2 aerodynamikou a zosilnenou 5 mm stenou presne v mieste, kde hrozí zrútenie podtlakom. 

*Poznámka pre Diel 2 (Ľavácka strana): Postup je identický, len do trasy v Kroku 1 pridáte rovnú 200 mm čiaru a stenu tohto rovného úseku udržíte na hrúbke 5 mm po celej jej dĺžke, aby neprevísala vlastnou váhou.*
