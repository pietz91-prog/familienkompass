# Familienkompass – Changelog Version 6 (28.12.2026)

## Design
- Neue Glass UI: halbtransparente Karten mit Unschärfe, ruhige Farbverläufe, weichere Schatten, klare Typohierarchie
- Emojis in der Oberfläche durch einheitliche Linien-Icons (SVG, eingebettet) ersetzt
- Navigation unten als schwebende Glasleiste, große Touchflächen für Handy und iPad
- Responsives Layout: Handy einspaltig, iPad/Desktop mit breiteren Kartenrastern

## Fortschritt neu aufgebaut
Vorher gab es drei Stellen (Erfolgshinweis im Hero, „Euer Weg“, separate Erfolge). Jetzt gibt es genau **eine** Sektion „Fortschritt“ mit vier Reitern:
- **Etappen**: der Weg zum Ziel, wie bisher
- **Dieser Monat**: 8 Monatsziele, die sich jeden Monat zurücksetzen (Buchungen erfasst, Wochenrückblicke, Monatsabsicht, Lebensmittelbudget gehalten, Töpfe im Rahmen, Gesamtbudget gehalten, Raten bezahlt, Monat abgeschlossen)
- **Gesamt**: 12 dauerhafte Meilensteine, jeweils mit Datum „Erreicht am …“
- **Rückblick**: Verlauf der Monatsziele der letzten 6 Monate als Balken plus Zeitleiste „Eure Geschichte“ mit erreichten Meilensteinen und Monatsabschlüssen
- Der Hero zeigt nur noch Budgetstatus und aktuelle Etappe, keine doppelte Erfolgszahl mehr

## Daten und Logik
- Datenmodell Version 7, Speicherschlüssel `familienkompass_v4` unverändert, alte Daten werden automatisch übernommen
- Neues Feld `achieved` speichert, wann ein Meilenstein erreicht wurde. Bereits erfüllte Meilensteine bekommen beim ersten Start das Startdatum (nicht das echte historische Datum, das ist nicht bekannt)
- Kostenliste bleibt einzige Quelle für die Budgetplanung
- Startplan-Import ersetzt nur Einnahmen und Budget, Buchungen, Rückblicke, Schulden und Erfolge bleiben erhalten

## Geprüft (automatisiert, Node.js)
60 von 60 Tests bestanden, u. a.:
- Migration von v6, Startplan-Import (verfügbar 4.068,00 €, geplant 3.809,23 €, frei 258,77 €), Pocket-Summen
- Intervall-Umrechnung (240 € jährlich = 20 €/Monat)
- Dashboard enthält genau eine Fortschrittssektion, keine Emojis, keine doppelte Erfolgsanzeige
- Monatsziele, Meilensteine mit Datum, Rückblick inkl. Monatsabschluss
- Alle Ansichten ohne `undefined`, `NaN`, `Infinity`, auch leerer Zustand und Onboarding
- Speichern und Laden erhalten die Erfolgsdaten; keine persönlichen Finanzdaten im App-Code

## Nicht geprüft / Hinweise
- **Kein echter Browsertest**: In der Arbeitsumgebung ist kein Browser installiert. Optik und Bedienung bitte auf Handy/iPad kontrollieren
- Kassenbon-Foto und PDF-Import nur mit Testtext geprüft, nicht mit echten Dateien
- Diese Version wurde aus Ausschnitten der `index 5.html` neu aufgebaut. Bitte vor dem Ersetzen ein Backup (Mehr → Daten → Export) machen
- Tesseract.js und PDF.js werden beim Import aus dem Internet geladen
- `Familienkompass_Startplan_PRIVAT.json` enthält Finanzdaten und gehört nicht auf GitHub
