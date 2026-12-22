---
type: Modulspezifikation
title: Bild
description: Einzelnes Bild mit Alternativtext, optionaler Bildunterschrift und Urheberangabe — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts und Grundlage aller Module mit Bild.
tags: [komponente, bild, medien, bildunterschrift, urheberangabe, barrierefreiheit, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/bild.md` bzw. `design-wiki/komponenten/bild.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt ein einzelnes Bild. Galerie, Slider, Video, Vergrößern in einer Ansicht über der Seite ([Lightbox](lightbox.md)) und Text über dem Bild (z.B. Hero) sind eigene Module bzw. Projekt-Erweiterungen. Ist ein Bild Teil eines Links (z.B. im Teaser), gehört der Link zum umgebenden Modul. Module mit Bild (Teaser, Text-Bild, Galerie …) verweisen für das Bild auf diese Spezifikation.

## Aufbau / Funktion

**[verbindlich]** Ein Bild hat einen **Alternativtext**, der Inhalt bzw. Zweck des Bilds in Worten wiedergibt — oder es ist als **reine Gestaltung** gekennzeichnet und wird dann von assistiven Technologien übergangen (siehe Barrierefreiheit).

**[optional]** Eine **Bildunterschrift** (Beschreibung zum Bild) und eine **Urheberangabe** (Copyright, Fotograf).

**[offen]** Position und Darstellung von Bildunterschrift und Urheberangabe (unter dem Bild, auf dem Bild) — Empfehlung: Bildunterschrift unter dem Bild; Urheberangabe als **©-Zeichen auf dem Bild** (so in allen drei Beispielprojekten), das den Text per eigenem Bedienelement öffnet. Zeichen und geöffneter Text liegen auf einer eigenen Fläche, weil Text direkt auf Fotos je nach Motiv unlesbar wird.

**[verbindlich]** Falls ein Bild ganz oder teilweise mit KI erzeugt oder verändert wurde und gekennzeichnet werden muss (EU AI Act, Art. 50 — z.B. wenn es echte Orte, Personen oder Ereignisse zeigt und echt wirken kann): Eine **KI-Kennzeichnung** ist sichtbar am Bild, auch in der Großansicht — mindestens das KI-Zeichen ist **immer zu sehen**, ohne Klick und nicht hinter einem anderen Symbol versteckt. Ob gekennzeichnet werden muss, entscheidet das Projekt (Recht), nicht diese Baseline.

**[verbindlich]** Falls Urheberangaben gezeigt werden (siehe unten): Die Urheberangabe erscheint, wenn das Bild eine hat (Angabe aus der Redaktion bzw. dem CMS); hat es keine, entfällt sie ohne leeren Platzhalter.

**[offen]** Ob ein Modul, das Bilder verwendet (z.B. Slider, Mediengalerie, Teaser), die Urheberangabe zeigt — Projekt-Entscheid für das ganze Modul. Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; ob sie entfallen darf, klärt das Projekt (Recht).

**[verbindlich]** Stehen Urheberangabe oder KI-Kennzeichnung auf dem Bild und ist ihr Text breiter als das Bild (z.B. in kleinen Kacheln), bricht er innerhalb des Bildes in mehrere Zeilen um; nichts wird abgeschnitten, ©- und KI-Zeichen bleiben sichtbar (WCAG 1.4.10).

**[verbindlich]** Lassen sich Urheberangabe und KI-Kennzeichnung per Klick öffnen, ist immer nur ein Text offen: Öffnet sich der eine, schließt sich der andere, weil sich die Texte sonst auf kleinen Bildern überdecken. Die Zeichen selbst bleiben sichtbar.

**[verbindlich]** Die KI-Kennzeichnung erscheint immer, wenn das Bild als KI-erzeugt oder -verändert markiert ist, und lässt sich in keinem Modul abschalten (EU AI Act, Art. 50).

**[offen]** Darstellung der KI-Kennzeichnung — das **KI-Zeichen legt jedes Projekt selbst fest**: ein Symbol (z.B. ein einheitliches Symbol, falls die EU eines empfiehlt) oder nur Text wie „KI" bzw. „AI". Empfehlung: Zeichen neben dem ©-Zeichen, mit Wort wie „KI-generiert" bzw. „KI-verändert", weil ein Wort besser verstanden wird als ein Symbol allein. Erlaubt ist auch nur das Zeichen, das per Klick den Text öffnet (z.B. „Vollständig mit KI erzeugt", „Teilweise mit KI verändert").

**[verbindlich]** Das Bild passt sich der Breite seines Platzes an und wird dabei nicht verzerrt.

**[offen]** Seitenverhältnis und Zuschnitt (z.B. Original, 16:9, 4:3, 1:1; Ausschnitt um einen Fokuspunkt) — Empfehlung: wenige feste Formate (z.B. 16:9 und 4:3) und Zuschnitt um einen Fokuspunkt, weil Bilder dann einheitlich wirken und das Wichtige im Bild bleibt.

**[optional]** Abgerundete Ecken.

Zweck: Inhalte zeigen, die sich besser im Bild als in Worten vermitteln lassen — für alle Nutzer zugänglich, auch ohne das Bild zu sehen.

### Bild-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Ratio` | VARIANT | `[offen]` | Seitenverhältnis — welche Werte es gibt, legt das Projekt fest (Empfehlung siehe oben). |
| `Caption` | BOOLEAN | `[optional]` | Bildunterschrift anzeigen. |
| `Caption text` | TEXT | `[optional]` | Text der Bildunterschrift. |
| `Copyright` | VARIANT | `[optional]` | Urheberangabe: `Aus` (keine) / `Zu` (nur ©-Zeichen) / `Offen` (©-Zeichen mit Text) — wie `AI label`. Den Text ändert der Designer direkt in der Ebene. |
| `AI label` | VARIANT | `[verbindlich]` | KI-Kennzeichnung: `Aus` (kein KI-Bild) / `Zu` (nur KI-Zeichen) / `Offen` (KI-Zeichen mit Text). Den Text ändert der Designer direkt in der Ebene. |

Das Bild selbst wechselt der Designer über die Füllung in Figma. Alternativtext, Kennzeichnung als Gestaltung und die Angabe, ob ein Bild mit KI erzeugt wurde, sind keine Figma-Properties — sie kommen aus der Redaktion (CMS).

## Interaktionsmodell

- **[verbindlich]** Das Bild selbst ist nicht interaktiv; ist es Teil eines Links, regelt das umgebende Modul das Verhalten. Ausnahme: ©- und KI-Zeichen, die ihren Text per Klick öffnen — auch auf einem klickbaren Teaser oder einer Kachel öffnet ein Klick darauf nur ihren Text, nicht das Ziel, weil Nutzer sonst beim Lesen der Angabe ungewollt die Seite wechseln.
- **[verbindlich]** Bevor das Bild geladen ist, ist sein Platz bereits reserviert — der Inhalt darum springt beim Laden nicht.
- **[verbindlich]** Die geladene Bildgröße passt zur angezeigten Größe und Pixeldichte des Bildschirms — ein Handy lädt kein Bild in Desktop-Größe.
- **[verbindlich]** Bilder außerhalb des sichtbaren Bereichs laden erst, wenn sie sich ihm nähern.
- **[offen]** Vorrang für das wichtigste Bild — Empfehlung: Das wichtigste Bild im ersten sichtbaren Bereich (z.B. ein großes Bild oben auf der Seite) lädt sofort und mit Vorrang, weil der wichtigste Inhalt so schnell erscheint.
- **[offen]** Welches Bild als wichtigstes gilt — Empfehlung: Das entscheidet die Seite bzw. das Template (z.B. das Bild im ersten Modul oben), nicht das Bild selbst, und höchstens ein bis zwei Bilder pro Seite bekommen Vorrang, weil Vorrang für viele Bilder keinen Vorrang mehr bringt.
- **[verbindlich]** Das Bild lädt mit möglichst geringer Datenmenge bei gleicher sichtbarer Qualität und wird in jedem gängigen Browser angezeigt, weil große Bilder die Seite langsam machen.
- **[verbindlich]** Falls eine Urheberangabe eingesetzt wird: Sie ist als Text lesbar, ohne Maus — nicht nur als Hinweis, der beim Überfahren mit der Maus erscheint. Steckt sie hinter einem Symbol (z.B. „©"), öffnet sie sich auch per Tippen und per Tastatur, und das Symbol ist ein Bedienelement mit Namen (WCAG 2.1.1, 4.1.2).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Ein Bild mit Inhalt hat einen Alternativtext, der Inhalt bzw. Zweck wiedergibt — ohne Floskeln wie „Bild von"; ein Bild, das nur Gestaltung ist, wird von assistiven Technologien übergangen (WCAG 1.1.1).
- **[verbindlich]** Ist ein Bild der einzige Inhalt eines Links (z.B. Logo zur Startseite), nennt sein Alternativtext das Ziel des Links, nicht das Motiv; bei einem Logo zusätzlich den Text des Logos (z.B. „Musterstadt – zur Startseite", siehe [Kopfbereich](kopfbereich.md)) (WCAG 1.1.1, 2.4.4).
- **[verbindlich]** Komplexe Bilder (z.B. Grafiken, Diagramme, Karten) haben zusätzlich eine ausführliche Beschreibung in der Nähe, z.B. im Text oder in der Bildunterschrift (WCAG 1.1.1).
- **[offen]** Alternativtext und Bildunterschrift — Empfehlung: Sie ergänzen sich und wiederholen sich nicht, weil Screenreader sonst denselben Text zweimal vorlesen.
- **[verbindlich]** Bildunterschrift und Urheberangabe sind dem Bild zugeordnet, auch für assistive Technologien (WCAG 1.3.1).
- **[verbindlich]** Text steht als echter Text neben oder unter dem Bild, nicht im Bild. Ausnahme: Text, der wesentlich zum Bild gehört (z.B. Logo) — er steht dann im Alternativtext (WCAG 1.4.5).
- **[offen]** AAA: Text im Bild nur bei Logos oder wenn die Darstellung wesentlich ist (WCAG 1.4.9).
- **[verbindlich]** Kontraste: Bildunterschrift und Urheberangabe mindestens 4,5:1 gegen ihre Fläche — auch wenn sie auf dem Bild liegen (WCAG 1.4.3).
- **[offen]** AAA: mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Falls die Urheberangabe hinter einem Symbol steckt: Das Symbol meldet seinen Zustand (offen/zu) (WCAG 4.1.2); der Fokus-Indikator auf dem Symbol ist sichtbar (WCAG 2.4.7), hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11) und ist nicht vollständig von anderen Inhalten verdeckt (WCAG 2.4.11); das Symbol misst als bedienbare Fläche mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[verbindlich]** Falls das KI-Zeichen den Text erst per Klick öffnet: Es öffnet sich auch per Tippen und Tastatur, nicht nur beim Überfahren mit der Maus, ist ein Bedienelement mit Namen (z.B. „KI-Hinweis anzeigen") und Zustand, misst mindestens **24 × 24 CSS-Pixel** und hat einen sichtbaren Fokus-Indikator mit mindestens 3:1 Kontrast gegen die angrenzenden Farben, der nicht vollständig von anderen Inhalten verdeckt ist (WCAG 2.1.1, 4.1.2, 2.5.8, 2.4.7, 1.4.11, 2.4.11).
- **[verbindlich]** Falls eine KI-Kennzeichnung eingesetzt wird: Sie ist nicht nur ein Symbol, sondern hat einen Text bzw. Namen auch für assistive Technologien (z.B. „KI-generiert"), ist dem Bild zugeordnet und hat mindestens 4,5:1 (Text) bzw. 3:1 (Symbol) Kontrast gegen ihre Fläche (WCAG 1.1.1, 1.3.1, 1.4.3, 1.4.11).
- **[verbindlich]** Bewegte Bilder (z.B. kurze animierte Grafiken), die länger als 5 Sekunden laufen, lassen sich anhalten oder laufen nicht länger (WCAG 2.2.2); nichts blitzt mehr als dreimal pro Sekunde, oder die Blitze bleiben unter den Schwellen für allgemeine und rote Blitze (WCAG 2.3.1).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleiben Bildunterschrift und Urheberangabe vollständig lesbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Bild:** Bilddatei mit Originalmaßen, Alternativtext oder Kennzeichnung als Gestaltung; optional Bildunterschrift, Urheberangabe, ausführliche Beschreibung (bei komplexen Bildern), Fokuspunkt für den Zuschnitt, Angabe, ob das Bild mit KI erzeugt oder verändert wurde.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Bildunterschrift, Urheberangabe und Wort der KI-Kennzeichnung in `copy/sm`.

**Übersetzbare Texte:** Namen von ©- und KI-Zeichen (z.B. „Urheberangabe anzeigen", „KI-Hinweis anzeigen"), Texte der KI-Kennzeichnung (z.B. „Teilweise mit KI verändert").

**Farbrollen** (aus `color/map` der Marke): Text der Bildunterschrift, Text der Urheberangabe, optional Fläche hinter ©-Zeichen, Urheberangabe und KI-Kennzeichnung auf dem Bild, ©-Zeichen, KI-Symbol, Fokus-Indikator, optional Platzhalterfläche während des Ladens.

**Abstands- und Größenrollen:** Abstand Bild–Bildunterschrift, optional Eckenradius, optional Innenabstand der Urheberangabe auf dem Bild.
