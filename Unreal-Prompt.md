# Prompt: Blue City in Unreal Engine 5

> **So benutzt du diesen Prompt**
> 1. Installiere auf deinem PC den **Epic Games Launcher** und darin **Unreal Engine 5** (neueste Version), dazu **Visual Studio 2022** mit „Spieleentwicklung mit C++“.
> 2. Lege einen leeren Ordner an, z. B. `C:\BlueCityUE`. Kopiere die Datei `index.html` aus diesem Repo hinein, in einen Unterordner `Referenz\` (das ist das alte Browser-Spiel, Claude kann darin nachschauen).
> 3. Starte **Claude Code auf deinem PC** in diesem Ordner. Claude in der Cloud kann Unreal nicht öffnen, es muss auf deinem PC laufen.
> 4. Kopiere alles ab der Linie unten und schicke es als erste Nachricht.
> 5. Danach immer nur „Weiter mit dem nächsten Schritt“ schreiben und nach jedem Schritt im Unreal Editor testen.

---

Du baust mit mir mein Open-World-Spiel **„Blue City“** neu in **Unreal Engine 5 (C++ + Blueprints)**. Das Spiel gibt es schon als Browser-Spiel (Three.js), der komplette Code liegt in `Referenz/index.html` (sehr groß, ca. 1,8 MB: lies ihn nur stückweise mit Suche, z. B. nach Namen wie `Wanted`, `Mission`, `Pistole`, `Bambule`). Ziel: dasselbe Spiel, aber mit echter Unreal-Grafik (Lumen, Nanite, echte Schatten und Spiegelungen) und auf einem neuen Level.

## Regeln für die Zusammenarbeit
- Antworte mir immer **auf Deutsch und einfach erklärt** (ich bin kein Profi-Programmierer).
- Arbeite in **kleinen Schritten** (Meilensteine unten). Nach jedem Schritt: kurz sagen, was neu ist, und **genau erklären, wie ich es im Unreal Editor teste** (welcher Knopf, welche Taste).
- Nach jedem Schritt muss das Projekt **kompilieren und startbar sein**. Wenn ich dir eine Fehlermeldung schicke, behebe sie zuerst.
- Schreib zuerst eine `CLAUDE.md` mit diesen Regeln und eine `README.md` mit der Liste **„Alle Updates“**: jeder Schritt bekommt einen Eintrag **ganz unten** im Format `### Update NN – TT.MM.JJJJ – Titel` mit kurzen Stichpunkten.
- Benutze **git** und mache nach jedem Schritt einen Commit (mit `.gitignore` für Unreal: `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`).
- Kein Kauf-Content nötig: baue Modelle zuerst aus einfachen Formen/Procedural Meshes oder nimm **kostenlose** Assets (Fab / Quixel Megascans, Unreal-Starter-Content). Sag mir genau, was ich herunterladen und wo ich es hinlegen soll.
- Alles soll **eigenständig und originell** sein (eigene Namen, eigene Autos, eigene Stadt), nichts aus anderen Spielen kopieren.
- Spielstand speichern mit `USaveGame`.

## Was Blue City ist
Ein Open-World-Spiel aus der **Third-Person-Sicht** auf einer **Miami-artigen Insel**: Stadt mit Hochhäusern, Strände mit Palmen, Villen, Dörfer, Berge, Felder, Flughafen. Man läuft, fährt Autos, fliegt Flugzeuge und Hubschrauber, schwimmt und taucht, hat Waffen, Geld und Fahndungssterne, Passanten mit eigenem Leben und Polizei, die erst nach einem Notruf kommt. Stimmung: Sonne, Palmen, violette Miami-Abenddämmerung, Neon in der Nacht.

