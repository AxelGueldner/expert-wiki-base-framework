---
type: Modulspezifikation
title: Bild
description: Einzelnes Bild mit Alternativtext, optionaler Bildunterschrift und Urheberangabe — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts und Grundlage aller Module mit Bild.
tags: [komponente, bild, medien, bildunterschrift, urheberangabe, barrierefreiheit, baseframework]
timestamp: 2026-12-11T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/bild.md` bzw. `design-wiki/komponenten/bild.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt ein einzelnes Bild. Galerie, Slider, Video, Vergrößern in einer Ansicht über der Seite (Lightbox) und Text über dem Bild (z.B. Hero) sind eigene Module bzw. Projekt-Erweiterungen. Ist ein Bild Teil eines Links (z.B. im Teaser), gehört der Link zum umgebenden Modul. Module mit Bild (Teaser, Text-Bild, Galerie …) verweisen für das Bild auf diese Spezifikation.

## Aufbau / Funktion

**[verbindlich]** Ein Bild hat einen **Alternativtext**, der Inhalt bzw. Zweck des Bilds in Worten wiedergibt — oder es ist als **reine Gestaltung** gekennzeichnet und wird dann von assistiven Technologien übergangen (siehe Barrierefreiheit).

**[optional]** Eine **Bildunterschrift** (Beschreibung zum Bild) und eine **Urheberangabe** (Copyright, Fotograf).

**[offen]** Position und Darstellung von Bildunterschrift und Urheberangabe (unter dem Bild, auf dem Bild) — Empfehlung: unter dem Bild; liegt die Urheberangabe auf dem Bild, dann auf einer eigenen Fläche, weil Text direkt auf Fotos je nach Motiv unlesbar wird.

**[verbindlich]** Das Bild passt sich der Breite seines Platzes an und wird dabei nicht verzerrt.

**[offen]** Seitenverhältnis und Zuschnitt (z.B. Original, 16:9, 4:3, 1:1; Ausschnitt um einen Fokuspunkt) — Projekt-Entscheid.

**[optional]** Abgerundete Ecken.

Zweck: Inhalte zeigen, die sich besser im Bild als in Worten vermitteln lassen — für alle Nutzer zugänglich, auch ohne das Bild zu sehen.

### Bild-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Ratio` | VARIANT | `[offen]` | Seitenverhältnis — welche Werte es gibt, legt das Projekt fest. |
| `Caption` | BOOLEAN | `[optional]` | Bildunterschrift anzeigen. |
| `Caption text` | TEXT | `[optional]` | Text der Bildunterschrift. |
| `Copyright` | BOOLEAN | `[optional]` | Urheberangabe anzeigen. |
| `Copyright text` | TEXT | `[optional]` | Text der Urheberangabe. |

Das Bild selbst wechselt der Designer über die Füllung in Figma. Alternativtext und Kennzeichnung als Gestaltung sind keine Figma-Properties — sie kommen aus der Redaktion (CMS).

## Interaktionsmodell

