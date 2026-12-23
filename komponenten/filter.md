---
type: Modulspezifikation
title: Filter
description: Auswahl, mit der Besucher eine Liste oder Treffer auf passende Einträge eingrenzen, mit Trefferzahl, aktiven Filtern und Zurücksetzen. Markenneutrale BaseFramework-Baseline.
tags: [komponente, filter, liste, treffer, formular, barrierefreiheit, baseframework]
timestamp: 2026-12-23T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/filter.md` bzw. `design-wiki/komponenten/filter.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Filter grenzt eine Liste ein, die schon auf der Seite steht. Das Suchen nach einem Begriff und die Trefferseite gehören zur [Suche](suche.md), einzelne Einträge der Liste folgen ihrem eigenen Modul (z.B. [Teaser](teaser.md)). Die Felder folgen [Checkbox](checkbox.md), [Radiobutton](radiobutton.md), [Select](select.md) und [Datumsfeld](datumsfeld.md). Sortieren, das Filtern in einer [Tabelle](tabelle.md) oder auf einer Karte sowie die Auswahl eines Wertebereichs (z.B. Preis) sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Filter besteht aus:
- einer oder mehreren **Filtergruppen** mit Bezeichnung und Optionen (z.B. „Dauer"),
- der **Trefferzahl**,
- den **aktiven Filtern**, sobald mindestens einer gewählt ist,
- einem Bedienelement **„Alle zurücksetzen"**, sobald mindestens einer gewählt ist.

**[verbindlich]** Die Filter stehen vor der Liste, auch in der Reihenfolge für Tastatur und assistive Technologien (WCAG 1.3.2, 2.4.3).

**[verbindlich]** Jeder aktive Filter ist mit seinem Namen zu sehen und lässt sich einzeln entfernen, weil Besucher sonst nicht erkennen, warum Einträge fehlen.

**[verbindlich]** Mehrere Optionen **derselben** Gruppe erweitern das Ergebnis („leicht" oder „mittel"), Optionen aus **verschiedenen** Gruppen grenzen es ein („leicht" und „mit Kindern"), weil Besucher das so erwarten.

**[verbindlich]** Gibt es keine Treffer, sagt die Liste das ausdrücklich und bietet an, Filter zurückzusetzen, weil eine leere Liste wie ein Fehler wirkt.

**[offen]** Filter direkt sichtbar oder hinter einem Knopf — Empfehlung: direkt sichtbar, wo der Platz reicht, sonst hinter einem Knopf „Filter", weil die Liste auf schmalen Bildschirmen sonst weit nach unten rutscht.

**[verbindlich]** Falls die Filter hinter einem Knopf liegen: Der Knopf nennt die Zahl der aktiven Filter (z.B. „Filter (2)"), weil sonst nicht zu sehen ist, dass die Liste eingegrenzt ist.

**[offen]** Sofort filtern oder erst mit einem Knopf „Anwenden" — Empfehlung: sofort, wenn die Liste neben den Filtern zu sehen ist, weil man das Ergebnis direkt sieht; mit „Anwenden", wenn die Filter die Liste verdecken, weil man die Änderung sonst nicht bemerkt.

**[optional]** Zahl der Treffer an jeder Option (z.B. „Familien (12)").

Zweck: Besucher finden in einer langen Liste schnell die Einträge, die zu ihnen passen.

### Filter-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[verbindlich]` | `Visible` (Filter direkt sichtbar) / `Button` (Filter hinter einem Knopf) — Empfehlung siehe Aufbau. |
| `State` | VARIANT | `[verbindlich]` | Nur bei `Button`: `Closed` / `Open` (Filter geöffnet). |
| `Interaction` | VARIANT | `[verbindlich]` | Nur bei `Button`, Knopf: `Default` / `Focus` |
| `Content` | SLOT | `[verbindlich]` | Filtergruppen aus Checkbox, Radiobutton, Select oder Datumsfeld. |
| `Active filters` | BOOLEAN | `[verbindlich]` | Aktive Filter und „Alle zurücksetzen" anzeigen — an, sobald mindestens ein Filter gewählt ist. |
| `Result count` | TEXT | `[verbindlich]` | Trefferzahl (z.B. „24 Treffer"). |
| `No results` | BOOLEAN | `[verbindlich]` | Hinweis bei keinen Treffern anzeigen. |
| `Apply` | BOOLEAN | `[offen]` | Knopf „Anwenden" anzeigen — Empfehlung siehe Aufbau. |

### Aktiver-Filter-Property (pro aktivem Filter)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Text` | TEXT | `[verbindlich]` | Name der gewählten Option. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |

## Interaktionsmodell

- **[verbindlich]** Beim ersten Laden ist kein Filter aktiv, weil Besucher sonst nicht merken, dass Einträge fehlen. Ausnahme: Die Adresse der Seite nennt Filter, oder der Besucher kehrt zur Liste zurück.
- **[verbindlich]** Kehrt der Besucher aus einem Eintrag zur Liste zurück, sind seine Filter noch gesetzt, weil er sonst jedes Mal von vorn anfangen muss.
- **[optional]** Die gewählten Filter stehen in der Adresse der Seite, damit man die gefilterte Liste teilen kann.
- **[verbindlich]** Falls sofort gefiltert wird: Das ist vorher erkennbar (z.B. durch einen kurzen Hinweis bei den Filtern), weil Nutzer sonst nicht merken, dass sich die Liste ändert. Seite und Fokus bleiben, wo sie sind (WCAG 3.2.2).
- **[verbindlich]** Falls nach Datum gefiltert wird: Es wirkt erst, wenn die Angabe vollständig und gültig ist, weil sich die Liste sonst mitten im Tippen ändert. Ein Zeitraum ist **ein** aktiver Filter (z.B. „1. bis 7. Juli 2027").
- **[verbindlich]** Falls es „Anwenden" gibt: Trefferzahl, aktive Filter und Liste ändern sich erst nach dem Klick, weil sie sonst nicht zusammenpassen.
- **[verbindlich]** Die Liste zeigt immer das Ergebnis der letzten Auswahl, auch wenn man schnell hintereinander wählt, weil sonst Einträge erscheinen, die nicht zu den Filtern passen.
- **[verbindlich]** Nach jeder Änderung beginnt die Liste wieder am Anfang (z.B. bei Seitenzahlen auf der ersten Seite), weil die bisherige Stelle im neuen Ergebnis nicht mehr stimmt.
- **[verbindlich]** Wird ein aktiver Filter entfernt, springt der Fokus auf den nächsten aktiven Filter, sonst auf den vorigen. War es der letzte oder wurden alle zurückgesetzt, springt er auf das erste Bedienelement des Filters, weil das bisherige Element nicht mehr da ist (WCAG 2.4.3).
- **[verbindlich]** Einen aktiven Filter zu entfernen oder alle zurückzusetzen wirkt immer sofort, auch wenn es „Anwenden" gibt, und die Auswahl in den Filtergruppen ändert sich mit, weil beides sonst Verschiedenes zeigt.
- **[verbindlich]** Falls die Filter hinter einem Knopf liegen: Er öffnet und schließt sie per Klick/Tap, Enter und Leertaste (WCAG 2.1.1). Öffnen sie sich über der Seite und sperren sie, gelten die Regeln des [Dialogs](dialog.md), mit „Anwenden" als Aktion.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der Filter ist für assistive Technologien ein Bereich mit eigenem Namen (z.B. „Touren filtern"), weil Nutzer ihn so finden und überspringen können.
- **[verbindlich]** Ändert sich das Ergebnis, wird die neue Trefferzahl mitgeteilt, ohne den Fokus zu verschieben (WCAG 4.1.3), auch bei keinen Treffern.
- **[verbindlich]** Aktive Filter sind für assistive Technologien als Liste mit Namen erkennbar (z.B. „Aktive Filter") (WCAG 1.3.1).
- **[verbindlich]** Das Bedienelement eines aktiven Filters nennt den Filter und was es tut (z.B. „Leicht, Filter entfernen") (WCAG 2.4.6, 4.1.2).
- **[verbindlich]** Falls die Filter hinter einem Knopf liegen: Für assistive Technologien ist erkennbar, ob sie offen oder geschlossen sind (WCAG 4.1.2); die Zahl der aktiven Filter wird mit vorgelesen (WCAG 2.5.3).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen seine Fläche (WCAG 1.4.3); Symbole (z.B. zum Entfernen) mindestens 3:1 (WCAG 1.4.11).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Filter:** Name des Bereichs, Filtergruppen mit Bezeichnung und Optionen, Trefferzahl.

**Pro Eintrag der Liste:** die Optionen, zu denen er passt.

**Übersetzbare Texte:** „Filter", „Anwenden", „Alle zurücksetzen", „Aktive Filter", „Filter entfernen", Trefferzahl (z.B. „{Anzahl} Treffer"), Text bei keinen Treffern, Hinweis, dass die Auswahl sofort wirkt.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Trefferzahl `copy/default`, aktive Filter `copy/default` oder `copy/sm`; Filtergruppen nach ihren eigenen Modulen.

**Farbrollen** (aus `color/map` der Marke): Fläche, Text und Symbol der aktiven Filter, Text der Trefferzahl, Fokus-Indikator; sonst die Rollen der eingesetzten Module.

**Abstands- und Größenrollen:** Abstand zwischen den Filtergruppen, Abstand zwischen den aktiven Filtern, Innenabstand eines aktiven Filters, Abstand zur Liste.

**Icons:** Filter, Entfernen — als Icon-Dateien der Marke.
