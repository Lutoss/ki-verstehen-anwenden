# KI verstehen und anwenden

Kursmaterial zu Künstlicher Intelligenz für neugierige Alltagsnutzerinnen und
-nutzer, ohne vorausgesetzte Fachkenntnisse. Dieses Repo enthält zwei Kurse:

- **„Per Anhalter durch die KI“** im Ordner [`kurs/`](kurs/): der Selbstlernkurs
  in zwei Teilen mit einer großen Linksammlung.
- **„KI im Alltag“** im Ordner [`keine-panik/`](keine-panik/): der Einstiegskurs
  davor, mit Kursseite, Seiten zu den Kursabenden und Aufgaben zum Kopieren.

**➡️ Live-Website:** https://lutoss.github.io/ki-verstehen-anwenden/

---

## Per Anhalter durch die KI

Ein praxisnaher Selbstlernkurs zu Künstlicher Intelligenz für neugierige
Alltagsnutzerinnen und -nutzer — entwickelt für die Volkshochschule und
vollständig ohne Präsenzveranstaltung nutzbar.

Der Kurs führt in zwei Teilen von „Was ist das eigentlich?" bis zum ersten
eigenen kleinen KI-Projekt: verständlich, praktisch und ohne vorausgesetzte
Fachkenntnisse. ChatGPT dient häufig als Beispiel; die Arbeitsprinzipien sind
weitgehend auf vergleichbare KI-Assistenten übertragbar.

Aktueller veröffentlichter Stand: Teil 1 V39 (28.10.2026), Teil 2 V23 und
Zusatzlinks V36 (23.09.2026, Herstellerkurse ergänzt am 08.12.2026). Der Kurs ist die Fortsetzung des VHS-Einstiegskurses
[„KI im Alltag“](keine-panik/index.html).

### Was der Kurs vermittelt

Nach dem Kurs kann die Zielgruppe KI im Alltag sicher ausprobieren, typische
Tools einordnen, bessere Fragen stellen, Antworten kritisch prüfen und ein
eigenes kleines KI-Projekt starten. Der Kurs ist bewusst für Einsteiger
gedacht — keine Expertenausbildung, keine vollständige Marktübersicht.

### Inhalte

| Material | Beschreibung |
|----------|--------------|
| [**Teil 1 — KI verstehen und anwenden**](kurs/teil-1-orientierung.html) | KI ausprobieren, ihre Funktionsweise verstehen, gute Aufträge schreiben und Ergebnisse kritisch prüfen. |
| [**Teil 2 — Projektwerkstatt**](kurs/teil-2-projektwerkstatt.html) | Ein eigenes Projekt lokal und in klaren Phasen planen, bearbeiten, prüfen und bewusst abschließen. |
| [**Die große Linksammlung**](kurs/zusatzlinks.html) | Kuratierte Tools, Spiele, Webseiten und Lernquellen zum Nachschlagen und Weiterstöbern. |

Alle Kursseiten sind eigenständige HTML-Dateien. Oberfläche, Interaktionen und
die lokalen Webseiten-Vorschaubilder funktionieren offline; externe Lernangebote
werden erst beim Öffnen eines Links benötigt.

## KI im Alltag

Der Einstiegskurs vor „Per Anhalter durch die KI“.

| Material | Beschreibung |
|----------|--------------|
| [**Kursseite „KI im Alltag“**](keine-panik/index.html) | Alle Aufgaben zum Kopieren, Anleitungen und Übungsdateien. |
| [**Einsteigerkurs an zwei Abenden**](keine-panik/zwei-abende.html) | Alle Schritte zum Mitmachen mit Texten zum Kopieren, von der ersten Frage bis zum eigenen Projekt mit der KI. |
| [**Kursbegleiter**](keine-panik/kursbegleiter.md) | Drehbuch, mit dem eine KI zu Hause durch den Einsteigerkurs an zwei Abenden führt. |
| [**Abend 1 — KI antwortet**](keine-panik/abend-1.html) | Ablauf, alle Materialien, Wissenshappen „Wie tickt die KI?“ und die Aufgabe für die Woche. |
| [**Abend 2 — KI erledigt**](keine-panik/abend-2.html) | Ablauf, Agenten und die Werkstatt „Mein eigener Helfer“. |

## Nutzung

**Online:** Über die [Live-Website](https://lutoss.github.io/ki-verstehen-anwenden/) direkt im Browser öffnen.

**Lokal:** Repository herunterladen und die gewünschte `.html`-Datei per
Doppelklick im Browser öffnen — keine Installation, kein Server nötig.

```bash
git clone https://github.com/Lutoss/ki-verstehen-anwenden.git
cd ki-verstehen-anwenden
# index.html oder kurs/teil-1-orientierung.html im Browser öffnen
```

## Aufbau des Repos

```
ki-verstehen-anwenden/
├── index.html                       Startseite mit Kursübersicht
├── kurs/                            „Per Anhalter durch die KI“
│   ├── teil-1-orientierung.html     Teil 1 — KI verstehen und anwenden
│   ├── teil-2-projektwerkstatt.html Teil 2 — Projektwerkstatt
│   ├── zusatzlinks.html             Zusatzlinks / Linksammlung
│   └── assets/                      Symbole und Vorschaubilder der Links
├── keine-panik/                     „KI im Alltag“
│   ├── index.html                   Kursseite
│   ├── zwei-abende.html             Einsteigerkurs an zwei Abenden
│   ├── kursbegleiter.md             Kursbegleiter für zu Hause
│   ├── abend-1.html                 Abend 1 — KI antwortet
│   ├── abend-2.html                 Abend 2 — KI erledigt
│   ├── weihnachten.html             KI-Weihnachtswerkstatt
│   ├── kurskarte.pdf                Kurskarte (PDF)
│   └── assets/                      Bilder, Schrift und Übungsdateien
├── rechtliches.html                 Impressum und Datenschutz
├── LICENSE                          Lizenztext CC BY-SA 4.0
└── README.md
```

## Lizenz

Copyright (c) 2026 Lukas (Lutoss)

Dieses Kursmaterial („KI verstehen und anwenden“) ist lizenziert unter der
Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0
International Lizenz (CC BY-SA 4.0). Der vollständige Lizenztext steht in
[`LICENSE`](LICENSE).

Du darfst:

- **Teilen** — das Material in jedwedem Format vervielfältigen und weiterverbreiten
- **Bearbeiten** — das Material remixen, verändern und darauf aufbauen,
  für beliebige Zwecke, sogar kommerziell.

Unter folgenden Bedingungen:

- **Namensnennung** — Du musst angemessene Urheber- und Rechteangaben machen,
  einen Link zur Lizenz beifügen und angeben, ob Änderungen vorgenommen wurden.
- **Weitergabe unter gleichen Bedingungen** — Wenn du das Material remixt,
  veränderst oder anderweitig darauf aufbaust, musst du deine Beiträge unter
  derselben Lizenz wie das Original verbreiten.

Der Lizenztext auf Deutsch (Legal Code):
https://creativecommons.org/licenses/by-sa/4.0/legalcode.de
Zusammenfassung (Deed):
https://creativecommons.org/licenses/by-sa/4.0/deed.de

Hinweis: In den Kursseiten verlinkte externe Werkzeuge, Bibliotheken und
Ressourcen unterliegen den jeweils eigenen Lizenzen ihrer Urheber.

---

_Erstellt für die VHS und als eigenständiger Selbstlernkurs. Rückmeldungen und Verbesserungsvorschläge sind willkommen._
