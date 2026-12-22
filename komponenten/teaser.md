---
type: Modulspezifikation
title: Teaser
description: Einzelne Karte, die auf ein Ziel verweist — Überschrift, optional Bild, Dachzeile, Text und Metaangaben; die Karte oder ihr Button bzw. Link führt zum Ziel. Markenneutrale BaseFramework-Baseline, Grundlage für Listen, Raster und den Slider.
tags: [komponente, teaser, karte, link, bild, barrierefreiheit, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/teaser.md` bzw. `design-wiki/komponenten/teaser.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt **einen** Teaser. Mehrere Teaser nebeneinander (Liste, Raster) sind kein eigenes Modul, sondern diese Teaser im Raster der Seite; im [Slider](slider.md) blättert ein eigenes Modul durch diese Teaser. Großer Teaser mit Text auf dem Bild (z.B. Hero, Bühne) ist ein eigenes Modul. Inhaltstyp-spezifische Angaben (z.B. Tourdaten, Bewertung, Öffnungsstatus, Preis) sind Projekt-Erweiterungen über die Metaangaben. Das Bild folgt der Spezifikation [Bild](bild.md), der „Mehr erfahren"-Button dem [Button](button.md) — bei klickbarer Karte in der Variante `Fake` (siehe Klickfläche).

## Aufbau / Funktion

**[verbindlich]** Ein Teaser hat eine **Überschrift** und führt zu genau **einem Hauptziel** (z.B. Artikel, Veranstaltung, Angebot).

**[optional]** Zusätzlich:
- ein **Bild** (nach [Bild](bild.md)),
- eine **Dachzeile** über der Überschrift (z.B. Kategorie),
- ein kurzer **Text**,
- **Metaangaben** (z.B. Datum, Ort, Dauer),
- ein **Hinweis** auf dem Bild oder am Text (z.B. „Neu", „Ausgebucht"),
- ein **Button** bzw. **Link** (z.B. „Mehr erfahren") — als `Fake` oder als echtes Bedienelement, siehe Klickfläche,
- **weitere eigenständige Aktionen** (z.B. Merken, zweiter Link, ©- und KI-Zeichen auf dem Bild) — siehe Interaktionsmodell.

**[offen]** Klickfläche — die **ganze Karte** (Button bzw. Link als `Fake`) oder **nur der Button bzw. Link** (echtes Bedienelement nach [Button](button.md) bzw. [Link](link.md)). Empfehlung: die ganze Karte, weil sie als ein Ganzes wahrgenommen wird (wie bei den normalen Teasern in allen drei Beispielprojekten).

**[verbindlich]** Die Reihenfolge, in der assistive Technologien den Teaser lesen, entspricht der sichtbaren Reihenfolge (WCAG 1.3.2). Steht das Bild sichtbar über der Überschrift, steht es auch im Inhalt davor.

**[offen]** Anordnung — Bild oben oder Bild neben dem Text. Empfehlung: Der Teaser richtet sich nach der Breite seines Platzes, nicht nach der Bildschirmbreite (schmal: Bild oben; breit: Bild daneben), weil derselbe Teaser in einer Spalte, im Raster und im Slider unterschiedlich viel Platz hat.

**[offen]** Seitenverhältnis und Zuschnitt des Bilds — Empfehlung: ein festes Format für alle Teaser einer Reihe, weil sie nebeneinander sonst unruhig wirken (siehe [Bild](bild.md)).

**[offen]** Platzhalter, wenn ein Inhalt kein Bild hat — Empfehlung: Steht der Teaser neben Teasern mit Bild (Liste, Raster, Slider), zeigt er an der Stelle des Bilds einen Platzhalter im gleichen Seitenverhältnis (z.B. Markenfläche, Logo oder Symbol des Inhaltstyps), weil die Karten sonst unterschiedlich hoch werden und die Reihe unruhig wirkt. Steht er allein, kann das Bild einfach entfallen.

**[verbindlich]** Falls ein Platzhalter gezeigt wird: Er ist als Gestaltung gekennzeichnet und wird von assistiven Technologien nicht vorgelesen, weil er keine Information trägt (WCAG 1.1.1).

**[offen]** Kürzen auf eine feste Zeilenzahl — Text und Überschrift dürfen gekürzt werden. Empfehlung: die Überschrift möglichst nicht kürzen, weil sie das Ziel benennt; wenn doch, nicht unter zwei bis drei Zeilen.

**[verbindlich]** Falls gekürzt wird: Die Kürzung ist sichtbar (z.B. durch „…"); assistive Technologien lesen trotzdem den vollständigen Titel und Text vor — gekürzt wird nur die Anzeige, nicht der Inhalt (WCAG 1.3.1, 2.4.4). Der vollständige Inhalt ist am Ziel erreichbar, weil der Teaser nur darauf hinführt.

**[verbindlich]** Das Bild im Teaser behält seine **KI-Kennzeichnung** nach [Bild](bild.md), falls es eine braucht; sie lässt sich im Teaser nicht abschalten (EU AI Act, Art. 50). Die **Urheberangabe** erscheint, wenn das Bild eine hat und der Teaser sie zeigt.

**[offen]** Urheberangabe im Modul anzeigen — Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; die Entscheidung gilt für das ganze Modul (siehe [Bild](bild.md)).

**[verbindlich]** Falls der Inhalt eines Teasers bezahlt oder gesponsert ist (Werbung, Partnerinhalt): Der Teaser ist sichtbar als **„Anzeige"** gekennzeichnet, z.B. als Hinweis, auch für assistive Technologien (EU-Richtlinie 2000/31/EG, Art. 6 lit. a; bei Inhalten, die wie eigene Beiträge wirken, zusätzlich Richtlinie 2005/29/EG, Anhang I Nr. 11). Ob ein Inhalt bezahlt ist, entscheidet das Projekt.

**[optional]** Fläche, Rahmen oder Schatten um den Teaser; abgerundete Ecken.

Zweck: Neugier wecken und mit einem Klick zum vollständigen Inhalt führen.

### Teaser-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Layout` | VARIANT | `[offen]` | Bild oben / Bild daneben — welche Werte es gibt, legt das Projekt fest; Empfehlung siehe Aufbau (nach der Breite des Platzes). |
| `Image` | BOOLEAN | `[optional]` | Bild anzeigen (Instanz des Moduls Bild). |
| `Roofline` | BOOLEAN | `[optional]` | Dachzeile anzeigen. |
| `Roofline text` | TEXT | `[optional]` | Text der Dachzeile. |
| `Title` | TEXT | `[verbindlich]` | Überschrift. |
| `Text` | BOOLEAN | `[optional]` | Text anzeigen. |
| `Teaser text` | TEXT | `[optional]` | Inhalt des Texts. |
| `Meta` | BOOLEAN | `[optional]` | Metaangaben anzeigen. |
| `Button` | BOOLEAN | `[optional]` | Button bzw. Link anzeigen — `Type` = `Fake`, wenn die ganze Karte klickbar ist, sonst ein echter Typ (siehe Klickfläche). |

Die Beschriftung des Buttons ist keine eigene Property: Die Button-Instanz im Teaser ist freigegeben, der Designer ändert den Text direkt dort.

Urheberangabe (`Copyright`) und KI-Kennzeichnung (`AI label`) sind keine eigenen Teaser-Properties: Die Bild-Instanz im Teaser ist freigegeben, der Designer stellt beide dort ein (`Aus` / `Zu` / `Offen`).

Die Stufe der Überschrift in der Gliederung ist keine Figma-Property — sie hängt von der Seite ab, auf der der Teaser steht (siehe Barrierefreiheit).

## Interaktionsmodell

- **[verbindlich]** Falls die ganze Karte klickbar ist: Klick/Tap auf eine beliebige Stelle des Teasers führt zum Hauptziel — weil die Karte als ein Ganzes wahrgenommen wird. Ausgenommen sind weitere eigenständige Aktionen (siehe unten).
- **[verbindlich]** Das Hauptziel ist **ein** Halt in der Tab-Reihenfolge; Enter führt zum Ziel (WCAG 2.1.1, 2.4.3). Bild, Überschrift und Button sind keine eigenen Halte zum selben Ziel.
- **[verbindlich]** Das Hauptziel verhält sich wie ein Link nach [Link](link.md): Es lässt sich z.B. in einem neuen Tab öffnen und seine Adresse kopieren — weil Nutzer das bei jeder Karte erwarten.
- **[verbindlich]** Falls die ganze Karte klickbar ist: Der Button bzw. Link ist `Fake`, hat kein eigenes Verhalten; ein Klick darauf wirkt wie ein Klick auf den Teaser (siehe [Button](button.md)).
- **[verbindlich]** Falls nur der Button bzw. Link klickbar ist: Er ist vorhanden und ist das Hauptziel; der Rest der Karte (Bild, Überschrift, Text) ist nicht klickbar.
- **[verbindlich]** Falls weitere eigenständige Aktionen eingesetzt werden: Jede ist ein eigenes Bedienelement nach [Button](button.md) bzw. [Link](link.md) (©- und KI-Zeichen nach [Bild](bild.md)) mit eigenem Tab-Halt; ein Klick darauf löst nur diese Aktion aus, nicht das Hauptziel.
- **[verbindlich]** Der Fokus allein löst nichts aus (WCAG 3.2.1).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Der zugängliche Name des Hauptziels enthält die Überschrift (z.B. nur die Überschrift oder „Mehr erfahren zu: …") — ein allgemeiner Text wie „Mehr erfahren" allein reicht nicht (WCAG 2.4.4, 2.5.3). Falls nur der Button bzw. Link klickbar ist: Sein Name enthält die sichtbare Beschriftung und die Überschrift (z.B. „Mehr erfahren: Rundweg über den Höhenrücken").
- **[verbindlich]** Die Überschrift ist für assistive Technologien als Überschrift erkennbar. Ihre Stufe richtet sich nach der Gliederung der Seite (eine Stufe unter der Überschrift des umgebenden Bereichs), unabhängig von ihrer Optik (WCAG 1.3.1; siehe [Typografie-Rollen](../standards/typografie.md)).
- **[offen]** Teaser als abgeschlossener Inhalt — Empfehlung: Der Teaser ist für assistive Technologien als in sich abgeschlossener Inhalt erkennbar, weil Screenreader-Nutzer so von Teaser zu Teaser springen können.
- **[offen]** Bild im Teaser — Empfehlung: als Gestaltung kennzeichnen, wenn es nur illustriert, was die Überschrift sagt, weil der Alternativtext sonst die Überschrift wiederholt; zeigt es mehr, gilt der Alternativtext nach [Bild](bild.md).
- **[verbindlich]** Dachzeile, Metaangaben und Hinweise sind als Text vorhanden und nicht allein an Farbe oder einem Symbol erkennbar (WCAG 1.1.1, 1.4.1).
- **[verbindlich]** Überschrift und Text werden bei Platzmangel umbrochen, nicht mitten im Wort oder ohne Kennzeichnung abgeschnitten; für das Kürzen auf eine feste Zeilenzahl siehe Aufbau / Funktion (WCAG 1.4.4, 1.4.10).
- **[verbindlich]** Kontraste: alle Texte mindestens 4,5:1 gegen ihre Fläche, großer Text (siehe Typografie-Rollen) mindestens 3:1 — auch Hinweise auf dem Bild (WCAG 1.4.3).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[offen]** Fokus bei ganz klickbarer Karte — Empfehlung: Der Fokus-Indikator umschließt den ganzen Teaser, weil so erkennbar ist, dass die ganze Karte das Ziel ist.
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[verbindlich]** Erhält der Teaser den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Teaser und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Falls weitere eigenständige Aktionen eingesetzt werden: Jede misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8) und hat einen Namen, der sagt, worauf sie sich bezieht (z.B. „Wanderung am See merken") (WCAG 2.4.4, 4.1.2).
- **[offen]** AAA: Weitere Aktionen messen mindestens 44 × 44 CSS-Pixel (WCAG 2.5.5).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleibt alles vollständig lesbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Teaser:** Überschrift, Hauptziel (Adresse); optional Bild (mit den Angaben nach [Bild](bild.md)), Dachzeile, Text, Metaangaben, Hinweis, Button-Beschriftung, weitere Aktionen.

**Übersetzbare Texte:** Kennzeichnung „Anzeige", Beschriftung von Button bzw. Link (z.B. „Mehr erfahren") und ihr zusätzlicher Kontext.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): entweder die allgemeinen Rollen (Dachzeile `title/roofline`, Überschrift `title/h…`, Text `copy/default` oder `copy/sm`, Metaangaben und Hinweis `copy/sm`) oder eigene Rollen der Modul-Familie `teaser/…` (z.B. `teaser/roofline`, `teaser/title`, `teaser/text`, `teaser/sm`), wenn der Teaser anders aussehen soll als der Fließtext.

**Farbrollen** (aus `color/map` der Marke): Fläche, optional Rahmen, Überschrift, Text, Metaangaben, Hinweis (Text und Fläche), Fokus-Indikator, optional Platzhalterfläche für fehlende Bilder.

**Abstands- und Größenrollen:** Innenabstand, Abstand Bild–Text, Abstände zwischen Dachzeile, Überschrift, Text, Metaangaben und Button, optional Eckenradius.
