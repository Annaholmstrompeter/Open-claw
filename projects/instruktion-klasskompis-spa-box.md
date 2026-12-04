# Så får du en egen digital box (QR-app) med hjälp av Claude

*Skriven 2026-12-04 åt Annas klasskompis. Anna har byggt en "digital box" åt sina spa-kunder: en QR-kod som öppnar en egen liten app med företagets bild, ljud/ritualer, bokning och shop. Här är vad du behöver för att din Claude ska kunna bygga samma sak åt ditt företag.*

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
| Python och Git (en gång) | ca 0,1–0,2 GB |
| Mallen/boxens filer | under 0,1 GB (mer om du har många ljudfiler) |
| **Första uppsättningen totalt** | **ca 0,5–1 GB** |
| En arbetsdag med Claude (mest text) | ca 0,05–0,3 GB |
| Lägga ut boxen på nätet | lika mycket som boxens filer, oftast under 0,1 GB per gång |

**Räkna med ungefär 1–2 GB första veckan.** Tips: ladda ner Claude-appen och Python där det finns wifi (bibliotek, café, skolan) så går det mesta av datan inte från mobilen. Datorn kan också ladda ner uppdateringar i bakgrunden (t.ex. Windows Update) som äter mycket surf: ställ in anslutningen som *anslutning med datapriser* i Windows.
