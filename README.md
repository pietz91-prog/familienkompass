# Familienkompass 🧭

Eine mobile, Kakeibo-inspirierte Haushalts-App für die gemeinsame Finanzplanung. Der Familienkompass zeigt Budgets, Ausgaben, offene Kosten, Schulden und den Weg zu mehr finanzieller Stabilität. Das Kontomodell bildet persönliche ING-Girokonten sowie ein C24-Gemeinschaftskonto mit Pockets **virtuell** ab.

> **Wichtig:** Dies ist eine private Haushaltsplanung, keine Banking-App. Es gibt keine Bankanbindung, keine automatischen Überweisungen und keine Finanzberatung. Die App und ihre Quelltexte sind öffentlich einsehbar, wenn dieses Repository öffentlich ist. **Keine echten Finanzdaten in GitHub-Dateien eintragen oder hochladen.**

## Funktionen

- **Übersicht:** Budgettöpfe als Karten, Plan/Ist, Fortschritt und Zielpfad.
- **Budgetplanung:** Posten hinzufügen, umbenennen, verschieben, löschen und Monatsbeträge ändern.
- **Monatspläne:** Vergangene bzw. abgeschlossene Monate behalten ihren Plan; Umschichtungen gelten nur im gewählten Monat.
- **Erfassung:** Ausgaben und Einnahmen eingeben, bearbeiten und löschen.
- **Kassenbon:** Foto aufnehmen oder auswählen; Gesamtbetrag, Geschäft und Datum werden zur Prüfung vorgeschlagen. Keine Einzelartikelerkennung.
- **ING-PDF-Import:** Buchungen aus einem digitalen Kontoauszug zur Prüfung vorschlagen, mögliche Duplikate kennzeichnen und Zuordnungen für spätere Importe merken.
- **Kakeibo:** Wochenrückblick, Monatsabschluss, Ausgabenkategorien und Erfolgsmomente.
- **Rücklagen:** Restbeträge beim Monatsabschluss nach Bestätigung als Rücklage verbuchen oder in den nächsten Monat mitnehmen.
- **Kontomodell:** ING-Konten, C24-Gemeinschaftskonto und Pockets als Planungsmodell, einschließlich Einzahlungsplan.
- **Datensicherung:** Lokaler JSON-Export und -Import.

## Schnellstart mit GitHub Pages

1. Ein **öffentliches** Repository anlegen, zum Beispiel `familienkompass`.
2. Die **datenfreie** App als `index.html` und diese Datei als `README.md` in den Hauptordner (`/`) hochladen.
3. Unter **Settings → Pages → Build and deployment** die Option **Deploy from a branch** auswählen.
4. Branch `main`, Ordner `/ (root)` einstellen und speichern.
5. Nach erfolgreicher Veröffentlichung die unter **Settings → Pages** angezeigte Website öffnen.
6. Auf dem gemeinsamen iPad in Safari **Teilen → Zum Home-Bildschirm** auswählen.
7. Private Startdaten ausschließlich **in der App auf dem iPad** importieren, niemals in das GitHub-Repository.

Bei späteren Änderungen nur `index.html` ersetzen und die Änderung committen. Vor jedem Update die lokale JSON-Sicherung exportieren.

## Bedienung

| Bereich | Zweck |
| --- | --- |
| **Übersicht** | Monatsbudget, verbleibende Beträge, Topfdetails und Fortschritt ansehen |
| **Erfassen** | Buchung manuell eingeben, Bon fotografieren oder digitalen ING-PDF-Auszug prüfen |
| **Rückblick** | Kakeibo-Wochenrückblick und Monatsabschluss durchführen |
| **Mehr → Budget planen** | Posten und Beträge pflegen, Ist-Durchschnitte prüfen |
| **Mehr → Kostenerfassung** | Unregelmäßige Kosten mit Zahlungsintervall erfassen |
| **Mehr → Konten & C24** | Virtuelle Konten, Pockets und Beiträge planen |
| **Mehr → Daten & Einstellungen** | Namen, Rücklagenstand, gelernte Zuordnungen und Sicherungen verwalten |

