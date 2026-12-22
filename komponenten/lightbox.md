---
type: Modulspezifikation
title: Lightbox
description: Großansicht eines Mediums (Bild oder Video) in einem Fenster über der Seite, mit Blättern durch die Medien derselben Sammlung — markenneutrale BaseFramework-Baseline, Grundlage der Großansicht in Mediengalerie und anderen Modulen.
tags: [komponente, lightbox, grossansicht, dialog, bild, video, mediengalerie, barrierefreiheit, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/lightbox.md` bzw. `design-wiki/komponenten/lightbox.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Die Lightbox regelt nur das **Fenster** über der Seite: Öffnen, Schließen, Blättern und Fokus. Das Bild darin folgt dem [Bild](bild.md), ein Video darin dem [Video](video.md). Welche Module eine Großansicht anbieten und welches Bedienelement sie öffnet, regelt das jeweilige Modul (z.B. [Mediengalerie](mediengalerie.md)). Andere Fenster über der Seite (z.B. Hinweise, Formulare, Krisen-Banner) sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Die Lightbox zeigt **ein Medium groß** in einem Fenster über der Seite. Die Seite dahinter ist abgedunkelt und lässt sich nicht scrollen, solange die Lightbox offen ist.

**[verbindlich]** Sie hat ein Bedienelement zum **Schließen**, das immer sichtbar ist.

**[verbindlich]** Gehört das Medium zu einer Sammlung mit mehreren Medien (z.B. einer Galerie): Bedienelemente für **Vor** und **Zurück**; sie zeigt nur die Medien dieser Sammlung.

**[offen]** Ende der Sammlung — Empfehlung: kein Endlos-Blättern; am ersten bzw. letzten Medium ist Zurück bzw. Vor deaktiviert oder ausgeblendet, weil Nutzer sonst nicht merken, dass sie alle Medien gesehen haben (wie in allen drei Beispielprojekten).

**[offen]** Positionsanzeige (z.B. „2 von 6") — Empfehlung: anzeigen, weil sie zeigt, wie viele Medien es gibt.

**[verbindlich]** Das Medium wird vollständig gezeigt, nicht beschnitten, und passt sich der Größe des Bildschirms an, ohne verzerrt zu werden.

**[verbindlich]** Falls das öffnende Modul **Bildunterschrift** und **Urheberangabe** des Mediums zeigt: Sie erscheinen auch in der Lightbox (nach [Bild](bild.md)), weil sie sonst in der Großansicht fehlen.

**[verbindlich]** Das Medium behält in der Lightbox seine **KI-Kennzeichnung** nach [Bild](bild.md), falls es eine braucht; sie lässt sich nicht abschalten (EU AI Act, Art. 50).

**[verbindlich]** Falls ein Video in der Lightbox gezeigt wird: Es folgt dem [Video](video.md) (u.a. nie mit Ton von selbst, Untertitel, Einwilligung bei fremden Anbietern) und hält an, sobald die Lightbox geschlossen oder weitergeblättert wird.

**[offen]** Video beim Öffnen — Empfehlung: Es startet beim Öffnen ohne Ton, weil der Klick auf das Video schon die Entscheidung war, es zu sehen (wie in zwei der drei Beispielprojekte möglich). Das gilt nicht als Start von selbst im Sinne des [Video](video.md)-Moduls, auch nicht bei „Bewegung reduzieren"; den Ton schaltet der Nutzer selbst ein.

Zoom, Vollbild, Herunterladen und Teilen sind nicht Teil der Basis.

Zweck: ein Medium in voller Größe zeigen, ohne die Seite zu verlassen.

### Lightbox-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Navigation` | BOOLEAN | `[verbindlich]` | Vor/Zurück anzeigen — an, wenn das Medium zu einer Sammlung mit mehreren Medien gehört. |
| `Position` | BOOLEAN | `[offen]` | Positionsanzeige (z.B. „2 von 6") — Empfehlung: an. |
| `Caption` | BOOLEAN | `[optional]` | Bildunterschrift anzeigen. |
| `Caption text` | TEXT | `[optional]` | Text der Bildunterschrift. |

Das Medium in der Lightbox folgt [Bild](bild.md) bzw. [Video](video.md), wird aber vollständig und größer gezeigt; Urheberangabe (`Copyright`) und KI-Kennzeichnung (`AI label`) stellt der Designer am Medium ein (`Aus` / `Zu` / `Offen`).

## Interaktionsmodell

- **[verbindlich]** Beim Öffnen springt der Fokus in die Lightbox (z.B. auf das Bedienelement zum Schließen) (WCAG 2.4.3).
- **[verbindlich]** Solange die Lightbox offen ist, bleibt der Fokus in ihr; Tastatur und assistive Technologien erreichen die Seite dahinter nicht, weil sie sonst in Inhalten landen, die gerade verdeckt sind (WCAG 2.4.3, 1.3.1).
- **[verbindlich]** Schließen geht per Bedienelement (WCAG 2.1.1, 2.1.2) und per Escape-Taste, weil Tastaturnutzer das bei einem Fenster über der Seite erwarten. Mit Maus oder Finger löst es erst beim Loslassen aus (WCAG 2.5.2).
- **[verbindlich]** Ein Klick/Tap auf die abgedunkelte Fläche neben dem Medium schließt die Lightbox, weil Nutzer das erwarten und so schnell zur Seite zurückkommen. Er zählt nur, wenn er neben dem Medium beginnt und endet, damit z.B. Wischen oder Ziehen über das Medium sie nicht schließt.
- **[verbindlich]** Nach dem Schließen steht der Fokus wieder auf dem Bedienelement, das die Lightbox geöffnet hat, weil Tastatur-Nutzer sonst an den Anfang der Seite zurückspringen (WCAG 2.4.3).
- **[verbindlich]** Falls geblättert werden kann: per Vor/Zurück-Bedienelement (WCAG 2.1.1) und per Pfeiltasten links/rechts, weil Nutzer das in einer Großansicht erwarten; auf Touch-Geräten zusätzlich per Wischen — Wischen ist nie der einzige Weg (WCAG 2.5.1).
- **[verbindlich]** Falls die Sammlung endet: Wird Vor oder Zurück deaktiviert oder ausgeblendet, während es den Fokus hat, wandert der Fokus auf das andere Bedienelement (WCAG 2.4.3).
- **[verbindlich]** ©- und KI-Zeichen auf dem Medium öffnen nur ihren Text, sie schließen die Lightbox nicht und blättern nicht (siehe [Bild](bild.md)).
- **[offen]** Übergang beim Öffnen, Schließen und Blättern — Empfehlung: kurz animiert, weil der Wechsel so nachvollziehbar bleibt.
- **[offen]** AAA: Falls animiert, entfällt die Animation bei der Systemeinstellung „Bewegung reduzieren" (WCAG 2.3.3).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Die Lightbox ist für assistive Technologien als Fenster (Dialog) erkennbar, das den Rest der Seite sperrt, und hat einen Namen (z.B. „Großansicht: Burgruine im Abendlicht") (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Das Bild in der Lightbox hat denselben Alternativtext wie im öffnenden Modul (WCAG 1.1.1).
- **[verbindlich]** Schließen, Vor und Zurück sind Bedienelemente mit Namen („Schließen", „Nächstes Medium", „Vorheriges Medium" — oder je nach Medium „Nächstes Bild" bzw. „Nächstes Video"), per Tastatur erreichbar; die Texte sind übersetzbar (WCAG 2.1.1, 4.1.2).
- **[verbindlich]** Beim Blättern wird das neue Medium angesagt (z.B. sein Name und die Position „2 von 6"), ohne den Fokus zu verschieben (WCAG 4.1.3).
- **[verbindlich]** Bedienelemente messen mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8); Symbole und ihre Fläche haben mindestens 3:1 Kontrast gegen den Hintergrund (WCAG 1.4.11).
- **[offen]** AAA: Bedienelemente mindestens 44 × 44 CSS-Pixel (WCAG 2.5.5).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar, hat mindestens 3:1 Kontrast gegen die angrenzenden Farben und ist nicht vollständig verdeckt (WCAG 2.4.7, 1.4.11, 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bildunterschrift, Urheberangabe und Positionsanzeige haben mindestens 4,5:1 Kontrast gegen ihre Fläche (WCAG 1.4.3).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleiben Bedienelemente erreichbar und Texte vollständig lesbar; das Medium verkleinert sich statt verdeckt zu werden (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Lightbox:** die Medien der Sammlung in fester Reihenfolge, das Medium, mit dem sie beginnt; pro Medium die Angaben nach [Bild](bild.md) bzw. [Video](video.md) (in einer großen Größe).

**Übersetzbare Texte:** Name des Fensters („Großansicht: …"), Namen der Bedienelemente (Schließen, Nächstes, Vorheriges), Positionsangabe („2 von 6").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Bildunterschrift und Urheberangabe nach [Bild](bild.md), Positionsanzeige in `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): abgedunkelte Fläche hinter dem Fenster, Bedienelemente (Fläche, Symbol), Text von Bildunterschrift, Urheberangabe und Positionsanzeige, Fokus-Indikator.

**Abstands- und Größenrollen:** Größe der Bedienelemente, Abstand des Mediums zum Bildschirmrand, Abstand Medium–Bildunterschrift.