## Die Insel (Karte)
Eine große Insel im Meer (World Partition, Landscape). Bereiche:
- **Innenstadt / Blue City Nord und Süd:** moderne Skyline aus Glastürmen mit Dachgärten, Pools und Hubschrauber-Landeplätzen. Mittendrin **BLUE SPIRE**, ein 230 m hoher Glasturm.
- **Neonmeile:** Art-Déco-Hotels mit Neon. **Kanalviertel:** Backsteinhäuser an Kanälen. **Gartenviertel**, **Palmenhain:** Miami-Vorstadt.
- **Bayside** (Südosten): Glastürme, weiße Wohntürme mit Balkonen und Dachpools, Art-Déco-Hotels an der Strandseite.
- **Westbucht:** Villenviertel. Insgesamt **24 Villen**: ein paar oben am Hang („**Sunset Hills**“, weißer Sockel, Glasgeländer, Bergstraße endet in einem Wendehammer), die meisten am Meer („**Ocean Drive**“, Pool zum Strand).
- **Autohaus „Sunset Motors“:** Luxusautos; Diebstahl dort löst Alarm und 2 Fahndungssterne aus.
- **BLUE-CITY-Schriftzug** am Hügel (nachts angestrahlt).
- Dörfer: **Seedorf**, **Bergheim** (mit Kreisverkehr), **Fischerhafen**, **Werkhafen**, **Nordkap**, **Prärie**-Bauernhöfe mit Traktoren (grün und rot, fahrbar).
- **Bambule** (Nordstrand): Hippie-Dorf. Breiter Sandstrand, Sandpiste als Dorfstraße, Dorftor mit Schild. **Bambushütten auf Stelzen** (geflochtene Wände, aufklappbare Fensterläden, dicke Strohdächer mit Fransen, Veranda mit Treppe, Batik-Vorhang, Hängematten, Surfbretter). **Bambule Bar** (Strohdach-Pavillon, Bambustheke, Hocker, Lichterkette, Kokos-Drink 10 $). Lagerfeuer mit Baumstämmen, Fackeln, Auslegerkanus, **Palapas** (Strohschirme) mit Bambusliegen. Nur Palmen und **Bambus-Haine**. Dort leben nur Hippies (lange Haare, Stirnbänder, barfuß, „Peace, Bruder!“), die liegen, tanzen, am Feuer sitzen, im Wasser stehen.
- **Strand** mit Palmen, Badegästen am Tag und einer **Beach Bar** (Cocktail 15 $).
- **Flughafen** im Osten: begehbares Terminal (Check-in, Abflugtafeln, Gates, Läden), Tower, Anflugbefeuerung, Jets und Propellerflugzeuge.
- **Leuchtturm** am Südostkap, **Küstenstraße** von Bayside bis Fischerhafen.
- **Berge** mit Fels, Gesteinsschichten und Schnee oben, ein **Tal mit Bach** unter einer Bahnbrücke, dahinter versteckt eine **Höhle**, am Talende der **Kristallsee**.
- **Kornfelder:** Weizen, Gerste, junges Grün, die sich im Wind wiegen, Feldwege, Strohballen.
- Wichtige Gebäude: **Polizeirevier** (mit Hubschrauber-Landeplatz), **Krankenhaus** (Aufzug zum Dach mit Rettungshubschrauber), **Waffenladen**, Läden, Bars, **Tankstelle „Blaupunkt“**.

## Straßen und Verkehr
- **Autobahnring** um die Insel, in der Stadt als **Hochstraße** über der Innenstadt. Autobahn ohne Kreuzungen (Brücken über Querstraßen), **5 Anschlussstellen** mit Einbahn-Rampen (u. a. „Bambule“, Westbucht, Seedorf, beide Stadtenden). Leitpfosten statt Betonwand in der Mitte.
- **Palmenring** als Vorstadtstraße, echte Kreuzungen, Kreisverkehr, „Vorfahrt achten“-Schilder, alle Sackgassen mit Wendehammer.
- Straßen mit **glattem Höhenprofil** (keine Stufen, kein Abheben an Kuppen). Am besten Spline-basierte Straßen.
- **KI-Verkehr:** hält Abstand, bremst vor Kurven, beachtet Vorfahrt, fährt um Hindernisse, fädelt nur bei Lücke ein, nimmt Rampen nur in Fahrtrichtung, keine Wenden auf der Autobahn. **Parkende Autos** am Straßenrand.

## Bahn
- **Ringbahn:** zweigleisige Hochbahn einmal um die Insel, mit Tunnel durch den Berg und Brücke über das Tal. Bahnhöfe **Flughafen**, **Hauptbahnhof** (Glashalle mit Aufzug) und **Westbucht**.
- **U-Bahn** unter der Innenstadt im Kreis: Stationen **Kanalviertel**, **Neonmeile**, **Hauptbahnhof**. Eingänge mit blauem U-Schild und Treppen, Bahnsteigtüren aus Glas.
- Züge halten **15 Sekunden**, Türen öffnen sich, **E** = einsteigen. Im Zug sitzt man im Wagen (Sitzbänke, Haltestangen, Blick aus dem Fenster) und steigt am nächsten Halt aus.

