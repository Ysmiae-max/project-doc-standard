# Qualitätsstandards- & Abnahme-Protokoll (Standard-Projekte)

Dieses Protokoll verhindert KI-Schönreden, stille Qualitätsverluste und wiederholte Fehler.

## 1. Grundgesetz: Keine Selbst-Abnahme

- **Eigene Punktzahlen sind kein Qualitätsbeweis.** Eine KI darf niemals behaupten, ein Feature habe „90/100“ oder sei „abgenommen“.
- Technische Tests (Unit-Tests, Builds, Linter, lokale Smoke-Tests) belegen nur **Funktionsfähigkeit im getesteten Rahmen** – nicht, dass der Qualitätsstandard des Nutzers erreicht ist.
- Das Prädikat **`Freigegeben`** / **`Qualitätsstandard erfüllt`** vergibt ausschließlich der Nutzer.

## 2. Verbindliche Status-Callouts

Jede Feature- oder Qualitätsnotiz beginnt direkt unter der Hauptüberschrift mit genau einem passenden Callout:

- **Vor Abnahme (Normalfall nach KI-Arbeit):**
  ```markdown
  > [!summary] Umgesetzt & lokal geprüft (YYYY-MM-DD) – Abnahme steht aus
  > Stand: Commit/Version `<X>`, **nicht deployed / nicht freigegeben**. Sicherung: `<Pfad/Branch>`.
  ```
- **Nach ausdrücklicher Nutzer-Abnahme:**
  ```markdown
  > [!success] Freigegeben am YYYY-MM-DD („<Kurzzitat des Nutzers>“)
  > Stand: Commit/Version `<X>`. Geprüft: `<Umfang>`. Offen: `<Restpunkte>`.
  ```
- **Bei Nutzer-Ablehnung:**
  ```markdown
  > [!failure] Qualitätsstandard NICHT erreicht – Nutzerbewertung YYYY-MM-DD
  > Urteil: „<Wörtliches Urteil>“. Nicht abgenommen. Ursachen und nächste Schritte siehe unten.
  ```
- **Bei ungespeicherten Ständen / Testumgebungen / Projektgrenzen:**
  ```markdown
  > [!warning] Projektgrenze / Ungespeicherter Stand
  > <Was nur lokal, nur im Prototyp oder noch nicht integriert ist>
  ```

## 3. Pflicht-Prüfung vor jeder Meldung an den Nutzer

Bevor die KI einen Stand als „fertig zur Prüfung“ meldet:
1. **Referenzvergleich:** Ergebnis direkt neben die vereinbarte Referenz (Design-Mockup, Spezifikation, Zielverhalten) legen und Punkt für Punkt prüfen.
2. **Test-Ehrlichkeit:** Alles, was wirklich ausgeführt und beobachtet wurde, unter `Getestet` (`[x]`) listen. Alles, was **nicht** getestet wurde (z. B. echte Mobilgeräte, langsame Netzwerke, Edge Cases, Parallelzugriffe), explizit unter `Noch nicht getestet / Offen` (`[ ]`) benennen.
3. **Keine unbemerkten Regressionen:** Prüfen, ob bestehende Kernfunktionen weiterhin laufen.
4. **Belege sichern:** Relevante Screenshots, Logs oder Messwerte in `Anhänge/YYYY-MM-DD-<Thema>/` ablegen.

## 4. Umgang mit Ablehnung („Qualität nicht erfüllt“)

Sobald der Nutzer einen Stand ablehnt oder als „nicht gut genug“ bewertet:
1. **Nicht verteidigen, nicht schönreden.** Das wörtliche Urteil des Nutzers oben in der Notiz festhalten.
2. **Sofort eine Negativ-Notiz anlegen** unter `Qualität/Nicht erfüllt/<Thema> - Qualität nicht erfüllt.md` (mit [template-quality-failure.md](../resources/template-quality-failure.md)).
3. **Pflichtinhalte der Negativ-Notiz:**
   - Referenz-Bild/Anforderung vs. tatsächliches Ergebnis (eingebettet)
   - Tabelle: `Nr. | Kritik des Nutzers | Technische Ursache | Konkreter Fix`
   - Abschnitt **„Was der Prozess falsch gemacht hat“** (z. B. falsche Annahme, fehlende Referenz, zu spät gezeigt)
   - Abschnitt **„So NICHT machen (dauerhafte Regel)“**
4. **Regel hochziehen:** Die neue „So NICHT“-Regel in `03 - Qualitätsstandards.md` unter *Bekannte Qualitätsfallen* verlinken, damit keine spätere KI denselben Fehler wiederholt.

## 5. Umgang mit Abnahme („Qualität erfüllt“)

Wenn ein wichtiges System, UI-Design oder Architekturmuster vom Nutzer ausdrücklich als Gold-Standard abgenommen wird:
1. Status der Feature-Notiz auf `[!success]` aktualisieren.
2. Optional eine kompakte Referenz-Notiz in `Qualität/Erfüllt/<Thema> - Qualitätsstandard.md` anlegen, die festhält:
   - Referenzen & Beleg-Screenshots
   - Verbindliche Checkliste (was erhalten bleiben muss)
   - Technische Parameter & Lektionen (Fehler → Lösung)
