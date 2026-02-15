# Productvisie - 👗 ClosetConnect 
> ### ℹ️ Project Context
> Dit project is ontwikkeld in het kader van de module **Analyse**. Ik volg enkel deze module (geen *Advanced Programming Techniques*). De focus van deze documentatie ligt dan ook volledig op de functionele en conceptuele analyse van het platform.

## 1.1 Productbeschrijving
**ClosetConnect** is een platform waar fashionista’s hun high-end kleding kunnen verhuren aan anderen.

* **Wat?** Een applicatie die het mogelijk maakt om exclusieve kledingstukken te huren en verhuren binnen een community van modeliefhebbers.
* **Voor wie?** Modebewuste mensen die graag willen meegenieten van dure merken, zonder daar direct een fortuin aan uit te geven.
* **Waarom?** Huurders besparen geld en verhuurders verdienen een extra centje bij met hun garderobe.

---

## 1.2 User story mapping
Hieronder zie je de visuele User Story Map van ClosetConnect.
**💡 Tip:** Klik op de afbeelding hieronder om deze in een nieuw tabblad op ware grootte te bekijken zodat de tekst leesbaar is.

[![Story Map ClosetConnect](https://github.com/user-attachments/assets/3e4f2b7e-1ea0-4af2-abf5-c48584925030)](https://github.com/user-attachments/assets/3e4f2b7e-1ea0-4af2-abf5-c48584925030)

### Uitgewerkte User Stories

### User Story 1: Artikelen reserveren
**Als Ella (Huurder)** wil ik een artikel kunnen reserveren via een kalender zodat ik zeker weet dat ik de outfit op de juiste datum heb.

**Acceptatiecriteria:**
* De gebruiker kan alleen data selecteren die nog niet gereserveerd zijn.
* Het systeem berekent automatisch de totaalprijs op basis van de dagprijs $\times$ aantal dagen.
* De reservatie wordt pas opgeslagen als de gebruiker is ingelogd.

### User Story 2: Artikelen uploaden
**Als Marie-Claire (Verhuurder)** wil ik een nieuw artikel kunnen uploaden zodat ik het kan verhuren aan anderen.

**Acceptatiecriteria:**
* Velden voor merk, maat, dagprijs en kleur zijn verplicht.
* Er moet minimaal één foto geüpload worden.
* Na publicatie is het artikel direct zichtbaar op de homepage voor andere gebruikers.

### User Story 3: Artikelen beheren
**Als Aisatou (Admin)** wil ik artikelen kunnen verwijderen zodat ik de kwaliteit en echtheid op het platform kan waarborgen.

**Acceptatiecriteria:**
* De admin kan elk artikel verwijderen dat niet voldoet aan de regels (bijv. namaak).
* Bij verwijdering krijgt de eigenaar (verhuurder) automatisch een bericht.

---

## 1.3 Personas
Beschrijving van de belangrijkste gebruikersgroepen.

### Persona 1: De Verhuurder — Marie-Claire (32 jaar)
* **Profiel:** Marie-Claire werkt als manager voor een modeketen en heeft een passie voor designertassen en jurken. Haar kast zit vol, maar ze heeft zelden tijd om elke outfit te dragen. Ze is nog niet klaar om haar spullen te verkopen, maar vindt het zonde dat ze ongebruikt in de kast hangen.
* **Doel:** Een extra centje bijverdienen met haar collectie om weer nieuwe items te kunnen kopen.
* **Bezorgdheid:** Ze is bang dat haar dure kleren beschadigd terug zullen komen.

---

### Persona 2: De Huurder — Ella (22 jaar)
* **Profiel:** Studente die binnenkort naar het trouwfeest van haar zus gaat. Ze wil er mooi uitzien zonder een fortuin uit te geven aan een jurk die ze maar één keer draagt.
* **Doel:** Voor één avond een luxe outfit dragen die indruk maakt, zonder diep in de schulden te belanden.
* **Bezorgdheid:** Vindt 'fast fashion' niet chic genoeg, maar vindt dure aankopen voor eenmalig gebruik zonde van het geld.

---

### Persona 3: De Beheerder (Admin) — Aisatou (28 jaar)
* **Profiel:** Werkt voor ClosetConnect en houdt overzicht over het platform. Ze heeft oog voor detail en een passie voor fashion.
* **Doel:** Zorgen dat het platform veilig blijft, namaakartikelen weren en conflicten tussen gebruikers oplossen.
* **Bezorgdheid:** Gebruikers die regels overtreden of onduidelijke foto's uploaden, wat zorgt voor extra handmatig werk.