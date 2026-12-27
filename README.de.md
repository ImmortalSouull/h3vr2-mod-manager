# H3VR2 Mod Manager

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | **Deutsch** | [Español](README.es.md)

Ein Mod-Manager für **Hot Dogs, Horseshoes & Hand Grenades 2** auf dem PC: über **Venture** (die Quest-Version) oder
in **RETUBED** (das für PC-VR neu gebaute Spiel).
Ein Knopf bringt den Mod-Loader in deine eigene Kopie des Spiels; danach fügst du Mods hinzu, schaltest
sie ein und aus und entfernst sie, alles in einem Fenster. Keine Kommandozeile, keine Android-Tools.

**Aktuelle Version: 1.3.0.1.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (der Link folgt hier, sobald die Spielseite freigegeben ist).
Änderungsliste aller Versionen: [docs/CHANGELOG.md](docs/CHANGELOG.md) (englisch).

> Mit KI (Claude) unter der Leitung des Autors erstellt und vom Autor getestet. Steht in keiner Verbindung zu den
> Entwicklern des Spiels, Meta oder Venture. Hier werden keine Spieldateien gespeichert oder verbreitet.

![](docs/images/mm_status_de.jpg)

![](docs/images/mm_mods_de.jpg)

![](docs/images/mm_new_de.jpg)

## Editionen

