---
name: project-doc-standard
description: >-
  Use this skill when starting a new software, web, app, or tool project, setting up
  a structured Obsidian/Markdown project documentation system, or working on any
  ongoing project that requires automatic AI documentation, a single source of truth
  hub, explicit quality standards, honest verification boundaries, and handoff-ready
  notes.
---

# Project Doc Architect — Standard Projects

Dieses Skill-System steuert, wie KI-Agenten Projektstrukturen aufbauen, **automatisch nach jedem Arbeitsschritt dokumentieren** und **verbindliche Qualitätsstandards** ohne Schönreden durchsetzen.

## Kernprinzipien (immer aktiv)

1. **Single Source of Truth (SSOT):** `00 - Projekt-Hub & Stand.md` ist immer die maßgebliche Wahrheitsquelle. Wenn eine neue Änderung eine ältere Notiz überholt, erhält die ältere Notiz ein `> [!important]`-Banner oder einen datierten **Nachtrag** – niemals widersprüchliche Stände unkommentiert stehen lassen.
2. **Automatische Dokumentations-Schleife:** Nach jedem abgeschlossenen Feature, Umbau, Fix oder Testlauf aktualisiert die KI **selbstständig** die passende Feature-Notiz (`NN - Thema.md`) sowie `00 - Projekt-Hub & Stand.md`.
3. **Ehrliche Status-Trennung:** Trenne immer strikt zwischen:
   - *umgesetzt* (Code/Dateien existieren)
   - *getestet* (was konkret geprüft wurde vs. was **nicht** geprüft wurde)
   - *gespeichert / gesichert* (Commit, Version, Backup-Pfad)
   - *vom Nutzer abgenommen* (Qualitätsstandard erfüllt)
   - *veröffentlicht / deployed*
4. **Anti-Schönreden (Zero Self-Approval):** Eigene Punktzahlen oder KI-Selbsteinschätzungen sind **kein Qualitätsbeweis**. Nur der Nutzer vergibt `[!success] Freigegeben`. Bei Ablehnung wird ein ehrlicher Fehlerbericht unter `Qualität/Nicht erfüllt/` angelegt.
5. **Entscheidungs-Transparenz:** Trenne in jeder Notiz klar zwischen **Entscheidungen des Nutzers** und **Vorschlägen/Festlegungen der KI**.
6. **Übergabe-Fähigkeit:** Jede Notiz enthält exakte Dateipfade, Backup-/Rollback-Hinweise und eine **„Selbst anpassen“-Tabelle**, damit sowohl der Nutzer als auch jede nachfolgende KI sofort weiterarbeiten können.

---

## Die 3 Betriebsmodi

### Modus 1: Neues Projekt strukturieren (Bootstrap)
Wird ausgeführt, wenn ein neues Projekt gestartet oder ein bestehendes Projekt sauber strukturiert wird.

1. Lies [folder-blueprint.md](./references/folder-blueprint.md) für die verbindliche Ordner- und Nummernstruktur.
2. Erstelle den Projektordner mit den vier Pflicht-Basisnotizen (`00` bis `03`) sowie `Qualität/Erfüllt/`, `Qualität/Nicht erfüllt/` und `Anhänge/`:
   - `00 - Projekt-Hub & Stand.md` → Vorlage: [template-00-hub.md](./resources/template-00-hub.md)
   - `01 - Vision, Scope & Regeln.md` → Vorlage: [template-01-vision-rules.md](./resources/template-01-vision-rules.md)
   - `02 - Architektur & Systemkarte.md` → Vorlage: [template-02-architecture.md](./resources/template-02-architecture.md)
   - `03 - Qualitätsstandards.md` → Vorlage: [template-03-quality.md](./resources/template-03-quality.md)
3. Kläre fehlende Projektregeln (Sprache im Produkt vs. Doku, Tech-Stack, Zielplattform, No-Gos) und trage sie in `01` und `03` ein.

### Modus 2: Automatisch dokumentieren (Nach jedem Arbeitsschritt)
Wird **automatisch** nach jedem Feature, Refactoring, Bugfix oder Testlauf ausgeführt.

1. Lies [auto-doc-rules.md](./references/auto-doc-rules.md).
2. Entscheide:
   - **Neues Thema / Feature / Meilenstein:** Lege `NN - <Thema>.md` mit fortlaufender zweistelliger Nummer an → Vorlage: [template-feature-note.md](./resources/template-feature-note.md).
   - **Weiterarbeit an bestehendem Thema:** Ergänze einen datierten Abschnitt (`## Update YYYY-MM-DD`) in der bestehenden Notiz.
3. Trage in der Notiz zwingend ein:
   - Status-Callout ganz oben (`[!summary]`, `[!warning]`, `[!failure]` oder erst nach Nutzer-OK `[!success]`)
   - Getrennte Entscheidungen (*Nutzer* vs. *KI*)
   - Geänderte Dateien, Version/Commit und Backup-Pfad
   - `Getestet` (`[x]`) vs. `Noch nicht getestet / Offen` (`[ ]`)
   - Tabelle `Selbst anpassen` (Was → Datei/Zeile/Config)
4. Aktualisiere `00 - Projekt-Hub & Stand.md` mit einem kurzen datierten Eintrag und `[[Wikilink]]`.
5. Markiere überholte Stellen in älteren Notizen mit einem `**Nachtrag YYYY-MM-DD:** ...`-Verweis.

### Modus 3: Qualitätsprüfung & Abnahme (Quality Gate)
Wird vor jeder Meldung an den Nutzer und nach jedem Nutzer-Feedback ausgeführt.

1. Lies [quality-standards-protocol.md](./references/quality-standards-protocol.md).
2. Prüfe das Ergebnis gegen `03 - Qualitätsstandards.md` und definierte Referenzen.
3. Lege Belege (Screenshots, Logs, Messwerte) in `Anhänge/YYYY-MM-DD-<Thema>/` ab.
4. **Wenn der Nutzer abnimmt:** Status-Callout auf `> [!success] Freigegeben am YYYY-MM-DD` setzen; ggf. Referenz-Notiz in `Qualität/Erfüllt/` anlegen.
5. **Wenn der Nutzer ablehnt („nicht gut genug“ / „Standards nicht erfüllt“):**
   - Status-Callout auf `> [!failure] Qualitätsstandard NICHT erreicht` setzen.
   - Sofort eine ehrliche Fehleranalyse unter `Qualität/Nicht erfüllt/` anlegen → Vorlage: [template-quality-failure.md](./resources/template-quality-failure.md).
   - Kritikpunkte, technische Ursachen, konkrete Fixes und dauerhafte „So NICHT“-Regel festhalten und in `03 - Qualitätsstandards.md` verlinken.

---

## Session-Start-Checkliste (für jede neue KI-Session)

Bevor du an einem bestehenden Projekt eine einzige Datei änderst:
1. Lies `00 - Projekt-Hub & Stand.md` (aktueller Stand, offene Punkte, letzte Entscheidungen).
2. Lies `01 - Vision, Scope & Regeln.md` (verbindliche Regeln, Sprachregeln, Tabus).
3. Lies `03 - Qualitätsstandards.md` + relevante Einträge in `Qualität/Nicht erfüllt/` (damit bekannte Fehler nicht wiederholt werden).
4. Lies die spezifische Feature-Notiz `NN - <Thema>.md`, an der du arbeitest.
