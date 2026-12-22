---
type: Modulspezifikation
title: Laufband
description: Zeile mit einer oder mehreren kurzen Meldungen, die von selbst durchläuft und sich anhalten lässt (Ticker). Markenneutrale BaseFramework-Baseline.
tags: [komponente, laufband, ticker, newsticker, meldung, bewegung, barrierefreiheit, baseframework]
timestamp: 2026-12-16T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/laufband.md` bzw. `design-wiki/komponenten/laufband.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Laufband zeigt kurze Meldungen in Bewegung. Elemente zum Blättern sind ein [Slider](slider.md), ein Hinweis, der die Seite sperrt, ist ein [Dialog](dialog.md). Stehende Hinweisleisten und die Stelle auf der Seite (z.B. über oder unter dem Kopfbereich) sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Das Laufband ist eine Zeile mit **einer oder mehreren kurzen Meldungen**, die von selbst und ohne Ende durchläuft.

**[verbindlich]** Es hat einen sichtbaren Knopf zum **Anhalten und Weiterlaufen** (WCAG 2.2.2). Anhalten nur beim Darüberfahren oder bei Fokus reicht nicht, weil es auf Touch-Geräten nicht geht.

**[verbindlich]** Steht das Laufband still, ist trotzdem jede Meldung ganz lesbar, weil ein abgeschnittener Text sonst nicht mehr erreichbar wäre.

**[offen]** Darstellung im Stillstand — Empfehlung: Die Meldungen brechen auf mehrere Zeilen um, weil so alles auf einen Blick lesbar ist.

**[verbindlich]** Im Stillstand lassen sich die Meldungen auch bei 320 CSS-Pixel Breite lesen, ohne seitlich zu scrollen (WCAG 1.4.10).

**[offen]** Geschwindigkeit — Empfehlung: so langsam, dass man eine Meldung beim Durchlaufen in Ruhe mitlesen kann, weil sie sonst erst nach dem Anhalten verständlich ist.