## Fahrzeuge
- Eigene, erfundene Autos (Namen aus dem Original): **Fulmine V12** und **Vento Spider** (Hypercars), **Strada GT**, **Tempesta 94**, **Verde Mantis**, **Interceptor** (Luxus/Sport), **Aurora** (auch als Taxi), **Regent**, **Bastion**, **Pico**, **Terra**, **Prärie**. Viele Lackfarben (z. B. Royalblau, Obsidianschwarz, Taxigelb). Polizeiautos.
- **Fahrphysik** mit Chaos Vehicles: Lenkung baut sich weich auf und ist schnell (bei 90 km/h ca. 12 m Kurvenradius), Reifenhaftung, **Handbremsen-Drift**, Federung, Sprünge über Kuppen, **kein Schaden bei Landungen**. Einstellung **„Einschlagwinkel“** (50–150 %) im Menü.
- Auspuff mit Rauch, realistischer leiser **Motorsound** (Drehzahl, Gangwechsel), **Hupe** (H), Fahrer sind echte Figuren mit Händen am Lenkrad.
- **Radio „BLUE MUSIC“** im Auto (F an/aus), eigenes Logo mit blauen Seifenblasen.
- **Flugzeuge** (Passagierjet, Propellerflugzeug) und **Hubschrauber** (Polizei, Rettung): klauen und selbst fliegen. Fahrzeuge gehen im Meer und im See unter.

## Spielfigur und Steuerung
- Eigene Hauptfigur: **blaue Blue-City-Bomberjacke** mit cyan Streifen und „BC“-Logo auf dem Rücken, weißes Shirt, dunkle Jeans mit Gürtel, weiße Sneaker mit cyan Streifen, Silberkette, Uhr, Fade-Frisur, Dreitagebart. Sichtbare **Schutzweste**.
- Tasten (Enhanced Input):
  - **W A S D** laufen/fahren, **Maus** umsehen/zielen, **Shift** rennen, **Leertaste** springen / Handbremse / auftauchen
  - **Strg / C** schleichen (an/aus), unter Wasser abtauchen
  - **E** ein-/aussteigen, benutzen, hinsetzen, einkaufen
  - **Q / Mausrad** Waffe wechseln, **R** nachladen, linke Maustaste schießen/schlagen
  - **F** Radio, **H** Hupe, **M** Karte, **P** Handy, **N** Ton an/aus, **ESC** Menü
  - Bei Passanten: **1** grüßen, **2** beleidigen, **3** ausrauben (mit Waffe)
  - Hubschrauber: Leertaste steigen, Shift sinken, W/S vor/zurück, A/D drehen. Flugzeug: W/S Schub, Leertaste Nase hoch, Shift Nase runter
- **Schwimmen und Tauchen:** Kraulen, Wassertreten, Brustschwimmen unter Wasser, Luftanzeige.
- **Hinsetzen überall** mit E: jede Bank, jeder Stuhl, Barhocker; auf Liegen hinlegen. Ausruhen gibt langsam Leben zurück.
- Laufen bis direkt an Wände (echte Kollisionen), Aufzüge, Treppen.

## Waffen und Kampf
| Waffe | Art | Schaden | Magazin | Preis |
|---|---|---|---|---|
| Faust | Nahkampf | 20 | – | – |
| Messer | Nahkampf | 45 | – | 120 $ |
| Baseballschläger | Nahkampf | 38 | – | 180 $ |
| Pistole | Halbautomatik | 34 | 12 | (ab Start mit etwas Munition) |
| Uzi | Automatik | 18 | 32 | Waffenladen |
| Schrotflinte | 8 Schrotkugeln | 17 je Kugel | 6 | Waffenladen |
| Sturmgewehr | Automatik | 30 | 30 | Waffenladen |

- **Schutzweste** (fängt 75 % ab) und **Schwere Schutzweste** für 650 $ (oliv, Kragen, Schulterschutz, fängt 90 % ab, goldene Leiste). Treffer: Funken, Klick-Geräusch, Leiste blitzt; „Schutzweste kaputt!“.
- **Ladenüberfall:** mit Waffe auf den Verkäufer zielen, er fleht und gibt das Geld. Ist er tot, mit E die Kasse leeren.
- Flugzeuge und Hubschrauber kann man beschießen.

## Fahndung und Polizei
- **Fahndungssterne 1–5.**
- Polizei kommt **nur nach einem Notruf**: Bei Mord, Schlägerei, Raub, Autodiebstahl oder Schüssen nimmt ein **Zeuge sein Handy und ruft an** (man sieht ihn telefonieren). Hält man ihn auf, kommt keiner. Ohne Zeugen wird eine Leiche erst später gefunden. Ist Polizei in der Nähe, sieht sie es selbst.
- Bei **5 Sternen** starten 2 **Polizeihubschrauber** vom Revier, kreisen und schießen.
- **Verhaftung** kostet 100 $, Waffen bleiben. Tod: Aufwachen im Krankenhaus mit Krankenhausrechnung.

