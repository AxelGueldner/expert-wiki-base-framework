---
type: Modulspezifikation
title: Mediengalerie
description: Sammlung von Bildern (optional auch Videos) zu einem Thema, als Slider, optional als Raster; jedes Medium öffnet sich in der Großansicht (Lightbox). Markenneutrale BaseFramework-Baseline.
tags: [komponente, mediengalerie, galerie, bild, video, slider, lightbox, barrierefreiheit, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/mediengalerie.md` bzw. `design-wiki/komponenten/mediengalerie.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Die Mediengalerie verwendet andere Module und regelt nur, was dazukommt. Jedes Medium folgt dem [Bild](bild.md) (Alternativtext, Bildunterschrift, Urheberangabe, Laden); das Blättern in der Darstellung als Slider folgt dem [Slider](slider.md); die Großansicht ist das eigene Modul [Lightbox](lightbox.md); Videos folgen dem [Video](video.md) — hier stehen nur die Regeln, die in der Galerie dazukommen. Eine Reihe von Teasern ist keine Mediengalerie, sondern ein Slider.

## Aufbau / Funktion

**[verbindlich]** Eine Mediengalerie zeigt **ein oder mehrere Medien zu einem Thema** (z.B. Bilder eines Ausflugsziels).

**[verbindlich]** Darstellung als **Slider**.

**[offen]** Medien pro Ansicht — Empfehlung: eins, weil jedes Medium so groß genug wirkt; mehrere nebeneinander (z.B. Kacheln unterschiedlicher Größe) sind möglich.

**[optional]** Zusätzlich die Darstellung als **Raster** (gleich große Kacheln oder Mosaik aus unterschiedlich großen Kacheln).

**[verbindlich]** Jedes Medium lässt sich in einer **Großansicht** öffnen (eigenes Modul [Lightbox](lightbox.md)).

**[offen]** Sichtbarer Hinweis, dass sich ein Medium groß öffnen lässt — Empfehlung: ein **Vergrößern-Symbol**, das immer zu sehen ist, nicht nur beim Darüberfahren, weil es auf Touch-Geräten kein Darüberfahren gibt. Wie das Symbol aussieht, legt jedes Projekt selbst fest.

**[offen]** Ende der Sammlung — Empfehlung: Slider und Großansicht enden beide, statt endlos zu blättern (wie in [Slider](slider.md) und [Lightbox](lightbox.md) empfohlen), weil sich dieselbe Galerie sonst zweimal verschieden verhält.

**[optional]** **Videos** zwischen den Bildern.

**[verbindlich]** Falls Videos eingesetzt werden: Ein Video zeigt in der Galerie sein **Vorschaubild mit Abspiel-Symbol**; es öffnet sich in der Großansicht und wird dort abgespielt; ob es beim Öffnen sofort startet, regelt die [Lightbox](lightbox.md). Abspielen direkt in der Galerie und mehrere Fassungen eines Videos (z.B. hoch und breit) sind nicht Teil der Basis.

**[optional]** **Bildunterschrift** und **Urheberangabe** je Medium — wie beim [Bild](bild.md) bzw. [Video](video.md), auch bei Videos und bei Kacheln im Raster. Die Urheberangabe erscheint je Medium, wenn es eine hat und die Galerie sie zeigt.

**[offen]** Urheberangabe im Modul anzeigen — Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; die Entscheidung gilt für das ganze Modul (siehe [Bild](bild.md)).

**[verbindlich]** Jedes Medium behält seine **KI-Kennzeichnung** nach [Bild](bild.md), falls es eine braucht — auch Videos und Kacheln im Raster; sie lässt sich in der Galerie nicht abschalten (EU AI Act, Art. 50).

**[verbindlich]** Die Reihenfolge, in der assistive Technologien die Medien lesen, entspricht der sichtbaren Reihenfolge — auch im Mosaik (WCAG 1.3.2).

**[verbindlich]** Jedes Medium erscheint für Tastatur und assistive Technologien genau einmal (WCAG 1.3.1, 2.4.3).

**[verbindlich]** Gibt es nur ein Medium, entfällt das Blättern (Vor/Zurück, Wischen). Das Medium öffnet sich weiterhin in der Großansicht ([Lightbox](lightbox.md)); ein Video spielt dort mit seinen Bedienelementen nach dem [Video](video.md)-Modul (u.a. Anhalten, Ton), weil sich die Galerie sonst je nach Anzahl der Medien anders verhält.

**[offen]** Positionsanzeige bei nur einem Medium — abweichend vom [Slider](slider.md) darf sie stehen bleiben. Empfehlung: weglassen, weil es nichts zu blättern gibt.

Zweck: viele Eindrücke zu einem Thema zeigen, ohne die Seite zu verlängern.

### Mediengalerie-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Layout` | VARIANT | `[verbindlich]` | Slider (`[verbindlich]`) / Raster (`[optional]`) — Slider ist Standard. |
| `Caption` | BOOLEAN | `[optional]` | Bildunterschrift anzeigen (wie [Bild](bild.md)). |
| `Caption text` | TEXT | `[optional]` | Text der Bildunterschrift. |
| `Copyright` | VARIANT | `[optional]` | Je Medium einzeln einstellbar; ob die Galerie Urheberangaben überhaupt zeigt, gilt für das ganze Modul (siehe oben) — Urheberangabe: `Aus` (keine) / `Zu` (nur ©-Zeichen) / `Offen` (©-Zeichen mit Text) — wie `AI label`. Den Text ändert der Designer direkt in der Ebene. |
| `AI label` | VARIANT | `[verbindlich]` | Je Medium einzeln — KI-Kennzeichnung `Aus` / `Zu` / `Offen` (siehe [Bild](bild.md)). |
| `Zoom icon` | BOOLEAN | `[offen]` | Vergrößern-Symbol auf den Medien anzeigen — Empfehlung: an (immer sichtbar); das Aussehen legt das Projekt fest. Die Großansicht öffnet sich auch ohne Symbol. |

Positionsanzeige und Steuerung sind die des [Sliders](slider.md).

## Interaktionsmodell

- **[verbindlich]** In der Darstellung als Slider gelten Steuerung, Blättern und Ansage nach dem [Slider](slider.md); für nur ein Medium gelten die Regeln oben.
- **[verbindlich]** Jedes Medium hat genau ein Bedienelement, das die Großansicht öffnet (z.B. das ganze Bild); sie beginnt bei diesem Medium und zeigt nur die Medien dieser Galerie, nicht die anderer Galerien auf der Seite, weil Nutzer sonst unerwartet in fremden Bildern landen.
- **[verbindlich]** Falls ©- und KI-Zeichen auf einem Medium ihren Text per Klick öffnen, sind sie eigene Bedienelemente: Ein Klick darauf öffnet nur ihren Text, nicht die Großansicht (siehe [Bild](bild.md)).
- **[verbindlich]** Falls Videos eingesetzt werden: Ein Klick/Tap oder Enter auf ein Video öffnet es in der Großansicht (WCAG 2.1.1); für das Abspielen gilt das [Video](video.md) (u.a. nie mit Ton von selbst, Untertitel).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Die Galerie hat einen Namen (z.B. eine Überschrift darüber oder „Bilder: Rundgang durch die Altstadt"); in der Darstellung als Slider mit mehreren Medien ist sie als Bereich zum Blättern erkennbar (nach dem [Slider](slider.md)) (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Der Name des Bedienelements nennt das Medium und dass sich die Großansicht öffnet (z.B. „Großansicht: Burgruine im Abendlicht") — ein leeres Bedienelement oder nur ein Symbol reicht nicht; die Texte sind übersetzbar (WCAG 2.4.4, 4.1.2).
- **[verbindlich]** Videos sind als Video erkennbar, nicht nur an einem Abspiel-Symbol (z.B. im Namen: „Video: Rundflug über den See") (WCAG 1.1.1).
- **[verbindlich]** Urheberangaben sind für alle erreichbar, nicht nur als Tooltip beim Darüberfahren (siehe [Bild](bild.md); WCAG 1.3.1, 2.1.1).
- **[verbindlich]** Die Bedienelemente zur Großansicht messen mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8), Symbole darauf (z.B. Vergrößern, Abspielen) haben mindestens 3:1 Kontrast gegen das Bild dahinter (WCAG 1.4.11).
- **[offen]** AAA: Bedienelemente mindestens 44 × 44 CSS-Pixel (WCAG 2.5.5).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar, hat mindestens 3:1 Kontrast gegen die angrenzenden Farben und ist nicht vollständig verdeckt (WCAG 2.4.7, 1.4.11, 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleiben Bildunterschriften und Namen vollständig lesbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Galerie:** Name (sichtbare Überschrift oder eigener Name), Medien in fester Reihenfolge.

**Pro Medium:** die Angaben nach [Bild](bild.md) (Bild in passenden Größen, Alternativtext, optional Bildunterschrift, Urheberangabe); bei Videos zusätzlich die Angaben nach [Video](video.md).

**Übersetzbare Texte:** Namen der Bedienelemente („Großansicht: …", „Video: …"), Positionsangaben.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Überschrift `title/h…`, Bildunterschrift und Urheberangabe nach [Bild](bild.md).

**Farbrollen** (aus `color/map` der Marke): Symbole (Vergrößern, Abspielen) und ihre Fläche, Fokus-Indikator.

**Abstands- und Größenrollen:** Abstand zwischen den Kacheln im Raster, Größe der Symbole.
