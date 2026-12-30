# Changelog Familienkompass

## Version 6.0

### Neu: Ein Geldplan statt zwei Listen
- **„Kosten & Budget“ ist jetzt die einzige Stelle für Kosten.** Die frühere Kostenerfassung und die Budgetplanung sind zusammengeführt.
- Jeder Posten hat Betrag und Intervall (monatlich, vierteljährlich, halbjährlich, jährlich, wöchentlich, vierwöchentlich). Den Monatswert rechnet die App.
- Aus den Posten entstehen automatisch die Topf-Budgets, der Geldfluss und die Beträge der Daueraufträge.
- Die alte Kostenliste aus der Vorversion wird angezeigt und kann Posten für Posten übernommen und danach gelöscht werden.

### Neu: Kontomodell nach eurem Plan
- Vier C24-Pockets: Haus, Lebensmittel, Familie & Freizeit, Sparen & Rücklagen.
- Familie und Freizeit sind ein gemeinsamer Topf. Private Versicherungen gehören dorthin, Hausversicherungen in den Topf Haus.
- Mobilität läuft über das C24-Gemeinschaftskonto.
- Schuldenraten sind Posten im Topf Schulden und bleiben auf seinem ING-Konto. Sie werden vom Beitrag an das Gemeinschaftskonto abgezogen.
- Neue Seite **„Konten & Daueraufträge“**: Einnahmen, persönlicher Puffer und alle Daueraufträge mit Beträgen, die sich bei jeder Planänderung mit aktualisieren.
- **Regel 1 ist eingebaut:** Wenn mehr verplant ist als eingeht, warnt die App auf Übersicht, Budgetseite und bei den Daueraufträgen.

### Neu: Dashboard
- Hero-Karte mit Budgetfortschritt, aktueller Etappe und Anzahl der Erfolge.
- **Finanzcoach:** Eine Botschaft, die aus euren Zahlen berechnet wird, zum Beispiel „Plan zu groß“, „Etwas langsamer machen“ mit Betrag pro Tag oder „Ihr liegt im Plan“.
- Kennzahlen: Monat vergangen, Budget genutzt, Wochen-Serie, Monate im Budget.
- Grafik **„So fließt euer Geld“**: beide ING-Konten und Kindergeld, das C24-Gemeinschaftskonto und ein farbiger Balken mit der Aufteilung auf Pockets, Gemeinschaftskonto und Puffer.
- **„Euer Weg“** in 6 Etappen: Transparenz, Plan gedeckt, C24 startklar, Im Budget, Schulden tilgen, Rücklagen.
- **Erfolge:** 12 Abzeichen, unter anderem für die erste Buchung, den gedeckten Plan, 4 Wochen am Stück und den ersten Monat im Budget.
- Neue Erfolgsmomente: erste Buchung, Plan gedeckt, Wochen-Serie.

### Design
- Überarbeitete Farbwelt mit eigener Farbe je Topf, Glas-Effekt in der Kopfzeile, Hero-Karten mit Verlauf und Abschnittsüberschriften.
- Kacheln mit farbiger Kante je Topf. Auf der Übersicht stehen nur Töpfe mit Budget oder Ausgaben.
- Dark Mode bleibt erhalten.

### Weitere Änderungen
- **Startplan-Import:** Eine private JSON-Datei mit `"planOnly": true` ersetzt nur Einnahmen, Puffer und Posten. Buchungen, Rückblicke und Schulden bleiben.
- Wochenrückblicke werden je Kalenderwoche gespeichert, daraus wird die Wochen-Serie berechnet.
- Der Rest beim Monatsabschluss wird über Haus, Lebensmittel, Familie & Freizeit und Mobilität gerechnet.
- Kontoauszug-Import: Hausrat-, Glas- und Gebäudeversicherungen werden dem Topf Haus vorgeschlagen, andere Versicherungen dem Topf Familie & Freizeit.
- Die Regeln sind an die neuen Vereinbarungen angepasst. Haken aus der Vorversion werden deshalb zurückgesetzt und müssen neu bestätigt werden.

### Datenübernahme
- Der Speicherschlüssel bleibt gleich. Daten der Vorversion werden automatisch übernommen.
- Alte Töpfe werden zugeordnet: Familie, Freizeit und Versicherungen zu Familie & Freizeit, Rücklagen zu Sparen.
- Bisherige Posten werden mit Intervall „Monatlich“ übernommen. Eingefrorene Monatspläne und Überträge werden ebenfalls umgestellt.

### Geprüft
- 59 automatische Prüfungen bestanden: Datenübernahme, Startplan, Intervallrechnung, Warnung bei Überplanung, eingefrorene Vormonate, Dashboard-Inhalte, Daueraufträge, Buchung, Wochen-Serie, Monatsabschluss mit Rücklagen und Aufheben, Belegerkennung, Speichern und Laden sowie alle Ansichten ohne Darstellungsfehler.
- HTML-Struktur aller Ansichten ist sauber geschlossen.
- Im Code stehen keine persönlichen Namen, Kontonummern, Fahrzeuge oder Beträge.

### Nicht geprüft
- Keine Prüfung in einem echten Browser oder auf dem iPad, die Darstellung wurde nicht visuell kontrolliert.
- Der ING-PDF-Import wurde in dieser Version nicht erneut mit dem Kontoauszug getestet, weil die Datei nicht mehr vorlag. Die Import-Logik ist unverändert, neu ist nur die Topf-Zuordnung.