**[optional]** Zusätzlich:
- eine **Kennzeichnung** vor den Meldungen (z.B. „Aktuell", auch mit Symbol),
- ein **Link** je Meldung,
- ein Knopf zum **Schließen**.

**[offen]** Platz der Kennzeichnung — Empfehlung: Sie läuft mit den Meldungen mit, weil sie ihnen auf schmalen Bildschirmen sonst den Platz nimmt. Alternativ steht sie fest davor, wenn sie kurz ist.

**[verbindlich]** Falls eine Meldung bezahlt oder gesponsert ist: Sie ist sichtbar als **„Anzeige"** gekennzeichnet, auch für assistive Technologien (EU-Richtlinie 2000/31/EG, Art. 6 lit. a; bei Meldungen, die wie eigene Inhalte wirken, zusätzlich Richtlinie 2005/29/EG, Anhang I Nr. 11). Ob das zutrifft, klärt das Projekt (Recht), nicht die Baseline.

Zweck: auf kurze, aktuelle Meldungen hinweisen, ohne viel Platz zu brauchen.

### Laufband-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Running` (läuft, Knopf zeigt Anhalten) / `Paused` (steht, Knopf zeigt Weiterlaufen). |
| `Text` | TEXT | `[verbindlich]` | Text der Meldung. |
| `Label` | BOOLEAN | `[optional]` | Kennzeichnung anzeigen. |
| `Label text` | TEXT | `[optional]` | Text der Kennzeichnung. |
| `Close` | BOOLEAN | `[optional]` | Knopf zum Schließen anzeigen. |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap, Enter oder Leertaste auf den Knopf hält das Laufband an bzw. lässt es weiterlaufen (WCAG 2.1.1) — mit Maus oder Finger erst beim Loslassen (WCAG 2.5.2).
- **[verbindlich]** Es läuft an der Stelle weiter, an der es angehalten wurde, weil man sonst mitten im Lesen den Anschluss verliert.
- **[verbindlich]** Hat der Nutzer es mit dem Knopf angehalten, startet es auf dieser Seite nicht wieder von selbst, weil sein Anhalten sonst wirkungslos wäre.
- **[optional]** Es bleibt auch auf den nächsten Seiten während des Besuchs angehalten bzw. geschlossen.
- **[verbindlich]** Bei der Systemeinstellung „Bewegung reduzieren" startet es im Stillstand, weil Bewegung Menschen mit Schwindel oder Konzentrationsproblemen stören kann. Mit dem Knopf lässt es sich trotzdem starten.
- **[verbindlich]** Falls Meldungen Links enthalten: Das Laufband hält zusätzlich an, solange Mauszeiger oder Fokus auf einer Meldung liegen, weil ein bewegtes Ziel schwer zu treffen ist.
- **[verbindlich]** Falls Meldungen Links enthalten: Erhält ein Link den Fokus, rückt sein Anfang mit dem Fokus-Indikator in den sichtbaren Bereich (WCAG 2.4.7) — eine lange Meldung passt auf schmalen Bildschirmen nicht ganz hinein.
- **[verbindlich]** Falls das Laufband geschlossen werden kann: Der Fokus springt danach auf das nächste Bedienelement der Seite, weil der Knopf nicht mehr da ist (WCAG 2.4.3).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Das Laufband ist für assistive Technologien ein Bereich mit eigenem Namen (z.B. „Aktuelle Meldungen"), damit Nutzer es finden und überspringen können.
- **[verbindlich]** Mehrere Meldungen sind für assistive Technologien als Liste erkennbar (WCAG 1.3.1).
- **[verbindlich]** Jede Meldung wird nur einmal vorgelesen und ist nur einmal per Tastatur erreichbar, auch wenn sie für den endlosen Lauf mehrfach zu sehen ist, weil Nutzer sonst mehrmals auf dasselbe stoßen.
- **[verbindlich]** Das Durchlaufen wird nicht laufend angesagt, weil es Screenreader-Nutzer ständig unterbrechen würde.
- **[verbindlich]** Die Knöpfe haben einen zugänglichen Namen, der sagt, was sie tun (z.B. „Laufband anhalten", „Laufband fortsetzen", „Laufband schließen") (WCAG 4.1.2). Sichtbarer Text ist unverändert darin enthalten (WCAG 2.5.3).
- **[verbindlich]** Falls Meldungen Links enthalten: Der Linktext nennt das Ziel (WCAG 2.4.4) und der zugängliche Name enthält den sichtbaren Text unverändert (WCAG 2.5.3).
- **[verbindlich]** Symbole neben Text werden nicht vorgelesen (WCAG 1.1.1).
- **[verbindlich]** Knöpfe und Links messen mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[offen]** AAA: Knöpfe und Links mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste gegen die Fläche des Laufbands: Text mindestens 4,5:1, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3); Symbole der Knöpfe mindestens 3:1 (WCAG 1.4.11).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar, wird vom Rand des Laufbands nicht abgeschnitten (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen wächst das Laufband in der Höhe mit: Die Schrift wird oben und unten nicht abgeschnitten, im Stillstand ist jede Meldung ganz lesbar, und die Knöpfe bleiben vollständig sichtbar und verdecken im Stillstand keinen Text (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Laufband:** mindestens eine Meldung (Text, optional Link-Ziel), optional Kennzeichnung. Ohne Meldung entfällt das Laufband.

**Übersetzbare Texte:** Name des Bereichs („Aktuelle Meldungen"), Namen der Knöpfe („Laufband anhalten", „Laufband fortsetzen", „Laufband schließen"), Kennzeichnung, „Anzeige".

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Meldung und Kennzeichnung `copy/default` oder `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Fläche, Text, Symbole der Knöpfe, Fokus-Indikator.

**Abstands- und Größenrollen:** Innenabstand, Abstand zwischen den Meldungen, Abstand zwischen Kennzeichnung, Meldungen und Knöpfen.

**Icons:** Anhalten, Weiterlaufen, Schließen, optional Symbol der Kennzeichnung — als Icon-Dateien der Marke. Schließen gemeinsam mit [Dialog](dialog.md), Anhalten gemeinsam mit [Video](video.md) und [Slider](slider.md).
