---
type: Modulspezifikation
title: Akkordeon
description: Generisches, auf- und zuklappbares Inhaltselement (einzelnes Panel oder Gruppe von Panels) für Progressive Disclosure — markenneutrale BaseFramework-Baseline.
tags: [komponente, akkordeon, interaktion, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/akkordeon.md` überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework"). In einzelnen Projekten können bereits projektspezifische Overrides existieren, die als Bestandsaufnahme eines schon konkret gebauten Moduls entstanden sind, nicht als Blaupause für einen Neubau — vor Wiederverwendung dort prüfen, ob die hier beschriebene abstrakte Variante nicht die bessere Grundlage ist.

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** [Reiter](reiter.md), Navigationsmenüs und einzelne Aufklapp-Links (z.B. „Mehr anzeigen" unter einem Text) sind nicht Teil dieser Baseline. Strukturierte Daten (z.B. für FAQ) gehören zur Umsetzungsebene.

## Aufbau / Funktion

**[verbindlich]** Eine Akkordeon-Komponente besteht aus einem Container mit **N Panels**. Jedes Panel hat einen **Header** (Titel + Auf/Zu-Symbol, klickbar/fokussierbar) und einen **Content-Bereich** (Text oder Custom-Content), der ein- und ausgeblendet wird.

**[verbindlich]** Steht das Akkordeon als eigener Abschnitt der Seite, hat die Gruppe einen Namen (z.B. eine Überschrift darüber), weil assistive Technologien den Bereich sonst nicht benennen können.

Zweck: lange Inhalte vorab verdichten, Nutzer entscheidet selbst, welche Abschnitte er aufklappt (Progressive Disclosure).

### Komponenten-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Mode` | VARIANT | `[verbindlich]` | `Multi-Open` — mehrere Panels gleichzeitig offen, unabhängig voneinander. Standard. |
| `Mode` = `Single-Open` | VARIANT-Wert | `[optional]` | Öffnen eines Panels schließt das aktuelle. |

### Panel-Property (pro Panel)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Closed` / `Open` |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` (Header) |
| `Content` | SLOT | `[verbindlich]` | Frei befüllbar — Fließtext oder beliebige andere Inhalte (nur bei State=Open sichtbar) |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf den Header — bzw. Enter oder Leertaste, wenn er den Fokus hat — togglet den `State` des zugehörigen Panels; der Fokus bleibt auf dem Header (WCAG 2.1.1).
- **[optional]** Falls `Single-Open` eingesetzt wird: Öffnen eines Panels schließt automatisch jedes andere bereits geöffnete Panel im selben Container.
- **[verbindlich]** Im Modus `Multi-Open`: Panels sind vollständig unabhängig voneinander.
- **[verbindlich]** Das Auf/Zu-Symbol wechselt synchron zum `State`.
- **[offen]** Übergang zwischen `Closed` und `Open` — Empfehlung: animiert (Höhenänderung des Content-Bereichs), weil der Wechsel so nachvollziehbar bleibt.
- **[verbindlich]** Die Seitensuche im Browser findet auch Text in geschlossenen Panels und öffnet das Panel, weil der Inhalt sonst unauffindbar ist. Wo das noch nicht möglich ist, bleibt der Inhalt geschlossen und das Akkordeon funktioniert unverändert.
- **[verbindlich]** Standard ist `Multi-Open`, weil Nutzer so mehrere Inhalte vergleichen können und nichts unerwartet zuklappt (Praxis: 3 von 3 Beispielprojekten).
- **[offen]** Visuelle Form des Auf/Zu-Symbols (Chevron-Rotation, Plus/Minus-Wechsel o.ä.) — Empfehlung: Chevron, der sich dreht, weil er die Richtung zeigt; Gestaltung siehe Datenbedarf.
- **[verbindlich]** Beim Laden sind alle Panels geschlossen, weil Nutzer so zuerst alle Titel überblicken.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der Header ist in der Tab-Reihenfolge erreichbar und per Tastatur bedienbar (WCAG 2.1.1).
- **[verbindlich]** Inhalte geschlossener Panels sind nicht erreichbar — weder per Tab noch für assistive Technologien (WCAG 2.4.3).
- **[verbindlich]** Der Header hat als zugänglichen Namen seinen Titel (WCAG 4.1.2).
- **[verbindlich]** Der auf-/zugeklappte Zustand jedes Panels ist für assistive Technologien erkennbar und bleibt synchron zum sichtbaren `State` (WCAG 4.1.2).
- **[verbindlich]** Die Zugehörigkeit zwischen Header und zugehörigem Content-Bereich ist programmatisch erkennbar (WCAG 1.3.1).
- **[offen]** Panel-Titel als Überschrift für assistive Technologien — Empfehlung: ja, wenn die Panels eigene Abschnitte der Seite sind (z.B. längere Inhalte), weil Nutzer dann über Überschriften zwischen ihnen springen können; bei kurzen Einträgen (z.B. Fragen und Antworten) nicht nötig. WCAG verlangt es nicht ausdrücklich. Falls Überschrift: Die Stufe richtet sich nach der Gliederung der Seite.
- **[verbindlich]** Kontraste: Titel und Inhalt mindestens 4,5:1 gegen ihre Fläche, großer Text (siehe Standard) mindestens 3:1 (WCAG 1.4.3); Auf/Zu-Symbol mindestens 3:1 (WCAG 1.4.11).
- **[verbindlich]** Die Pfeiltasten bewegen nicht zwischen den Headern, weil Tastaturnutzer mit ihnen lange geöffnete Inhalte scrollen.

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt (siehe Hinweis unten).

**Pro Panel:**
- Titel (Kurztext, darf umbrechen)
- Inhalt (Fließtext oder Custom-Content)
- Optional: Icon im Header (dekorativ, z.B. Kategorie-Icon vor dem Titel)

**Farbrollen** (aus `color/map` der Marke): Fläche des Panels (geschlossen, offen, falls abweichend), Überschrift, Text, Trennlinie zwischen den Panels, Symbol (Auf/Zu), Fokus-Indikator.

**Übersetzbare Texte:** Name der Gruppe, falls keine Überschrift darüber steht; Titel und Inhalt sind Inhalte, keine festen Texte.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)):
- Panel-Titel (falls Überschrift: die Stufe richtet sich nach der Gliederung der Seite)
- Inhaltstext (Fließtext-Rolle der Marke)

**Abstands- und Größenrollen:**
- Innenabstand Header (horizontal/vertikal)
- Innenabstand Content-Bereich
- Abstand zwischen Icon und Titel im Header
- Trennlinienstärke zwischen Panels

> **Hinweis zu neu entstehenden Tokens:** Abstands- und Schriftgrößen-Werte für ein Modul wie dieses existieren oft noch nicht als vorab getroffene Markenentscheidung — sie entstehen erst durch den konkreten Bau. Beim projektspezifischen Override gilt: zuerst prüfen, ob ein bestehender `size/base`-Primitivwert der Marke passt (Wiederverwendung vor Neuerfindung); nur wenn keiner passt, einen neuen Wert konsistent zur bestehenden Skala vorschlagen, in Figma als Entwurf kennzeichnen (z.B. Description-Feld der Variable: „Entwurf — Review ausstehend") und im markenspezifischen Override sowie im `log.md` der Marke dokumentieren, statt ihn im BaseFramework-Eintrag selbst festzuschreiben.
