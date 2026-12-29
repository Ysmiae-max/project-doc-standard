![Project Doc Standard Thumbnail](./assets/thumbnail.png)

# Project Doc Standard — AI Agent Skill

Ein sofort einsetzbarer **Agent Skill** im offenen `SKILL.md`-Standard für **Software-, Web-, App-, API- und Tool-Projekte**. Kompatibel mit **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI** und **GitHub Copilot**.

---

## 1. Extrem simpel erklärt (in 20 Sekunden)

> **Kurz gesagt:** Dieser Skill bringt deiner KI bei, jedes Projekt wie ein Profi zu ordnen, **nach jedem Schritt automatisch mitzuschreiben** und **ehrlich über Qualität und Tests** zu bleiben.
>
> - **Kein Chaos mehr:** Jedes Projekt bekommt eine feste, nummerierte Ordner- und Notizstruktur (`00` bis `03` + fortlaufende Feature-Notizen).
> - **Kein Vergessen mehr:** Nach jedem Feature, Fix oder Test aktualisiert die KI automatisch die Doku und die zentrale Übersicht (`00 - Projekt-Hub & Stand.md`).
> - **Kein Schönreden mehr:** Die KI darf sich niemals selbst ein „Fertig / 100 %“ geben. Nur du nimmst Dinge ab. Wenn etwas nicht gut genug ist, dokumentiert die KI den Fehler automatisch unter `Qualität/Nicht erfüllt/`, damit er nie wieder passiert.

---

## 2. Extrem genau erklärt — Was der Skill kann & macht

Der Skill arbeitet in **3 festen Betriebsmodi** und erzwingt verbindliche Regeln für jede KI-Session:

### Modus 1: Projekt-Struktur aufsetzen (Bootstrap)
Wenn du ein neues Projekt startest oder ein bestehendes aufräumst, legt die KI automatisch diese standardisierte Struktur an:

```text
<Projektname>/
├── 00 - Projekt-Hub & Stand.md        # Single Source of Truth (Stand, Entscheidungen, offene Punkte)
├── 01 - Vision, Scope & Regeln.md     # Produktziel, MVP, Sprachregeln, harte Projektregeln & No-Gos
├── 02 - Architektur & Systemkarte.md  # Ordnerstruktur, Module, Datenfluss, zentrale Configs, Backups
├── 03 - Qualitätsstandards.md         # Messbare Quality Gates, Referenzen, Checklisten & Verbotsliste
├── 04 - <Erstes Feature / Modul>.md   # Fortlaufend nummerierte Feature- & System-Notizen
├── ...
├── Tagesberichte/                     # Optional bei intensiven Sprints
├── Qualität/
│   ├── Erfüllt/                       # Abgenommene Gold-Standards & Referenz-Umsetzungen
│   └── Nicht erfüllt/                 # „So NICHT machen“: Kritik, Ursache, Fix & dauerhafte Regel
└── Anhänge/
    └── YYYY-MM-DD-<Thema>/            # Screenshots, Mockups, Logs, Videos (keine losen Bilder im Root)
```

### Modus 2: Automatische Dokumentations-Schleife (Auto-Doc Loop)
Nach **jedem** abgeschlossenen Feature, Umbau, Bugfix, Testlauf oder nach jeder Nutzer-Entscheidung führt die KI automatisch 4 Schritte aus:
1. **Notiz anlegen oder erweitern:** Erstellt `NN - <Thema>.md` oder ergänzt einen datierten `## Update YYYY-MM-DD`-Abschnitt.
2. **Nur belegte Fakten dokumentieren:**
   - Status-Callout ganz oben (`[!summary]`, `[!warning]`, `[!failure]` oder erst nach Nutzer-OK `[!success]`).
   - Strenge Trennung von **Entscheidungen des Nutzers** vs. **Vorschlägen/Festlegungen der KI**.
   - Exakte Dateipfade, Commit/Version und Backup-/Rollback-Ort.
   - Ehrliche Liste **`Getestet` (`[x]`)** vs. **`Noch nicht getestet / Offen` (`[ ]`)**.
   - **„Selbst anpassen“-Tabelle** (*Was → Datei / Config / Zeile*), damit du Werte auch ohne KI sofort ändern kannst.
3. **Master-Hub synchronisieren:** Aktualisiert `00 - Projekt-Hub & Stand.md` mit Kurz-Update, Link und offenen Punkten.
4. **Überholte Notizen markieren:** Ergänzt in älteren, ersetzten Notizen einen datierten **Nachtrag**, damit sich nie zwei Notizen widersprechen.

### Modus 3: Qualitätsstandards & Anti-Schönreden-Protokoll (Quality Gate)
- **Zero Self-Approval:** Eigene KI-Punktzahlen (z. B. „90/100“) sind verboten als Abnahmebeweis. Nur du vergibst `[!success] Freigegeben`.
- **Referenz-Pflicht:** Ergebnisse werden vor jeder Meldung direkt neben der definierten Referenz geprüft.
- **Automatisches Fehler-Gedächtnis:** Wenn du etwas ablehnst (*„Qualität nicht erfüllt“*), erstellt die KI automatisch eine strukturierte Analyse in `Qualität/Nicht erfüllt/` mit deinem Urteil, Screenshots, Tabelle (*Kritik → Ursache → Fix*), Prozessfehler und einer neuen dauerhaften **„So NICHT“-Regel**, die in `03 - Qualitätsstandards.md` verlinkt wird.
- **Session-Start-Pflicht:** Jede neue KI-Session liest zuerst `00`, `01`, `03` und `Qualität/Nicht erfüllt/` – so kennt auch eine komplett neue KI nach 10 Sekunden den exakten Projektstand.

