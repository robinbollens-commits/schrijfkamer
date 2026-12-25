# Schrijfkamer: overdracht voor wie hierop verder bouwt

Schrijfkamer is een app om boeken te plannen en te schrijven: manuscript per hoofdstuk, plot, personages, wereld, ideeën, voortgang en publicatie. Ze is gemaakt voor Robin. Robin schrijft Engelstalige romans, zoals *Strangers* en *Rise of the Shadows*, op basis van roleplay-tekst uit chat-apps. Robins zus gebruikt de app voor haar eigen boeken, met een eigen account.

- **Taal met de gebruiker:** altijd Nederlands. De UI is ook Nederlands.
- **Toon:** Robin wil een adviseur, geen ja-knikker. Benoem fouten en risico's eerst, zonder loze lof, en geef zekerheid aan met [Certain], [Likely] of [Guessing].
- **Repository:** `robinbollens-commits/schrijfkamer` (openbaar, nodig voor de auto-update).
- **Huidige release:** 1.11.1. Account-sync via Firebase staat aan; er is een Android-app, en op iPhone/iPad werkt de webversie als app op het beginscherm.

## Stand van zaken

**Af en uitgebracht t/m 1.7.0** (door de gebruiker getest en goed bevonden, de update-knop inbegrepen):

- Zoeken en vervangen ("vervang alles", ook voor namen).
- Herschrijfmodus:
  - Het origineel staat naast de editor.
  - Er zijn versies, met dropdowns "Vergelijk met" links en "Werk aan" rechts.
  - Je kunt passages afvinken als klaar, zonder dat de pagina terugspringt.
- Taal per boek, ook in te stellen bij Instellingen. De spellingcontrole gebruikt meegeleverde woordenboeken.
- Updates met één klik vanuit de app, via GitHub Releases.
- Een 60-hoofdstukkenstructuur als plothulp.
- Het venster volgt de cursor tijdens het typen.
- Afbeeldingen openen groot (lightbox) of in een apart venster.
- Hoofdstukken:
  - Je kunt een hoofdstuk tussenvoegen na het huidige.
  - Je kunt passages uit een ander hoofdstuk meenemen naar een nieuw hoofdstuk.
- "Naslag"-tabbladen naast je tekst: andere hoofdstukken, personages, wereld, plot en ideeën.
- Een inklapbaar linkermenu.
- Sync via een cloudmap, zoals Google Drive voor computers (1.6.0, `sync.js`).

**1.8.x (gebouwd in de lokale sessie op Robins pc):**

