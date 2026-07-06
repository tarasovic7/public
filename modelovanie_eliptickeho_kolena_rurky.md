# Projekt: Aerodynamické odsávacie koleno na brúsku (Kameň)
**Zadanie pre 3D modelovanie a tlač**

Tento dokument slúži ako technická špecifikácia pre vytvorenie 3D modelu a následnú tlač flexibilného adaptéra na odsávanie kamenného prachu. Systém je navrhnutý s ohľadom na vysokofrekvenčné vibrácie, plynulú aerodynamiku prúdenia vzduchu a odolnosť voči extrémnemu podtlaku z priemyselného/popolového vysávača.

## 🛠️ Všeobecné technické požiadavky
- **Materiál:** Flexibilné TPU (tvrdosť 90A, prípadne 95A).
- **Technológia:** FDM (tolerancie sú prispôsobené pre frikčné nasúvanie gumených dielov).
- **Aerodynamika:** Oblúk musí mať plynulý rádius (polomer cca 45–50 mm) s **G2 spojitosťou (Curvature)** na zamedzenie odtrhnutia hraničnej vrstvy prúdiaceho vzduchu a vzniku turbulencií.

---

## 📐 Špecifikácia dielu

### Odsávacie koleno (Zvod priamo dole)
Diel sa zapája priamo medzi brúsku a hadicu vysávača.
- **Vstupná strana (nasúva sa na brúsku):** Vnútorný priemer presne **30.5 mm**. Hrúbka steny v tejto časti **2.5 mm** (aby bola guma flexibilná na natiahnutie). Dĺžka tejto rovnej flexi časti cca 25 mm.
- **Telo kolena (Zákruta):** Plynulý aerodynamický oblúk 90° (G2 Curvature). V tejto časti musí byť hrúbka steny plynule zosilnená (loftovaná) na **5 mm**, aby teleso odolalo silnému podtlaku z vysávača a nevtiahlo ju dovnútra.
- **Výstupná strana (nasúva sa na vysávač):** Vnútorný priemer presne **33.5 mm**. Hrúbka steny opäť zúžená na **2.5 mm**. Dĺžka rovnej flexi časti cca 25 mm.

---

## 🖥️ Fusion 360 Workflow: Postup pre dizajnéra (Ako to vymodelovať)

Na dosiahnutie plynulej aerodynamiky (G2 Curvature) a premenlivej hrúbky steny (aby konce zostali flexibilné, ale stred odolal podtlaku), prosím, nepoužívajte základný nástroj `Shell` ani `Pipe`. Najčistejší prístup pre 3D tlač je vytvoriť plné vnútorné jadro ("vzduch"), plný vonkajší plášť ("gumu") a odpočítať ich od seba.

### KROK 1: Vodiaca krivka / Os prúdenia vzduchu (Centerline Path)
*(Klikací postup pre začiatočníkov – najjednoduchšia metóda cez ostrý roh a zaoblenie)*
1. V hornom menu kliknite na **Create Sketch** (Vytvoriť náčrt) a vyberte si zvislú rovinu (napr. pohľad spredu).
2. Aktivujte nástroj Čiara (stlačte klávesu **L**). Nakreslite obyčajné, ostré 90-stupňové "L-ko": potiahnite čiaru kolmo dole (cca 70 mm) a z rovnakého rohového bodu potiahnite druhú čiaru vodorovne do strany (70 mm).
3. V hornom menu v sekcii **Modify** kliknite na nástroj **Fillet** (Zaoblenie).
4. Kliknite myšou presne na ten ostrý vnútorný roh, kde sa tieto dve čiary spájajú.
5. Do políčka pre rozmer zadajte polomer **45 mm** (zatiaľ nestláčajte Enter).
6. **DÔLEŽITÝ KLIK:** V paneli nástroja na pravej strane obrazovky (Fillet Palette) nájdite položku **Continuity** (Spojitosť). Prepnúť ju z predvoleného *Tangent (G1)* na **Curvature (G2)**.
7. Stlačte **Enter** a kliknite na **Finish Sketch**. Fusion 360 oblúk sám matematicky upraví na aerodynamický prechod. Os prúdenia je hotová.

### KROK 2: Vnútorné jadro (Vzduchový tunel)
*Toto bude reprezentovať prúdiaci vzduch (prázdny priestor).*
1. Na začiatku a na konci vašej nakreslenej čiary z Kroku 1 vytvorte konštrukčné roviny (Menu: *Construct -> Plane Along Path*).
2. Na týchto rovinách otvorte nový Sketch a nakreslite kružnice s presnými vnútornými priemermi (**30.5 mm** na vstupe od brúsky a **33.5 mm** na výstupe k vysávaču).
3. V menu *Create* vyberte nástroj **Loft**. Ako profily označte tieto dve kružnice a v okne nástroja v sekcii `Guided Type` prepnite na **Centerline** a kliknite na vašu G2 krivku z Kroku 1.
4. Výsledok: Plné teleso, ktoré má dokonale hladký a aerodynamický tvar. V paneli *Bodies* ho zatiaľ skryte (kliknutím na ikonku oka).

### KROK 3: Vonkajší plášť (TPU Guma s premenlivou hrúbkou)
*Toto bude samotný gumový materiál adaptéra.*
1. Vytvorte tri konštrukčné roviny (*Plane Along Path*): Na úplnom začiatku čiary, presne v strede oblúka a na úplnom konci čiary.
2. Na týchto troch miestach nakreslite 3 nové profily (kružnice):
   - **Začiatok (Vstup brúsky):** Priemer 35.5 mm (vnútorná diera 30.5 mm + stena 2.5 mm z každej strany).
   - **Stred zákruty (Koleno):** Priemer 42 mm (stena zosilnená na 5 mm z každej strany pre odolnosť voči podtlaku).
   - **Koniec (Výstup vysávača):** Priemer 38.5 mm (vnútorná diera 33.5 mm + stena 2.5 mm).
