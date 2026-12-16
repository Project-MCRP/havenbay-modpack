# Minecraft Roleplay – Modpack

Modpack für den privaten deutschen Roleplay-Server (Stadt-RP in Haven Bay, Closed Alpha). Mitspielen geht nur nach Antrag im Discord (#mitspielen).

Du brauchst **Minecraft Java Edition** (gekauftes Konto) und einen Launcher. Am besten nimmst du **Prism Launcher**, denn nur dort (und in MultiMC) aktualisiert sich das Modpack von selbst.

## Prism Launcher (empfohlen, Auto-Update)
1. Prism installieren: https://prismlauncher.org und mit dem Microsoft-Konto anmelden.
2. **Instanz hinzufügen** → links **Importieren** → diesen Link einfügen → OK:
   `https://raw.githubusercontent.com/Project-MCRP/havenbay-modpack/main/rp-neu-prism.zip`
3. Instanz starten. Beim ersten Start installiert ein kleines Fenster das Modpack. Optionale Mods einfach angehakt lassen. Fragt Prism nach Java, wähle „automatisch herunterladen“ (Java 25).
4. Mehrspieler → **„Minecraft Roleplay“**.

Updates kommen von selbst bei jedem Start. Sagt der Server „Modpack veraltet“, starte das Spiel einfach neu. Deine Tasten und Serverliste bleiben dabei erhalten.

## MultiMC
Wie Prism: **Instanz hinzufügen** → **Aus Zip importieren** → gleicher Link. Unterschiede:
- Java 25 musst du selbst installieren (z. B. Adoptium Temurin 25) und in MultiMC auswählen.
- Fehlt das Auto-Update, prüf unter Instanz bearbeiten → Einstellungen → Eigene Befehle den Pre-Launch-Befehl. Er muss so lauten:
  `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Project-MCRP/havenbay-modpack/main/packwiz/pack.toml`

Mit MultiMC ist das Modpack noch nicht getestet.

## Modrinth App (ohne Auto-Update)
1. `rp-neu.mrpack` herunterladen: `https://raw.githubusercontent.com/Project-MCRP/havenbay-modpack/main/rp-neu.mrpack`
2. Links **+** → **Aus Datei importieren** → Datei wählen → Installieren.

**Update:** Die neue `rp-neu.mrpack` wieder importieren. Vorher `options.txt` sichern, wenn du Tasten geändert hast.

## Andere Launcher
- **ATLauncher, GDLauncher:** nicht getestet. Kann dein Launcher eine `.mrpack`-Datei importieren, geht es wie bei der Modrinth App, aber ohne Auto-Update.
- **CurseForge App:** geht nicht. Sie kann keine `.mrpack` öffnen, und unsere Mods liegen auf Modrinth, nicht auf CurseForge. Bitte nimm Prism.

## Inhalt
- `rp-neu-prism.zip`: Prism/MultiMC-Instanz (Auto-Update über packwiz)
- `packwiz/`: das Modpack für das Auto-Update (`pack.toml`, `index.toml`, `mods/`)
- `rp-neu.mrpack`: immer die aktuelle Version für die Modrinth App
- `versionen/`: ältere `.mrpack`-Stände

## Versionen
| Version | Datum | Änderung | sha256 (`.mrpack`) |
|---|---|---|---|
| 0.30.0 | 13.12.2026 | Neue Darkpad-Karte mit Legende nach Kategorien, Infokarte beim Überfahren, Namen der Gebiete und Knopf „Auf mich zentrieren“; die Karte öffnet sich immer auf der eigenen Position. Neue Übersichtsseite mit Reitern, Kacheln mit Bildern und Mausrad-Scrollen (Shop-Menüs), Esc schließt nur das oberste Fenster und lässt die Übersicht offen. Das R-Menü bleibt beim Rechtsklick auf Figuren und Möbel stehen. Fahrräder zeigen nur ihre eigene Lampe, Darkpad-Apps laufen wieder zuverlässig, die Energieleiste zeigt den durch Verletzung gesperrten Teil. |
| 0.30.1 | 13.12.2026 | Serverliste: Eintrag „Haven Bay (Testserver)“ mit der Adresse dev.havenbay.de (neue Installationen; bestehende Serverlisten bleiben unverändert). Mods wie 0.30.0 | `ae7898c6a04f4c4ab4b127d2572d13486715e6be56e56787a738309f0a2c4b7f` |
| 0.30.2 | 13.12.2026 | rp-client 0.258.0: Einreise- und Einwilligungsfenster größer mit sichtbarer Scrollleiste, Weiter-lesen-Hinweis und laufender Uhr, Fenster öffnen gleich in der richtigen Größe. Sprachchat ohne Hall: Sound Physics Remastered wirkt nicht mehr auf Simple Voice Chat (Datei soundphysics.properties wird bei jedem Update gesetzt). Mods sonst wie 0.30.1 |
| 0.30.3 | 13.12.2026 | rp-client 0.259.0: Bildschirmanzeigen (HUD) bleiben bei offenem Chat sichtbar, Größenmeldungen der Fenster werden gebündelt. Mods sonst wie 0.30.2 |
| 0.30.4 | 13.12.2026 | rp-client 0.261.0: Esc beendet das Training, Stummschalten im Anruf. Mods sonst wie 0.30.3 |
| 0.30.5 | 13.12.2026 | rp-client 0.265.0: Minimap standardmäßig an, Minecraft-Tutorial aus, Stadtführung, Bewusstlos gedämpft hören. Mods sonst wie 0.30.4 |
| 0.30.6 | 13.12.2026 | rp-client 0.269.0 und rp-emotes 0.20.0: Funkgerät mit Taste N öffnen, Fernglas-Zoom mit Mausrad, Nebenhand aus, Casino-Stimme abschaltbar, R-Menü zeigt die angeklickte Figur, im Wasser bleibt man beim R-Menü oben, Kabelbinder eigene Optik. Mods sonst wie 0.30.5 |
| 0.30.7 | 13.12.2026 | rp-client 0.270.0: Man läuft nicht mehr durch Fahrzeuge, sondern dagegen und kann auf Dächern stehen. Mods sonst wie 0.30.6 |
| 0.30.8 | 14.12.2026 | rp-client 0.272.0: Das Darkpad hat sofort die richtige Größe (auch beim Wechsel der Ansicht), Narrator standardmäßig aus, dazu eine neue App für Mitteilungen. rp-emotes 0.21.0: neue Sitzpose „festhalten“ für Mitfahrer auf dem Quad. Mods sonst wie 0.30.7 |
| 0.30.9 | 14.12.2026 | rp-client 0.273.0: Dienstzeile über der Minimap, die Arbeit-App zeigt den Dienstbeginn mit Ort und Wegpunkt-Knopf. Mods sonst wie 0.30.8 |
| 0.31.0 | 14.12.2026 | rp-client 0.274.0: tiefere Kamera und Sichtfeld-Effekt bei Geschwindigkeit auf Zweirädern. Mods sonst wie 0.30.9 |
| 0.31.1 | 14.12.2026 | rp-client 0.276.0: anonym anrufen, Sack-Anzeige über dem Kopf (blendet die Minimap aus, auch bei Ausweiskarten und Namensschildern). Mods sonst wie 0.31.0 |
| 0.31.2 | 14.12.2026 | rp-client 0.277.0: Die Fensterposition wird nach dem Start wiederhergestellt. Mods sonst wie 0.31.1 |
| 0.31.3 | 14.12.2026 | rp-client 0.278.0: Das Haven-Bay-Emblem erscheint im Kopf der Overlays. Mods sonst wie 0.31.2 |
| 0.31.4 | 14.12.2026 | rp-client 0.279.0: Das Haven-Bay-Emblem erscheint auf der Darkpad-Startseite. Mods sonst wie 0.31.3 |
| 0.31.5 | 14.12.2026 | rp-client 0.280.0: Pannenruf-Kachel und Stadtdienst-Rolle im Darkpad. Mods sonst wie 0.31.4 |
| 0.31.6 | 14.12.2026 | rp-client 0.281.0: Die Fahrzeug-App zeigt Tuningstufen und den Tuner-Auftrag, Übersetzungen ergänzt. Mods sonst wie 0.31.5 |
| 0.31.7 | 14.12.2026 | rp-client 0.283.0: Das Charakter-Menü öffnet schneller, der gewählte Hautton färbt auch Gesicht und Hände, die Figur in den Menüs lässt sich mit der Maus drehen. Mods sonst wie 0.31.6 |
| 0.31.8 | 15.12.2026 | rp-client 0.290.0: Ein Tipp auf die Darkpad-Karte setzt den Wegpunkt sofort, die Minimap erscheint, sobald ein Wegpunkt gesetzt ist, Mitteilungen bekommen einen Knopf zum Öffnen der App. Dazu neue Rauscheffekte (Unschärfe, Taumeln, Wellen im ganzen Bild, stärkeres Doppelbild), Fahrzeug-Karosserieteile und Neigung, die eigene bewusstlose Figur liegt auch in der Außenansicht. Mods sonst wie 0.31.7 |
| 0.31.11 | 15.12.2026 | rp-client 0.297.0: Neuer Charakter-Editor bei der Einreise (ganze Figur drehbar, Gesicht, Augen, Mund, Haare, Körper, Würfeln und Sperren), Absturz bei glatten Straßen behoben. Mods sonst wie 0.31.10 |
| 0.31.12 | 15.12.2026 | rp-client 0.298.0: Die Tastenbelegung wird einmalig auf den Haven-Bay-Standard gesetzt, auch in bestehenden Installationen (Darkpad auf Tab, Funk auf V, Sprachchat-Menü auf Komma), mit einem Hinweis im Chat. Mods sonst wie 0.31.11 |
| 0.31.13 | 15.12.2026 | rp-client 0.299.0: Vogelgezwitscher, Wellen und andere Außengeräusche verstummen unter Tage, in Minen, Höhlen und dunklen Räumen. Mods sonst wie 0.31.12 |
| 0.31.14 | 15.12.2026 | rp-client 0.304.0: Rausch wirkt sanfter und baut sich über Minuten auf, mit leichtem Taumeln beim Gehen, dezenten Bildeffekten und einer Anzeige je Substanz mit Stufe. Unter Tage klingt es nach Höhle (Raumton, Tropfen, fernes Knacken), und in den großen Minenräumen hallt die Sprache mit Echo. Der Mund bleibt auch mit Kopfschmuck ohne Gesicht an. Mods sonst wie 0.31.13 |
| 0.31.15 | 16.12.2026 | rp-client 0.309.0: Darkpad und Overlay-Fenster öffnen sich gleich in der richtigen Größe, auch unter Windows. Das Darkpad hat eine neue Leiste oben, Dokumentkarten lassen sich verschieben, das Fernglas zoomt bis 16x, der Umgebungston ist standardmäßig auf 30 %, und es gibt eine Taste für den Suchscheinwerfer sowie einen Fachgebiet-Knopf. Im Charakter-Menü stehen jetzt Anleitungen. Mods sonst wie 0.31.14 |
| 0.31.10 | 15.12.2026 | rp-client 0.294.0, rp-emotes 0.22.0: Der Mund bewegt sich beim Sprechen mit glatten Lippen und einer stufenlosen Öffnung, Augenlider blinzeln und schließen sich bei Rausch, Bewusstlosigkeit und Schlaf (zunächst nur auf eigenen Gesichtern). Neue Hautton-Palette mit zwölf Tönen. Die Armbreite folgt der Figur, Handschellen und Kabelbinder passen auch auf schmale Arme. Mods sonst wie 0.31.9 |
| 0.31.9 | 15.12.2026 | rp-client 0.292.0: Die Darkpad-Karte öffnet als Luftbild mit Vierteln und allen Ebenen, die Route bleibt auch dort sichtbar. In der Arbeit-App gibt es die Streife-Karte (Viertel wählen, Wegpunkt zeigen, Streife beenden), Aufträge zeigen die Zeit nach Annahme und den Weg zum Auftragsbrett. Der Motorton passt zur neuen Tachokurve. Mods sonst wie 0.31.8 |
| 0.29.0 | 12.12.2026 | Darkpad überarbeitet: Wohnen mit „Mein Zuhause“ und „Grundstücke“, Rechnungen als klare Liste, Fahrzeugverwaltung mit Orten, Wegpunkt und Leihzeile im Fahrzeug-HUD, Arbeitsgebiete auf Minimap und Karte, Aufträge mit Wegpunkt, Texte lassen sich markieren und kopieren, Ausweiskarten, Tempomat auf der mittleren Maustaste, Popups schließen mit Esc, größeres Roulette. Optionaler FPS-Zähler, Sprachzeilen der Figuren ohne Hall (Sound Physics), neue Boxkamera, Laufband-Lauf überarbeitet, Hanteln, Bankdrücken, Boxen und Klettern an der Kante als Animationen (rp-client 0.250.0, rp-emotes 0.19.0) | `3179c8b18a49af3fcc4a4ff268964e567e2e47b994d7371a678311a742c5f6eb` |
| 0.28.0 | 11.12.2026 | Bildschirmanzeigen überlappen sich nicht mehr, auch nicht in kleinen Fenstern; Funk- und Hinweiszeilen nutzen den freien Platz, gekürzte Texte enden mit Auslassungspunkten. Über der Minimap stehen Straße, Bezirk und Blickrichtung. Arbeit-App: Personalseite mit Gehaltstabelle, Suspendierung, Abwesenheiten und Dienstminuten, Befähigungen zum Abhaken für die Leitung und eigene Befähigungen unter „Mein Dienst“. Casino: Sprechblasen am Tisch und Hilfekarte beim ersten Besuch. Firmen-App: Werbung schalten (rp-client 0.228.0) | `b6980e250e8cce38109a15109214d7da19084028c30b436ac51eab1913afb335` |
| 0.27.0 | 11.12.2026 | Casino: Spielautomat „Hafenglück“ mit Walzen und Gewinntabelle, Krabbenrennen mit Quoten und Einsätzen, Chip-Anzeige und Hilfekarten. Geschick-Momente mit Zeitring, Lauf-Spiel am Laufband, Gefängnis-Arbeit mit Medaillenkarte, neue Animationen (Trinken, Training an Laufband, Hanteln und Boxsack). Nachts mit Shader dunkler, Sicht und Ton bei Bewusstlosigkeit gedämpft, Taschenlampe an Wänden repariert, Knöpfe in Einblendungen zuverlässig (rp-client 0.223.0, rp-emotes 0.16.0) | `bb51ef7620276208bf1782d6fa7b1f2b1a73fb2583a16ac19f22423b4c4adb5f` |
| 0.26.0 | 09.12.2026 | Kleidung ist ausgebaut: Muster auf Kleidungsstücken, die Anzugweste verschwindet unter dem Sakko, Haare sitzen an der richtigen Stelle, Hut und Brille lassen sich zusammen tragen. Im Kleidungsladen probierst du Teile an deiner eigenen Figur an, mit Farbe und Muster. Neu für Streams (optional): Mit den Java-Argumenten `-Drp.windowTitle=Name` (mit `{name}` für den Spielernamen), `-Drp.windowMonitor` und `-Drp.noFocusOnStart=true` bekommt jede Instanz ihren eigenen Fenstertitel, das Fenster merkt sich seine Position, der Bildschirm ist wählbar und der Fokus beim Start abschaltbar. Ohne diese Einstellungen ändert sich nichts (rp-client 0.220.1) | `723b62149bd14a2e779e1f315ff054b5e53371292dc0ce8b698857009dc52595` |
| 0.25.0 | 09.12.2026 | Kleidung als eigene Schicht im Spiel mit Figur, Hautton und Haaren. Die Darkpad-App „Rezepte“ ist neu, das Darkpad hat runde Ecken, größere Schrift, Vorgänge und Durchsuchungsbeschlüsse. Fahrzeuge haben einen Leerlauf-Ton und eine frei drehbare F5-Kamera, Haltezeiten zeigen einen Zeitbalken. Distant Horizons ist als optionale Mod dabei (Standard aus) (rp-client 0.219.0) | `1946a4475aad11dd6c53d514edcaba7017248a6e1d06adff9000eb52b7551b3f` |
| 0.24.0 | 07.12.2026 | Das Darkpad hat eine eigene App „Aufträge“, die Arbeit-App zeigt nur noch die Laufbahn. Der Stadt-Ankauf zeigt die Warennamen vollständig, jede Ware in zwei Zeilen. Der Suchscheinwerfer des Hubschraubers leuchtet auf Wasser die Oberfläche statt den Grund aus (rp-client 0.201.1) | `529557611100ee15b6d4e3d84727e680a5e6d27fe9b6137d8fed1350f1f54c27` |
| 0.23.0 | 07.12.2026 | Das Darkpad hat einen Geräterahmen mit runden Ecken: zugeklappt wirkt es wie ein Smartphone, aufgeklappt wie ein Tablet. Das Karriere-Overlay bricht Text um und ist auf Englisch, Spanisch, Französisch und Italienisch übersetzt, und die aufgeklappten Mitteilungsspalten werden nicht mehr abgeschnitten (rp-client 0.200.0) | `b8495cde66c5236ae2e78ede1e5d74b0d26c6e94cfa5fe64534bcb7728557738` |
| 0.22.0 | 07.12.2026 | Das aufgeklappte Darkpad behält in jedem Fensterformat sein Tablet-Format (16:10), sitzt mittig mit Abstand oben und unten und wird nicht mehr in die Breite gezogen. In der Immobilien-App ist die Seitenleiste schmaler und die Kartenlegende bleibt sichtbar (rp-client 0.199.0) | `0ad585d1fe209c3c102118b08214db12845cc3d6e056f9759a5dc74ba647fec9` |
| 0.21.0 | 07.12.2026 | Der Hubschrauber hat einen eigenen Rotorton, und im Fahrzeug folgt die Kamera dem Cockpit. Neu sind ein Fahrzeug-Display mit Tempo, Tank, Kennzeichen, Gang, Blinker und Licht, Hinweise und Rückfragen im Darkpad-Stil, ein Verletzungs-Display und Bildschirm-Überblendungen. Das Darkpad gibt es jetzt auch auf Englisch, Spanisch, Französisch und Italienisch, und beim Zielen folgen Körper und Waffe dem Fadenkreuz (rp-client 0.198.0) | `9e753eebc63c03e1d946d604ed8c009201c205c777224f62bfaea1752935fd80` |
| 0.20.0 | 06.12.2026 | Die Immobilien-App im Darkpad zeigt die Parzellenkarte, Mieten und den Umzug mit Übergang. Dazu kommen das Radialmenü per Ziffernblock, ein Trefferbild am Schießstand, Positionslichter an Hubschraubern und Booten, Mitneigen in Kurven mit Kamera, Schlüssel teilen per Personenwahl und ein aufgeräumtes Pausemenü mit „Hilfe & Support“ (rp-client 0.187.0) | `77d63d0131cfcb018a7cf46d14ffd939d4c4dceae645e042d98d2d21343c8feb` |
| 0.19.0 | 06.12.2026 | In der Darkpad-App „Firma“ lädst du Personen mit Kontonummer, Telefonnummer oder RP-Namen ein; passen mehrere Personen, wählst du sie aus einer Liste aus (rp-client 0.175.0) | `1c6a231b090cbb785a4b8ca29e775e2689a9d46ab92438574852dcfab773979c` |
| 0.18.0 | 05.12.2026 | Im Darkpad gibt es die App „Firma“: Name, Nummer und Konto für Inhaber und Prokura, Mitglieder und Telefondienst (rp-client 0.172.0) | `e70be6649c2d02ba96421aa5dc703483618f75830741f1b4845e435df3d4666e` |
| 0.17.0 | 05.12.2026 | Fahrzeuge fühlen sich ruhiger an: Mitfahrende neigen sich mit dem Fahrzeug, der Körper dreht sich weicher, die eigene Sirene ist im Fahrzeug gedämpft, Tastennamen sind kürzer, Hitbox-Namensschilder entfallen. Flugzeuge haben Positionslichter, Ampeln leuchten sichtbar (rp-client 0.171.0, rp-emotes 0.15.2) | `dcfaa1617fb44f867dbe0a40ed4f824aa9b22bf91fecdf7c445c9c175fcbed31` |
| 0.16.0 | 05.12.2026 | Neu sind eine Übung im Fitnessstudio, eine Vorschau auf Verletzungen, der Rucksack sichtbar auf dem Rücken, ein Schalter für Töne und das Nachschlagen mit Rubriken (rp-client 0.168.1). Außerdem gibt es optional Shader: Iris und das leichte Shaderpack MakeUp Ultra Fast sind angehakt wählbar und standardmäßig aus; einschalten unter Optionen → Videoeinstellungen → Shader-Pakete. Scheinwerfer, Blaulicht und Autoscheiben sind jetzt auch mit Shader sichtbar. Shader schaltest du mit F7 ein und aus; die übrigen Iris-Tasten sind unbelegt, damit sie nicht mit unseren Tasten (R, I, K) kollidieren | `45c865c8f1d159dcfda8743d8fbb6c04b30e133963182449de8c93765bc55e3e` |
| 0.15.0 | 05.12.2026 | Fahrzeuge haben jetzt in fünf Modellen echtes Glas in Scheiben und Fenstern; das Darkpad zeigt 17 Kacheln; neu ist das Nachschlagen mit Leitfäden, in denen Spielerinnen und Spieler Regeln und Abläufe selbst finden können (rp-client 0.164.0, rp-emotes 0.15.1) | `fd9ecd23528a19faa1227b8feb9f9231ac8a291ec9495559528ffa393138b5b1` |
| 0.14.0 | 05.12.2026 | Sichtweite jetzt 16 statt 12 (bei schwächerem Rechner unter Optionen → Grafik senken); automatische Außenansicht beim Einsteigen ins Fahrzeug; sichtbare Scheinwerfer mit Lichtkegel auf der Straße, Fahrzeuglichter folgen Rampen und glatten Straßen; Umgebungsgeräusche werden im Fahrzeug gedämpft; keine schwebenden Arme mehr in der Ego-Ansicht beim Ablegen (rp-client 0.159.0, rp-emotes 0.15.1) | `19a185ad8eff8a222b8a084d63fb3563107d0181c6bc97ddb54597c60d54ca44` |
| 0.13.0 | 05.12.2026 | Brandung an der Küste; eigenes Sound-Menü mit Reglern nach Rubriken (Optionen → Musik & Geräusche); Meeresrauschen wird drinnen und unter Wasser leiser; neu dabei Sound Physics Remastered (optional, Wände dämpfen Geräusche, Hall in Räumen); kein Geräusch mehr beim Klick auf fremde Schilder (rp-client 0.156.0, rp-emotes 0.15.0) | `096cd8adf90318508618eb698f5fb797c4bca7c2f36b12fb0574f50e08c1d441` |
| 0.12.0 | 04.12.2026 | Glatte Straßen ohne Halbstufen, auch in Kurven und auf schrägen Straßen; Kennzeichen und Fahrzeuglichter folgen der Neigung; Grundstücksgrenzen mit Adresse; Darkpad mit Hinweisen, Notruf, Tastenfeld und Anrufen; eigenes Mündungsfeuer und Einschläge; Megafon-Taste (Maustaste 5); Umgebungsgeräusche; bessere Fahrzeug-Kamera (rp-client 0.151.0, rp-emotes 0.15.0) | `5ff95f707011b1b6a0ce9e9656341ba91f832db00f83e29b9f4f886fff79330a` |
| 0.11.0 | 30.11.2026 | Neue Lebensanzeige über der Hotbar (Hunger, Energie, Ausdauer), Charakter-Menü (Taste I), Funkgerät-Overlay, sichtbare Verbände, Blaulicht und Scheinwerfer an Fahrzeugen, Feuer- und Raucheffekte, bessere Fahrzeug-Kamera (Taste Punkt), neue Kletter-Animationen (rp-client 0.105.0, rp-emotes 0.15.0) | `df83b98fc68ec85d01bf6c31949d1cd7cb13d0fb542c1125eaa93c28ef7985ab` |
| 0.10.0 | 28.11.2026 | Darkpad-Kacheln Gesetze, Fähigkeiten und Hotelzimmer (rp-client 0.71.0, rp-emotes 0.13.2) | `c2f3a7e05f5257fcec6655d17c1bfc1c84e4edc28c39f2d320d1a775eb20d7b5` |
| 0.9.0 | 28.11.2026 | Casino-Tischansicht, Darkpad-Kachel Karriere, Rucksack-Platz, Wetter und Schnee, Rausch-Effekte, Leitstelle, Fristen bei Aufträgen, flüssigere Minimap (rp-client 0.68.0, rp-emotes 0.13.2) | `3f523179036efa91e12ba0ed9127f1974d22c4bbb6f75241666ccef343eb1848` |
| 0.8.0 | 28.11.2026 | Neue Overlay-Menüs im Hafenstein-Stil (Bank, Shop, Auswahl), Kleinfixes im Darkpad und R-Menü, Währung Dollar (rp-client 0.58.2, rp-emotes 0.13.2) | `c7e5dc04572f863af27d9c5fdd4980533d228c982eb5af83f6d95c3b9a94cc0b` |
| 0.7.8 | 28.11.2026 | Inventar mit Ausrüstungs-Slots, Dokumente-App im Darkpad, größere Kofferräume, Langwaffen-Holstern (rp-client 0.47.0, rp-emotes 0.13.2) | `be9eb464f0c4faa219cc1334c07ec36635cfdda20da6cb047cd94375b9e1d289` |
| 0.7.7 | 28.11.2026 | Kleinfixes (Arzt-Ansicht, Ablegen, Darkpad), Pack-Version als Marker-Mod `rp-modpack` (rp-client 0.46.1, rp-emotes 0.13.0) | `af9fd633f49e7efd99f965473d3c0cc4d5c72d48848cb7b8cd5fdfc9e15cae79` |
| 0.7.6 | 28.11.2026 | Arzt-Untersuchung, Ablegen statt Wegwerfen, Funkgerät an der Brust, Modpack-Prüfung beim Verbinden (rp-client 0.45.0, rp-emotes 0.12.0) | `bfc02cbed2d47082f80ea7c47d90893b78ddf49422461bf80dafcc266cbfb082` |
| 0.7.0 | 27.11.2026 | Auto-Update für Prism/MultiMC (packwiz). rp-client meldet dem Server seine Version | `297c3a6f0dec97a4c7c323157034b9be98b5bbf46790ee4618e42e7f391677bb` |
| 0.6.2 | 27.11.2026 | Server „Minecraft Roleplay“ in der Serverliste eingetragen | `482ea8768c6ee58a705c1f0b03b5b8fcdff5dba0e62828307368144b1682400c` |
| 0.6.1 | 27.11.2026 | Suchscheinwerfer-Taste `^` (Mac `<`), LambDynamicLights optional | `4e5ccd234d95f45b84dd29292e72f19dacbd305956f2566402b6cc59cda73add` |

## Lizenzen und Datenschutz
Fremde Mods (Fabric API, Simple Voice Chat, Sodium u. a.) sind im Pack **nicht enthalten**, sondern nur als Download-Link auf Modrinth eingetragen. Der Launcher lädt sie dort direkt, es gelten deren Lizenzen.

**Optionale Shader (Standard aus):** Iris Shaders 1.11.4 (https://modrinth.com/mod/iris, LGPL-3.0-only, nur als Link) und das Shaderpack MakeUp - Ultra Fast 9.6b von KDXavier (https://modrinth.com/shader/makeup-ultra-fast-shaders, https://github.com/javiergcim/MakeUpUltraFast, Lizenz LGPL-3.0-or-later, Quelltext liegt im Zip). Das Zip wird unverändert vom Launcher bei Modrinth geladen. Lizenztext und Credits des Shaderpacks liegen unter `lizenzen/`. Unsere festen Einstellungen stehen in `packwiz/shaderpacks/MakeUp-UltraFast-9.6b.zip.txt`, die Voreinstellung (Shader aus) in `packwiz/config/iris.properties`. Einschalten: Optionen, Videoeinstellungen, Shader-Pakete.

Die eigenen Mods `rp-client` und `rp-emotes` sind für die Nutzung auf diesem Server bestimmt. Alle Rechte vorbehalten. Weitergabe oder Nutzung auf anderen Servern nur mit Erlaubnis.

Die Prism-Zip enthält `packwiz-installer-bootstrap.jar` (MIT-Lizenz, https://github.com/packwiz/packwiz-installer-bootstrap; Lizenztext liegt daneben). Beim Start fragt der Launcher GitHub und Modrinth nach Updates. Dabei sehen diese Dienste deine IP-Adresse. Mehr dazu in #datenschutz.

Kein offizielles Minecraft-Produkt. Nicht von Mojang oder Microsoft genehmigt oder mit ihnen verbunden.
