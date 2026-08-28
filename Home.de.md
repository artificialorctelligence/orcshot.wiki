[English](Home) | [Español](Home.es) | [Français](Home.fr) | **Deutsch** | [Українська](Home.uk) | [हिन्दी](Home.hi) | [日本語](Home.ja) | [中文](Home.zh)

# Startseite

Willkommen im Orcshot-Wiki – ergänzendes Referenzmaterial, das aus dem Hilfe-Dialog der Anwendung heraus verlinkt ist (Menü Bearbeiten → Hilfe).

## Installation

**Über das PPA** (Ubuntu 24.04 LTS, Ubuntu 26.04 LTS und Ubuntu-basierte Distributionen wie Linux Mint):

```
sudo add-apt-repository ppa:artificialorctelligence/orcshot
sudo apt update
sudo apt install orcshot
```

Im [Haupt-README](https://github.com/artificialorctelligence/orcshot#installing) finden Sie Hinweise zum Bauen aus dem Quellcode.

## Einen Screenshot aufnehmen

Orcshot nimmt über das Menü des Tray-Symbols oder über globale Tastenkürzel auf – einzurichten unter Einstellungen → Allgemein → Tastenkürzel einrichten ...; beim ersten Start von Orcshot wird Ihnen das automatisch angeboten (nur unter Cinnamon richtet Orcshot die Tastenkürzel für Sie ein; bei anderen Desktop-Umgebungen müssen Sie sie in deren eigenen Tastatureinstellungen selbst belegen).

| Modus | Standard-Tastenkürzel | Funktion |
|---|---|---|
| Bereich aufnehmen | <kbd>Print</kbd> | Ziehen Sie mit der Maus, um einen rechteckigen Bildschirmbereich auszuwählen. |
| Gesamten Bildschirm aufnehmen | <kbd>Ctrl</kbd>+<kbd>Print</kbd> | Nimmt alles auf, über sämtliche Bildschirme hinweg. |
| Aktives Fenster aufnehmen | <kbd>Alt</kbd>+<kbd>Print</kbd> | Nimmt das Fenster auf, das gerade den Fokus hat. |
| Fenster aufnehmen ... | *(kein Standard-Tastenkürzel)* | Wählen Sie interaktiv ein bestimmtes Fenster aus, auch eines ohne Fokus. |
| Letzten Bereich wiederholen | <kbd>Shift</kbd>+<kbd>Print</kbd> | Nimmt genau denselben Bildschirmbereich wie Ihre letzte Bereichsaufnahme erneut auf, ohne dass Sie ihn neu auswählen müssen. |

Nach jeder Aufnahme öffnet sich anschließend die Zielauswahl (beschrieben [weiter unten](#destinations)) – es gibt keinen Modus, der automatisch direkt zu einem einzelnen Ziel springt.

## Werkzeuge und ihre Untermodi

Die meisten Werkzeuge in der Werkzeugleiste tun genau eine Sache. Drei davon – Hervorheben, Unkenntlich machen und Zuschneiden – sind in Wirklichkeit eine Familie verwandter Untermodi, die sich eine Schaltfläche in der Werkzeugleiste und eine Taste teilen; welchen Untermodus Sie zuletzt verwendet haben, den holt ein Druck auf die Schaltfläche (oder auf deren Taste) wieder zurück. Zwischen den Untermodi eines Werkzeugs wechseln Sie über das Auswahlmenü neben dessen Stilleiste.

### Alle Werkzeuge auf einen Blick

| | Werkzeug | Funktion |
|---|---|---|
| ![Select](icons/select.png) | Auswählen | Klicken Sie auf eine Form, um sie auszuwählen, ziehen Sie sie zum Verschieben, oder ziehen Sie auf der leeren Arbeitsfläche einen Auswahlrahmen auf, um mehrere Formen auf einmal auszuwählen. |
| ![Rectangle](icons/rectangle.png) | Rechteck | Zeichnet ein Rechteck (mit gedrückter Shift-Taste ein Quadrat). |
| ![Ellipse](icons/ellipse.png) | Ellipse | Zeichnet eine Ellipse (mit gedrückter Shift-Taste einen Kreis). |
| ![Line](icons/line.png) | Linie | Zeichnet eine gerade Linie. |
| ![Freehand](icons/freehand.png) | Freihand | Zeichnet eine Freihandlinie, die Ihrem Mauszeiger folgt, wie ein Stift. |
| ![Arrow](icons/arrow.png) | Pfeil | Zeichnet einen geraden Pfeil, der von der Stelle, an der Sie zu ziehen beginnen, auf die Stelle zeigt, an der Sie loslassen. |
| ![Text](icons/text.png) | Text | Fügt ein bearbeitbares Textfeld ein. |
| ![Speech Bubble](icons/speech_bubble.png) | Sprechblase | Ein Textfeld in einer Sprechblase – wie im Comic. Der Zipfel beginnt dort, wo Sie zu ziehen beginnen. |
| ![Step Label](icons/step_label.png) | Schrittnummer | Setzt einen nummerierten Kreis, dessen Nummer bei jedem weiteren automatisch hochgezählt wird – zum Beschriften von Schritten in einer Abfolge. |
| ![Emoji](icons/emoji.png) | Emoji | Fügt ein Emoji als bearbeitbare, in der Größe veränderbare Form ein – doppelklicken Sie darauf und wählen Sie über die Emoji-Auswahl bzw. Emoji-Tastatur Ihres Systems ein anderes aus. |
| ![Highlight](icons/highlight_group.png) | Hervorheben (H) | Eine Schaltfläche, vier Untermodi – [siehe unten](#highlight-h). |
| ![Obfuscate](icons/obfuscate_group.png) | Unkenntlich machen (O) | Eine Schaltfläche, vier Untermodi – [siehe unten](#obfuscate-o). |
| ![Crop](icons/crop_group.png) | Zuschneiden (C) | Eine Schaltfläche, drei Untermodi – [siehe unten](#crop-c). |
| ![Resize](icons/resize.png) | Größe ändern (Z) | Ein Effekt für das gesamte Bild, keine gezeichnete Form – ändert die Größe der gesamten Arbeitsfläche. |

<a id="highlight-h"></a>
### ![Highlight](icons/highlight_group.png) Hervorheben (H)

Das Modus-Auswahlmenü neben der Stilleiste unterscheidet diese Modi nur über den Namen – es gibt kein eigenes Symbol pro Modus, nur die eine oben gezeigte Schaltfläche „Hervorheben“.

#### Untermodi

| Modus | Funktion |
|---|---|
| Hervorheben | Legt eine deckende Textmarker-Farbe über den ausgewählten Bereich, wie ein Textmarker – der Rest des Bildes bleibt unberührt. |
| Spotlight-Fokus | Die umgekehrte Richtung: hellt alles *außerhalb* der Auswahl auf und zeichnet es weich; die Aufmerksamkeit richtet sich so auf das Innere, weil alles andere abgeschwächt wird. |
| Spotlight-Farbe | Dieselbe „nach außen“ gerichtete Wirkung wie Spotlight-Fokus, entsättigt aber stattdessen alles außerhalb der Auswahl zu Graustufen. |
| Vergrößerung | Vergrößert den ausgewählten Bereich an Ort und Stelle, wie eine Lupe. |

<a id="obfuscate-o"></a>
### ![Obfuscate](icons/obfuscate_group.png) Unkenntlich machen (O)

Schwärzt bzw. verbirgt den ausgewählten Bereich. Wie bei Hervorheben oben zeigt das Modus-Auswahlmenü nur Namen an, kein Symbol pro Modus.

#### Untermodi

Hier vom sichersten zum unsichersten Modus aufgeführt, passend zur Reihenfolge im Auswahlmenü:

| Modus | Funktion | Sicherheit |
|---|---|---|
| Deckende Füllung | Ersetzt den Bereich vollständig durch eine deckende Farbe (auf Wunsch mit einem vorgegebenen Beschriftungstext, z. B. „GESCHWÄRZT“). Vom ursprünglichen Inhalt lässt sich nichts wiederherstellen. | **Am sichersten** – empfohlen für alles Vertrauliche |
| Farben verwürfeln | Ersetzt den Bereich durch synthetisches Rauschen, das an dessen Gesamtfarbe angepasst ist. Widersteht bekannten Rekonstruktionsangriffen (z. B. Depix), auch wenn sich ein vorherrschender Farbton weiterhin erschließen lässt. | Mäßig sicher |
| Verpixeln | Der klassische Mosaikeffekt zum „Verpixeln“. | **Nicht sicher** – mit öffentlich verfügbaren Werkzeugen (Depix, unredacter) rekonstruierbar, selbst mit der Rauschhärtung dieser Anwendung |
| Weichzeichnen | Gaußscher Weichzeichner. | **Nicht sicher** – mit öffentlich verfügbaren Werkzeugen rekonstruierbar |

Verpixeln und Weichzeichnen sind kosmetisch, keine echte Schwärzung – verwenden Sie sie nicht für Inhalte, die wirklich vertraulich bleiben müssen. Wann immer der Inhalt zählt, ist Deckende Füllung die empfohlene Wahl.

<a id="crop-c"></a>
### ![Crop](icons/crop_group.png) Zuschneiden (C)

Anders als Hervorheben/Unkenntlich machen ist Zuschneiden eine Transformation des gesamten Bildes und keine gezeichnete Form – es verändert die Arbeitsfläche selbst. Wie oben zeigt das Modus-Auswahlmenü nur Namen an, kein Symbol pro Modus.

#### Untermodi

| Modus | Funktion |
|---|---|
| Standard | Behält nur die Pixel innerhalb Ihrer Auswahl und verwirft alles außerhalb – das übliche Verhalten „auf dieses Rechteck zuschneiden“. |
| Vertikal | Entfernt einen vertikalen Streifen über die gesamte Höhe und fügt die verbleibende linke und rechte Hälfte wieder zusammen – nützlich, um eine unerwünschte Spalte aus der Mitte eines Bildes herauszuschneiden, ohne dessen Ränder anzutasten. |
| Horizontal | Dieselbe Idee, entfernt aber stattdessen einen horizontalen Streifen über die gesamte Breite. |

## Einstellungen

Erreichbar über das Menü des Tray-Symbols oder über das Menü Bearbeiten des Editors, aufgeteilt auf fünf Reiter:

- **Allgemein** – Sprache (siehe [Sprache](#language) weiter unten), Symbolgröße, Orcshot beim Anmelden starten, welcher externe Bildeditor verwendet wird, ob der Editor vor dem Schließen nach dem Speichern fragt, die Einrichtung der Tastenkürzel und wie oft (und ob überhaupt) Orcshot im Hintergrund nach Updates sucht.
- **Aufnahme** – ob der Mauszeiger mit aufgenommen wird, die Lupe beim Auswählen eines Bereichs sowie Kameraton und Benachrichtigung nach einer Aufnahme.
- **Ausgabe** – Dateinamensmuster (eine Mischung aus Greenshot-Platzhaltern der Form `${...}` und strftime-`%`-Codes – die vollständige Liste erhalten Sie über die Schaltfläche `?` neben dem Feld), der Dateizähler, das primäre Speicherformat, ob der Dateipfad nach dem Speichern in die Zwischenablage kopiert wird, der Speicherort sowie die Qualitätseinstellungen für JPEG und Farbreduktion.
- **Ziele** – siehe unten.
- **Drucker** – Seitenlayout (Ausdruck verkleinern/vergrößern/drehen/zentrieren, damit er passt, Datum/Uhrzeit in der Fußzeile) und Farbmodus (volle Farbe, erzwungene Graustufen oder erzwungenes Schwarzweiß).

<a id="destinations"></a>
### Ziele

Nach jeder Aufnahme zeigt Orcshot eine Auswahl an, was damit geschehen soll. Fünf Ziele sind immer eingebaut:

| Ziel | Funktion |
|---|---|
| In die Zwischenablage kopieren | Kopiert das Bild in die Zwischenablage des Systems. |
| Speichern | Speichert das Bild ohne Rückfrage mit einem Zeitstempel im Dateinamen in Ihrem eingestellten Screenshot-Ordner (Einstellungen). |
| Speichern unter ... | Öffnet einen Dateiauswahldialog, um an einem beliebigen Ort zu speichern. |
| Bearbeiten ... | Öffnet das Bild im Editor von Orcshot. |
| Drucken | Sendet das Bild an einen Drucker. |

Sie können außerdem eigene **externe Befehle** hinzufügen – jedes Programm, das mit dem aufgenommenen Bild ausgeführt werden soll, z. B. ein externer Editor, ein Optimierer oder ein Upload-Skript. Verwaltet werden sie unter Einstellungen → Ziele, das in zwei Listen aufgeteilt ist: **Standard** (die fünf oben genannten eingebauten Ziele, jeweils mit einem Kontrollkästchen, um sie aus der Auswahl auszublenden) und **Extern** (Ihre eigenen Befehle, mit Hinzufügen/Bearbeiten/Löschen).

#### Einen externen Befehl hinzufügen

Ein Klick auf Hinzufügen bietet zwei Möglichkeiten:

- **App suchen** durchsucht Ihre installierten Snap- und Flatpak-Anwendungen sowie die nativ installierten Anwendungen und trägt den Befehl für Sie ein – wählen Sie ein Ergebnis aus, prüfen Sie die vorausgefüllten Felder und speichern Sie. Das ist der einfachste Weg, um etwas wie GIMP, Krita oder einen bereits auf Ihrem System vorhandenen Bildoptimierer hinzuzufügen.
- **Befehl hinzufügen** ist das schlichte Formular für alles, was App suchen nicht abdeckt – ein Skript oder ein Programm, das die Suche nicht findet (geben Sie den Befehl und bei Bedarf Argumente ein; `{0}` in den Argumenten wird durch den Dateipfad des aufgenommenen Bildes ersetzt).

#### Automatisch erkannte Anwendungen

Beim allerersten Start prüft Orcshot, ob LibreOffice, OpenOffice, Krita und GIMP vorhanden sind (über dieselbe Erkennung, die auch die Suche App suchen verwendet – native Installation, Snap oder Flatpak, bei mehreren Treffern jeweils die neueste Variante), und fügt alle gefundenen automatisch als Ziele vom Typ Externer Befehl hinzu, sodass sie ohne jede Einrichtung sofort zur Verfügung stehen. Das geschieht nur ein einziges Mal; wenn Sie eines davon später löschen, kommt es nicht wieder, und ein Befehl, den Sie selbst unter demselben Namen angelegt haben, wird nie überschrieben.

## Ihre Arbeit speichern und wieder öffnen

Beim Speichern als `.orcshot` bleibt jede von Ihnen gezeichnete Form eine eigene, bearbeitbare Ebene statt eines flachgerechneten Bildes – wenn Sie die Datei wieder öffnen (Datei → Öffnen ... oder Doppelklick auf die Datei im Dateimanager), machen Sie genau dort weiter, wo Sie aufgehört haben. Beim Speichern als PNG/JPEG usw. wird dagegen alles zu einem einfachen Bild verschmolzen, das sich nicht weiter bearbeiten lässt.

<a id="language"></a>
## Sprache

Orcshot ist auf Englisch, Spanisch, Französisch, Deutsch, Ukrainisch, Hindi, Japanisch und Chinesisch verfügbar. Standardmäßig richtet es sich nach der Spracheinstellung Ihres Systems – ganz ohne Konfiguration.

Wenn Sie eine andere Sprache als den Systemstandard verwenden möchten (oder auf einem nicht englischsprachigen System Englisch erzwingen wollen), wählen Sie sie ausdrücklich unter Einstellungen → Allgemein → Sprache aus. Orcshot fordert Sie dann auf, zum Übernehmen neu zu starten. Unter Wayland ist auch das Menü des Tray-Symbols übersetzt und folgt derselben Auswahl in den Einstellungen, unabhängig von der Sprache Ihres Systems.

Sie möchten eine Übersetzung verbessern oder eine neue Sprache hinzufügen? Siehe [TRANSLATING.de.md](https://github.com/artificialorctelligence/orcshot/blob/main/TRANSLATING.de.md) im Repository – dafür sind weder Programmierkenntnisse noch der Quellcode nötig.

## Warum hat das Tray-Symbol unter Wayland nur eine Klickaktion?

Unter X11 unterstützt das Tray-Symbol von Orcshot getrenntes Verhalten für Links- und Rechtsklick: Ein Linksklick startet sofort eine Bereichsaufnahme, ein Rechtsklick öffnet das vollständige Menü.

Unter Wayland verwendet das Tray-Symbol eine andere zugrunde liegende Implementierung mit einer echten, gut bekannten Einschränkung im Upstream-Projekt: Sobald dem Symbol ein Menü zugeordnet ist, öffnet jeder Klick – ob links oder rechts – genau dieses Menü. Es gibt keine Möglichkeit, eine getrennte Aufteilung nach dem Muster „Klick macht X, Rechtsklick macht Y“ einzurichten, wie X11 sie erlaubt. Das ist im Upstream-Projekt dokumentiert: [launchpad.net/bugs/1910521](https://bugs.launchpad.net/bugs/1910521).

Das ist kein Fehler in Orcshot und lässt sich auch nicht im Code dieser Anwendung beheben – es ist eine Plattformeinschränkung des Tray-Symbol-Protokolls selbst unter Wayland. Wenn Sie dort eine Bereichsaufnahme mit einem einzigen Klick möchten, verwenden Sie stattdessen das globale Tastenkürzel (in den Einstellungen einstellbar), das sich in jeder Desktop-Umgebung gleich verhält.
