---
type: Modulspezifikation
title: Textblock
description: Redaktioneller Text mit optionaler Überschrift (Überschrift, Subline), Fließtext, Listen und Links im Text — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, textblock, fließtext, überschrift, liste, typografie, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/textblock.md` bzw. `design-wiki/komponenten/textblock.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Textblock zeigt Text — keine Bilder, Medien oder Tabellen (eigene Module, z.B. [Tabelle](tabelle.md)). Alle Textrollen und die Regeln für Schrift, Umbruch und Größen kommen aus den [Typografie-Rollen](../standards/typografie.md); hier steht nur, wie der Textblock sie zusammensetzt. Ein Link unter dem Text ist ein [Link](link.md) bzw. [Button](button.md); ein Link mitten im Fließtext gehört zum Textblock.

## Aufbau / Funktion

**[verbindlich]** Ein Textblock enthält **Fließtext** (`copy/default`) mit mindestens einem Absatz.

**[optional]** Davor eine **Überschrift** — dazu optional eine **Subline** darunter (`title/subline`).

**[optional]** Im Fließtext: **Listen** (Aufzählung und nummeriert, auch verschachtelt), **Hervorhebungen** und **Links**.

**[optional]** Unter dem Text ein oder mehrere [Links](link.md) bzw. [Buttons](button.md).

**[verbindlich]** Die **Stufe der Überschrift in der Gliederung** wird pro Einsatz festgelegt und folgt der Seite, nicht der Optik. Die optische Rolle (`title/h1` … `title/h6`) ist davon getrennt (siehe [Typografie-Rollen](../standards/typografie.md), Optik und Gliederung): Ohne `Heading style` folgt sie der Stufe, mit `Heading style` wird sie eigens gewählt.

**[verbindlich]** Absätze sind voneinander erkennbar getrennt — durch Abstand, nicht durch Leerzeilen im Inhalt. Der Abstand hängt davon ab, was folgt:
- zwischen Absätzen und Listen sowie von einer Überschrift zum folgenden Text: `size/map/article/copy/gap`,
- vom Text zur nächsten Zwischenüberschrift: `size/map/article/section/gap` — größer als `copy/gap`, damit der neue Abschnitt erkennbar ist.

Weitere Abstufungen (z.B. vor `h2` größer als vor `h3`, eigener Abstand nach dem Kopf) sind Sache des Projekts und folgen dem Muster `size/map/article/section/<stufe>/gap` bzw. `size/map/article/<teil>/gap`.

**[verbindlich]** Hervorhebungen nutzen die Modes von `fontstyle/map` (`highlight`), keinen eigenen Textstil.

**[offen]** Abstand zwischen Überschrift und Subline — Empfehlung: kleiner als `copy/gap`, weil Überschrift und Subline als eine Einheit gelesen werden. (Der Abstand von der Überschrift bzw. Subline zum Fließtext ist `copy/gap`, siehe oben.)

**[offen]** Aufzählungszeichen und Nummern der Listen (Form, Farbe, Einzug) — Empfehlung: sichtbare Zeichen, Folgezeilen eines Listenpunkts bündig mit dessen Text, weil die Listenpunkte so getrennt erkennbar bleiben.

**[offen]** Breite des Textblocks — Empfehlung: der Fließtext steht so schmal, dass eine Zeile höchstens etwa 80 Zeichen hat, auch wenn der Textblock breiter im Raster steht, weil längere Zeilen den Sprung zur nächsten Zeile erschweren.

**[offen]** Ausrichtung — Empfehlung: linksbündig (bzw. am Zeilenanfang der Sprache), kein Blocksatz; zentriert höchstens für kurze Texte ohne Listen, weil ungleiche Zeilenanfänge längeres Lesen stören.

**[optional]** Eine **Fläche** hinter dem Textblock (Hintergrundfarbe) — Kontraste siehe Barrierefreiheit.

Zweck: redaktionellen Inhalt lesbar und gegliedert zeigen — vom kurzen Absatz bis zum langen Artikel.

### Textblock-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Heading` | BOOLEAN | `[optional]` | Überschrift anzeigen. |
| `Heading style` | VARIANT | `[optional]` | Optische Rolle der Überschrift, `title/h1` … `title/h6`, getrennt von der Stufe in der Gliederung — sonst folgt die Optik der Stufe. |
| `Subline` | BOOLEAN | `[optional]` | Subline unter der Überschrift anzeigen. |
| `Text` | TEXT | `[verbindlich]` | Fließtext; Listen, Hervorhebungen und Links sind Teil des Inhalts. |
| `Links` | BOOLEAN | `[optional]` | Link bzw. Button unter dem Text anzeigen. |