## Passanten (KI mit eigenem Leben)
- Realistische Menschen (Metahuman oder modulare Figuren): Frauen und Männer, 1,60–1,95 m, verschiedene Statur, viele Frisuren, Bärte, Brillen. Kleidung: T-Shirts, Hemden, Hoodies, Anzüge, Kleider, Röcke, Shorts, Badesachen am Strand. Polizisten in Uniform, eine Gang in Lila mit Bandana.
- Nur in Stadt, Vorstadt, Bayside und Dörfern (nicht an einsamen Landstraßen).
- Haben **echte Ziele**: laufen über Gehwege, gehen in Läden und Häuser und kommen wieder raus, setzen sich auf Bänke, schauen in Schaufenster, treffen sich in Gruppen und reden (Sprechblasen, Gesten, Lachen). Viele gehen zu zweit. Man weicht sich aus. Köpfe drehen sich zum Spieler oder zum Gesprächspartner.
- **Gedächtnis:** Wer geschlagen, beleidigt oder ausgeraubt wurde, bleibt eine Weile sauer; Zuschauer merken sich das; wütende Leute halten Abstand oder fangen Streit an. Mit Messer/Schläger wehrt sich manchmal einer.
- Nutze dafür **Behavior Trees** / **State Trees** und **Mass AI** für viele Figuren.

## Missionen
- **Lieferung**, **Rennen** (Checkpoints, z. B. „Checkpoint 1/6“) und **Flucht** (man bekommt Sterne und muss entkommen). Belohnung in Geld.

## B Phone (Handy, Taste P)
- **Kamera** mit Selfie-Modus, **Galerie** (Fotos bleiben gespeichert), **Telefon** mit Tastenfeld (0-9, Enter = anrufen), **Nachrichten**. Später: Kontakte und Chats.

## Welt und Grafik (hier soll es auf ein neues Level gehen)
- **Tag-Nacht-Zyklus** mit langen Tagen, sichtbarer Sonne, **violetter Miami-Abenddämmerung**, Wolken, die sich bei Sonnenauf- und -untergang färben, blauer Dunst in der Ferne, Talnebel am Morgen. Nachts Neon und Straßenlaternen. (Sky Atmosphere, Volumetric Clouds, Exponential Height Fog, Lumen.)
- **Meer und Kristallsee:** Wellen, Spiegelungen, Sonnenglitzern, Schaum an der Küste, Farbe nach Tiefe, nasser Sand, unter Wasser blaugrüner Farbstich, tiefer zur Mitte hin. (Water Plugin.)
- **Natur:** Laubbäume, Nadelbäume, Palmen, Bambus, Gras, Wildblumen, Farne, Schilf, Dünengras, Sträucher, Felsen. Wind mit Böen, alles schwankt. (PCG-Framework + Foliage, Nanite.)
- Weiche Übergänge im Gelände: Gras, Waldboden, Sand, Fels, Schnee.

## Menü und Oberfläche
- **Ladebildschirm** mit Tipps, **Hauptmenü** mit Kamerafahrt über die Hochstraße und Karten „Neu in Blue City“.
- HUD: Leben, Weste, Geld, Waffe und Munition, Fahndungssterne, Minikarte. Große **Karte** (M) mit allen Orten, Bahnlinien, Bahnhöfen und Läden.
- Einstellungen: Steuerung (inkl. Einschlagwinkel), Grafik, Ton.

## Meilensteine (in dieser Reihenfolge)
1. Projekt anlegen (C++ Third-Person-Vorlage), CLAUDE.md, README, git, Enhanced Input mit allen Tasten.
2. Insel: Landscape, Meer (Water Plugin), Strand, Tag-Nacht-Zyklus, Himmel und Nebel.
3. Spielfigur: Laufen, Rennen, Springen, Schleichen, Schwimmen, Tauchen, Hinsetzen.
4. Ein fahrbares Auto mit guter Fahrphysik, Ein-/Aussteigen, Kamera, Motorsound, Radio.
5. Straßennetz (Splines), Autobahnring mit Hochstraße und Rampen.
6. Stadt: Innenstadt, BLUE SPIRE, Neonmeile, Kanalviertel, Vorstadt, Bayside, Villen.
7. Alle Autos und KI-Verkehr, parkende Autos.
8. Passanten mit Zielen, Gruppen, Gedächtnis.
9. Waffen, Kampf, Schutzwesten, Waffenladen, Geld, Läden, Ladenüberfall.
10. Fahndung, Zeugen mit Notruf, Polizei, Polizeihubschrauber, Krankenhaus, Verhaftung.
11. Ringbahn und U-Bahn mit Bahnhöfen.
12. Flughafen, Flugzeuge und Hubschrauber zum Fliegen.
13. Dörfer, Bambule mit Hippies, Felder, Tal, Höhle, Kristallsee, Leuchtturm.
14. B Phone, Missionen, Karte, Menü, Ladebildschirm, Speichern.
15. Feinschliff: Grafik, Leistung (FPS), Fehler beheben.

Fang jetzt mit **Meilenstein 1** an. Erkläre mir zuerst in ein paar Sätzen, wie wir vorgehen, und sag mir, was ich auf meinem PC vorbereiten muss.
