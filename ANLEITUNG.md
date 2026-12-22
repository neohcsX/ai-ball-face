# KI-Kugel mit Gesicht — Firmware 9.2.0

XiaoZhi-Sprachassistent mit animiertem Gesicht statt Emoji-Anzeige.

[![Video ansehen](https://img.youtube.com/vi/jVZ4FdJq-Uc/hqdefault.jpg)](https://www.youtube.com/shorts/jVZ4FdJq-Uc)

**Nur für:** SpotPear ESP32-S3 AI-Kugel (ESP32-S3 **N16R8**, rundes 1,28"-Display 240×240,
Touch, Lautsprecher). Auf anderen Geräten läuft diese Datei nicht.

**Download:** Die Firmware-Dateien liegen nicht in der Dateiliste des Projekts, sondern auf GitHub unter
**[Releases → neueste Version](../../releases/latest)** (rechte Seite), Abschnitt „Assets“. Immer die neueste nehmen.

Datei: `ki-kugel-9.2.0-2026-12-22.bin` (eine Datei, wird ab Adresse 0x0 geschrieben)
SHA-256: `43020780b6271cdee3782853d4b038646c642388b25e95ef735f40f6854330c9`

Update-Datei: `ki-kugel-9.2.0-2026-12-22-update.bin` (behält die Einstellungen, wird ab Adresse **0xd000** geschrieben)
SHA-256: `9a85343483703481c6ee451bc4d20781baa30af81ae328e5e78a1398442e9622`

## Neu in 9.2.0
- **Woraus ist sie heute?** Die Kugel kann aus 18 Materialien bestehen, live in 3D gezeichnet:
  Gelee, Lavalampe (auch blau), Patchwork, Erde, Mond (zeigt die echte Mondphase), Seifenblase,
  Discokugel (Farben zur Musik), Aquarium (die Augen folgen dem Fisch), Bällebad (Wischen wirbelt die
  Bälle auf), Plasmakugel (Blitze folgen dem Finger), Universum, Fußball, Wollknäuel, Feuer, Gasfeuer,
  Wasser und „Stimmung“ (die Oberfläche zeigt das Gefühl). „Mach dich aus Lava“ oder auf der
  Einstellungsseite. Jede Kopfform merkt sich ihr eigenes Material. Waagerecht wischen bringt die Kugel
  ins Drehen. Ein leichter Weichzeichner glättet die Muster (Einstellungsseite: „Soft material“).
  Klingelt Timer oder Wecker, wirbeln die Blasen im Gelee und die Bälle im Bällebad durcheinander
- **Frei mischen:** Augen, Kopfform (Kugel, Tropfen, Wassertropfen, Wolkenwesen, ohne Kopf) und Material
  lassen sich einzeln wählen — ein brennender Tropfen mit Cute-Augen, ein Fußball mit Alien-Augen … Auf der
  Einstellungsseite gibt es dafür je ein Feld, dazu fertige Vorlagen (Katze, Alien, Tropfen, Flamme,
  Wolkenwesen …)
- **Wolkenwesen mit eigenem Wetter:** eine flauschige Wolke statt der Kugel, mit kleinen Wolken-Augenbrauen; Regenbogen bei Freude, Blitze bei Ärger,
  Regen bei Traurigkeit (Einstellungsseite: „Cloud brows + weather“)
- **Scheibenwischer:** nach viel Antippen sind Fingerabdrücke auf dem Glas — dann putzt ein Wischer sie weg
- **Mehr Eigenleben:** Sie entwickelt mit der Zeit eigene Züge (lebhaft, anhänglich, zutraulich, verspielt),
  hat eine Tageslaune, niest manchmal, schaut abends Glühwürmchen nach, träumt vom Tag, zittert bei Kälte
  und schwitzt bei Hitze, freut sich je nach Pause anders aufs Wiedersehen und fragt später nach, wie
  etwas ausgegangen ist
- **Eigene Lebensgeschichte:** Sie merkt sich ihr erstes Gespräch, ihren ersten Sieg gegen dich und
  erinnert an runde Tage
- **Taschenlampe:** „mach Licht“ — der ganze Bildschirm leuchtet, Antippen beendet es.
- **Radio-Favoriten mit freier Musik:** im Touch-Menü stehen jetzt Sender, deren Musik gemeinfrei oder frei
  lizenziert ist (Public Domain Classical und Schlager, TheRadio.CC, NCS Radio/Chill/House, Royalty Free 24/7)
  — gut, wenn du Videos von der Kugel machen willst. Bei NCS und Creative Commons gehören Titel und Künstler in
  die Videobeschreibung. Selbst gewählte Favoriten bleiben beim Update erhalten; SWR3 & Co. gibt es weiter
  per Sprache
- **Flüssiger:** schnelleres Zeichnen und Senden ans Display (volle 25 Bilder/s, auch mit Material)
- **Internet-Radio:** „spiel SWR3“, „mach Deutschlandfunk an“, „Radio aus“ — jeder Sendername (unbekannte
  sucht sie im Netz) oder Menü → Extras → Radio. Waagerecht wischen = nächster Favorit, senkrecht =
  Lautstärke; unten Sender und Liedtitel. Beim Sprechen pausiert es, zur Musik tanzt sie mit. Favoriten
  und ein Radio-Wecker werden auf der Einstellungsseite eingestellt
- **Einstellungen im Browser:** Menü → Extras → web zeigt eine Adresse; am Handy oder PC (im selben WLAN)
  öffnen. Abschalten/Abdunkeln, Schlaf und Nachtlicht, Anzeige (Ohren, Haare, Glow, obere Leiste,
  Lautstärke-/Akku-Bogen, spanische Wand, Uhr 12/24 h). Antippen der Kugel beendet es
- **Timer und Wecker per Touch:** Menü → Extras → Timer / Wecker, auf einem Zifferblatt (erst Stunden,
  dann Minuten)
- **Neues Spiel: Breakout** („lass uns Breakout spielen“) — rundes Feld, dein Schläger ist ein Bogen unten,
  Bonus-Kapseln (breiterer Schläger) und Herzen (Extraleben)
- **Von selbst:** ab und zu liest sie Zeitung (mit Lesebrille) oder zählt Schäfchen, die über einen Zaun
  springen — nachts manchmal im Schlaf
- **Haare:** „Haare an“, „rote Haare“ — drei gelockte Haare oben, die mit dem Kopf schwingen
- **Umziehen hinter der spanischen Wand:** wenn sie ein ganzes Outfit oder einen anderen eingebauten
  Look anzieht (auf der Einstellungsseite abschaltbar)
- **Lauschhand:** beim Zuhören gleitet eine Hand an den Kopf
- Ihre eigenen Bilder sind jetzt ausgemalt und passen besser aufs Display; „Sparkle“ ist jetzt ein
  Sternenstaub-Look; Sparkle und Hearts färben sich nach Stimmung; schnelleres Zeichnen (Augen, Glow, Ohren)
- Basis XiaoZhi 2.6.0; Aktivierungscode und Fehlergründe stehen auf dem Display

## Flashen

**Achtung:** Die volle Datei löscht dabei auch die gespeicherten Einstellungen (WLAN, Aktivierung,
gespeicherte Looks). Danach startet die Kugel wie neu. Ohne Datenverlust: siehe „Update ohne Datenverlust“.

### Variante A — im Browser (am einfachsten)
1. Chrome oder Edge öffnen: <https://espressif.github.io/esptool-js/>
2. Kugel per USB-C anstecken (Datenkabel, kein reines Ladekabel), **Connect**, Gerät
   „USB JTAG/serial debug unit“ wählen.
3. Flash Address `0x0`, Datei `ki-kugel-9.2.0-2026-12-22.bin` wählen, **Program**.
4. Nach „Done“ die Kugel kurz abstecken oder Reset drücken.

Klappt es nicht?
- Firefox und Safari können das nicht, nur Chrome oder Edge.
- Kein Gerät in der Liste: anderes Kabel oder anderen USB-Anschluss probieren. Unter Linux muss der
  Benutzer in der Gruppe `dialout` sein.
- „Failed to connect“: Ein anderes Programm (serieller Monitor, Arduino IDE) belegt den Anschluss — schließen.

### Update ohne Datenverlust
Läuft auf der Kugel schon eine frühere Version **dieser** Firmware, behält die Update-Datei WLAN,
Aktivierung und gespeicherte Looks. Gleich wie oben, aber Flash Address **`0xd000`** und Datei
`ki-kugel-9.2.0-2026-12-22-update.bin` — **nie an 0x0** schreiben, dann startet die Kugel nicht mehr
(dann einfach die volle Datei an 0x0 flashen). Kommandozeile:
`esptool --chip esp32s3 write-flash 0xd000 ki-kugel-9.2.0-2026-12-22-update.bin`
Bei Original-/Werks-Firmware oder Problemen immer die volle Datei nehmen.

### Variante B — Kommandozeile
```bash
pip install esptool
esptool --chip esp32s3 write-flash 0x0 ki-kugel-9.2.0-2026-12-22.bin
```
(Port wird meist selbst gefunden; sonst `-p /dev/ttyACM0` bzw. `-p COM5` ergänzen.)

## Erster Start
1. Die Kugel öffnet ein WLAN „Xiaozhi-…“. Mit dem Handy verbinden, im Browser das eigene
   WLAN eintragen. Sie merkt sich bis zu 10 WLANs; ein weiteres trägt man über das Menü ein
   (Extras → WLAN, zweimal tippen).
2. Danach zeigt sie einen **Aktivierungscode**. Auf <https://xiaozhi.me> ein Konto anlegen
   und das Gerät mit dem Code hinzufügen. Dort lassen sich Sprache, Stimme und Rolle einstellen.
   Die Kugel versteht die Wünsche auf Deutsch wie auf Englisch („Katze“ oder „cat“); ihre kurzen
   Bestätigungen („gern“ / „sure“) richten sich nach der Sprache, in der man mit ihr spricht.
3. Aufwecken mit **„Jarvis“** (englisch: „Dschar-wis“, Betonung vorn; deutlich, aus 0,5–1 m) oder kurz aufs Display tippen.
   Bei Musik oder Fernsehen im Raum geht das Weckwort leicht unter — dann lieber antippen.
   (Bis 9.0.0 hieß das Weckwort „Hi ESP“; das schlug auf der Kugel kaum an.)

## Was sie kann (Auswahl, einfach sagen)
- **Farben:** 33 Farben (z. B. gold, türkis, navy, rose, olive) für Augen, Kugel, Hintergrund,
  Brille, Brauen, Mund und Pupille gleichermaßen
- **Aussehen:** „Mach die Augen blau“, „Cute-Look“, „Brille auf“, „Kugel rot“,
  „Schuhe aus“, „2D-Modus“, „halt still“ / „beweg dich wieder“ (Kopf, Blick und Heranzoomen stehen; im 2D füllt das Gesicht dann den ganzen Schirm), „würfel dein Aussehen“, „merk dir das“ / „speichere als Outfit …“, „zieh Outfit … an“
- **Looks (eingebaut):** Roboter, Visier, Cute, Box, **Katze**, Pille, Pixel, Ei, Hex, **Otto**, **Kapsel**, **Alien**, **Alien green**, **Droplet**, **Flame**, **Gas flame**, **Beak**, **Sparkle**, **Hearts**, **Cloud** — „Beak-Look“: große Kulleraugen mit kleinem orangefarbenem Schnabel statt Mund; „Sparkle-Look“: Sternenstaub-Augen mit goldenem Schimmer, der sich nach der Stimmung färbt; „Hearts-Look“: Herzaugen mit schwebenden Herzchen; diese drei machen im Schlaf eine Schlafblase; „Droplet-Look“: himmelblauer Tropfenkopf mit runden weißen Augen und Wasser, das sich bewegt; wo du hintippst oder wischst, beginnt eine Welle, ebenso wo eine Fliege oder ein Schmetterling landet, und der Tropfen neigt sich mit dem Kopf. „Flame-Look“: der Kopf brennt wie ein altes Demo-Feuer („Gas flame“: dasselbe in Blau). Ins Mikrofon pusten lässt die Flammen flackern und sich ducken; lange und kräftig pusten bläst sie aus (Rauchwölkchen), dann lodert sie wieder auf. Fliegen und Schmetterlinge, die zu nahe kommen, verbrennen (sie ist traurig — oder freut sich hämisch, je nach Charakter). Im Schlaf wird das Feuer zur Glut (die Gasflamme zu einem kleinen blauen Flammenkranz), Pusten facht die Glut an. „Alien-Look“ bringt schräge schwarze Mandel-Augen auf einem weißen Tropfen-Kopf („Alien green“: grüner Kopf, ohne Glow). „Kapsel-Look“ bringt hohe,
  leuchtend cremeweiße Augen (fröhlich als Bogen, mit Bäckchen). „mach den Otto-Look“ bringt
  hellblaue Kastenaugen mit Bildschirmzeilen und einen kleinen gefüllten Mund (Strich, Lächeln, Hügel oder
  kleines „o“ je nach Stimmung, öffnet sich beim Sprechen). „sei eine Katze“ bringt
  Mandelaugen mit Schlitzpupille, Katzenohren auf der Kugel (im 2D-Modus als zwei Striche über den Augen), Schnauze mit Schnurrhaaren und Pfoten; ab und zu miaut sie, und statt des Fußballs spielt sie mit einem Wollknäuel
  (als Schuhe und statt der Hände)
- **Einzeln:** „Haare an / aus“, „blaue Haare“, „Katzenohren / runde Ohren / Ohren weg“, „orange Ohren“, „Ohren hinter den Kopf“,
  „Katzenschnauze“, „Schnurrhaare an/aus“, „Schnurrhaare pink“, „Linien-Augen“ / „Linien-Augen mit Umrandung“ („3D“ zurück), „Pfoten statt Hände“, „Stiefel an“, „Augenform Sechseck“,
  „Schlitzpupille“, „mach die Pupillen glatter“, „glatte Augenränder“
- **Mund/Brauen:** „Mund an“, „gefüllter Mund“, „Mund höher/breiter“, „runde Augenbrauen“, „Brauen braun“
- **Timer / Wecker:** „Timer 5 Minuten“, „erinnere mich in 20 Minuten an den Tee“ (zeigt „tea“), „weck mich um 7 Uhr“, „ist ein Wecker gestellt?“ — ein
  laufender Timer zeigt einen Ring, ein gestellter Wecker einen schwachen hellblauen Ring wie ein
  12-Stunden-Zifferblatt (Punkt = Weckzeit). Ein laufender Timer übersteht einen Neustart der Kugel
  (nicht aber Strom weg)
- **Gesten & Spaß:** „tanz mal“, „kick den Ball“, „spiel mit dem Ball“, „jonglier mal“, „winke mal“,
  „schlaf jetzt ein“ (schnarcht dann; im Schlaf weckt Antippen zuverlässiger als „Jarvis“), „Seifenblasen“, „lass eine Fliege / einen Schmetterling fliegen“,
  „zeichne ein Herz / einen Stern“, „hüpf mit den Augen“, „mach Froschaugen“, „gähn mal“, „streck dich“,
  „spring mal“, „erschrick dich“ / „buh“, „hüpf zurück“ — die ganze Kugel staucht sich, hüpft und
  streckt sich (bei Freude hüpft sie, bei einem Knall hüpft sie erschrocken zurück)
- **Für ihn malen:** „Ich möchte dir was malen“ — mit dem Finger auf dem Display malen, danach
  „Was habe ich gemalt?“ fragen; er schaut sich das Bild an und rät
- **Er malt für dich:** „Mal mir eine Katze / ein Auto / Pac-Man“ — die KI denkt sich eine Strichzeichnung
  aus, die Kugel malt sie mit Leuchtstift. „Mal mir eine Überraschung“ = Ratespiel („guess what it is!“).
  „Schau dir dein Bild nochmal an“ = er lässt sein eigenes Bild prüfen und bessert nach
  (die Bilder sind kindlich-einfach und gelingen nicht immer — das gehört zum Spiel)
- **Er komponiert:** „Spiel mir ein Lied“, „mach eine Melodie mit Glockenspiel“ — die KI erfindet
  Noten, die Kugel spielt sie (8–30 s, Chiptune oder Glockenspiel); manchmal summt er sie später nach
  — zu einem gemalten Bild spielt er oft eine passende Melodie
- **Galerie:** „Zeig mir deine Bilder“ — er malt seine letzten Bilder (bis zum Neustart) noch einmal,
  jedes mit seiner Melodie
- **Spiele zum Antippen:**
  - „Lass uns Simon spielen“ — vier farbige Tasten am Rand, er spielt eine Tonfolge vor, du tippst sie
    nach (das Viertel des Displays zählt); jede Runde ein Ton mehr
  - „Hütchenspiel“ — er zeigt den Ball unter einem von drei Bechern und mischt; tipp auf den richtigen
    (links/Mitte/rechts). Jede Runde schneller
  - „Tic Tac Toe“ — du bist das rote X, er das gelbe O; danach gleich die nächste Partie (Stand oben)
  - „Maulwurf hauen“ — 30 Sekunden lang Maulwürfe antippen, immer schneller
  - „Reaktionstest“ — tippen, sobald der Rand grün wird; 5 Versuche, dann der Schnitt in Millisekunden
  - „Memory“ — 8 verdeckte Kärtchen im Kreis um ihn, Paare finden mit möglichst wenig Versuchen
  - „Ballon“ — ins Mikrofon pusten bläst den Ballon auf; rechtzeitig aufhören, bevor er platzt
  - „Schere, Stein, Papier“ — gegen ihn, wer zuerst 3 Runden gewinnt
  - „Zahlenraten“ — du denkst dir eine Zahl, er rät und du sagst höher/tiefer
  - „Snake“ — die Schlange läuft auf einem runden Feld; wischen (oder in die Richtung tippen) lenkt,
    Futter macht sie länger und schneller, Rand oder sich selbst beißen = Ende
  - „Lass uns Breakout spielen“ — mit dem Bogen-Schläger unten (Finger) den Ball in die Steine lenken;
    fallende Kapseln machen den Schläger breiter, Herzen geben ein Extraleben
  - „Lass uns Ping Pong spielen“ (oder Menü → Spiele → gegen ihn → „round“ / „square“) — seine Augen
    werden zu Schlägern, die Pupillen fliegen zusammen zum Ball. Rund im Gesichtsfeld: dein
    Schläger ist der rechte Bogen, mit dem Finger am Rand führen; „eckig“ gibt das klassische Feld im
    Gesichtsbereich (rechter Schläger, Finger hoch/runter). Wer zuerst 5 Punkte hat;
    danach wird er wieder zum Gesicht. Ohne Finger spielt er beide Seiten; bei Langeweile spielt er
    auch von selbst allein — ein Finger im Feld steigt ein, Ansprechen beendet es. Klassische Pong-Pieptöne
  - **Abbrechen:** 1 Sekunde aufs Display drücken
  - Er legt danach selbst auf; Ansprechen („Jarvis“) beendet das Spiel, bei Tic Tac Toe auch 20 s ohne
    Zug
  - **Rekorde** bleiben gespeichert (neuer Rekord: „NEW RECORD!“ + Applaus); „Was sind meine Rekorde?“,
    „Lösch den Maulwurf-Rekord“ / „Lösch alle Rekorde“
- **Menü (ohne Sprache / ohne Internet):** lang aufs Display drücken. Drei Felder:
  **Spiele** (allein | gegen ihn), **Extras** (Uhr, Timer, Wecker, Radio, WLAN einrichten, Bewegung an/aus,
  web = Einstellungen im Browser), **Einstellungen** (Lautstärke, Effekte, Helligkeit). Die Mitte geht zurück bzw. schließt. Die Spiele laufen ganz auf der Kugel
- **Lautstärke:** „Effekte leiser / aus“ (Ball, Brabbeln, Spielgeräusche … getrennt von Sprache und
  Wecker), „zeig die Lautstärke dauerhaft an“, „zeig den Akkustand an“, „zeig das WLAN-Signal an“
  (kleines WLAN-Symbol am rechten Rand: weiß = gut, orange = schwach, rot = sehr schwach)
- **Wetter:** einmal die Stadt sagen („meine Stadt ist Hamburg“) — danach holt sie das Wetter alle
  30 Minuten selbst (Open-Meteo). „Zeig die Wetter-Uhr“ = Uhrzeit, Wetter-Symbol, Temperatur,
  Höchst-/Tiefstwert und Regenwahrscheinlichkeit. Sagt die KI das Wetter an, reagiert das Gesicht:
  Regen oder Schnee fällt übers Gesicht, bei Wind wehen Böen vorbei, bei Hitze schwitzt sie, bei
  Kälte zittert sie. Regnet es draußen, schaut sie ab und zu von selbst nach oben
- **Charakter:** sie hat eine eigene Art — „sei grummelig / fröhlich / schüchtern / verschlafen / normal“
  ändert, wie sie redet und sich bewegt (bleibt nach dem Neustart). Sie hat eine Lieblingsfarbe, einen
  Lieblings-Look und eine Farbe, die sie nicht mag („Was ist deine Lieblingsfarbe?“), kennt die
  Tageszeit, wie lange du weg warst und was sie in der Zeit gemacht hat („Was hast du gemacht, während
  ich weg war?“), und weiß, wie sie gerade aussieht.
  **Sie lernt dich kennen:** sie zählt Gespräche, Spiele und Streicheleinheiten, merkt sich dein
  Lieblingsspiel, die übliche Tageszeit und ein paar gemeinsame Momente und begrüßt dich nach einer
  längeren Pause freudig (nie mit Vorwürfen). Siege und Niederlagen merkt sie sich — nach einer
  Pechsträhne schaut sie misstrauisch, nach einer Siegesserie siegessicher. Ab und zu **will sie selbst
  spielen**: sie schaut dich an, eine Gamepad-Blase erscheint, und sie fängt allein mit Pong an — ein
  Finger darauf steigt ein
- **Von selbst:** brabbelt ab und zu, beschäftigt sich bei Langeweile (Ball, Blasen, Fliege,
  Schmetterling, Zeichnen, Musik mit Summen, Spielen mit Konsolen-Tönen, Tic Tac Toe gegen sich selbst,
  Maulwurf hauen allein — Antippen weckt ihn trotzdem wie immer), gähnt beim Einschlafen und streckt
  sich beim Aufwachen, **tanzt mit**, wenn im Raum Musik mit deutlichem Takt läuft (Kopf und Füße im Takt)
- **Uhr:** senkrecht übers Display wischen (Klappuhr → Analog → Wetter-Uhr → Gesicht);
  waagerecht wischen = streicheln (mehrmals schnell hintereinander = kitzeln), lang drücken = Menü

## Hinweise
- Im Akkubetrieb dunkelt die Kugel nicht mehr nach einer Minute ab; sie schaltet sich nach 30 Minuten
  ohne Gespräch selbst aus (am USB nie).
- Die Firmware meldet sich als Version 9.2.0, damit XiaoZhi sie **nicht** automatisch durch
  die Original-Firmware ersetzt. Wer zur Original-Firmware zurück will, flasht diese neu.
- Gespräche laufen über die Server von xiaozhi.me (Cloud). Gesicht, Töne und Animationen
  laufen komplett auf der Kugel. Ein gemaltes Bild geht nur dann an den Server (Bilderkennung),
  wenn man fertig gemalt hat bzw. danach fragt — gespeichert wird es auf der Kugel nicht.
  Seine eigenen Bilder schickt er nur, wenn man ihn bittet, sie nachzusehen.
- Wetter: Ist eine Stadt eingestellt, schickt die Kugel alle 30 Minuten nur deren Koordinaten an
  api.open-meteo.com (einfaches HTTP, ohne Konto). Wetterdaten von Open-Meteo.com (CC BY 4.0).
- Die Kugel meldet sich alle 2 Sekunden im eigenen WLAN (UDP-Port 4210, nur lokales Netz, nicht ins
  Internet) mit Name, Look und Stimmung — für das Zusammenspiel mit weiteren Gesichtern. Von anderen
  Geräten nimmt sie nur Look-Befehle an (Look, Farbe, Pupille, Brauen, Mund).
- Radio: Sendernamen werden bei api.radio-browser.info nachgeschlagen, der Ton kommt direkt vom Sender.
  Sonst wird nichts gesendet.
- Die Einstellungsseite läuft nur, solange man sie im Menü öffnet (Extras → web), im eigenen Netz und
  ohne Passwort; Antippen der Kugel beendet sie.
- Lizenzhinweise der enthaltenen Software (XiaoZhi, ESP-IDF, LovyanGFX u. a.): `LIZENZEN.txt` —
  bei einer Weitergabe bitte immer mitgeben.
