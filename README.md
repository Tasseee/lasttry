# MatheQuest – Die Runenprüfung

Ein deutschsprachiges Mathe-RPG als statische Website. Öffne `index.html` lokal oder veröffentliche das Repository mit GitHub Pages.

## Aufgabenbasis und Prüfung

Die aktuelle Spielrunde verwendet die **Pflichtaufgaben P1 bis P8 der Aufgabengruppe A (Gymnasialbereich)** aus dem Mathematik-Wettbewerb des Landes Hessen, **1. Runde 2025/2026**.

- 17 spielbare Teilaufgaben aus P1 bis P8
- Aufgabentexte sind sinngemäß in eigenen Worten wiedergegeben
- Zahlen, mathematische Anforderungen und erwartete Ergebnisse wurden mit dem offiziellen Aufgabenblatt und den offiziellen Lösungshinweisen abgeglichen
- Die Aufgabengruppe A ist laut Wettbewerbsarchiv dem Gymnasialbereich zugeordnet
- Der offizielle Archivhinweis zeigt für den aktuellen Jahrgang noch keine neu eingestellten Aufgaben; deshalb ist 2025/26 der aktuell verfügbare vollständige Aufgabensatz

**Offizielle Quellen**
- Aufgabenblatt: https://mathematik-wettbewerb.de/pages/aufgloes/mw2025_2026_1r.pdf
- Lösungshinweise: https://mathematik-wettbewerb.de/pages/aufgloes/mw2025_2026_1r_loes_ohne_pkte.pdf
- Aufgabenarchiv: https://mathematik-wettbewerb.de/pages/aufgloes.xml

## Spielumfang

- Charakterwahl: Runenmagier, Goblin-Tüftler oder Kristallritter
- Interaktives Schritt-für-Schritt-Tutorial mit kleiner Eingabeübung
- 4 Regionen und 17 Runenprüfungen
- Fragen mit Zahlen-, Bruch-, Verhältnis-, Textlisten-, Winkel- und Zahlenpaar-Antworten
- Hinweise, Lösungswege, Herzen, XP, Level und Runensplitter
- Automatisches Speichern im Browser (localStorage)
- Responsive Oberfläche für Desktop und Smartphone

## Starten

`index.html` im Browser öffnen. Es werden keine externen Bibliotheken benötigt.

## GitHub Pages

In den Repository-Einstellungen unter **Pages** als Quelle **GitHub Actions** auswählen. Der Workflow unter `.github/workflows/pages.yml` veröffentlicht die Website bei Pushes auf `main`.

Der Spielfortschritt wird auf dem jeweiligen Gerät und im jeweiligen Browser gespeichert.
