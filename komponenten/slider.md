---
type: Modulspezifikation
title: Slider
description: Waagerecht blätterbare Reihe gleichartiger Elemente (z.B. Teaser) mit Vor/Zurück-Steuerung und Positionsanzeige. Markenneutrale BaseFramework-Baseline.
tags: [komponente, slider, karussell, teaser, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/slider.md` bzw. `design-wiki/komponenten/slider.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt die **Reihe und ihr Blättern**. Die Elemente darin folgen ihrem eigenen Modul, z.B. [Teaser](teaser.md). [Mediengalerie](mediengalerie.md) (mehrere Bilder und Videos zu einem Thema), [Lightbox](lightbox.md) (vergrößerte Ansicht über der Seite) und [Hero](hero.md) sind eigene Module; sie können den Slider und das [Bild](bild.md) verwenden, so wie der Slider den Teaser und der Teaser das Bild verwendet. Die Vor/Zurück-Steuerung folgt dem [Button](button.md) und darf nur aus einem Symbol bestehen (Name siehe Barrierefreiheit), der Link „Alle anzeigen" dem [Link](link.md).

## Aufbau / Funktion

**[verbindlich]** Ein Slider zeigt eine **endliche Reihe gleichartiger Elemente** nebeneinander, von denen nicht alle gleichzeitig Platz haben, und hat eine **Vor/Zurück-Steuerung** und eine **Positionsanzeige** (Punkte oder Zähler, z.B. „2 von 6").

**[optional]** Zusätzlich:
- eine **Überschrift** und ein kurzer Text über oder neben der Reihe,
- ein Link **„Alle anzeigen"** zur vollständigen Übersicht.

Automatisches Weiterblättern ist nicht Teil der Basis (siehe Falls-Regel im Interaktionsmodell).

**[verbindlich]** Bilder und Videos in den Elementen behalten im Slider ihre **KI-Kennzeichnung** nach [Bild](bild.md) bzw. [Video](video.md), falls sie eine brauchen — auch angeschnittene Elemente; sie lässt sich im Slider nicht abschalten (EU AI Act, Art. 50). Die **Urheberangabe** erscheint, wenn das Medium eine hat und der Slider sie zeigt. Beide werden beim Blättern nicht verdeckt; öffnen sie ihren Text per Klick, sind sie auch per Tastatur erreichbar (WCAG 2.1.1, 2.4.11).

**[offen]** Urheberangabe im Modul anzeigen — Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; die Entscheidung gilt für das ganze Modul (siehe [Bild](bild.md)).

**[verbindlich]** Passen alle Elemente auf einmal in den Platz, entfallen Steuerung und Positionsanzeige, weil es nichts zu blättern gibt.

**[verbindlich]** Gibt es nur ein Element, steht es ohne Slider da: keine Steuerung, keine Positionsanzeige und keine Ansage als Bereich zum Blättern, weil es nichts zu blättern gibt. Gibt es kein Element, entfällt das Modul samt Überschrift, statt einen leeren Bereich zu zeigen.

**[verbindlich]** Die Reihenfolge, in der assistive Technologien die Elemente lesen, entspricht der sichtbaren Reihenfolge (WCAG 1.3.2).

**[offen]** Anzahl der sichtbaren Elemente — Empfehlung: Sie richtet sich nach der Breite des Platzes, nicht nach der Bildschirmbreite (schmal: eins, breiter: mehrere), weil derselbe Slider in unterschiedlich breiten Bereichen steht.

**[offen]** Angeschnittenes nächstes Element — Empfehlung: Das nächste Element ist am Rand angeschnitten sichtbar, weil Nutzer so erkennen, dass es weitergeht.

**[verbindlich]** Falls angeschnittene Elemente abgeblendet werden: Ein Element hat volle Deckkraft, sobald es ganz sichtbar ist oder den Fokus erhält, weil abgeblendeter Text sonst zu wenig Kontrast hat (WCAG 1.4.3, 2.4.7).

**[offen]** Höhe der Elemente — Empfehlung: Alle Elemente einer Reihe sind gleich hoch, das höchste gibt die Höhe vor; ein Button am Ende steht in allen Elementen auf derselben Linie, weil die Reihe sonst unruhig wirkt.

**[verbindlich]** Die Elemente haben keine feste Höhe, weil vergrößerter Text sonst abgeschnitten würde (WCAG 1.4.4).

**[offen]** Ende der Reihe — Empfehlung: Die Reihe endet und die Steuerung zeigt am Ende, dass es nicht weitergeht (wie in der [Lightbox](lightbox.md)), weil Nutzer so merken, dass sie alle Elemente gesehen haben. Alternativ blättert der Slider ab drei Elementen vom letzten wieder zum ersten; die Elemente werden dafür nicht verdoppelt.

**[offen]** Art der Positionsanzeige — Empfehlung: Punkte nur bei wenigen Elementen (etwa bis 6), sonst ein Zähler, weil Punkte bei vielen Elementen zu klein und zu breit werden und anklickbare Punkte jeweils ein eigener Halt in der Tab-Reihenfolge sind.

**[verbindlich]** Ein Klick blättert um alle ganz sichtbaren Elemente, weil man bei vielen Elementen sonst sehr oft klicken muss; beim Wischen entscheidet die Geste.

Zweck: mehrere gleichartige Inhalte auf wenig Platz anbieten, ohne die Seite zu verlängern.

### Slider-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Heading` | BOOLEAN | `[optional]` | Überschrift (und Text) anzeigen. |
| `Show all` | BOOLEAN | `[optional]` | Link „Alle anzeigen" anzeigen. |
| `Position` | VARIANT | `[verbindlich]` | Punkte / Zähler — welche Art, legt das Projekt fest (`[offen]`); Empfehlung: Punkte bis etwa sechs Elemente, sonst Zähler (Begründung siehe Aufbau). |
| `Peek` | VARIANT | `[offen]` | `true` / `false` — nächstes Element angeschnitten zeigen — Empfehlung: `true`, weil man so sieht, dass es weitergeht. |

Die Elemente sind keine Property: Sie sind Instanzen ihres eigenen Moduls (z.B. Teaser), der Designer tauscht oder ergänzt sie direkt in der Reihe.

## Interaktionsmodell

- **[verbindlich]** Geblättert wird mit der Vor/Zurück-Steuerung (Klick/Tap, Enter, Leertaste) und mit Wischen bzw. waagerechtem Scrollen (WCAG 2.1.1). Wischen am Ende der Reihe scrollt nicht die Seite und löst nicht die Zurück-Geste des Browsers aus, weil Nutzer sonst ungewollt die Seite verlassen.
- **[verbindlich]** Wischen und Ziehen sind nie der einzige Weg: Alles geht auch mit einfachem Klick/Tap auf die Steuerung; sie bleibt deshalb auch auf kleinen Bildschirmen sichtbar (WCAG 2.5.1, 2.5.7).
- **[verbindlich]** Die Elemente bleiben einzeln erreichbar wie außerhalb des Sliders (z.B. ein Teaser = ein Tab-Halt). Erhält ein Element außerhalb des sichtbaren Bereichs den Fokus, blättert der Slider so weit, dass es sichtbar ist (WCAG 2.4.7, 2.4.11).
- **[verbindlich]** Nicht sichtbare Elemente bleiben für Tastatur und assistive Technologien erreichbar, statt ausgeblendet zu werden, weil Screenreader-Nutzer sonst nur die gerade sichtbaren Elemente finden.
- **[verbindlich]** Vor/Zurück steht in der Tab-Reihenfolge vor den Elementen, auch wenn die Steuerung sichtbar darunter steht — abweichend vom Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (in der Regel sichtbare Reihenfolge), weil Tastatur-Nutzer so blättern können, ohne erst durch alle Elemente zu springen; WCAG 2.4.3 bleibt erfüllt.
- **[verbindlich]** Falls die Reihe endet: Wird ein Bedienelement deaktiviert, während es den Fokus hat, wandert der Fokus auf das andere Bedienelement (WCAG 2.4.3).
- **[verbindlich]** Falls eine Positionsanzeige mit Punkten eingesetzt wird und die Punkte anklickbar sind: Jeder Punkt springt zu seinem Element und hat einen zugänglichen Namen, der das Element und seine Position nennt (WCAG 2.1.1, 4.1.2).
- **[offen]** Bauart der anklickbaren Punkte — Empfehlung: je ein Bedienelement nach [Button](button.md), nur aus einem Symbol, oder die Punkte des Browsers, weil beide per Tastatur erreichbar und benannt sind.
- **[verbindlich]** Falls automatisch weitergeblättert wird: Es gibt ein sichtbares Bedienelement zum Anhalten und wieder Starten (WCAG 2.2.2), und das Blättern hält an, solange Fokus oder Mauszeiger im Slider sind, weil man sonst nicht in Ruhe lesen oder bedienen kann. Hat der Nutzer ihn angehalten, startet er nicht wieder von selbst, weil sein Anhalten sonst wirkungslos wäre. Bei „Bewegung reduzieren" startet er im Stillstand.
- **[verbindlich]** Bei „Bewegung reduzieren" springt der Slider ohne Animation zum Ziel (siehe Standard [Barrierefreiheit](../standards/barrierefreiheit.md)).

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der Slider ist für assistive Technologien als zusammengehöriger Bereich zum Blättern mit einem Namen erkennbar — seiner Überschrift oder, ohne sichtbare Überschrift, einem eigenen Namen (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Jedes Element ist mit seiner Position in der Reihe erkennbar (z.B. „2 von 6"), weil man so hört, wie viele Elemente es gibt und wo man ist.
- **[verbindlich]** Die Bedienelemente der Steuerung haben einen Namen, der Richtung und Inhalt nennt (z.B. „Nächste Teaser", „Vorherige Teaser") — nicht nur ein Pfeil-Symbol (WCAG 1.1.1, 2.4.6, 4.1.2).
- **[verbindlich]** Nach dem Blättern wird die neue Position angesagt, ohne die Nutzer zu unterbrechen (WCAG 4.1.3) — auch nach Wischen oder Scrollen, aber erst wenn die Bewegung steht und nicht beim Laden der Seite, weil Ansagen sonst während des Wischens oder beim Seitenstart stören. Automatisches Weiterblättern wird nicht angesagt, weil es Screenreader-Nutzer ständig unterbrechen würde.
- **[verbindlich]** Bei der Positionsanzeige ist das aktive Element nicht allein an der Farbe erkennbar (z.B. zusätzlich Größe oder Form) (WCAG 1.4.1); ein Zähler ist als Text vorhanden.
- **[verbindlich]** Jedes Bedienelement (Vor/Zurück, Punkte, Anhalten) misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[verbindlich]** Was ein Bedienelement erkennbar macht, hat mindestens 3:1 Kontrast gegen die angrenzenden Farben — z.B. der Pfeil, bei der Positionsanzeige die Punkte. Eine Fläche hinter dem Pfeil braucht das nicht, wenn der Pfeil das Bedienelement allein erkennbar macht (WCAG 1.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleibt alles vollständig lesbar; die Seite selbst scrollt nicht waagerecht (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Slider:** Name — Pflicht, auch ohne sichtbare Überschrift: Ist eine Überschrift da, ist sie der Name; sonst wird ein eigener Name gepflegt (z.B. „Veranstaltungen"); Elemente; optional Überschrift und Text, Ziel des Links „Alle anzeigen".

**Übersetzbare Texte:** Namen der Bedienelemente, Positionsangabe („2 von 6"), Ansage nach dem Blättern.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Überschrift `title/h…`, Text `copy/default`, Zähler `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Bedienelemente (Fläche, Symbol, optional Rahmen) mit deaktiviertem Zustand, Punkte (inaktiv, aktiv), Zähler, Fokus-Indikator, optional Abdeckung des angeschnittenen Elements.

**Abstands- und Größenrollen:** Abstand zwischen den Elementen, Abstand Reihe–Steuerung, Größe der Bedienelemente und Punkte, Breite des angeschnittenen Bereichs.
