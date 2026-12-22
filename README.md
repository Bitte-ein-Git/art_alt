# A.R.T. Trier – Alter Abfuhrkalender

Simple Konverter-Seite, die den **besseren alten Kalender-Stil** von A.R.T. wiederherstellt.

### **--> [Zur Seite](https://bitte-ein-git.github.io/art_alt/)**

Du lädst dein aktuelles A.R.T.-Abfuhrkalender-PDF hoch und bekommst denselben Kalender zurück – nur mit **farbigen Markierungen am jeweiligen Tag** statt schwarzer Punkte und Textlisten unter den Monaten.

## Farben

| Farbe | Abfallart |
|-------|-----------|
| 🟡 Gelb | Gelber Sack |
| 🔵 Blau | Papier / Blaue Tonne |
| 🟤 Braun | Alttextilien |
| ⚫ Schwarz | Restabfall |

Mehrere Abfallarten am selben Tag werden als geteilter Kreis dargestellt.

## Nutzung

1. Auf [art-trier.de](https://www.art-trier.de) deinen Abfuhrkalender als PDF herunterladen
2. Das PDF hier hochladen
3. „Altes Design erzeugen“ klicken → fertig

Alles läuft lokal im Browser (pdf.js + jsPDF). Es werden keine Daten hochgeladen.

## Technik

- PDF-Text extrahieren mit pdf.js
- Termine aus den Zeilen „Restabfall: …“, „Papier, Gelber Sack: …“ usw. parsen
- Einseitiges A4-PDF im 3×4-Monats-Layout mit farbigen Tagesmarkierungen erzeugen

Dies ist ein inoffizielles Hobby-Projekt und steht in keiner Verbindung zum Zweckverband Abfallwirtschaft Region Trier (A.R.T.).

github.com/Bitte-ein-Git/art_alt