- **[verbindlich]** Das Bild selbst ist nicht interaktiv; ist es Teil eines Links, regelt das umgebende Modul das Verhalten.
- **[verbindlich]** Bevor das Bild geladen ist, ist sein Platz bereits reserviert — der Inhalt darum springt beim Laden nicht.
- **[verbindlich]** Die geladene Bildgröße passt zur angezeigten Größe und Pixeldichte des Bildschirms — ein Handy lädt kein Bild in Desktop-Größe.
- **[verbindlich]** Bilder außerhalb des sichtbaren Bereichs laden erst, wenn sie sich ihm nähern. Das wichtigste Bild im ersten sichtbaren Bereich (z.B. ein großes Bild oben auf der Seite) lädt sofort und mit Vorrang — so erscheint der wichtigste Inhalt schnell.
- **[offen]** Welches Bild als wichtigstes gilt — Empfehlung: Das entscheidet die Seite bzw. das Template (z.B. das Bild im ersten Modul oben), nicht das Bild selbst, und höchstens ein bis zwei Bilder pro Seite bekommen Vorrang, weil Vorrang für viele Bilder keinen Vorrang mehr bringt.
- **[verbindlich]** Das Bild wird in einem modernen, sparsamen Format ausgeliefert (z.B. AVIF, WebP), mit Rückfall für Browser, die das Format nicht kennen.
- **[verbindlich]** Falls eine Urheberangabe eingesetzt wird: Sie ist als Text lesbar, ohne Maus — nicht nur als Hinweis, der beim Überfahren mit der Maus erscheint. Steckt sie hinter einem Symbol (z.B. „©"), öffnet sie sich auch per Tippen und per Tastatur, und das Symbol ist ein Bedienelement mit Namen (WCAG 2.1.1, 4.1.2).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Ein Bild mit Inhalt hat einen Alternativtext, der Inhalt bzw. Zweck wiedergibt — ohne Floskeln wie „Bild von"; ein Bild, das nur Gestaltung ist, wird von assistiven Technologien übergangen (WCAG 1.1.1).
- **[verbindlich]** Ist ein Bild der einzige Inhalt eines Links (z.B. Logo zur Startseite), nennt sein Alternativtext das Ziel des Links, nicht das Motiv (WCAG 1.1.1, 2.4.4).
- **[verbindlich]** Komplexe Bilder (z.B. Grafiken, Diagramme, Karten) haben zusätzlich eine ausführliche Beschreibung in der Nähe, z.B. im Text oder in der Bildunterschrift (WCAG 1.1.1).
- **[offen]** Alternativtext und Bildunterschrift — Empfehlung: Sie ergänzen sich und wiederholen sich nicht, weil Screenreader sonst denselben Text zweimal vorlesen.
- **[verbindlich]** Bildunterschrift und Urheberangabe sind dem Bild zugeordnet, auch für assistive Technologien (WCAG 1.3.1).
- **[verbindlich]** Text steht als echter Text neben oder unter dem Bild, nicht im Bild. Ausnahme: Text, der wesentlich zum Bild gehört (z.B. Logo) — er steht dann im Alternativtext (WCAG 1.4.5).
- **[offen]** AAA: Text im Bild nur bei Logos oder wenn die Darstellung wesentlich ist (WCAG 1.4.9).
- **[verbindlich]** Kontraste: Bildunterschrift und Urheberangabe mindestens 4,5:1 gegen ihre Fläche — auch wenn sie auf dem Bild liegen (WCAG 1.4.3).
- **[offen]** AAA: mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Falls die Urheberangabe hinter einem Symbol steckt: Der Fokus-Indikator auf dem Symbol ist sichtbar (WCAG 2.4.7), hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11) und ist nicht vollständig von anderen Inhalten verdeckt (WCAG 2.4.11); das Symbol misst als bedienbare Fläche mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[verbindlich]** Bewegte Bilder (z.B. animierte GIFs), die länger als 5 Sekunden laufen, lassen sich anhalten oder laufen nicht länger (WCAG 2.2.2); nichts blitzt mehr als dreimal pro Sekunde (WCAG 2.3.1).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleiben Bildunterschrift und Urheberangabe vollständig lesbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Bild:** Bilddatei mit Originalmaßen, Alternativtext oder Kennzeichnung als Gestaltung; optional Bildunterschrift, Urheberangabe, ausführliche Beschreibung (bei komplexen Bildern), Fokuspunkt für den Zuschnitt.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Bildunterschrift und Urheberangabe in `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Text der Bildunterschrift, Text der Urheberangabe, optional Fläche hinter der Urheberangabe auf dem Bild, optional Platzhalterfläche während des Ladens.

**Abstands- und Größenrollen:** Abstand Bild–Bildunterschrift, optional Eckenradius, optional Innenabstand der Urheberangabe auf dem Bild.