| Datei | Was drin ist |
|---|---|
| `H3VR2-Mod-Manager-<ver>.zip` | Der Mod Manager und der Mod-Loader, **ohne Mods** |
| `H3VR2-Mod-Manager-prohands-<ver>.zip` | + [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro) (taktische Handanimationen) |
| `H3VR2-Mod-Manager-cursed-<ver>.zip` | + [H3VR2: Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) (jede Patrone, jedes Magazin und jedes Anbauteil passt überall) |
| `H3VR2-Mod-Manager-h3mp2-<ver>.zip` | + [H3MP2](https://github.com/ImmortalSouull/h3mp2) (Koop und PvP im Netzwerk) und Cursed |

Jede Edition ist dasselbe Programm und aktualisiert sich selbst auf die nächste Version derselben Edition. Eine
Collection mit all unseren Mods folgt.

## Was er kann

- Findet das Spiel, Venture und RETUBED von selbst (beliebiges Laufwerk). Hast du beide, fragt er beim Start, wo du spielst; du kannst einen Standard wählen.
- **Loader installieren**: fügt den Mod-Loader zu **deiner** Kopie des Spiels hinzu und behält das Original; **Originalspiel wiederherstellen** macht das rückgängig.
- Mods-Seite: Füg einen Mod hinzu, `.qmod` für Venture oder `.zip` für RETUBED (per Knopf, Drag & Drop oder Doppelklick auf die Datei), sieh dir an, was sie ist
  und was sie braucht, schalte Mods ein und aus, entferne sie. Abhängigkeiten kommen von selbst.
- Einstellungsseiten für unsere Mods (H3MP2, Cursed, Hands of a Pro) mit Schaltern und Schiebereglern.
- Sagt dir, wenn es für das Spiel, Venture oder den Mod Manager eine neuere Version gibt, und aktualisiert sich selbst.
- 5 Sprachen: English, Русский, Polski, Deutsch, Español.
- **Seite „Spielen“ (mit H3MP2):** einem Server in deinem Netzwerk oder per Code eines Freundes beitreten und prüfen, ob du und ein Freund dieselben Mods habt (schickt euch eine Textzeile; geht auch zwischen Venture und RETUBED).
- **Werkzeuge:** Installationsprüfung mit Reparatur (auch direkt vor dem Spielstart), jeden Mod auf eine seiner 3 vorherigen Versionen zurücksetzen (Seite „Mods“, Knopf „Frühere Versionen“), Protokoll aller Änderungen, Mod-Profile, Sicherung und Wiederherstellung der Spielstände, „Logs sammeln“ in einer ZIP-Datei.
- Zwei Stile (Optionen → Stil; ohne H3MP2: Werkzeuge → Stil): der klassische mit Designs und eigenen Farben und ein neuer wie der Bunker im Spiel. Das Handgelenk-Menü im Spiel sieht genauso aus (mit H3MP2 1.2.0 oder neuer).
- **Katalog:** ein offener [Katalog mit H3VR2-Mods](https://github.com/ImmortalSouull/h3vr2-mod-catalog) direkt im Programm: Installation mit einem Klick, jeder Autor kann seinen Mod vorschlagen.

## Voraussetzungen

- Windows 10 oder 11 (das Fenster nutzt Microsoft Edge WebView2, das zu Windows gehört).
- Deine eigene, gekaufte Kopie von H3VR2, Spielversion **20261215C**, in **Venture 0.3.0** oder neuer oder in **RETUBED**, gebaut aus dieser Version.
- **Nur PC.** Das gemoddete Spiel läuft nicht auf einer Quest ohne PC.

## Installation

1. Lade das Zip der gewünschten Edition von Releases (oder Nexus Mods) herunter, entpacke es und starte die `Setup.exe` darin.
   Windows meldet eventuell „unbekannter Herausgeber“: **More info → Run anyway**. Das Programm installiert sich in
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (ohne Adminrechte), mit Verknüpfungen auf dem Desktop und im Startmenü.
2. Venture: Schließ es und drück **Loader installieren**. In der Edition mit einem Mod nennt der Knopf ihn, zum Beispiel **Loader und Cursed installieren**, und installiert ihn gleich mit.
   RETUBED: Lass es das Spiel einmal bauen, drück dann **Mods einschalten** und installiere den Mod auf der Mods-Seite.
3. Starte H3VR2.

Rückgängig machen: Mods-Seite → **Originalspiel wiederherstellen** oder Windows-Einstellungen → Apps → H3VR2 Mod Manager → Deinstallieren.
Die Spieldateien verlassen nie deinen PC.

## Fehlerberichte (abschaltbar)

Solange die App offen ist, schickt sie ihr Log an den Autor (Sentry, Speicherung in der EU): was sie tut (Installationen,
Mods, Fehler), welche Seiten und Knöpfe du öffnest (nie, was du eintippst), die Versionen von App, Spiel, Venture und
Windows. Aus dem Spiel schickt sie auch das Spiel-Log von Venture: jede Zeile unserer Mods, Fehler und Hänger des Spiels,
die Bildrate und Abstürze (Spiele bei geschlossener App gehen beim nächsten Start mit).
Vorübergehend, solange H3MP2 optimiert wird, gehen nach jedem Spiel damit auch Speicher- und FPS-Werte und die RAM-Größe mit.
Nicknames, Kontonummern, IP-Adressen und Pfade mit deinem Benutzernamen werden auf deinem PC vor dem Senden entfernt;
stattdessen steht im Bericht ein zufälliger Code (Hilfe → Diagnose und Datenschutz, neu erstellbar). Es werden keine Spieldateien, Spielstände
oder Kontodaten gesendet. Abschalten: Seite „Hilfe“ → **Diagnoseberichte an den Autor senden**.

## Hilfe

Spiel-Log: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. App-Log: Seite „Hilfe“ → **Programm-Logs**.
Probleme mit der App: Bugs-Tab / Kommentare auf Nexus Mods, GitHub Issues oder Discord **immortal_souul**.
Probleme mit Mods anderer Leute: Sag ihren Autoren Bescheid.

## Wie er entstanden ist (wie KI eingesetzt wurde)

Der Code des Programms wurde vom KI-Assistenten **Claude** (Anthropic) unter meiner Leitung geschrieben. Ich habe
entschieden, was es tun muss und wie es aussieht, und jede Version auf meinem eigenen PC und Headset getestet. Es sind
keine KI-generierten Grafiken, Modelle, Texturen oder Sounds enthalten.

## Lizenz

© 2026 ImmortalSouull. Alle Rechte vorbehalten — H3VR2 Mod Manager ist **nicht Open Source**. Er wird nur hier auf
GitHub und auf seiner Seite bei Nexus Mods veröffentlicht. Du darfst ihn benutzen, in Videos und Streams zeigen (nenne
das Programm, seinen Autor ImmortalSouull und die Seite, von der du ihn heruntergeladen hast, mit Link) und zu Nexus
Collections hinzufügen. Re-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen
meine Erlaubnis — Discord: **immortal_souul**. Mods anderer Leute gehören ihren Autoren. Vollständige Bedingungen:
[LICENSE](LICENSE); Teile von Drittanbietern: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
