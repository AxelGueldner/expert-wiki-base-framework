---
type: Modulspezifikation
title: Reiter
description: Reiterleiste (Tabs), mit der Nutzer zwischen mehreren gleichrangigen Inhaltsbereichen an derselben Stelle umschalten. Markenneutrale BaseFramework-Baseline.
tags: [komponente, reiter, tabs, interaktion, tastatur, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/reiter.md` bzw. `design-wiki/komponenten/reiter.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Reiter zeigen immer genau einen Inhaltsbereich. Sollen Nutzer mehrere Inhalte gleichzeitig öffnen oder lange Inhalte untereinander lesen, ist das [Akkordeon](akkordeon.md) das passende Modul. Reiter, die zu anderen Seiten führen, sind Navigation und nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Eine Reiter-Komponente besteht aus einer **Reiterleiste** mit mindestens zwei **Reitern** und je einem **Inhaltsbereich** pro Reiter. Genau ein Reiter ist ausgewählt, sein Inhaltsbereich ist sichtbar, alle anderen sind verborgen.

**[verbindlich]** Die Reiterleiste steht direkt über den Inhaltsbereichen, weil Nutzer so sehen, welcher Reiter zu welchem Inhalt gehört.

**[verbindlich]** Der ausgewählte Reiter ist nicht allein durch Farbe erkennbar, z.B. zusätzlich durch einen Strich oder eine andere Fläche (WCAG 1.4.1).

**[verbindlich]** Beim Laden ist der erste Reiter ausgewählt, sofern die Adresse keinen anderen nennt, weil Nutzer dort zu lesen beginnen. Dabei ist sofort nur sein Inhaltsbereich zu sehen, nicht kurz alle, weil die Seite sonst springt.

**[optional]** Symbol am Reiter, zusätzlich zum Text.

**[verbindlich]** Schmale Bildschirme: Die Reiter bleiben in einer Zeile. Passen sie nicht, ist die Reiterleiste seitlich verschiebbar, am Rand ist erkennbar, dass weitere Reiter folgen, und der ausgewählte Reiter rückt in den sichtbaren Bereich, weil Reihenfolge und Auswahl über mehrere Zeilen schwer zu verfolgen sind.

**[optional]** Ab einer Bildschirmbreite, in der die Reiter nicht mehr sinnvoll nebeneinander passen, zeigt das Projekt dieselben Inhalte als [Akkordeon](akkordeon.md).

Zweck: gleichrangige Inhalte (z.B. Aktivitäten im Winter und im Sommer) auf wenig Platz anbieten, ohne die Seite zu verlassen.

### Reiter-Property (pro Reiter)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Text` | TEXT | `[verbindlich]` | Beschriftung des Reiters, nennt den Inhalt. |
| `State` | VARIANT | `[verbindlich]` | `Unselected` / `Selected` (Reiter ist ausgewählt). |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |
| `Icon` | BOOLEAN | `[optional]` | Symbol zusätzlich zum Text anzeigen. |
| `Icon instance` | INSTANCE_SWAP | `[optional]` | Welches Symbol. |

### Inhaltsbereich-Property (pro Reiter)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Content` | SLOT | `[verbindlich]` | Frei befüllbar — Fließtext oder beliebige andere Inhalte. |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf einen Reiter wählt ihn aus und zeigt seinen Inhaltsbereich.
- **[verbindlich]** Der Wechsel geschieht an derselben Stelle: Die Seite springt nicht, und der Fokus bleibt auf dem Reiter, weil Nutzer sonst die Orientierung verlieren.
- **[verbindlich]** Die Tabulatortaste führt auf genau einen Reiter, den ausgewählten, und von dort in den Inhaltsbereich. Mit den Pfeiltasten links/rechts bewegt man sich zwischen den Reitern, nach dem letzten wieder zum ersten; Pos1 und Ende führen zum ersten und letzten Reiter. Grund: Nutzer von Screenreadern erwarten dieses Verhalten bei Reitern, und die Tab-Reihenfolge bleibt kurz (WCAG 2.1.1 verlangt nur die Bedienbarkeit per Tastatur).
- **[verbindlich]** Der Reiter wird schon beim Ansteuern mit den Pfeiltasten ausgewählt, weil das einen Schritt spart. Das gilt als Bedienung, nicht als Fokus allein (siehe Standard [Barrierefreiheit](../standards/barrierefreiheit.md)); es entsteht kein Kontextwechsel (WCAG 3.2.2). Muss der Inhalt erst geladen werden, ändert die Auswahl die Adresse der Seite oder startet sie Medien, wählt erst Enter oder Leertaste den Reiter aus, weil sonst jeder Pfeiltastendruck Wartezeit, einen Verlaufseintrag oder Ton auslöst.
- **[verbindlich]** Enter und Leertaste wählen den Reiter mit dem Fokus aus (WCAG 2.1.1).
- **[offen]** Übergang zwischen den Inhaltsbereichen — Empfehlung: ohne Animation, weil der Inhalt so sofort da ist.
- **[optional]** Der ausgewählte Reiter steht in der Adresse der Seite, damit man ihn teilen und mit „Zurück" wieder erreichen kann.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Für assistive Technologien sind Reiterleiste, Reiter und Inhaltsbereiche als solche erkennbar, ebenso die Zugehörigkeit jedes Inhaltsbereichs zu seinem Reiter (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Welcher Reiter ausgewählt ist, ist für assistive Technologien erkennbar und bleibt synchron zur Anzeige (WCAG 4.1.2).
- **[verbindlich]** Verborgene Inhaltsbereiche sind nicht erreichbar, weder per Tab noch für assistive Technologien (WCAG 2.4.3).
- **[verbindlich]** Die Seitensuche im Browser findet auch Text in verborgenen Inhaltsbereichen und wählt den passenden Reiter aus, weil der Inhalt sonst unauffindbar ist. Wo das noch nicht möglich ist, bleibt der Inhalt verborgen und die Reiter funktionieren unverändert.
- **[verbindlich]** Enthält ein Inhaltsbereich kein bedienbares Element, ist er selbst per Tabulatortaste erreichbar, weil Tastaturnutzer sonst nicht zum Inhalt gelangen.
- **[verbindlich]** Die Reiterleiste hat einen Namen (z.B. die Überschrift darüber), weil assistive Technologien sie sonst nicht von anderen Reiterleisten auf der Seite unterscheiden können.
- **[verbindlich]** Kontraste: Text der Reiter mindestens 4,5:1 gegen ihre Fläche (WCAG 1.4.3); die Kennzeichnung des ausgewählten Reiters und Symbole mindestens 3:1 (WCAG 1.4.11).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Reiter:** Text, optional Symbol, Inhalt des Inhaltsbereichs.

**Übersetzbare Texte:** Name der Reiterleiste, falls keine Überschrift darüber steht; Texte und Inhalte der Reiter sind Inhalte, keine festen Texte.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Reiter `copy/default`, Inhalt nach den Regeln des eingesetzten Inhalts.

**Farbrollen** (aus `color/map` der Marke): Fläche und Text des Reiters (normal, ausgewählt), Kennzeichnung des ausgewählten Reiters, Trennlinie zwischen Reiterleiste und Inhalt, Fokus-Indikator.

**Abstands- und Größenrollen:** Innenabstand der Reiter, Abstand zwischen den Reitern, Stärke der Kennzeichnung, Abstand zum Inhaltsbereich.
