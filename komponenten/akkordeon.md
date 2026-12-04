---
type: Modulspezifikation
title: Akkordeon
description: Generisches, auf- und zuklappbares Inhaltselement (einzelnes Panel oder Gruppe von Panels) für Progressive Disclosure — markenneutrale BaseFramework-Baseline.
tags: [komponente, akkordeon, interaktion, baseframework]
timestamp: 2026-11-09T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/akkordeon.md` überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe [Design Wiki AGENTS.md](../../design-wiki/AGENTS.md#override-kette-marke--projektweit--base-framework)). In einzelnen Projekten können bereits projektspezifische Overrides existieren, die als Bestandsaufnahme eines schon konkret gebauten Moduls entstanden sind, nicht als Blaupause für einen Neubau — vor Wiederverwendung dort prüfen, ob die hier beschriebene abstrakte Variante nicht die bessere Grundlage ist.

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [README](../README.md#konvention-status-je-entscheidungspunkt).

## Aufbau / Funktion

**[verbindlich]** Eine Akkordeon-Komponente besteht aus einem Container mit **N Panels**. Jedes Panel hat einen **Header** (Titel + Toggle-Icon, klickbar/fokussierbar) und einen **Content-Bereich** (Text oder Custom-Content), der ein- und ausgeblendet wird.

Zweck: lange Inhalte vorab verdichten, Nutzer entscheidet selbst, welche Abschnitte er aufklappt (Progressive Disclosure).

### Komponenten-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Mode` | VARIANT | `[verbindlich]` | `Single-Open` (nur ein Panel gleichzeitig offen, Öffnen eines anderen schließt das aktuelle) oder `Multi-Open` (mehrere Panels gleichzeitig offen, unabhängig voneinander). Beide Modi müssen darstellbar sein; welcher davon Default ist, ist `[offen]` — siehe Interaktionsmodell. |

### Panel-Property (pro Panel)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Closed` / `Open` |
| `Content` | SLOT | `[verbindlich]` | Frei befüllbar — Fließtext oder beliebige AutoLayout-Kombination (nur bei State=Open sichtbar) |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf den Header togglet den `State` des zugehörigen Panels.
- **[verbindlich]** Im Modus `Single-Open`: Öffnen eines Panels schließt automatisch jedes andere bereits geöffnete Panel im selben Container.
- **[verbindlich]** Im Modus `Multi-Open`: Panels sind vollständig unabhängig voneinander.
- **[verbindlich]** Der Übergang zwischen `Closed` und `Open` ist animiert (Höhenänderung des Content-Bereichs); das Toggle-Icon wechselt synchron zum `State`.
- **[offen]** Welcher Modus (`Single-Open` / `Multi-Open`) der sinnvollere Default ist, hängt vom Anwendungsfall ab — Entscheidung gehört in den markenspezifischen Override bzw. das konkrete Template.
- **[offen]** Visuelle Form des Toggle-Icons (Chevron-Rotation, Plus/Minus-Wechsel o.ä.) — markenspezifisch, siehe Datenbedarf.
- **[offen]** Standard-Offen-Zustand beim Laden (alle Panels geschlossen vs. erstes Panel offen) — Anwendungsfall-Entscheid, im jeweiligen UseCase bzw. Template zu treffen.

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt — natives Disclosure-Element oder selbstgebautes Widget — entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [README](../README.md#konvention-status-je-entscheidungspunkt)).

- **[verbindlich]** Der Header ist in der Tab-Reihenfolge erreichbar und per Tastatur bedienbar.
- **[verbindlich]** Der auf-/zugeklappte Zustand jedes Panels ist für assistive Technologien erkennbar und bleibt synchron zum sichtbaren `State`.
- **[verbindlich]** Die Zugehörigkeit zwischen Header und zugehörigem Content-Bereich ist programmatisch erkennbar.
- **[verbindlich]** Der Fokus-Indikator auf dem Header ist sichtbar (Farbrolle siehe Datenbedarf).
- **[optional]** Pfeiltasten-Navigation zwischen Headern (hoch/runter) — kein verbindlicher Bestandteil der Baseline.

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt (siehe Hinweis unten).

**Pro Panel:**
- Titel (Kurztext, eine Zeile)
- Inhalt (Fließtext oder Custom-Content)
- Optional: Icon im Header (dekorativ, z.B. Kategorie-Icon vor dem Titel)

**Farbrollen** (aus `color/map` der Marke zu konkretisieren):
- Hintergrund Panel geschlossen / Hintergrund Panel offen (falls abweichend)
- Textfarbe Titel, Textfarbe Inhalt
- Rahmen-/Trennlinienfarbe zwischen Panels
- Icon-Farbe (Toggle-Icon)
- Fokus-Indikator-Farbe (Tastaturnavigation)

**Typografie-Rollen:**
- Panel-Titel (welche Überschriftenebene semantisch passt, hängt von der Einbettung im jeweiligen Template ab — keine pauschale Vorgabe durch diese Baseline)
- Inhaltstext (Fließtext-Rolle der Marke)

**Abstandsrollen:**
- Innenabstand Header (horizontal/vertikal)
- Innenabstand Content-Bereich
- Abstand zwischen Icon und Titel im Header
- Trennlinienstärke zwischen Panels

> **Hinweis zu neu entstehenden Tokens:** Abstands- und Schriftgrößen-Werte für ein Modul wie dieses existieren oft noch nicht als vorab getroffene Markenentscheidung — sie entstehen erst durch den konkreten Bau. Beim projektspezifischen Override gilt: zuerst prüfen, ob ein bestehender `size/base`-Primitivwert der Marke passt (Wiederverwendung vor Neuerfindung); nur wenn keiner passt, einen neuen Wert konsistent zur bestehenden Skala vorschlagen, in Figma als Entwurf kennzeichnen (z.B. Description-Feld der Variable: „Entwurf — Review ausstehend") und im markenspezifischen Override sowie im `log.md` der Marke dokumentieren, statt ihn im BaseFramework-Eintrag selbst festzuschreiben.