### Enthaltene Dateien in diesem Skill
- `SKILL.md` – Haupt-Anweisung mit YAML-Frontmatter und den 3 Betriebsmodi
- `references/folder-blueprint.md` – Verbindlicher Ordner-, Nummern-, Frontmatter- & Wikilink-Standard
- `references/auto-doc-rules.md` – Exakter Ablauf der automatischen Dokumentations-Schleife
- `references/quality-standards-protocol.md` – Anti-Schönreden- & Abnahme-Protokoll
- `resources/` – **6 fertige Markdown-Templates** (`template-00-hub.md`, `template-01-vision-rules.md`, `template-02-architecture.md`, `template-03-quality.md`, `template-feature-note.md`, `template-quality-failure.md`)

---

## 3. Was du brauchst, bevor du den Skill herunterlädst

### Pflicht
- **Einen KI-Coding-Agent, der `SKILL.md` unterstützt:** z. B. **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI** oder **GitHub Copilot**.
- **Grundlegende Datei-Schreibrechte** für den Agent in deinem Projekt- oder Dokumentationsordner.

### Optional (aber stark empfohlen)
- **[Obsidian](https://obsidian.md/)** (kostenlos) – Alle Notizen nutzen sauberes YAML-Frontmatter, Callouts (`[!success]`, `[!failure]`, `[!important]`) und `[[Wikilinks]]`, die in Obsidian sofort als klickbarer Wissensgraph funktionieren. Die Dateien sind aber reines Markdown und auch in jedem normalen Editor oder auf GitHub perfekt lesbar.
- **Git** – Falls du den Skill per `git clone` statt als ZIP herunterladen möchtest.

---

## 4. Installation (Schritt für Schritt)

### Option A: Direkt per `git clone` (am schnellsten)

Wähle einfach den passenden Befehl für deinen KI-Agent:

| Agent | Projekt-lokal (nur für ein Projekt) | Global (für alle Projekte) |
|---|---|---|
| **Antigravity** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .agents/skills/project-doc-standard` | `git clone https://github.com/Ysmiae-max/project-doc-standard.git ~/.gemini/config/skills/project-doc-standard` |
| **Claude Code** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .claude/skills/project-doc-standard` | `git clone https://github.com/Ysmiae-max/project-doc-standard.git ~/.claude/skills/project-doc-standard` |
| **Cursor** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .cursor/skills/project-doc-standard` | `git clone https://github.com/Ysmiae-max/project-doc-standard.git ~/.cursor/skills/project-doc-standard` |
| **Codex** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .agents/skills/project-doc-standard` | `git clone https://github.com/Ysmiae-max/project-doc-standard.git ~/.codex/skills/project-doc-standard` |
| **Gemini CLI** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .gemini/skills/project-doc-standard` | `git clone https://github.com/Ysmiae-max/project-doc-standard.git ~/.gemini/skills/project-doc-standard` |
| **GitHub Copilot** | `git clone https://github.com/Ysmiae-max/project-doc-standard.git .github/skills/project-doc-standard` | – |

### Option B: Manuell als ZIP (ohne Git)
1. Klicke oben rechts auf **Code → Download ZIP**.
2. Entpacke die ZIP-Datei und benenne den Ordner in `project-doc-standard` um.
3. Kopiere den Ordner `project-doc-standard` in das Skill-Verzeichnis deines Agents (z. B. `.agents/skills/project-doc-standard/`).
4. Starte ggf. eine neue Chat-Session – dein Agent erkennt `SKILL.md` automatisch.

---

## 5. Direkt loslegen (Copy-Paste-Prompts)

- **Neues Projekt strukturieren:**
  > *„Nutze den `project-doc-standard` Skill und lege die komplette Projekt- und Dokumentationsstruktur (`00`–`03`, `Qualität/`, `Anhänge/`) für mein neues Projekt an.“*
- **Weiterarbeiten mit Auto-Doku:**
  > *„Arbeite nach dem `project-doc-standard` Skill: Lies zuerst `00`, `01` und `03`, setze Feature X um und dokumentiere danach alles automatisch.“*
- **Qualität ablehnen & Fehler festhalten:**
  > *„Qualitätsstandard nicht erfüllt: [deine Kritik]. Dokumentiere das nach dem `project-doc-standard` Skill unter `Qualität/Nicht erfüllt/` und ergänze die Regel in `03`.“*

---

## Du baust Roblox- oder 3D-Spiele?
Für **Roblox Studio + Blender + VFX + Combat + UI** gibt es die spezialisierte Game-Dev-Version mit eigenen Produktions- und Release-Standards:
👉 **[project-doc-roblox-gamedev](https://github.com/Ysmiae-max/project-doc-roblox-gamedev)**

---

## Lizenz
MIT – siehe [LICENSE](./LICENSE).
