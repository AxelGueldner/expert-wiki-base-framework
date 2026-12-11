---
type: Modulspezifikation
title: Tabelle
description: Darstellung von Daten in Zeilen und Spalten mit Spaltenüberschriften — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, tabelle, table, daten, baseframework]
timestamp: 2026-12-10T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/tabelle.md` bzw. `design-wiki/komponenten/tabelle.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Tabellen nur für Daten, nie für das Layout einer Seite. Sortieren, Filtern, verbundene Zellen und verschachtelte Tabellen sind nicht Teil dieser Baseline. Spezielle Tabellen (z.B. Öffnungszeiten, Wetter) bauen auf diesem Modul auf und gehören zum jeweiligen Modul bzw. Anwendungsfall.

## Aufbau / Funktion

**[verbindlich]** Eine Tabelle besteht aus einer **Kopfzeile** mit Spaltenüberschriften und **Zeilen** mit Zellen. Jede Datenspalte hat eine Überschrift mit Text.

**[offen]** Überschrift der ersten Spalte bei Zeilenüberschriften — Empfehlung: mit Text (z.B. „Eigenschaft" über der Spalte mit den Eigenschaften), die Zelle oben links bleibt nicht leer, weil die erste Spalte sonst keine Überschrift hat. Bleibt sie leer, ist sie keine Überschrift (siehe Barrierefreiheit).

**[optional]** Ein **Tabellentitel** über der Tabelle, der benennt, was die Tabelle zeigt.

**[optional]** **Zeilenüberschriften** in der ersten Spalte, wenn diese die Zeile benennt (z.B. Eigenschaft und Wert).

**[offen]** Darstellung (z.B. Linien zwischen den Zeilen, Gitter, Zebrastreifen, farbige Kopfzeile) — Projekt-Entscheid.

Zweck: Daten, die sich über zwei Merkmale (Zeile und Spalte) vergleichen lassen, übersichtlich darstellen.

### Tabellen-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Style` | VARIANT | `[offen]` | Darstellung der Marke (z.B. Linien, Gitter, Zebra) — Anzahl und Namen legt das Projekt fest. |
| `Caption` | TEXT | `[optional]` | Tabellentitel über der Tabelle. |
| `Row headers` | BOOLEAN | `[optional]` | Erste Spalte als Zeilenüberschriften. |
| `Stacked` | BOOLEAN | `[optional]` | Gestapelte Darstellung, wenn der Platz für die Tabelle nicht reicht (siehe Interaktionsmodell). |

**Pro Zelle:** `Text` (TEXT, `[verbindlich]`).

**[offen]** Optik der Spalten- und Zeilenüberschriften — Empfehlung: von den Zellen unterscheidbar (z.B. fett, eigene Fläche), weil man Überschrift und Wert sonst schwer auseinanderhält.

## Interaktionsmodell

- **[verbindlich]** Ist die Tabelle breiter als der verfügbare Platz, scrollt sie horizontal innerhalb ihres eigenen Bereichs; die Seite selbst scrollt nicht seitlich (WCAG 1.4.10 — Datentabellen sind von der Reflow-Pflicht ausgenommen, der übrige Inhalt nicht).
- **[verbindlich]** Falls die Tabelle scrollt: Nur die Tabelle scrollt seitlich, der Tabellentitel bleibt stehen — so bleibt erkennbar, was die Tabelle zeigt.
- **[verbindlich]** Falls die Tabelle scrollt: Der scrollbare Bereich ist per Tastatur erreichbar und scrollbar (WCAG 2.1.1).
- **[optional]** Falls die Tabelle scrollt: Spalten- und Zeilenüberschriften bleiben beim Scrollen sichtbar.
- **[offen]** Falls die Tabelle scrollt: Hinweis, dass sie seitlich weitergeht — Empfehlung: sichtbar (z.B. Scrollbalken, angeschnittene letzte Spalte), weil sonst nicht erkennbar ist, dass es weitere Spalten gibt.
- **[optional]** Gestapelte Darstellung, wenn der Platz für die Tabelle nicht reicht: Jede Zeile erscheint als Block, jede Zelle mit ihrer Spaltenüberschrift. Empfehlung: abhängig von der Breite der Tabelle selbst, nicht des Bildschirms (sie kann auch in einer schmalen Spalte stehen).
- **[verbindlich]** Falls die gestapelte Darstellung eingesetzt wird: Die Zuordnung der Überschriften zu den Zellen bleibt für assistive Technologien erhalten (WCAG 1.3.1).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Die Tabelle ist für assistive Technologien als Tabelle erkennbar; Spalten- und, falls eingesetzt, Zeilenüberschriften sind als Überschriften ausgezeichnet und den Zellen zugeordnet (WCAG 1.3.1). Eine Überschrift ohne Text gibt es nicht — Screenreader würden sonst eine leere Überschrift vorlesen.
- **[verbindlich]** Falls eingesetzt, ist der Tabellentitel programmatisch mit der Tabelle verknüpft und bildet ihren zugänglichen Namen (WCAG 1.3.1).
- **[verbindlich]** Falls die Tabelle scrollt: Der scrollbare Bereich hat einen zugänglichen Namen (z.B. den Tabellentitel) (WCAG 4.1.2).
- **[verbindlich]** Falls die Tabelle scrollt: Der Fokus-Indikator auf dem scrollbaren Bereich ist sichtbar (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA, falls die Tabelle scrollt: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Bereich und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Falls die Tabelle scrollt: Erhält der scrollbare Bereich den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen seine Fläche — auch auf Zebrastreifen und farbiger Kopfzeile (WCAG 1.4.3).
- **[offen]** AAA: Text mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Die Bedeutung einer Zelle ergibt sich aus Text bzw. Überschriften, nicht allein aus Farbe (WCAG 1.4.1).
- **[verbindlich]** Bei 200 % Textvergrößerung bleiben alle Zellen vollständig lesbar; Text wird nicht abgeschnitten (WCAG 1.4.4).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Tabelle:** Spaltenüberschriften, Zeilen mit Zellen, optional Tabellentitel, optional Zeilenüberschriften.

**Farbrollen** (aus `color/map` der Marke): Fläche und Text der Kopfzeile, Fläche der Zeilen (bei Zebra: beide Flächen), Text der Zellen, Linien, Fokus-Indikator.

**Typografie-Rollen:** Tabellentitel, Spalten- und Zeilenüberschriften, Zellen.

**Abstands- und Größenrollen:** Innenabstand der Zellen, Mindestbreite einer Spalte, Abstand Tabellentitel–Tabelle, Linienstärke.
