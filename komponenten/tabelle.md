---
type: Modulspezifikation
title: Tabelle
description: Darstellung von Daten in Zeilen und Spalten mit Spaltenüberschriften — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, tabelle, table, daten, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/tabelle.md` bzw. `design-wiki/komponenten/tabelle.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Tabellen nur für Daten, nie für das Layout einer Seite. Sortieren, Filtern, verbundene Zellen und verschachtelte Tabellen sind nicht Teil dieser Baseline. Spezielle Tabellen (z.B. Öffnungszeiten, Wetter) bauen auf diesem Modul auf und gehören zum jeweiligen Modul bzw. Anwendungsfall.

## Aufbau / Funktion

**[verbindlich]** Eine Tabelle besteht aus einer **Kopfzeile** mit Spaltenüberschriften und **Zeilen** mit Zellen. Jede Datenspalte hat eine Überschrift mit Text.

**[offen]** Überschrift der ersten Spalte bei Zeilenüberschriften — Empfehlung: mit Text (z.B. „Eigenschaft" über der Spalte mit den Eigenschaften), die Zelle oben links bleibt nicht leer, weil die erste Spalte sonst keine Überschrift hat. Bleibt sie leer, ist sie keine Überschrift (siehe Barrierefreiheit).

**[optional]** Ein **Tabellentitel** über der Tabelle, der benennt, was die Tabelle zeigt.

**[optional]** **Zeilenüberschriften** in der ersten Spalte, wenn diese die Zeile benennt (z.B. Eigenschaft und Wert).

**[offen]** Darstellung (z.B. Linien zwischen den Zeilen, Gitter, Zebrastreifen, farbige Kopfzeile) — Empfehlung: Linien zwischen den Zeilen, weil sie Zeilen trennen, ohne vom Inhalt abzulenken.

Zweck: Daten, die sich über zwei Merkmale (Zeile und Spalte) vergleichen lassen, übersichtlich darstellen.

### Tabellen-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Style` | VARIANT | `[offen]` | Darstellung der Marke (z.B. Linien, Gitter, Zebra) — Anzahl und Namen legt das Projekt fest (Empfehlung siehe oben). |
| `Caption` | BOOLEAN | `[optional]` | Tabellentitel über der Tabelle anzeigen. |
| `Caption text` | TEXT | `[optional]` | Text des Tabellentitels. |
| `Row headers` | VARIANT | `[optional]` | `true` / `false` — erste Spalte als Zeilenüberschriften. |

**Pro Zelle:** `Text` (TEXT, `[verbindlich]`).

**[offen]** Optik der Spalten- und Zeilenüberschriften — Empfehlung: von den Zellen unterscheidbar (z.B. fett, eigene Fläche), weil man Überschrift und Wert sonst schwer auseinanderhält.

## Interaktionsmodell

- **[verbindlich]** Ist die Tabelle breiter als der verfügbare Platz, scrollt sie horizontal innerhalb ihres eigenen Bereichs; die Seite selbst scrollt nicht seitlich (WCAG 1.4.10 — Datentabellen sind von der Reflow-Pflicht ausgenommen, der übrige Inhalt nicht).
- **[offen]** Falls die Tabelle scrollt: Tabellentitel — Empfehlung: Nur die Tabelle scrollt seitlich, der Tabellentitel bleibt stehen, weil so erkennbar bleibt, was die Tabelle zeigt.
- **[verbindlich]** Falls die Tabelle scrollt: Der scrollbare Bereich ist per Tastatur erreichbar und scrollbar (WCAG 2.1.1).
- **[offen]** Falls die Tabelle scrollt: Hinweis, dass sie seitlich weitergeht — Empfehlung: sichtbar (z.B. Scrollbalken, angeschnittene letzte Spalte), weil sonst nicht erkennbar ist, dass es weitere Spalten gibt.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Die Tabelle ist für assistive Technologien als Tabelle erkennbar; Spalten- und, falls eingesetzt, Zeilenüberschriften sind als Überschriften erkennbar und den Zellen zugeordnet (WCAG 1.3.1). Eine Überschrift ohne Text gibt es nicht — Screenreader würden sonst eine leere Überschrift vorlesen.
- **[verbindlich]** Falls eingesetzt, ist der Tabellentitel programmatisch mit der Tabelle verknüpft und bildet ihren zugänglichen Namen (WCAG 1.3.1).
- **[verbindlich]** Falls die Tabelle scrollt: Der scrollbare Bereich hat einen zugänglichen Namen (z.B. den Tabellentitel; ohne Titel eine kurze Angabe zum Inhalt) (WCAG 4.1.2).
- **[verbindlich]** Falls die Tabelle scrollt: Der Fokus-Indikator auf dem scrollbaren Bereich ist sichtbar (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen seine Fläche — auch auf Zebrastreifen und farbiger Kopfzeile (WCAG 1.4.3).
- **[verbindlich]** Die Bedeutung einer Zelle ergibt sich aus Text bzw. Überschriften, nicht allein aus Farbe (WCAG 1.4.1).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Tabelle:** Spaltenüberschriften, Zeilen mit Zellen, optional Tabellentitel, optional Zeilenüberschriften.

**Farbrollen** (aus `color/map` der Marke): Fläche und Text der Kopfzeile, Fläche der Zeilen (bei Zebra: beide Flächen), Text der Zellen, Linien, Fokus-Indikator.

**Übersetzbare Texte:** Name des Scrollbereichs (z.B. „Tabelle: … — seitlich scrollbar").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Tabellentitel, Spalten- und Zeilenüberschriften, Zellen.

**Abstands- und Größenrollen:** Innenabstand der Zellen, Mindestbreite einer Spalte, Abstand Tabellentitel–Tabelle, Linienstärke.
