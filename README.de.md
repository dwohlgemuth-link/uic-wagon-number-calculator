![UIC-Wagennummer-Rechner](docs/images/banner.png)

# UIC-Wagennummer-Rechner

[![Neueste Version](https://img.shields.io/github/v/release/dwohlgemuth-link/uic-wagon-number-calculator?label=release)](https://github.com/dwohlgemuth-link/uic-wagon-number-calculator/releases/latest)
![Plattform](https://img.shields.io/badge/platform-web%20browser-0078d4)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e)
![Offline](https://img.shields.io/badge/offline-ready-2ea043)
![No uploads](https://img.shields.io/badge/uploads-none-lightgrey)

**[Live-App öffnen](https://dwohlgemuth-link.github.io/uic-wagon-number-calculator/)** (ohne Installation)

Berechne die Selbstkontrollziffer einer europäischen Güterwagen- oder Reisezugwagennummer und verfolge jeden Schritt des Luhn-Algorithmus. Alles läuft in deinem Browser. Kein Konto, keine Cookies, keine Analyse-Dienste.

**[English version](README.md)**

## Vorschau

Bildschirmfoto mit erfundenen Beispieldaten.

![Rechner: eingegebene Nummer, vollständige Wagennummer mit Prüfziffer und der Rechenweg](docs/images/preview.de.png)

## Funktionen

| Funktion | Details |
| --- | --- |
| Sofortergebnis | Die Prüfziffer erscheint mit der elften Ziffer |
| Lesbares Format | Vollständige Nummer, gegliedert als `XX XX XXX X XXX-D` |
| Rechenweg | Multiplikator, Produkt und Quersumme je Stelle |
| Kopieren | Legt die formatierte Nummer in die Zwischenablage |
| Mobil | Ziffernblock und ein Hinweis zum iOS-Home-Bildschirm |
| Sprachen | Deutsch und Englisch, jederzeit umschaltbar |

## Schnellstart

1. Live-App öffnen.
2. Die ersten elf Ziffern der Wagennummer eingeben.
3. Prüfziffer ablesen und die vollständige Nummer kopieren.

**Auf dem Home-Bildschirm:** Die App erkennt Gerät und Browser und zeigt die passenden Schritte, beim ersten Aufruf und im Info-Fenster.

## Offline

Beim ersten Besuch legt ein Service Worker die App, ihre Styles und die Schrift in deinem Browser ab. Danach öffnet sie auch ohne Verbindung. Bist du online, kommen Änderungen an der App von selbst an.

## So funktioniert es

1. Die elf Ziffern von links abwechselnd mit 2 und 1 multiplizieren.
2. Ist ein Produkt 10 oder größer, seine Quersumme bilden (aus 14 wird 1 + 4 = 5).
3. Alle Werte addieren.
4. Die Differenz zum nächsten Vielfachen von 10 ist die Prüfziffer (0, wenn die Summe schon eines ist).

## Bekannte Grenzen

- Berechnet wird die Prüfziffer; es wird kein Fahrzeug nachgeschlagen und nicht geprüft, ob eine Nummer vergeben ist.
- Ergebnisse vor der betrieblichen Verwendung bitte prüfen.
- Der erste Besuch braucht eine Internetverbindung, danach läuft die App offline.

## Lokal ausführen

Es gibt keinen Build-Schritt. Die App ist die `index.html`; als Datei geöffnet läuft sie ohne Offline-Funktion.

```powershell
git clone https://github.com/dwohlgemuth-link/uic-wagon-number-calculator.git
start uic-wagon-number-calculator/index.html
```

Gebaut mit: HTML · JavaScript · Tailwind CSS.

## Datenschutz und Lizenz

© 2026 Damon C. Wohlgemuth-Link ([@dwohlgemuth-link](https://github.com/dwohlgemuth-link))

Die eingegebenen Nummern werden in deinem Browser verarbeitet. Sie werden weder gesendet noch gespeichert. Die Seite selbst lädt Tailwind CSS und die Schrift Inter von externen Servern, siehe [PRIVACY.md](PRIVACY.md). Veröffentlicht unter der [MIT-Lizenz](LICENSE); Komponenten Dritter stehen in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
