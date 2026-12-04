# Så får du en egen digital box (QR-app) med hjälp av Claude

*Skriven 2026-12-04 åt Annas klasskompis. Anna har byggt en "digital box" åt sina spa-kunder: en QR-kod som öppnar en egen liten app med företagets bild, ljud/ritualer, bokning och shop. Här är vad du behöver för att din Claude ska kunna bygga samma sak åt ditt företag.*

> **HUVUDINSTRUKTIONEN är Google-dokumentet "Startpaket: gratis hemsida och digitala boxar med Claude och Stripe"** (Annas Drive, https://docs.google.com/document/d/1rQH9qXVG2STphpUB3NniShZtZgO2xGjXfV7wC7rl22M/edit). Det är den Anna gav sin klasskompis (Cloudflare Pages, Stripe Payment Links, mappen "Min hemsida" på skrivbordet, Del 2 att klistra in). Den här filen (skriven 2026-12-04 utan att känna till dokumentet) är bara ett komplement: avsnittet om **mobildata utan wifi** och kostnadssammanfattningen. Där filen nedan säger GitHub Pages eller Python gäller Startpaketet (Cloudflare, Node.js, inget GitHub).

## Det du behöver

1. **En dator** (Windows eller Mac).
2. **Ett Claude-konto med betalt abonnemang** (Pro räcker för att börja), på claude.ai.
3. **Claude-appen för datorn** (heter bara *Claude*, laddas ner från claude.ai/download). I appen finns fliken **Code** (Claude Code). Det är den som bygger boxen. Du behöver *inte* OpenClaw ("claw"): det är Annas egen assistent-uppsättning och behövs inte för det här.
4. **En mapp på datorn** där boxen ska ligga, t.ex. `Dokument\Min-box`. Claude arbetar i den mappen.
5. **Ditt eget material:** företagsnamn, en bra bild, logga (om du har), länk till bokning, länk till shop, och de ljud eller texter du vill att kunderna ska få (Annas ritualer och ljud är hennes varumärke och följer inte med).

## Steg för steg

1. Ladda ner och installera **Claude**-appen från claude.ai/download. Logga in.
2. Skapa en tom mapp på datorn, t.ex. `Min-box` under Dokument. Lägg din bild, logga och dina ljudfiler där.
3. Öppna Claude-appen → fliken **Code** → välj **lokalt** (din dator, inte molnet) och välj mappen `Min-box`.
4. Lägg in mallen Anna ger dig (en zip-fil, packa upp den i `Min-box`). *(Anna: be din Claude göra en "mall-version" av boxen utan BME:s ljud och bilder.)*
5. Skriv till Claude, ungefär:
   > *"I den här mappen finns en mall för en digital box (QR-kod → egen app för mina kunder). Läs README.md. Gör en box för mitt företag [namn] med bilden [fil], bokning [länk] och shop [länk]. Byt ut ljuden mot mina filer. Visa mig hur den ser ut och gör en QR-kod."*
6. Claude frågar om lov innan den installerar saker (t.ex. **Python**, som verktygen behöver). Svara ja.
7. För att kunderna ska nå boxen måste den läggas ut på nätet (t.ex. gratis via GitHub Pages eller Cloudflare). Be Claude visa dig stegen; kontot och inloggningen gör du själv. **Tryck inga QR-koder förrän adressen är slutgiltig.**

## Utan wifi: hur mycket mobildata går det åt?

Dela internet från mobilen (surfzon/hotspot). Ungefärliga siffror (uppskattningar, inte uppmätta):

| Vad | Ungefär |
|---|---|
| Claude-appen (en gång) | 0,2–0,5 GB |
| Git (Windows), Node.js och Cloudflares verktyg wrangler (en gång) | ca 0,1–0,3 GB |
| Mallen/boxens filer | under 0,1 GB (mer om du har många ljudfiler) |
| **Första uppsättningen totalt** | **ca 0,5–1 GB** |
| En arbetsdag med Claude (mest text) | ca 0,05–0,3 GB |
| Lägga ut boxen på nätet | lika mycket som boxens filer, oftast under 0,1 GB per gång |

**Räkna med ungefär 1–2 GB första veckan.** Tips: ladda ner Claude-appen och Python där det finns wifi (bibliotek, café, skolan) så går det mesta av datan inte från mobilen. Datorn kan också ladda ner uppdateringar i bakgrunden (t.ex. Windows Update) som äter mycket surf: ställ in anslutningen som *anslutning med datapriser* i Windows.

## Om du vill ha en vanlig hemsida i stället (med Stripe-betalning)

*Tillagt 2026-12-04.* En hemsida görs på samma sätt som boxen: samma Claude-app, samma mapp, och Claude bygger sidorna. Skillnaden är att en hemsida ska hittas på Google (boxen är dold och nås bara via QR), behöver flera sidor (om oss, tjänster, kontakt) och en egen domän (t.ex. `dittforetag.se`, ca 100–200 kr/år). Boxens installera-som-app-del behövs inte.

Skriv till Claude ungefär:
> *"Bygg en enkel, snygg hemsida för mitt företag [namn] i den här mappen: startsida, tjänster, om mig, kontakt. Använd mina bilder. Den ska kunna läggas ut gratis (GitHub Pages eller Cloudflare Pages) och ha betalknappar via Stripe Payment Links."*

**Stripe, det enklaste sättet: Payment Links (betalningslänkar).**
1. Du skapar ett konto på stripe.com **själv** (företagsuppgifter, bankkonto och legitimation; ge aldrig dessa till Claude).
2. I Stripe: *Produkter* → lägg in det du säljer med pris → *Skapa betalningslänk*. Du får en länk (`https://buy.stripe.com/...`).
3. Ge **länken** (inget annat) till Claude och be den sätta den bakom en *Köp*/*Boka*-knapp.
4. Kunden betalar på Stripes egen säkra sida; pengarna kommer till ditt bankkonto. Ingen server och ingen kod för betalningen behövs, och sidan kan vara gratis att ha uppe.
5. Testa först med Stripes *testläge* (testkort 4242 4242 4242 4242) innan du slår på riktiga betalningar.

**Hemliga nycklar:** Stripe har "secret keys" (börjar med `sk_`). Med Payment Links behövs de inte alls. Klistra aldrig in en sådan i chatten eller på sidan.

**Kostnad:** Stripe tar en avgift per betalning (se stripe.com/se/pricing), ingen månadsavgift. Hemsida på GitHub/Cloudflare Pages: gratis. Domän: egen kostnad.

**Mobildata:** ungefär samma som för boxen ovan; Stripes webbsida tar lite.

**Om hon vill slippa allt tekniskt:** färdiga tjänster som Squarespace, Wix eller Shopify har inbyggd betalning (ofta via Stripe) men kostar månadsavgift.

## Kostnader (Annas tidigare sammanfattning till henne, sparad 2026-12-04)

Att testbygga är gratis men tar lite tid; ju tydligare bild av hur det ska se ut, desto fortare. Bäst: hitta en sida du gillar och be Claude kopiera *strukturen*, och lägg sedan in din egen text och bild.

**E-post**
- Vanlig gratis Gmail som avsändare: 0 kr.
- Egen adress (`kontakt@hennesnamn.se`) som bara tar emot och vidarebefordrar till vanliga mejlen: gratis, men kräver egen webbadress (ca 100–200 kr/år).
- Riktig brevlåda där hon också kan skicka från egna adressen: ca 60–80 kr/månad (Google Workspace eller Microsoft 365). Kolla aktuellt pris.

**Stripe**
- Ingen startavgift, ingen månadsavgift.
- Avgift bara när någon betalat: en liten procent plus några kronor (Stripes prislista för Sverige).
- Ingen försäljning = 0 kr.
- Vid återbetalning brukar Stripe inte ge tillbaka sin avgift.
- Stripe kan själv mejla kvitto till kunden, så ingen egen e-posttjänst behövs för kvitton.
