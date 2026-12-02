# Konst-iga Tilda – konstigatilda.se

Hemsidan för Tildas tavlor. Tilda lägger till tavlor själv på **konstigatilda.se/admin**.

## Så hänger det ihop

- `index.html` – själva hemsidan. Den läser in tavlorna från `content/galleri.json` och texten om Tilda från `content/om.json`.
- `admin/` – adminsidan (Sveltia CMS). När Tilda sparar något där skrivs det in i GitHub-repot, och Netlify publicerar om sidan automatiskt.
- `bilder/` – här hamnar fotona hon laddar upp.

## Engångsinställning (görs en gång)

### 1. Lägg upp repot på GitHub
1. Skapa ett nytt repo på GitHub, t.ex. `konstigatilda`.
2. Ladda upp alla filerna i den här mappen dit (Add file › Upload files går bra).
3. Öppna `admin/config.yml` och byt `DITT-GITHUB-NAMN` mot ert GitHub-användarnamn.

### 2. Koppla repot till Netlify
1. Netlify › Add new project › Import an existing project › GitHub › välj repot.
2. Build command: lämna tomt. Publish directory: lämna tomt (eller `.`).
3. Deploy.

### 3. Koppla domänen
Domain management › Add a domain › `konstigatilda.se`. Följ Netlifys instruktioner för DNS, som med KVITZ och Weylo.

### 4. Inloggning till adminsidan
1. GitHub › Settings › Developer settings › OAuth Apps › New OAuth App.
   - Application name: `Konst-iga Tilda admin`
   - Homepage URL: `https://konstigatilda.se`
   - Authorization callback URL: `https://api.netlify.com/auth/done`
2. Kopiera **Client ID**, skapa en **Client secret** och kopiera den (den visas bara en gång).
3. Netlify › Project configuration › Security › **OAuth** (inte Identity) › Install provider › GitHub › klistra in båda.

### 5. Ge Tilda behörighet
Den som loggar in på adminsidan måste ha skrivrätt till repot. Antingen:
- Tilda skaffar ett eget GitHub-konto (GitHub kräver att man är minst 13 år) och ni bjuder in henne under repots Settings › Collaborators, eller
- hon loggar in med ert konto.

## Så lägger Tilda till en tavla
1. Gå till **konstigatilda.se/admin** och logga in med GitHub.
2. Hemsidan › Galleri (tavlor) › Lägg till tavla.
3. Ladda upp fotot, skriv titel, teknik, storlek och år.
4. Spara. Efter någon minut syns tavlan på sidan.

Tips: tavlor kan dras om i listan för att ändra ordningen. Bocka i "Visa som stor bild överst" på den hon vill ha som toppbild.

Tips 2: fotografera tavlan rakt framifrån i dagsljus. Mobilfoton fungerar bra, men stora bilder gör sidan långsammare. Skala gärna ner till ca 2000 pixlar på längsta sidan innan uppladdning.

## Egna penseldrag
De målade rutorna (Galleri, Om Tilda) och vågen använder färdiga strukturer i `bilder/strukturer/`.
Byt dem mot Tildas egna penseldrag: fota en tavla på nära håll så att penseldragen syns och ladda upp under
**Hemsidan › Om Tilda och kontakt › Penseldrag …** på adminsidan.

## Testa lokalt
Sidan hämtar JSON-filer, så den fungerar inte om man bara dubbelklickar på `index.html`. Kör t.ex. `python3 -m http.server` i mappen och öppna http://localhost:8000.
