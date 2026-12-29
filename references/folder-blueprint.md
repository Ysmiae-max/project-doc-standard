# Ordner- & Nummernstruktur (Standard-Projekte)

Diese Struktur ist für jedes Software-, Web-, App- oder Tool-Projekt verbindlich, das mit dem Skill `project-doc-standard` dokumentiert wird.

## Verzeichnisbaum

```text
<Projektname>/
├── 00 - Projekt-Hub & Stand.md        # Master-SSOT: Stand, Entscheidungen, offene Punkte, Links
├── 01 - Vision, Scope & Regeln.md     # Produktziel, MVP, Sprachregeln, harte Projektregeln, No-Gos
├── 02 - Architektur & Systemkarte.md  # Ordnerstruktur, Module, APIs, Datenmodell, zentrale Configs
├── 03 - Qualitätsstandards.md         # Verbindliche Quality Gates, Messwerte, Referenzen, Checklisten
├── 04 - <Erstes Feature / Modul>.md   # Fortlaufend nummerierte Feature-/System-Notizen
├── 05 - <Zweites Feature / Modul>.md
├── ...
├── Tagesberichte/                     # Optional bei intensiven Sprints: YYYY-MM-DD - Tagesbericht.md
├── Qualität/
│   ├── Erfüllt/                       # Abgenommene Gold-Standards & Referenz-Umsetzungen
│   └── Nicht erfüllt/                 # „So NICHT machen“: abgelehnte Stände, Ursachen & Lektionen
└── Anhänge/
    └── YYYY-MM-DD-<Thema>/            # Screenshots, Mockups, Videos, Logs, Export-Skripte
```

## Namens- & Nummernregeln

1. **Zweistellige Präfixe (`00`, `01`, `02`, …):**
   - `00` bis `03` sind **immer reserviert** für die vier Kern-Dokumente.
   - Ab `04` werden alle Feature-, Modul-, Redesign- oder Integrations-Notizen chronologisch durchnummeriert (`04 - Auth & Sessions.md`, `05 - Dashboard UI.md`, …).
   - Keine unnummerierten losen Markdown-Dateien im Projekt-Root – jede Notiz gehört entweder in die Nummernreihe, in `Tagesberichte/` oder in `Qualität/`.
2. **Anhänge zentral bündeln:**
   - Niemals lose `.png` / `.jpg` / `.mp4`-Dateien in den Projekt-Root legen.
   - Alle Medien kommen in `Anhänge/YYYY-MM-DD-<Thema>/` und werden per Obsidian-Embed `![[Anhänge/YYYY-MM-DD-Thema/bild.png|820]]` eingebunden.
3. **Verworfene oder geplante Notizen klar kennzeichnen:**
   - Geplante, noch nicht begonnene Umbauten: `NN - <Thema> (geplant).md`
   - Bewusst verworfene Ansätze: `(verworfen)` im Titel oder Verschieben nach `Qualität/Nicht erfüllt/` mit Begründung.

## Pflicht-Frontmatter (YAML)

Jede Markdown-Notiz beginnt mit einem konsistenten YAML-Frontmatter:

```yaml
---
title: <Kurzer klarer Titel>
project: <Projektname>
date: YYYY-MM-DD
updated: YYYY-MM-DD
status: entwurf | in-arbeit | getestet-nicht-abgenommen | freigegeben | nicht-erfuellt | ersetzt
tags: [<projekt-slug>, <bereich>, <typ>]
aliases: [<optionaler Kurzname>]
---
```

## Vernetzung (Wikilinks)

- Jede Feature-Notiz verlinkt oben direkt zurück auf `[[00 - Projekt-Hub & Stand|Projekt-Hub]]` und verwandte Notizen.
- `00 - Projekt-Hub & Stand.md` verlinkt alle aktiven Notizen mit Kurzstatus.
- Wenn eine Notiz durch eine neuere ersetzt wird, bleibt sie als Historie erhalten, bekommt aber oben ein Banner:

```markdown
> [!important] Historischer Stand (ersetzt am YYYY-MM-DD)
> Maßgeblich für den aktuellen Stand: [[00 - Projekt-Hub & Stand]] und [[NN - Neue Notiz]].
```
