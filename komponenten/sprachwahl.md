---
type: Modulspezifikation
title: Sprachwahl
description: Sprachumschalter, mit dem Besucher dieselbe Seite in einer anderen Sprache aufrufen. Markenneutrale BaseFramework-Baseline.
tags: [komponente, sprachwahl, sprachumschalter, sprache, navigation, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/sprachwahl.md` bzw. `design-wiki/komponenten/sprachwahl.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Diese Baseline beschreibt die Sprachwahl selbst. Wo sie steht (im [Kopfbereich](kopfbereich.md), im geöffneten Menü oder im [Fußbereich](fussbereich.md)), regelt das jeweilige Modul. Die Übersetzung der Inhalte und automatische Weiterleitungen nach Browsersprache sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Die Sprachwahl bietet jede Sprache der Website als Link an, der zur **selben Seite in dieser Sprache** führt; gibt es diese Seite nicht, zur Startseite der Sprache, weil ein Link ohne Ziel eine Sackgasse ist.

**[verbindlich]** Die Sprachwahl steht auf allen Seiten an derselben Stelle, weil Besucher sie dort wiederfinden; die Sprachen stehen immer in derselben Reihenfolge (WCAG 3.2.3).

**[offen]** Form — Empfehlung: Bei zwei bis drei Sprachen stehen alle direkt nebeneinander, weil Besucher ihre Sprache so ohne Zwischenschritt finden (Praxis: 1 von 3 Beispielprojekten). Bei mehr Sprachen öffnet ein Knopf eine Liste (Praxis: 2 von 3 Beispielprojekten).

**[offen]** Darstellung der Sprachen — Empfehlung: Name oder Kürzel (z.B. „English", „EN") statt nur einer Flagge, weil Flaggen für Länder stehen, nicht für Sprachen.

**[verbindlich]** Die aktuelle Sprache ist erkennbar: Sie steht im Knopf, der die Liste öffnet, oder ist in der Reihe hervorgehoben, nicht allein durch Farbe (WCAG 1.4.1), weil Besucher sonst nicht sehen, in welcher Sprache sie sind.

**[offen]** Aktuelle Sprache in der geöffneten Liste — Empfehlung: Sie steht mit in der Liste und ist hervorgehoben, weil die Reihenfolge so in jeder Sprache gleich bleibt.

Zweck: Besucher wechseln die Sprache, ohne die Seite neu suchen zu müssen.

### Sprachwahl-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[verbindlich]` | `Row` (alle Sprachen nebeneinander) / `Menu` (Knopf öffnet eine Liste) — Empfehlung siehe Aufbau. |
| `State` | VARIANT | `[verbindlich]` | Nur bei `Menu`: `Closed` / `Open` (Liste geöffnet). |
| `Interaction` | VARIANT | `[verbindlich]` | Nur bei `Menu`, Knopf: `Default` / `Focus` |

### Eintrag-Property (pro Sprache)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Text` | TEXT | `[verbindlich]` | Name oder Kürzel der Sprache. |
| `Current` | VARIANT | `[verbindlich]` | `true` / `false` — Eintrag ist die aktuelle Sprache. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |

## Interaktionsmodell

- **[verbindlich]** Jede Sprache ist ein Link und verhält sich nach [Link](link.md).
- **[verbindlich]** Bei `Menu`: Der Knopf öffnet und schließt die Liste per Klick/Tap, Enter und Leertaste (WCAG 2.1.1); der Fokus allein öffnet nichts, weil sich sonst beim Durchgehen mit der Tastatur ungewollt etwas öffnet. Nach dem Öffnen führt die Tabulatortaste in die Liste.
- **[verbindlich]** Bei `Menu`: Escape und ein Klick/Tap neben die Liste schließen sie, weil Nutzer das erwarten. Nach dem Schließen per Escape steht der Fokus wieder auf dem Knopf, weil man mit der Tastatur sonst die Stelle verliert.
- **[verbindlich]** Verlässt der Fokus die geöffnete Liste, schließt sie sich, weil sie sonst andere Inhalte verdeckt.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der zugängliche Name nennt jede Sprache in ihrer eigenen Sprache (z.B. „English"), auch wenn nur eine Flagge sichtbar ist (WCAG 1.1.1); ist ein Kürzel sichtbar, steht es mit im Namen (z.B. „EN – English") (WCAG 2.5.3). Der Name wird in dieser Sprache ausgesprochen (WCAG 3.1.2), weil Besucher ihre Sprache sonst nicht erkennen.
- **[verbindlich]** Die aktuelle Sprache ist auch für assistive Technologien als aktuell erkennbar (WCAG 1.3.1).
- **[verbindlich]** Bei `Menu`: Der Knopf hat einen Namen, der seine Aufgabe nennt (z.B. „Sprache wählen") (WCAG 4.1.2); ist am Knopf die aktuelle Sprache sichtbar (z.B. „DE"), steht sie mit im Namen (z.B. „Sprache wählen, aktuell DE – Deutsch") (WCAG 2.5.3), und sein Zustand offen/geschlossen ist für assistive Technologien erkennbar (WCAG 4.1.2). Die geschlossene Liste ist nicht erreichbar, weder per Tab noch für assistive Technologien (WCAG 2.4.3).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen die Fläche (WCAG 1.4.3); Symbole und die Kennzeichnung der aktuellen Sprache mindestens 3:1 (WCAG 1.4.11).
- **[verbindlich]** Jeder Eintrag und der Knopf messen als bedienbare Fläche mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Website (einmal gepflegt):** Sprachen mit Name in eigener Sprache, Kürzel und Startseite.

**Pro Seite:** Ziel der Seite in jeder anderen Sprache, falls vorhanden.

**Übersetzbare Texte:** „Sprache wählen".

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Einträge `copy/default`.

**Farbrollen** (aus `color/map` der Marke): Text, Fläche der Liste, Kennzeichnung der aktuellen Sprache, Fokus-Indikator.

**Abstands- und Größenrollen:** Abstand zwischen den Einträgen, Innenabstand der Liste.

**Icons:** Sprache, Kennzeichen für die Liste (z.B. Pfeil) — als Icon-Dateien der Marke.
