# Automatische Dokumentations-Regeln (Auto-Doc Loop)

Jede KI, die in diesem Projekt arbeitet, dokumentiert **automatisch** – nicht erst auf Zuruf am Ende einer langen Session.

## 1. Wann automatisch dokumentiert wird

Die Auto-Doku-Schleife läuft zwingend nach jedem dieser Ereignisse:
- Ein neues Feature, Modul oder UI-Element wurde implementiert.
- Eine bestehende Architektur, Config oder Schnittstelle wurde geändert.
- Ein relevanter Bug wurde gefunden und behoben (inkl. Ursache).
- Ein Playtest, Integrationstest oder Review hat stattgefunden.
- Der Nutzer hat eine Design-, Produkt- oder Qualitätsentscheidung getroffen.
- Ein Stand wurde verworfen, zurückgerollt oder durch einen neuen ersetzt.

## 2. Ablauf der Auto-Doku-Schleife (4 Schritte)

1. **Zielnotiz bestimmen:**
   - Gehört die Arbeit zu einer bestehenden `NN - Thema.md`? → Dort neuen Abschnitt `## Update YYYY-MM-DD – <Kurztitel>` ergänzen und `updated:` im Frontmatter aktualisieren.
   - Ist es ein neues eigenständiges Thema? → Nächste freie Nummer `NN` ermitteln und neue Notiz aus [template-feature-note.md](../resources/template-feature-note.md) erstellen.
2. **Fakten statt Vermutungen eintragen:**
   - **Nur belegte Fakten** schreiben: Was wurde wirklich ausgeführt, gemessen oder im Code verifiziert?
   - Wenn etwas nur im Code gelesen, aber nicht im Laufzeittest geprüft wurde, explizit so kennzeichnen (`geprüft (Code, nicht im Laufzeittest)`).
   - Entscheidungen klar trennen: **Entscheidungen des Nutzers** vs. **Von der KI festgelegt / vorgeschlagen**.
   - **Backups & Versionen** nennen (Branch, Commit, Backup-Ordner, gespeicherte Version).
   - **„Selbst anpassen“-Tabelle** pflegen, wenn es Parameter, Layouts, Texte oder Config-Werte gibt.
3. **Master-Hub synchronisieren (`00 - Projekt-Hub & Stand.md`):**
   - Kurzen datierten Eintrag im Abschnitt *Aktueller Stand / Chronik* ergänzen mit `[[Wikilink]]`.
   - Erledigte Punkte aus *Offene Punkte* abhaken oder entfernen; neue offene Punkte ergänzen.
   - Verbindliche Entscheidungen in die *Entscheidungstabelle* übernehmen.
4. **Überholte Notizen markieren (Nachtrags-Pflicht):**
   - Wurde eine frühere Notiz oder ein früheres Urteil überholt (z. B. ein abgelehntes UI wurde neu gebaut und freigegeben), schreibe am Ende der alten Notiz einen kurzen datierten Nachtrag:
     ```markdown
     **Nachtrag YYYY-MM-DD:** Dieser Stand ist ersetzt. Aktuelle Fassung siehe [[NN - Neue Notiz]].
     ```

## 3. Sprach- & Stilregeln für die Dokumentation

- **Doku-Sprache:** Klar, knapp, faktenbasiert (Deutsch, sofern in `01 - Vision, Scope & Regeln.md` nicht anders festgelegt).
- **Produkt-Sprache:** Strikt getrennt dokumentieren (z. B. UI/App-Texte immer Englisch, Doku Deutsch).
- **Keine Marketing-Floskeln:** Statt „läuft perfekt und nahtlos“ schreiben: „Geprüft: Login, Logout und Token-Refresh lokal auf macOS; offen: Mobile Safari, Offline-Verhalten, Lasttest.“
- **Verlinkung:** Immer relative Obsidian-Wikilinks (`[[00 - Projekt-Hub & Stand|Projekt-Hub]]`) nutzen.