- **1.8.0:** account-sync aan. `firebase-config.json` staat in de root, voor project `schrijfkamer-ec48b`. De webversie staat op https://robinbollens-commits.github.io/schrijfkamer/.
- **1.8.1:** het inlogscherm wacht tot `<body>` bestaat. Eerder bleef de app soms hangen op "wordt geopend".
- **1.8.2:** opslagmeter voor de beheerder (Instellingen → Account). Elke app schrijft alleen getallen naar `data/usage/accounts/<uid>`; de regels staan in FIREBASE.md.
- **1.8.3:** afbeeldingen boven 200 kB worden verkleind voor ze naar het account gaan: WebP, max. 1600 px, ~300 kB; GIF blijft ongewijzigd. Op de desktop blijft het origineel lokaal.
- **1.8.4:** Android-app in `android/`, pakket `be.robin.schrijfkamer`.
  - Het is een eigen WebView-app die de online webversie laadt. Updates van de webversie komen dus vanzelf; een nieuwe APK is alleen nodig als `android/` verandert.
  - De app regelt bestanden kiezen, back-ups bewaren naar Downloads/Schrijfkamer, de terugknop en externe links.
  - `build.yml` hangt `Schrijfkamer-<versie>.apk` aan elke release, als de repository-geheimen `ANDROID_KEYSTORE_B64` en `ANDROID_KEYSTORE_PASSWORD` bestaan.
  - De SHA-256 van de signeersleutel wordt gecontroleerd. **De keystore staat niet in git. Zonder die sleutel installeert een nieuwe APK niet als update.**
    - De sleutel staat in `android/keystore/` en `android/keystore.properties` op Robins pc.
    - Een kopie staat op `\\RBNas\Apps And Projects\Schrijfkamer\Signeersleutel Android`.
    - De vingerafdruk begint met `47:BB:A7:31`.
  - `versionCode` is (versie als getal × 100) + `ANDROID_REV` in `android/app/build.gradle.kts`. Verhoog `ANDROID_REV` als de APK verandert zonder een nieuwe webversie.
  - `web-shim.js` geeft downloads aan de app door via `window.SchrijfkamerAndroid`, een `WebMessageListener` die alleen berichten van de eigen origin aanneemt. De app bewaart ze in `Downloads/Schrijfkamer`.
  - De webinhoud is alleen in debug-builds inspecteerbaar (chrome://inspect).
  - **Geschiedenis:** eerst was het een Trusted Web Activity. Op Robins gsm toonde die toch een adresbalk, en Robin wilde een volledige app zoals zijn Jarvis-app. Uit die periode stamt de repo `robinbollens-commits.github.io`, met `.well-known/assetlinks.json` (nu niet meer nodig) en een `index.html` die doorverwijst naar `/schrijfkamer/`.

**Nagekeken op 15/11/2026 (lokale sessie):**

- **Robins eerste login** gebeurde op de desktop met 1.8.1. De 4 boeken (326 documenten) staan online, en 16 van de 17 afbeeldingen gingen meteen mee.
  - De wereldkaart (JPG van 4800 px, 4,9 MB) bleef toen lokaal, omdat ze boven ~740 kB zat. Ze is daarna online gezet als JPEG van 1600 px (611 kB), op Robins keuze. Op de desktop staat het origineel nog.
- **De zus heeft nog geen account.** Op 15/11 bestond alleen Robins account.
- **Het beheerder-e-mailadres staat in de gepubliceerde Firestore-regels.** Het repo-bestand `firebase/firestore.rules` bevat de plaatshouder `JOUW-EMAILADRES`.
  - **Publiceer dat bestand nooit ongewijzigd naar `schrijfkamer-ec48b`.** Dan verliest Robin de opslagmeter. Vul eerst zijn e-mailadres in, en zet dat niet in git.
- **De Android-app** (WebView, 1.8.4) is geïnstalleerd op Robins gsm en werkt.

**1.9.0: interface voor de gsm.** Dit geldt alleen onder 900 px; de desktop blijft gelijk.

- **Kop:** één rij met ¶, het boek, + en ☰. Het ☰-menu (`body.mob-menu-open`) bevat de schrijfsessie, de opslagstatus (ook als stip op ☰, `#mled`), zoeken en instellingen.
- **Onderbalk:** de vaste `nav.nav` toont `NAV_PRIM` (Overzicht, Manuscript, Plot, Personages) plus "Meer". "Meer" opent het paneel `.navmore` (`body.nav-more-open`); op de desktop is `.navmore` gewoon `display:contents`.
- **Valkuil:** geef een body-klasse nooit dezelfde naam als een elementklasse. `body.navmore` gecombineerd met de regel `.navmore{display:none}` verborg de hele pagina.
- **Manuscript:**
  - Eerst de lijst (`.ms.listing`). Een tik opent het schrijfscherm (`.ms.writing`, `body.mwrite`), met de werkbalk achter ⋯ (`S.msTools`).
  - `selCh` doet een `history.pushState({sk:'write'})`, zodat de terugknop van Android naar de lijst gaat. `go()` ruimt die stap weer op.
- **Overige onderdelen:**
  - Plotmomenten zijn ingeklapt met een `.bsum`-regel (`S.openBeats`).
  - Banners zijn een strook van 68 px.
  - Knoppen en velden zijn minstens 40 à 44 px hoog.
  - `.app{align-content:start}`, anders ontstaat er een lege strook onder de kop bij korte pagina's.
- **Getest:** in de Firebase-emulator, met headless Edge op 412×915 en met DOM-metingen voor alle 10 onderdelen. Nergens valt iets buiten het scherm, en geen knop is lager dan 36 px.

**1.9.1: de Android-app werkt zichzelf bij.**

- `Updater.kt` zoekt bij het opstarten (hoogstens om de 6 uur, via `web-shim.js`) en via Instellingen → Updates naar de nieuwste release op GitHub, met een asset `Schrijfkamer-<versie>.apk`.
- Het downloadt naar `cacheDir/updates` en controleert de pakketnaam, een hogere `versionCode` en dezelfde signeersleutel. Daarna opent het het installatiescherm via de FileProvider `<pakket>.files`. De eerste keer vraagt Android "apps installeren toestaan"; `onResume` gaat daarna verder.
- `window.SKAppUpdate` heeft dezelfde vorm als `window.desktop.update`, zodat `UPD` in de app dezelfde knoppen toont. Er zijn twee extra statussen: `permission` en `confirm`.
- De brug `SchrijfkamerAndroid` werkt met `{type, id}`-berichten. Een app van vóór 1.9.1 antwoordt met een kale "ok" en heeft geen `SchrijfkamerAndroid/<versie>` in de user-agent. Dan staat `window.SKAppOld` aan en toont Instellingen een knop om de nieuwe APK te downloaden.
- **Testen:** met `gradlew assembleRelease -PskDebuggable=true` maak je een release-build met de echte sleutel, maar wel inspecteerbaar via chrome://inspect of `adb forward ... webview_devtools_remote_<pid>`. Getest in de emulator: zoeken, downloaden, de controles en het toestemmingsscherm. De laatste stap (het installatiescherm van Android) is niet in de emulator getest.

**1.9.2: iPad/iPhone.** De webversie werkt als app op het beginscherm (Safari → "Zet op beginscherm"). Robin gebruikt dit op een iPad van het werk.

- Een eigen iOS-app is bewust niet gemaakt. Daarvoor zijn een Apple-ontwikkelaarsaccount en een Mac nodig, en een werk-iPad laat sideloaden meestal niet toe.
- `build/apple-touch-icon.png` is 180 px, zonder eigen afgeronde rand: iOS rondt zelf af.
- `build-renderer.js --web` zet het icoon en de `apple-mobile-web-app-*`-metatags (titel, statusbalk `black`) in `web/`.
- Er staat bewust geen `viewport-fit=cover` in, zodat de Android-WebView niet verandert.
- `web-shim.js` bewaart op iOS via het deelmenu (`navigator.share({files})`). iPadOS wordt herkend als een Macintosh met aanraakscherm.
  - Annuleren geeft `declined` en blijft stil.
  - Faalt delen om een andere reden (bijvoorbeeld omdat de tik te lang geleden is bij een grote back-up), dan volgt de gewone download.
- Dit is getest met nagebootste toestellen in Node, niet op een echte iPad.
- Rechtop (ongeveer 820 px) krijgt de iPad de gsm-indeling, liggend de desktopindeling.

**1.9.3:** in de focusmodus blijft de werkbalk (`.edtools`) bovenaan staan. `.rwref` (naslag) is maximaal `100vh - 96px` hoog, zodat de 72px ondermarge van de pagina het paneel onderaan niet meer omhoog duwt.

**1.9.4: Taalcheck** (knop naast "Controleer", alleen waar AI aanstaat, dus in de desktopapp).

- Robin schrijft Engels als Nederlandstalige. Typische fouten: to/too, its/it's, of/off, Nederlandse woorden ertussen, verkeerd gespelde namen.
- `buildTcPrompt` geeft de vaste namen (personages en wereld) en de tekst mee. Claude antwoordt met JSON: per fout `citaat` (4 tot 12 woorden, letterlijk), `fout` (het stuk binnen het citaat), `goed` (alleen de vervanging) en `uitleg`, plus hooguit drie `tips` over terugkerende fouten.
- Stijl wordt niet gemeld en er wordt nooit een zin herschreven. Robin schrijft zelf.
- `tcLocate` zoekt het citaat, en anders kortere stukken rond de fout. Zo blijven twee fouten in dezelfde zin vindbaar nadat de eerste is toegepast.
- `tcApply` werkt van achter naar voor, slaat overlappende punten over en bewaart één stap "ongedaan maken".
- "Pas alle toe" vraagt een tweede klik (`armed`).
- Kosten: met Sonnet 5.5 ongeveer $0,03 per hoofdstuk (schatting).
- Getest met een nagebootst antwoord in de browser. Robin heeft het daarna echt getest (desktop): het werkt zoals hij wilde, alleen taalfouten.

**1.9.5: opmerkingen bij de consistentiecheck.**

- Robin past eerdere stukken aan, en de check meldde dan dat het niet meer overeenkwam met de eerste versie, de kaarten of de synopsis.
- `book.checkNotes` is een lijst `{id, text, chapterId, created}` per boek. Je bewerkt ze in het check-venster onder "Jouw opmerkingen voor de controle".
- Je voegt ze toe met "+ Opmerking". Een reactie op één punt komt sinds 1.9.7 niet meer in deze lijst; zie hieronder.
- `buildCheckPrompt` zet de opmerkingen in een sectie die voorgaat op kaarten, synopsis en eerdere hoofdstukken. Botst het hoofdstuk met een opmerking zelf, dan wordt dat wel gemeld.
- Getest met een nagebootst antwoord in de browser.

**1.9.6: per punt opnieuw nakijken.**

- Het laatste check-resultaat staat bewaard op het hoofdstuk als `chapter.ckLast` (`ckSave()`), samen met wat Robin negeerde of al nakeek. `openCheck` laadt het weer in.
- "Kijk opnieuw na" (`recheckPoint`) stuurt dezelfde context mee met `buildCheckPrompt(c, punt)`, maar vraagt alleen naar dat ene punt. Het antwoord is `{opgelost, uitleg, punt|null}`.
- Een punt krijgt de status `opgelost` of `nog`, met `statusMsg` en `checkedAt`. Opgeloste punten zakken naar onderen en worden gedimd.
- "Alles opnieuw controleren" vraagt een tweede klik (`armed`), omdat het de hele lijst vervangt.
- Getest met nagebootste antwoorden in de browser.

**1.9.7: reacties per punt en markeringen in de tekst.**

- **Reageer** (actie `ckNote`) opent bij het punt een tekstvak `data-ckreply`. De reactie staat in `punt.reply` in `chapter.ckLast`.
  - Robin wilde dit niet in de boekbrede opmerkingen: die lijst zou te lang worden.
  - "Kijk opnieuw na" stuurt de reactie mee. Claude weegt ze en laat het punt vallen als ze terecht is.
  - Een volledige controle stuurt de reacties van de vorige lijst mee, en zet een reactie terug bij een punt met hetzelfde citaat.
- **Markeringen:**
  - Je selecteert tekst in `#ch-text`; dan verschijnt de knop "+ Opmerking" (`#hlpill`, `selectionchange` en `caretOffset`).
  - Opslag in `chapter.marks = [{id, at, len, quote, note, done, created}]`.
  - De kleur komt van een laag achter het transparante tekstvak (`.hlwrap` en `#ch-hl`). `hlRender` neemt de `MIRROR_PROPS` over, zodat de tekst precies op elkaar valt.
  - `hlShift` laat de markeringen meeschuiven bij typen, via een diff op gelijk begin en einde. Typen net vóór of na een markering rekt ze niet op.
  - Verandert de tekst op een andere manier, dan zoekt `hlFix` het citaat terug. Lukt dat niet, dan krijgt de markering `lost`.
  - Een klik op een markering, of op een regel in "Opmerkingen in de tekst", opent het kaartje (`#hlpop`) met de opmerking, "Afgehandeld" en "Verwijder".
  - Het kaartje staat buiten `#main` en telt mee in `isEditing`, zodat een uitgestelde `renderMain` het niet wist.
- Getest in de browser: meeschuiven, verdwenen tekst, de uitlijning van de laag en het kaartje. Niet getest op een echte gsm of iPad.

**1.9.8: gedachten tussen enkele aanhalingstekens worden schuin getoond.** Robin gebruikt dit voor wat een personage denkt.

- `thoughtRanges` gebruikt `THOUGHT_RE`. Een openend `'`/`‘` staat aan het begin van een woord, een sluitend `'`/`’` niet vlak voor een letter, en alles blijft binnen één alinea. Apostrofs zoals don't, Ada's en elves' tellen dus niet.
- Een `<textarea>` kan geen deel van de tekst cursief tonen. Daarom:
  - Zodra er een gedachte in het hoofdstuk staat, krijgt het tekstvak de klasse `ghost` (doorzichtige tekst, de cursor blijft zichtbaar).
  - De laag `#ch-hl` (`.vis`) toont dan de hele tekst, met de gedachten in `.th`.
  - Zonder gedachten blijft alles zoals vroeger.
- **Belangrijk:** `.th` gebruikt het lettertype `'SK Upright'`. Dat is alleen de rechtopstaande Newsreader, toegevoegd in `fonts.css` door `build-renderer.js`. De browser maakt de letters daarmee zelf schuin, met dezelfde letterbreedtes, zodat de cursor op zijn plaats blijft.
  - Getest: verschil met de gewone tekst ≤ 0,6 px, en de regels lopen identiek af.
  - Echte cursieve letters zijn veel breder en verschuiven de regels. Gebruik dus nooit de gewone italic face.
  - In `src/schrijfkamer.html` zonder build ontbreekt `'SK Upright'`, dus daar klopt de uitlijning niet. Test met de build.
- De export "Manuscript (.md)" zet gedachten om naar `*cursief*`, zonder de aanhalingstekens. De .txt-export houdt ze zoals ze zijn.
- De Taalcheck-prompt zegt dat `'…'` een gedachte is en geen fout in de leestekens.

**1.10.0: kleurenthema's en een opgefriste interface.** Robin vroeg om de UI na te kijken en om thema's in de instellingen.

- **Thema's:** kaarslicht (standaard), middernacht, dennenbos, bordeaux, schemering en grafiet zijn donker; perkament, daglicht en lavendel zijn licht.
  - Elk thema is één blok `[data-theme="…"]` bovenaan de CSS. Alle kleuren in de app komen uit die variabelen. Zet dus nergens een vaste kleur, behalve op foto's (lightbox, eigen banner).
  - Een thema toevoegen: een blok in de CSS en een regel in `THEMES`. Een licht thema hoort ook in de regel met `--shade`, `--scrim`, `--tshadow` en `--af`.
  - Minimale contrasten op `--paper`, `--surface`, `--sunk` en `--wash`: `--ink` 9:1, `--muted` 5,5:1, `--faint` en `--pencil` 4,5:1. `--af` is de demping van afgehandelde punten.
  - De keuze staat in `prefs.theme` en geldt per toestel. Er is bewust geen stand "automatisch".
  - Een klein script vóór `<div class="app">` zet het thema vóór de eerste weergave, zodat een licht thema niet eerst donker oplicht.
  - `applyTheme()` meldt de kleur aan de buitenkant: op de desktop via `desktop.ui.theme` (titelbalk, `nativeTheme`), in de Android-app via `window.SKAppTheme` (bericht `{type:'theme', bg, dark}`, vanaf app 1.10.0; de app bewaart de kleur voor de volgende start).
  - **Valkuil:** `applyTheme()` draait al tijdens het laden, vóór `const DESK`. Gebruik daar `window.desktop`. Met `DESK` startte de desktopapp niet, en in de browsertest viel dat niet op.
- **Fase van een hoofdstuk:** een rondje dat zich vult (`--st0` tot `--st4`, één tint van licht naar vol) en groen (`--st5`) bij "Klaar". Vroeger hadden verschillende fases dezelfde kleur.
- **Manuscript:** smalle banner, en de statusregel (`.edfoot`) loopt over de hele breedte van het blad. Ze staat in `.sheet`, niet meer in `.inner`.
- **Banners:** de titel op de banner is de `<h1>` van de pagina; de dubbele koppen eronder zijn weg. Eigen klassen: `v-<onderdeel>`, `beeld`, `omslag`.
- **Vensters:** elk venster heeft een sluitknop (`.mx`) die blijft staan bij het scrollen.
- **Voortgang:** de schrijfkalender toont zoveel weken als er passen (`heatWeeks`, 12 tot 53), en alle hoofdstukbalken hebben dezelfde schaal, met een streepje voor het doel.
- **Gedachten per boek:** `book.thoughts`, een vinkje bij Boek. Zonder keuze staat het aan, behalve in een boek waar "Nederlands" echt gekozen is: daar staat dialoog vaak tussen ' '.
  - Let op: `bookLang()` geeft ook 'nl' als er nooit een taal gekozen is. Bij oudere boeken is dat vaak zo. Kijk daarom naar `b.lang` zelf.
- **Getest:** alle schermen in de browser op zes schermmaten, het contrast van elke tekst in negen thema's, en de laag achter de tekst pixel voor pixel. Ook de echte Electron-app (eigen testmap) en de Android-app in de emulator. Niet getest op een echte gsm of iPad.
- **Zo test je de echte apps vóór een release:**
  - Desktop: bouw met `SK_FIREBASE_CONFIG=/nonexistent.json` (dan zonder account), start Electron met `SCHRIJFKAMER_DATA=<testmap>` en `--remote-debugging-port`. De documenten staan in `schrijfkamer-data.json` onder `data/users/desktop/…`. Bouw daarna gewoon opnieuw.
  - Ontbreekt `node_modules/electron/dist`, voer dan `node node_modules/electron/install.js` uit.
  - Android: installeer de build met `-PskDebuggable=true` en vervang de online bestanden via het DevTools-protocol (`Fetch.fulfillRequest`, met `Network.setCacheDisabled` en `Network.setBypassServiceWorker`). Geef de pagina een nagemaakte `localStorage`, zodat er geen testboek in de emulator of in een account belandt.

**1.11.0: de knoppenbalk bij Manuscript staat in één rij.** Robin keurde eerst een schets goed. Vroeger stonden er tot 16 knoppen en velden, in 2 tot 4 rijen. Op een liggende iPad zie je nu 9 regels tekst in plaats van 6 à 7.

- **Indeling** (`edToolsHtml`): fase, perspectief, doel, de AI-knoppen, Naslag, Herschrijf (sinds 1.11.1), Focusmodus en ⋯.
  - In het menu achter ⋯ staan: naar voren, naar achteren, nieuw hoofdstuk hierna, sessie, sprint en verwijderen.
  - In de focusmodus staan sessie en sprint gewoon in de balk en is er geen ⋯.
- **Passend maken:** `fitTools()` probeert de indelingen in `FIT` van ruim naar krap en zet de eerste die past in `data-fit`. De CSS beslist per woord wat er gebeurt:
  - `kort`: kortere woorden. `doel` en `pov`: het veld verhuist naar ⋯. `ai`: de AI-knoppen worden één knop "AI-hulp ▾". `her`: herschrijven verhuist als laatste naar ⋯.
  - `rij2` is een noodoplossing voor een kolom onder ongeveer 430 px.
  - Doel en perspectief staan daardoor twee keer in de pagina (balk en menu). `handleBind` houdt ze gelijk.
  - Voeg je een knop toe, kijk dan op alle breedtes. Wat uit de balk verdwijnt, moet in een menu staan.
- **Menu's:** `edMenu(v)` opent en sluit zonder het scherm opnieuw te tekenen (`S.edMenu`: `'meer'`, `'her'`, `'ai'` of `null`).
  - Na een keuze gaat het menu dicht, behalve na de acties in `ED_BLIJFT` (verplaatsen en verwijderen).
  - Een tik ernaast sluit het via `pointerdown`, want op een iPad geeft een tik op een lege plek geen `click`.
  - Escape sluit eerst het menu, dan het paneel op de gsm, dan de focusmodus.
- **Gsm:** de hele balk zit in het paneel achter ⋯ bovenaan het scherm (`showTools`, `S.msTools`), met het menu opengeklapt.
- **Verwijderen** opent daarna het hoofdstuk ernaast. Op de gsm ga je terug naar de lijst.
- **Opgelost:**
  - Op de gsm bleef het scherm leeg als je vanuit de focusmodus terugging naar de lijst, omdat `body.focus` de lijst verbergt. `msOpenList()` zet de focusmodus nu uit.
  - `soft()` wacht tot een ingedrukte knop is losgelaten. Anders verving het opslaan de knop onder je vinger en ging de klik verloren, bijvoorbeeld bij snel verplaatsen.
- **Valkuil:** kent een browser `:has()` niet, dan vervalt de hele CSS-regel. Zet `:has()` dus altijd in een eigen regel.
- **Getest:** elke kolombreedte van 340 tot 1500 px, met en zonder AI, met naslag en met een heel lange naam. Verder muis, toetsenbord, de gsm-indeling, de contrasten in alle thema's, de echte Electron-app en de Android-app in de emulator (met de echte terugknop). Niet getest op een echte gsm of iPad.

**1.11.1: "Herschrijf ▾" staat weer in de balk, in elk hoofdstuk.** Robin miste de knop twee dagen na 1.11.0. Hij zat toen achter ⋯, en in een hoofdstuk dat al versies had, was hij nergens te vinden (dat laatste was vóór 1.11.0 ook al zo).

- **Les:** Robin gebruikt deze knop bij elk hoofdstuk. Haal hem niet meer uit het zicht. Verhuist er ooit nog een knop die Robin gebruikt naar een menu, zeg dat dan apart in woorden; in de schets van 1.11.0 stond het erbij, maar dat bleek niet genoeg.
- **Altijd op dezelfde plaats**, ook met versies en op een leeg blad (dan volgt een melding). Een knop die soms verdwijnt, ga je zoeken.
- **Een menu met twee keuzes**, "Herschrijf van nul" en "Bewerk een kopie". Er is bewust geen directe knop: één verkeerde klik zou het blad leegmaken in een hoofdstuk waar Robin net aan schrijft.
- **`rwStart` met versies:**
  - De huidige tekst wordt "Versie n" en komt links; de naslag springt naar het tabblad Tekst.
  - Staat precies die tekst al bij de versies, dan komt er geen dubbele bij.
  - `rwBase` wordt leeg bij een leeg blad, anders klopt "gebaseerd op …" niet.
- **Smal venster:** de knop verhuist pas naar ⋯ (`.mher`) onder een kolom van ongeveer 545 px met AI, of 445 px zonder AI. De AI-knoppen gaan daardoor vroeger samen in "AI-hulp ▾": al in het standaardvenster van 1360 px.
- **Getest:** zoals 1.11.0, plus alle toestanden van een hoofdstuk (zonder versies, met versies, leeg), terugzetten, en bewaren na herstart in de echte Electron-app. Niet opnieuw getest in de Android-emulator, en niet op een echte gsm of iPad.

**Waarschuwingen:**

- De boeken op claude.ai (de oude artifact-versie) staan los van alles. Wil Robin die online, dan eerst daar een back-up exporteren en die importeren.
- De zus logt in met een eigen account. Haar lokale boeken gaan naar háár account.

## Architectuur

**Eén app in drie vormen:**

- **Bron:** `src/schrijfkamer.html`, één groot HTML-bestand met alle UI en logica.
  - Oorspronkelijk was het een claude.ai-artifact. Die versie (artifact-versie 24) is identiek aan dit bestand, maar wordt niet meer bijgewerkt. Werk vanaf nu rechtstreeks in `src/schrijfkamer.html`.
  - De app praat alleen met `window.claude.use('db'|'user'|'downloads'|'assets'|'sample')`, de artifact-API. Houd die interface intact; de shims hieronder vullen ze in.
  - Top-level `const S` is de app-state. In tests: `typeof S !== 'undefined'`, want `window.S` bestaat niet.
- **Desktop (Electron 44.5.1):** `scripts/build-renderer.js` maakt `renderer/` (in .gitignore).
  - Het script haalt externe fonts weg en zet lokale @fontsource-fonts in de plaats.
  - Het zet een strikte CSP met sha256-hashes van de inline scripts.
  - Het vervangt AI-teksten die naar "Claude" verwijzen door neutrale teksten.
  - Het voegt de shim-scripts toe.
- **Web/PWA:** `node scripts/build-renderer.js --web` maakt `web/`, met manifest, iconen, service worker (`src/sw.js`) en `web-shim.js`.

| Bestand | Rol |
|---|---|
| `main.js` | hoofdproces: venster, `app://schrijfkamer`-protocol (serveert `renderer/` en `/_blob/<id>`), opslag in één JSON-bestand, dagelijkse reservekopieën (14 bewaard), spellcheck, afbeeldingsvenster, menu, IPC |
| `preload.js` | `window.desktop` via contextBridge: `store`, `assets`, `files`, `ai`, `sync`, `images`, `spell`, `update`, `version` |
| `src/desktop-shim.js` | `window.claude.use(...)` bovenop `window.desktop`; in cloudmodus: login, migratie, spiegel naar het lokale bestand, afbeeldingen uit de cloud |
| `src/cloud.js` | Firebase (compat-UMD 12.19.0): login-overlay (NL-foutmeldingen, account maken, wachtwoord vergeten), `dbApi`, `assetPut/Get/Del`, `migrate`, `summary`, `signOut`; ondersteunt de emulator |
| `src/web-shim.js` | dezelfde brug voor de browser; migreert ook uit localStorage `schrijfkamer:data:v1` |
| `src/sw.js` | app-shell-cache, `_blob/<id>`-cache |
| `ai.js` | Claude (`@anthropic-ai/sdk` 0.129.0, `client.beta.messages.stream`, server-side fallback, effort medium; geen fallbacks of effort voor Haiku), Ollama (`/api/chat`, `num_ctx`), OpenAI-compatibel (LM Studio enz.) |
| `updater.js` | electron-updater 6.8.10, `autoDownload=false`; één klik = downloaden → installeren → herstarten |
| `android/` | Android-app (Kotlin, `MainActivity.kt` met een WebView op de Pages-URL); bouwen met `gradlew assembleRelease`, de keystore in `android/keystore/` staat niet in git |
| `sync.js` | map-sync: één bestand per document in `<map>/Schrijfkamer/docs`, poll elke 4 s, aanwezigheidsbestanden, offline wachtrij, conflictkopieën |

**Gegevens in Firebase:**

- Documenten staan onder `data/users/<uid>/library/...`; afbeeldingen als base64 onder `data/users/<uid>/library/assets/<id>`.
- Maximaal ~740 KB per afbeelding. Sinds 1.8.3 wordt alles eerst verkleind, zodat ook grote foto's meegaan.
- De regels (`firebase/firestore.rules`) laten elke gebruiker alleen in `data/users/{zijnUid}/**`.
- **Opslagmeter (1.8.2):**
  - `cloud.js` meet elk account één keer per halve dag. Het is een schatting volgens de Firestore-rekenregels, de indexen inbegrepen.
  - Alleen de getallen gaan naar `data/usage/accounts/<uid>`.
  - De grootte van elke afbeelding staat in de map `assetSizes` op het document `data/users/<uid>/library`. Zo hoeft de meter geen afbeeldingen te downloaden. `assetPut` en `assetDel` houden die map bij.
  - Lezen van alle accounts mag alleen het beheerder-e-mailadres, en dat staat alleen in de gepubliceerde regels. De app toont de meter alleen als dat lezen lukt; het e-mailadres staat dus niet in de openbare code.
- **Gratis Spark-limiet:** 1 GiB voor alle accounts samen.

## Back-ups (buiten de repo, op Robins pc)

Robin wil de NAS **niet** als cloudopslag voor de app, alleen als lokale back-up. Er draaien twee geplande Windows-taken. De scripts staan in `C:\AI waifu\nas-backup\`, de logs in `nas-backup\logs\`.

| Taak | Wat |
|---|---|
| "Schrijfkamer reservekopieën naar NAS" (20:00) | `schrijfkamer-naar-nas.ps1`: robocopy van `%APPDATA%\Schrijfkamer\reservekopieen` naar `\\RBNas\Apps And Projects\Schrijfkamer\Reservekopieen`; verwijdert niets op de NAS |
| "Schrijfkamer Firebase-back-up naar NAS" (20:15) | `firebase-backup.js`: alle accounts naar `...\Schrijfkamer\Firebase-backup\<datum>\` |

De Firebase-back-up maakt per dag:

- `database.json`: alle documenten;
- `accounts.json`: de accounts, **zonder** wachtwoord-hashes (Robins keuze);
- per account `<e-mail>.schrijfkamer.json`, in het formaat van "Back-up exporteren", dus terug te zetten via Instellingen → Back-up importeren.

Bewaring en veiligheid:

- Bewaard worden de laatste 30 dagen plus de eerste back-up van elke maand.
- Krimpt het aantal documenten met meer dan 30%, dan volgt een waarschuwing en wordt er niets opgeruimd.
- Het script logt in met het serviceaccount `schrijfkamer-backup`, dat alleen mag lezen (`roles/datastore.viewer` en `roles/firebaseauth.viewer`). De sleutel staat in `%USERPROFILE%\.schrijfkamer-backup\sleutel.json`.

Projectbestanden horen op de NAS in `\\RBNas\Apps And Projects\Schrijfkamer\` (met een LEESMIJ.txt), niet bij de foto's in `\\RBNas\Robbol Photography`.

**Eerste login (migratie), zo dat er niets verloren gaat:**

1. Eerst een reservekopie: `voor-account`.
2. Dan per document:
   - ontbreekt het online, dan gaat het online;
   - is het identiek, dan wordt het overgeslagen;
   - verschillen de twee, dan wint de nieuwste `updated`, en de verliezer gaat naar de reservekopie `verschillen-bij-account`.
3. De lokale data wordt "geclaimd": `localStorage['schrijfkamer:cloud-owner'] = uid`.
4. Logt op die computer daarna een ánder account in, dan wordt het lokale bestand niet gespiegeld. Zo mengen de boeken van Robin en de zus nooit.
5. De map-sync gaat automatisch uit zodra een account actief is.

## Bouwen, testen, uitbrengen

```bash
npm install
npm start                               # bouwt renderer/ en start de app
node scripts/build-renderer.js --web    # webversie in web/
npm run dist                            # Windows-installer (op Windows)
```

**Uitbrengen:**

- Verhoog `version` in `package.json` en push naar `main`. `build.yml` (windows-latest, electron-builder 26.17.0, NSIS, niet ondertekend) maakt dan release `v<versie>` aan, met de .exe, de blockmap en `latest.yml`. Daarna hangt een tweede job de APK aan dezelfde release.
- Tags pushen hoeft niet. Push zonder versieverhoging geeft alleen een build-artefact.

**Valkuilen die al eens misgingen:**

- CRLF op Windows maakt de CSP-hash ongeldig: de app blijft hangen op "wordt geopend". Het buildscript normaliseert naar LF en `.gitattributes` helpt mee. Voeg je een inline `<script>` toe, dan rekent het buildscript de hash vanzelf mee.
- Spellcheck: Chromium downloadt geen woordenboeken. De `.bdic`-bestanden in `dictionaries/` gaan mee via extraResources en worden gekopieerd naar `<userData>/Dictionaries`.
- In een workflow-YAML geeft een onaangehaalde `: ` in een `run:`-regel "workflow file issue". Gebruik dan een block scalar (`|`).
- Firestore-documentpaden moeten een even aantal segmenten hebben, vandaar `library/assets/<id>`.
- De single-instance-lock moet ná `app.setPath` komen.
- Mislukt "Webversie publiceren" met `No artifacts named "github-pages"`, dan was GitHub te traag met het pakket en is er niets mis met de code (gebeurd bij 1.11.0). Start de workflow opnieuw, of push een wijziging in alleen `README.md`: dat start de webversie wel en de installer niet.

**Testen:**

- `SCHRIJFKAMER_DATA=<map>` laat de app een eigen datamap gebruiken; zo kunnen meerdere "computers" naast elkaar draaien.
- De end-to-end-tests draaiden met Playwright `_electron` in de cloud-sessie en zitten niet in de repo: ze gebruikten Robins privéboek als testdata, en de repo is openbaar.
- Die tests dekten:
  - herschrijven, zoeken en vervangen, de 60-structuur, tussenvoegen, naslag, lightbox, taal, caret, update en map-sync;
  - de account-sync: login verplicht, migratie zonder verlies, live sync tussen twee toestellen, de zus kan Robins data niet lezen (permission-denied), login blijft bewaard, PWA offline schrijven en later syncen.
- Firebase-emulator: `firebase/firebase.json` (auth 9099, firestore 8080), project `demo-schrijfkamer`:
  ```bash
  npx firebase-tools@15.34.2 emulators:start --project demo-schrijfkamer --config firebase/firebase.json
  SK_FIREBASE_CONFIG=firebase/emulator-config.json npm start
  ```
  De testconfig bevat `emulator`-velden. Zet die **nooit** als `firebase-config.json` in de root.

## Afspraken

- Geen persoonlijke gegevens of boekinhoud van Robin of de zus in de (openbare) repo.
- Er staat een `LICENSE`-bestand in de repo (alle rechten voorbehouden). Robin heeft de toevoeging ervan eigenlijk geweigerd, maar ze was al gepusht; Robin vroeg niet om het te verwijderen. Vraag het na als het ter sprake komt.
- Grote veranderingen eerst kort voorleggen. Robin test zelf op Windows en meldt problemen met een screenshot.
- Geheimen en sleutels vult Robin zelf in, zoals de GitHub-geheimen en zijn wachtwoord. Git-inloggegevens uitlezen om zelf naar de GitHub-API te uploaden wordt geweigerd. Laat GitHub Actions het doen, of laat Robin uploaden.
- Robin schrijft zijn boeken zelf. Bied geen AI-proza aan; feedback, ordenen en controles mogen wel.
