# Bundeswehr Leistungsrechner

Ein eigenständiger Webrechner für die drei gängigsten Leistungsnachweise im
dienstlichen und sportlichen Umfeld — in einem einzigen, offline lauffähigen
HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/BW-Leistungsrechner/

---

## Module

Das Tool bündelt drei Rechner unter einer Umschalt-Navigation. Alter und
Geschlecht werden einmal oben eingegeben und gelten für alle drei.

| Modul | Funktion |
|-------|----------|
| **BFT** | Basis-Fitness-Test: Pendellauf, Klimmhang, 1000-m-Lauf. Automatische Alters- und Geschlechtszuschläge, Mindestleistungsprüfung, Punkte, Note und Bestehen. |
| **Cooper** | 12-Minuten-Lauf. Bewertung wahlweise nach internationaler Cooper-Norm (1968) oder historischem Bundeswehr-PFT. Inklusive geschätzter VO₂max. |
| **Sportabzeichen** | Deutsches Sportabzeichen (DSA) für Erwachsene 18–54: alle vier Disziplingruppen, Bronze/Silber/Gold je Disziplin, Gesamtpunkte, Schwimmnachweis und Gesamtabzeichen. |

---

## Bedienung

1. Alter und Geschlecht oben eingeben.
2. Über die Reiter das gewünschte Modul wählen.
3. Leistungen eintragen — die Auswertung erscheint live.

Alle Berechnungen laufen ausschließlich im Browser. Es werden keinerlei Daten
gespeichert oder übertragen.

---

## Datengrundlage

- **BFT** — offizielle Berechnungsformeln (ZDv A1-224/0-1).
- **Cooper** — internationale Norm nach Cooper (1968); alternativ der
  historische Bundeswehr-PFT-Maßstab (durch den BFT abgelöst).
- **DSA** — Leistungskatalog des Deutschen Olympischen Sportbundes,
  Altersbereich 18–54.

**Ohne Gewähr, keine amtliche Auswertung.** Verbindlich ist stets die aktuelle
offizielle Vorlage — für das Sportabzeichen die DOSB-Tabelle auf
deutsches-sportabzeichen.de. Einzelne Schwellenwerte können von der amtlichen
Fassung abweichen.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Vollständig offline lauffähig.
- `index.html` ist minifiziert (Auslieferungsfassung).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