Die Stufe der Überschrift in der Gliederung ist keine Figma-Property — sie legt die Redaktion bzw. die Umsetzung pro Einsatz fest.

## Interaktionsmodell

- **[verbindlich]** Interaktiv sind nur die Links im Text und unter dem Text; der Textblock selbst ist nicht klickbar.
- **[verbindlich]** Der Textblock hat keine feste Höhe und kürzt den Text nicht; er wächst mit dem Inhalt (WCAG 1.4.12).
- **[verbindlich]** Bei Platzmangel umbricht der Text; weder Seite noch Textblock scrollen seitlich (WCAG 1.4.10).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest. Allgemeine Regeln für Text (Kontrast, Vergrößerung, Text-Abstände, Sprache) stehen in den [Typografie-Rollen](../standards/typografie.md) und gelten hier ebenso.

- **[verbindlich]** Überschrift, Absätze und Listen sind für assistive Technologien als solche erkennbar, nicht nur optisch (WCAG 1.3.1).
- **[verbindlich]** Überschriften beschreiben den folgenden Inhalt (WCAG 2.4.6).
- **[verbindlich]** Die Subline gehört zur Überschrift und ist keine eigene Stufe in der Gliederung (WCAG 1.3.1).
- **[verbindlich]** Die Reihenfolge beim Vorlesen entspricht der sichtbaren Reihenfolge: Überschrift, Subline, Fließtext (WCAG 1.3.2).
- **[verbindlich]** Hervorhebungen mit inhaltlicher Bedeutung sind auch für assistive Technologien als Betonung erkennbar (WCAG 1.3.1).
- **[verbindlich]** Links im Fließtext unterscheiden sich nicht allein über die Farbe vom umgebenden Text (WCAG 1.4.1).
- **[verbindlich]** Der Zweck jedes Links ist aus dem Linktext oder seinem Satz erkennbar — kein „hier" ohne Zusammenhang (WCAG 2.4.4).
- **[offen]** AAA: Der Zweck jedes Links ist allein aus dem Linktext erkennbar (WCAG 2.4.9).
- **[verbindlich]** Der Fokus-Indikator auf einem Link ist sichtbar (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Link und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält ein Link den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Kontraste: Text und Links mindestens 4,5:1 gegen ihre Fläche, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3) — auch auf einer Fläche hinter dem Textblock.
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Aufzählungszeichen als Icon oder Grafik sind reine Gestaltung und werden nicht vorgelesen (WCAG 1.1.1).
- **[offen]** AAA: Zeilenlänge, Zeilenhöhe, Absatzabstand und kein Blocksatz nach WCAG 1.4.8 (Werte siehe Typografie-Rollen).
- **[offen]** AAA: Längere Texte sind durch Überschriften gegliedert (WCAG 2.4.10).
- **[offen]** AAA: Ist der Text schwer verständlich, gibt es eine einfachere Fassung oder Zusammenfassung (WCAG 3.1.5).

Links mitten im Fließtext sind von der Mindest-Zielgröße ausgenommen (WCAG 2.5.8, Ausnahme „im Satz"); Links und Buttons unter dem Text folgen [Link](link.md) bzw. [Button](button.md).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Inhalt:** Fließtext; optional Überschrift samt Stufe in der Gliederung, Subline, Ziel und Text der Links unter dem Text.

**Übersetzbare Texte:** keine festen Texte — Überschrift, Text und Links sind Inhalte; Hinweise für Links nach [Link](link.md).

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): `title/h1` … `title/h6`, `title/subline`, `copy/default`, `copy/default/listitem`; Schnitt über `fontstyle/map` (`default`, `highlight`).

**Farbrollen** (aus `color/map` der Marke): Text, Überschrift, Subline, Link im Text, Aufzählungszeichen, Fokus-Indikator, optional Fläche.

**Abstands- und Größenrollen:** `size/map/article/copy/gap` (Absätze, Listen, nach Überschriften), `size/map/article/section/gap` (vor Zwischenüberschriften), Abstand zwischen Listenpunkten (`size/map/article/copy/<rolle>/listitem/gap`); Abstände innerhalb des Kopfs (Überschrift, Subline); Einzug der Listen; maximale Breite des Fließtexts; optional Innenabstand der Fläche.
