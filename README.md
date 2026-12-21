# Oudejaarsquiz

Een webapp voor oudejaarsavond. Vooraf vullen gasten **Ranking the Stars** in en op de avond spelen twee teams een **live pubquiz** op hun telefoon. De hosts sturen de presentatie op de tv aan.

- **Website:** GitHub Pages (gratis)
- **Database:** Firebase Firestore (gratis Spark-abonnement), live bijgewerkt
- **Gasten:** hebben geen account nodig. De app logt ze onzichtbaar en anoniem in, zij kiezen alleen hun naam.

## Eenmalig instellen (ongeveer 10 minuten)

### 1. Firebase-project maken
1. Ga naar <https://console.firebase.google.com> en log in met je Google-account.
2. Klik op **Create a project** (of **Add project**). Noem het bijvoorbeeld `oudejaarsquiz`. Google Analytics mag uit.

### 2. Database en anoniem inloggen aanzetten
1. Kies links **Build → Firestore Database → Create database**.
   - Vraagt Firebase om een editie, kies dan **Standard**.
   - Locatie: **eur3 (Europe)**.
   - Kies **Start in production mode**.
2. Open het tabblad **Rules**, vervang alles door de inhoud van [`firestore.rules`](firestore.rules) en klik op **Publish**.
3. Kies links **Build → Authentication → Get started → Sign-in method**, klik op **Anonymous**, zet die **aan** en sla op.

### 3. Web-app koppelen
1. Klik bovenaan links op het tandwiel → **Project settings**.
2. Klik onder *Your apps* op het **`</>`**-icoon (Web). Geef een bijnaam en zet Hosting **niet** aan.
3. Je krijgt een blok `const firebaseConfig = { ... }` te zien. Kopieer wat tussen `{` en `}` staat.
4. Open in deze repository [`firebase-config.js`](firebase-config.js), klik op het potloodje en vervang de lege waarden door die van jou. Klik op **Commit changes**.
   (Je mag het blok ook naar Claude sturen, dan doet Claude dit voor je.)

### 4. Website aanzetten
1. Ga in deze repository naar **Settings → Pages**.
2. Kies bij *Source* **Deploy from a branch**, branch **main**, map **/ (root)** en klik op **Save**.
3. Na een minuutje staat de site op `https://<jouw-gebruikersnaam>.github.io/oudejaarsquiz/`.

### 5. Eerste keer openen
1. Open de site en klik op **Ik ben host**. De pincode is **2027**; die kun je onder Instellingen wijzigen.
2. Klik op **Startinhoud laden**. Dan komen de 12 Ranking the Stars-vragen en 3 voorbeeld-quizvragen erin.
3. Zet onder **Deelnemers** de 12 namen erin, met foto's en teams.
4. Deel de link met de groep.

## Zo gebruik je het
| Wie | Waar | Wat |
|---|---|---|
| Gasten | de link | naam kiezen, per vraag alle 12 mensen ranken en eventueel een grappige opmerking achterlaten |
| Hosts | knop *Ik ben host* (of `#host` achter de link) | deelnemers, foto's en teams, vragen beheren, inzendingen bekijken, deadline, pincode |
| TV | `#tv` achter de link, op de laptop aan de tv | presentatie; doorklikken met pijltjes, spatie of een presenter |

## Goed om te weten
- Elke inzending gaat direct naar Firestore. Gasten zien dan "✓ Opgeslagen om …", en lukt het niet, dan krijgen ze een knop om het opnieuw te proberen.
- In Firebase zie je alles terug onder **Firestore Database → Data**.
- Het gratis abonnement biedt 50.000 keer lezen en 20.000 keer schrijven per dag. Dat is ruim genoeg voor 12 gasten.
- De pincode is alleen bedoeld om nieuwsgierige gasten uit het hostscherm te houden. Het is geen echte beveiliging.

## Als app op je telefoon
- Gasten: open https://nnadieh.github.io/oudejaarsquiz/ in Safari (iPhone) of Chrome (Android) → Deel-knop → "Zet op beginscherm". Icoon: bordeaux "27 QUIZ".
- Host: open https://nnadieh.github.io/oudejaarsquiz/#host en doe hetzelfde. Icoon: roze "27 HOST". De pincode wordt op dat apparaat onthouden (uitloggen kan in het hostscherm).
