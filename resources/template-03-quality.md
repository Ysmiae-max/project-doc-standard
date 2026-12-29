---
title: Qualitätsstandards & Abnahme-Regeln
project: <Projektname>
date: YYYY-MM-DD
updated: YYYY-MM-DD
status: verbindlich
tags: [<projekt-slug>, quality-standard, regeln]
---

# <Projektname> – Qualitätsstandards

Zurück zum Hub: [[00 - Projekt-Hub & Stand|Projekt-Hub]]

> [!important] Grundregel
> Ein Stand gilt erst dann als **erfüllt**, wenn alle Kriterien geprüft sind **und der Nutzer ausdrücklich abgenommen hat**. KI-Selbstbewertungen oder interne Punktzahlen sind kein Abnahmebeweis.

## 1. Referenzen (verbindlicher Maßstab)
| Nr. | Referenz | Wofür verbindlich |
|---|---|---|
| Ref 01 | `<Link / Bild in Anhänge/>` | `<Design / Layout / Verhalten>` |

## 2. Technische & Messbare Quality Gates

| Kriterium | Zielwert | Prüfmethode | Status |
|---|---|---|---|
| Build & Typprüfung | 0 Fehler | `<Befehl>` | Offen |
| Automatisierte Tests | 100 % grün | `<Befehl>` | Offen |
| Performance / Ladezeit | `<Zielwert>` | `<Messung>` | Offen |
| Responsive / Mobile | Kein Overflow, Touch ≥ 44 px | `<Testgerät / Viewport>` | Offen |

## 3. Pflicht-Abnahme-Checkliste (vor jeder Meldung an den Nutzer)
- [ ] Ergebnis direkt neben die Referenz gelegt und Punkt für Punkt verglichen
- [ ] Alle neuen und betroffenen Kernfunktionen im echten Laufzeittest geprüft
- [ ] Nicht getestete Bereiche ehrlich unter „Offen“ dokumentiert
- [ ] Sicherung / Backup des vorherigen Stands vorhanden
- [ ] Produkt-Texte entsprechen der Sprachregel aus [[01 - Vision, Scope & Regeln]]

## 4. Positiv- & Negativ-Katalog
- **Abgenommene Gold-Standards (`Qualität/Erfüllt/`):**
  - *(noch leer)*
- **Bekannte Qualitätsfallen (`Qualität/Nicht erfüllt/` – strikt verboten!):**
  - *(jede Ablehnung wird hier verlinkt, damit Fehler nicht wiederholt werden)*
