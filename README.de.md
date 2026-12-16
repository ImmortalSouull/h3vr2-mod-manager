# H3VR2 Mod Manager

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | **Deutsch** | [Español](README.es.md)

Ein Mod-Manager für **Hot Dogs, Horseshoes & Hand Grenades 2** (die Quest-Version), gespielt auf dem PC über **Venture**.
Ein Knopf bringt den Mod-Loader in deine eigene Kopie des Spiels; danach fügst du Mods (`.qmod`) hinzu, schaltest
sie ein und aus und entfernst sie, alles in einem Fenster. Keine Kommandozeile, keine Android-Tools.

**Aktuelle Version: 1.1.5.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (der Link folgt hier, sobald die Spielseite freigegeben ist).

> Mit KI (Claude) unter der Leitung des Autors erstellt und vom Autor getestet. Steht in keiner Verbindung zu den
> Entwicklern des Spiels, Meta oder Venture. Hier werden keine Spieldateien gespeichert oder verbreitet.

![](docs/images/mm_status_de.jpg)

![](docs/images/mm_mods_de.jpg)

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

- Findet das Spiel und Venture von selbst (beliebiges Laufwerk, beliebige Venture-Version).
- **Install loader**: fügt den Mod-Loader zu **deiner** Kopie des Spiels hinzu und behält das Original; **Restore original game** macht das rückgängig.
- Mods-Seite: Füg eine `.qmod` hinzu (per Knopf, Drag & Drop oder Doppelklick auf die Datei), sieh dir an, was sie ist
  und was sie braucht, schalte Mods ein und aus, entferne sie. Abhängigkeiten kommen von selbst.
- Einstellungsseiten für unsere Mods (Hands of a Pro, Cursed) mit Schaltern und Schiebereglern.
- Sagt dir, wenn es für das Spiel, Venture oder den Mod Manager eine neuere Version gibt, und aktualisiert sich selbst.
- 5 Sprachen: English, Русский, Polski, Deutsch, Español.
- **Werkzeuge:** Installationsprüfung mit Reparatur (auch direkt vor dem Spielstart), jeden Mod auf eine seiner 3 vorherigen Versionen zurücksetzen, Protokoll aller Änderungen, Mod-Profile, Sicherung und Wiederherstellung der Spielstände, „Collect logs“ in einer ZIP-Datei.
- Designs mit eigenen Farben.
- **Katalog:** ein offener [Katalog mit H3VR2-Mods](https://github.com/ImmortalSouull/h3vr2-mod-catalog) direkt im Programm: Installation mit einem Klick, jeder Autor kann seinen Mod vorschlagen.

## Voraussetzungen

- Windows 10 oder 11 (das Fenster nutzt Microsoft Edge WebView2, das zu Windows gehört).
- Deine eigene, gekaufte Kopie von H3VR2, Spielversion **20261210B**, in **Venture 0.3.0 (Alpha)**.
- **Nur PC / Venture.** Das gemoddete Spiel läuft nicht auf einer Quest ohne PC.

## Installation

1. Lade das Zip der gewünschten Edition von Releases (oder Nexus Mods) herunter, entpacke es und starte die `Setup.exe` darin.
   Windows meldet eventuell „unbekannter Herausgeber“: **More info → Run anyway**. Das Programm installiert sich in
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (ohne Adminrechte), mit Verknüpfungen auf dem Desktop und im Startmenü.
2. Schließ Venture und drück **Install** (die Edition mit einem Mod installiert diesen Mod gleich mit).
3. Starte H3VR2 in Venture.

Rückgängig machen: Mods-Seite → **Restore original game** oder Windows-Einstellungen → Apps → H3VR2 Mod Manager → Deinstallieren.
Die Spieldateien verlassen nie deinen PC.

## Fehlerberichte (abschaltbar)

Solange die App offen ist, schickt sie ihr Log an den Autor (Sentry, Speicherung in der EU): was sie tut (Installationen,
Mods, Fehler), welche Seiten und Knöpfe du öffnest (nie, was du eintippst), die Versionen von App, Spiel, Venture und
Windows. Aus dem Spiel schickt sie auch das Spiel-Log von Venture: jede Zeile unserer Mods, Fehler und Hänger des Spiels,
die Bildrate und Abstürze (Spiele bei geschlossener App gehen beim nächsten Start mit).
Pfade mit deinem Benutzernamen und IP-Adressen werden ausgeblendet. Es werden keine Spieldateien, Spielstände
oder Kontodaten gesendet. Abschalten: Help-Seite → **Send diagnostic reports to the author**.

## Hilfe

Spiel-Log: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. App-Log: Help-Seite → **Program logs**.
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