### PDF- und Bonimport

1. Unter **Erfassen** „Bon fotografieren“, „Bon aus Fotos“ oder „Kontoauszug“ wählen.
2. Erkannte Angaben **immer** kontrollieren. Unklare Beträge und Kategorien manuell korrigieren.
3. Beim Kontoauszug das richtige Konto auswählen, mögliche Duplikate prüfen und nur gewünschte Buchungen anhaken.
4. Erst danach die Buchungen übernehmen. Umbuchungen zwischen eigenen Konten nicht als neue Einnahmen oder Ausgaben zählen.

Der PDF-Import ist auf das bisher untersuchte **digitale ING-Auszugsformat** ausgelegt. Gescannte PDFs und andere Banken können fehlschlagen. Die Bonerkennung ist von Fotoqualität und Druck abhängig. Beide Funktionen benötigen zum Laden der Bibliotheken eine Internetverbindung.

## Datenschutz und Datensicherung 🔒

- Das Repository darf **nur Anwendungscode und unkritische Dokumentation** enthalten.
- **Niemals hochladen:** Kontoauszüge, Kassenbons, Startdaten-JSON, Sicherungs-JSON, echte IBANs, Adressen, Namen oder Finanzbeträge.
- Finanzdaten werden im lokalen Browserspeicher des verwendeten Geräts gehalten. **GitHub Pages synchronisiert keine Finanzdaten.**
- PDF- und Boninhalte werden im Browser ausgewertet; die App lädt dafür Bibliotheken von externen CDNs. Der Originalbeleg wird nicht als Datei in GitHub gespeichert.
- Ein Zurücksetzen des Browsers, Löschen der Website-Daten oder Wechsel des Geräts kann die lokalen Daten entfernen.
- **Mindestens monatlich eine JSON-Sicherung** exportieren und geschützt aufbewahren. Die Sicherungsdatei enthält vertrauliche Finanzinformationen.
- Zwei Geräte haben ohne zusätzliche Synchronisierung **getrennte Datenstände**. Für den Start ist ein gemeinsam genutztes iPad vorgesehen.

## Technische Hinweise

- Statische HTML/CSS/JavaScript-App, kein eigener Server und keine Datenbank erforderlich.
- Veröffentlichung über GitHub Pages möglich; das Repository und die Website sind beim kostenlosen öffentlichen Setup öffentlich erreichbar.
- PDF-Auslesen über **PDF.js**, Bon-Texterkennung über **Tesseract.js**. Beide werden beim Bedarf von CDNs geladen.
- Es werden keine Zahlungen ausgeführt und keine Kontostände automatisch bei ING oder C24 abgerufen.
- Monatsbudget und tatsächlicher Bankkontostand sind unterschiedliche Größen. Vor Daueraufträgen die tatsächliche Deckung im Onlinebanking prüfen.

## Bekannte Grenzen

- OCR und PDF-Parser können Buchungen oder Summen falsch lesen. **Keine ungeprüften Importe übernehmen.**
- Duplikaterkennung und automatische Kategorien sind Vorschläge, keine Garantie.
- Der Einzahlungsplan basiert auf der Budgetvorlage und berücksichtigt nicht automatisch jede monatliche Umschichtung oder jeden Übertrag.
- Die App ist nicht für gleichzeitige Bearbeitung auf zwei Geräten ausgelegt.
- Hinweise auf Wochen- oder Monatsabschlüsse erscheinen in der App; echte Push-Erinnerungen müssen separat, z. B. über Apple Erinnerungen, eingerichtet werden.

## Lizenz

Für dieses Projekt wurde noch keine Open-Source-Lizenz festgelegt. Die Veröffentlichung des Quellcodes auf GitHub bedeutet **nicht automatisch**, dass eine freie Nutzung, Weitergabe oder Veränderung erlaubt ist.
