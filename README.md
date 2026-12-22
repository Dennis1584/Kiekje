# Kiekje

Kiekje is een screenshot-app voor je Mac. Hij zit in je menubalk en legt vast wat je ziet: een gebied, een venster, je hele scherm, een lange pagina of een video.

- **Gebied** (⌥⇧⌘4): sleep een kader. Met een vergrootglas en kruisdraad kies je tot op de pixel. ⇧ maakt een vierkant, spatie verschuift.
- **Venster**: druk tijdens het kiezen op spatie en klik op een venster. Je krijgt het venster los, met een nette schaduw.
- **Heel scherm** (⌥⇧⌘3), **vorig gebied** en een **zelfontspanner**.
- **Scrollend vastleggen** (⌥⇧⌘6): kies een gebied en scroll rustig naar beneden. Kiekje plakt alles aan elkaar tot één lang beeld en herkent een vaste kop of voet. Met **Automatisch** scrolt Kiekje voor je (vraagt toestemming bij Toegankelijkheid).
- **Tekst herkennen** (⌥⇧⌘T): kies een gebied en de tekst staat op je klembord. Werkt ook met QR-codes. Alles gebeurt op je Mac.
- **Opnemen** (⌥⇧⌘5): neem een gebied of je hele scherm op als video (MP4) of GIF. Met het geluid van je Mac, je microfoon (macOS 15) en zichtbare klikken. Kiekje **zoomt zacht in op je klikken** (uit te zetten in de opnamebalk).
- **Naar Zoomer**: heb je Zoomer, dan stuur je een video vanaf het voorbeeld door om hem daar verder te bewerken.
- **Voorbeeld** na elk kiekje, linksonder: kopieer, bewaar, sleep het naar een andere app, bewerk of pin het vast. Mislukt? Met de prullenbak gooi je het meteen weg, ook uit je map en de geschiedenis.
- **Bewerken**: pijlen, lijnen, rechthoeken, ovalen, tekst, markeren, pen, nummers, verbergen (blokjes over gevoelige info), spotlight en bijsnijden. In- en uitzoomen met ⌘+, ⌘− of knijpen. Open ook een bestaande afbeelding of wat op je klembord staat. Na Kopieer sluit de editor. Zet je kiekje op een **achtergrond** met ruimte, ronde hoeken en schaduw.
- **Vastpinnen**: een kiekje blijft zweven boven je vensters. Scroll om te zoomen, rechtsklik voor doorzichtigheid of vergrendelen.
- **Geschiedenis** van alles wat je vastlegde, alleen op je Mac.
- **Bureaubladsymbolen verbergen** met één schakelaar, of automatisch tijdens het vastleggen.
- Liquid Glass-ontwerp op macOS 26 en nieuwer.
- Werkt zichzelf bij via GitHub.

## Wat je nodig hebt

- macOS 14 (Sonoma) of nieuwer, op een Mac met Apple-chip of Intel
- Voor bouwen: de Xcode Command Line Tools (`xcode-select --install`)

## Bouwen en testen

- `bash testlus.sh` bouwt en test automatisch zodra de broncode verandert (laat het Terminal-venster open).
- `./build.sh --install` bouwt Kiekje en zet hem in Programma's.
- `bash maak-installer.sh` maakt `Kiekje.dmg` om te delen.

Kiekje vraagt bij de eerste keer toestemming voor **schermopname**. Dat is nodig om iets vast te leggen. Kiekje kijkt alleen naar je scherm op het moment dat jij iets vastlegt, en er gaat niets je Mac uit.

## Ondertekening en updates

- `Ondertekening-GEHEIM` bevat het eigen certificaat (hetzelfde als bij Liniaal en Plakboek) waarmee elke versie wordt ondertekend. Zo onthoudt macOS de toestemming voor schermopname, ook na updates.
- `Updatesleutel-GEHEIM` bevat de sleutel waarmee updates worden ondertekend. Kiekje installeert alleen updates met die handtekening.

Deel deze twee mappen met niemand en zet ze nooit op GitHub. Bewaar een kopie in je wachtwoordmanager.

Kiekje gebruikt [Sparkle](https://sparkle-project.org) voor updates (licentie in `Frameworks/Sparkle-LICENSE.txt`).
