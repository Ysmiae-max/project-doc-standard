---
title: Architektur & Systemkarte
project: <Projektname>
date: YYYY-MM-DD
updated: YYYY-MM-DD
status: entwurf
tags: [<projekt-slug>, architektur]
---

# <Projektname> – Architektur & Systemkarte

Zurück zum Hub: [[00 - Projekt-Hub & Stand|Projekt-Hub]] · [[01 - Vision, Scope & Regeln]]

## 1. Tech-Stack & Laufzeitumgebung
- **Sprache / Framework:** `<...>`
- **Datenbank / Speicher:** `<...>`
- **Build / Deployment:** `<...>`

## 2. Ordner- & Modulstruktur

```text
<repo-root>/
├── src/
│   ├── config/        # Zentrale Einstellungen (Single Source of Truth für Parameter)
│   ├── core/          # Kernlogik / Domänenmodelle
│   ├── services/      # Geschäftslogik, APIs, Persistenz
│   └── ui/            # Oberfläche / Komponenten
└── tests/             # Automatisierte Tests
```

## 3. Zentrale Einstellungen (Config)
- **Datei:** `<Pfad zur zentralen Config>`
- **Enthält:** `<Welche Werte dort zentral gesteuert werden>`
- **Regel:** Keine verstreuten Magic Numbers im Code – alle konfigurierbaren Werte liegen zentral.

## 4. Datenfluss & Schnittstellen
- **Eingabe → Validierung → Verarbeitung → Persistenz → Ausgabe:**
  `<Kurze, präzise Beschreibung des Hauptdatenflusses>`

## 5. Backups & Wiederherstellung
- **Code:** Git (`main` + Feature-Branches)
- **Daten / Konfiguration:** `<Backup-Strategie>`