3. Použite znova nástroj **Loft**, označte postupne všetky 3 kružnice a opäť prepnite na `Centerline` a zvoľte vašu G2 krivku.
4. Výsledok: Vznikne plné "napumpované" teleso, ktoré plynule hrubne smerom k zákrute.

### KROK 4: Finálny rez (Boolean Cut)
1. V paneli *Bodies* zviditeľnite obe telesá (Jadro z Kroku 2 aj Plášť z Kroku 3).
2. V hornom menu vyberte nástroj **Combine** (Modify -> Combine).
3. **Target Body:** Kliknite na vonkajší plášť (hrubá guma).
4. **Tool Body:** Kliknite na vnútorné jadro (vzduch).
5. **Operation:** Nastavte na **Cut**. Uistite sa, že nemáte zaškrtnuté *Keep Tools*.
6. Kliknite na **OK**. Program presne "vyžerie" vnútro z plášťa. Vznikne dokonalé koleno s plynulým vnútorným prierezom, G2 aerodynamikou a zosilnenou stenou v oblúku. Model je pripravený na export do STL/STEP pre tlač.

---

## 📜 Licencia a Autorstvo
Tento dokument, ako aj v ňom popísaný technický koncept a dizajn, je chránený licenciou **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. 
Znamená to, že tento materiál môžete voľne zdieľať a upravovať, ale **musíte uviesť autora, nesmiete ho použiť na komerčné účely** a akékoľvek vaše úpravy musia byť šírené pod touto istou licenciou.

**✅ Výnimka pre modelárov (Explicit Permission):**
Použitie tohto dokumentu na vytvorenie 3D modelu (či už pre vašu osobnú potrebu, alebo ako služba v rámci platenej zákazky pre autora tohto textu) je úplne bezplatné a legitímne. Nehrozia za to žiadne poplatky ani právny postih. Nekomerčná doložka (NC) slúži výhradne na ochranu pred tým, aby tretia strana tento dizajn sériovo vyrábala a predávala ako svoj vlastný komerčný produkt.

**Autor konceptu a dizajnu:** [Martin Tarasovič]  
**Technická textová formulácia:** Gemini (AI Asistent)  
**Výhrada TDM:** „Všetky práva týkajúce sa ťaženia textu a dát sú vyhradené v zmysle článku 4 ods. 3 smernice EÚ o autorskom práve na digitálnom jednotnom trhu (2019/790).“

### 🧠 Autorský prínos (Moje originálne myšlienky a riešenia v tomto dizajne):
Do dizajnu tohto adaptéra som navrhol a zakomponoval tieto kľúčové riešenia:
* **Materiálová a rozmerová definícia:** Identifikácia problému s vysokofrekvenčnými vibráciami pri brúsení kameňa a určenie presných tolerancií (30.5 mm a 33.5 mm) pre pevné frikčné nasadenie pomocou TPU.
* **Aerodynamická optimization:** Rozhodnutie nahradiť bežné ostré uhly plynulým vnútorným ohybom (G2 Curvature), aby si slabší vysávač na popol udržal maximálny ťah a prach sa v zákrute neusádzal.
* **Aplikácia tlakovej fyziky:** Použitie princípu klenutých eliptických tvarov na plynulé rozloženie podtlakového konštrukčného napätia.
* **Štrukturálna integrita materiálu:** Zadefinovanie požiadavky na plynule variabilnú hrúbku steny (od 2.5 mm na flexi koncoch po 5 mm v tlaku), čím sa predchádza natrhnutiu materiálu pri nasadzovaní a zrúteniu kolena podtlakom.


## 📜 License and Authorship

This document, as well as the technical concept and design described within, is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. 
This means you are free to share and adapt this material, but **you must give appropriate credit, you may not use the material for commercial purposes**, and any modifications must be distributed under this exact same license.

**✅ Explicit Exemption for 3D Modelers:**
Using this document to create a 3D model (whether for personal use or as a commissioned paid service for the author of this text) is completely free and carries no legal risk. The NonCommercial (NC) clause exists solely to prevent the mass production and retail sale of this design by third parties as their own commercial product.

**Author of the concept and design:** [Martin Tarasovič]  
**Technical text formulation:** Gemini (AI Assistant)  
**TDM-Reservation:** "All rights regarding Text and Data Mining reserved under Article 4(3) of EU DSM Directive (2019/790)."

### 🧠 Author's Contribution (My original ideas and solutions in this design):
I have designed and incorporated the following key solutions into this adapter:
* **Material and dimensional definition:** Identifying the issue with high-frequency vibrations during stone grinding and determining precise tolerances (30.5 mm and 33.5 mm) for a secure friction fit using TPU.
* **Aerodynamic optimization:** The decision to replace sharp angles with a continuous internal curve (G2 curvature) to maintain maximum suction for an ash vacuum and prevent dust accumulation.
* **Application of pressure physics:** Utilizing the principle of dished elliptical shapes for the safe and even distribution of negative pressure stress.
* **Structural integrity of the material:** Defining the requirement for a continuously variable wall thickness (from 2.5 mm at the flexible ends to 5 mm in the curve) via lofting, preventing material tearing during installation and collapse under high suction.
