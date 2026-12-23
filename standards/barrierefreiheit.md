---
type: Standard
title: Barrierefreiheit
description: Gemeinsame Anforderungen an die Barrierefreiheit aller Modulspezifikationen (Tastatur, Fokus, Namen, Kontrast, Größe, Vergrößerung, Bewegung) — Grundlage, auf die die Module verweisen und von der sie nur begründet abweichen.
tags: [standard, barrierefreiheit, wcag, tastatur, fokus, kontrast, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **Systemweiter Standard** — gilt für jedes Projekt, das das BaseFramework einbindet, und für jede Modulspezifikation, ob Baseline oder projektspezifischer Override. Er beschreibt die *Anforderung*, nicht das Markup: Welches Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (siehe [Statusmarkierungen](statusmarkierungen.md)). Wie ein Projekt sie technisch umsetzt und prüft, steht in dessen Frontend Wiki (`frontend-wiki/barrierefreiheit.md`).

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](statusmarkierungen.md).

## Niveau und Verhältnis zu den Modulen

**[verbindlich]** Maßstab ist **WCAG 2.2, Niveau AA**. Alle AA-Anforderungen sind verbindlich, weil sich die EU-Vorgaben zur Barrierefreiheit (Richtlinien (EU) 2016/2102 und (EU) 2019/882) über die Norm EN 301 549 an WCAG AA orientieren.

**[offen]** Die zusätzlichen Anforderungen nach **AAA** — Empfehlung: dort umsetzen, wo sie ohne Einschränkung der Gestaltung möglich sind (z.B. größere Zielflächen), weil sie vielen Nutzern helfen. Ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

**[verbindlich]** Die Regeln dieses Standards gelten für jedes Modul, auch wenn das Modul sie nicht wiederholt. Ein Modul nennt nur, was für es zusätzlich gilt oder wie eine Regel bei ihm konkret aussieht (z.B. welche Teile bedienbar sind).

**[verbindlich]** Weicht ein Modul ab oder ist es strenger als WCAG, steht das im Modul mit einem „weil", weil die Umsetzungsebene sonst nicht erkennt, ob die Abweichung gewollt ist.

## Tastatur

- **[verbindlich]** Alles, was man mit Maus oder Finger bedienen kann, ist auch per Tastatur bedienbar (WCAG 2.1.1).
- **[verbindlich]** Der Fokus kann jedes Element per Tastatur auch wieder verlassen (WCAG 2.1.2).
- **[verbindlich]** Die Reihenfolge, in der der Tastaturfokus wandert, folgt dem Sinn (WCAG 2.4.3) und in der Regel der sichtbaren Reihenfolge, weil Sehende den Fokus sonst suchen.
- **[verbindlich]** Erhält ein Element den Fokus, löst das allein keine Aktion aus und öffnet nichts, außer um das fokussierte Element sichtbar zu machen oder Bewegung anzuhalten, weil Tastatur-Nutzer sonst beim Durchgehen ungewollt etwas auslösen (geht über WCAG 3.2.1 hinaus). Pfeiltasten, die in einer Gruppe zugleich auswählen (z.B. Radiobutton, Reiter), gelten als Bedienung, nicht als Fokus allein.
- **[verbindlich]** Mit Maus oder Finger löst ein eigenes Bedienelement erst beim Loslassen aus (die Standard-Bedienung des Browsers bleibt, z.B. Auswahlliste öffnet beim Drücken), weil man so durch Wegziehen noch abbrechen kann (geht über WCAG 2.5.2 hinaus, das auch Rückgängigmachen erlaubt).
- **[verbindlich]** Was sich nur durch Ziehen bedienen lässt, hat auch einen Weg ohne Ziehen (WCAG 2.5.7).
- **[verbindlich]** Schließt man einen Bereich über der Seite per Knopf oder Escape, kehrt der Fokus zum Element zurück, das ihn geöffnet hat, weil man sonst die Stelle verliert.
- **[verbindlich]** Verschwindet durch eine Aktion das Element, das den Fokus hat (z.B. ein Abspiel-Knopf oder ein gelöschter Eintrag), geht der Fokus auf das, was an seine Stelle tritt, sonst auf ein passendes Element in der Nähe, weil er sonst an den Anfang der Seite springt (WCAG 2.4.3).
- **[verbindlich]** Liegt ein offener Bereich in einem anderen (z.B. Sprachliste im Menü, Kalender im Dialog), bleibt der äußere offen, und Escape schließt zuerst nur den inneren, weil sonst beides auf einmal zugeht.
- **[verbindlich]** Sperrt der Bereich die Seite (z.B. Dialog, Lightbox, ein Menü, das die Seite ganz verdeckt), bleibt der Fokus darin, bis er geschlossen wird. Die Seite dahinter scrollt nicht, und „Zurück“ auf Mobilgeräten schließt nur den Bereich, weil Nutzer sonst die Stelle auf der Seite verlieren.
- **[verbindlich]** Sperrt er die Seite nicht (z.B. Untermenü, Suchfeld, Sprachliste), schließt er sich, sobald der Fokus ihn verlässt, weil er sonst Inhalte verdeckt. Der Fokus bleibt, wo er hingegangen ist.
- **[verbindlich]** Verborgene Inhalte (z.B. geschlossene Bereiche, Menüs, nicht ausgewählte Reiter) sind weder per Tastatur noch für assistive Technologien erreichbar (WCAG 2.4.3). Inhalte, die nur aus dem sichtbaren Ausschnitt gescrollt sind (z.B. im Slider), gelten nicht als verborgen.
- **[verbindlich]** Erscheint beim Darüberfahren ein zusätzlicher Inhalt, lässt er sich ohne Wegbewegen schließen, man kann mit der Maus darauf fahren, und er bleibt stehen, bis man ihn verlässt oder schließt (WCAG 1.4.13).

## Fokus

- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[verbindlich]** Erhält ein Element den Fokus, ist es nicht vollständig von anderen Inhalten verdeckt (z.B. stehender Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens so groß wie ein 2 CSS-Pixel starker Rahmen um das Element und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13) — Empfehlung: umsetzen, weil der Fokus so auf jedem Hintergrund gut zu sehen ist.
- **[offen]** AAA: Das fokussierte Element ist überhaupt nicht verdeckt (WCAG 2.4.12) — Empfehlung: umsetzen, wo der Kopfbereich steht, weil Nutzer sonst Teile des Elements nicht sehen.

## Namen, Rollen und Zustände

- **[verbindlich]** Jedes Bedienelement hat einen zugänglichen Namen, und assistive Technologien erkennen, was es ist (z.B. Link, Schaltfläche) (WCAG 4.1.2).
- **[verbindlich]** Ist ein Text sichtbar, kommt er unverändert im zugänglichen Namen vor (WCAG 2.5.3).
- **[verbindlich]** Besteht ein Element nur aus einem Symbol oder Bild, hat es einen Namen, der den Zweck nennt (WCAG 1.1.1, 4.1.2). Ein Symbol neben einem Text ist reine Gestaltung und wird nicht vorgelesen (WCAG 1.1.1).
- **[verbindlich]** Zustände (z.B. ausgewählt, geöffnet, aktuell, deaktiviert) sind für assistive Technologien erkennbar und bleiben synchron zur Anzeige (WCAG 4.1.2).
- **[verbindlich]** Zusammenhänge, die man sieht (z.B. Überschrift und Inhalt, Beschriftung und Feld), sind auch für assistive Technologien erkennbar (WCAG 1.3.1).
- **[verbindlich]** Ändert sich etwas ohne neue Seite (z.B. Trefferanzahl, Fehlermeldung), wird es assistiven Technologien mitgeteilt, auch wenn der Fokus nicht dorthin wechselt (WCAG 4.1.3).
- **[verbindlich]** Wird ein Formular mit Fehlern abgeschickt, springt der Fokus auf das erste fehlerhafte Feld und die Zahl der Fehler wird mitgeteilt, weil Nutzer sonst nicht merken, dass und wo das Absenden gescheitert ist (WCAG 3.3.1, 4.1.3). Beim Verlassen eines einzelnen Felds bleibt der Fokus, wo er ist.

## Kontrast und Farbe

- **[verbindlich]** Text mindestens 4,5:1 gegen seine Fläche, großer Text (ab 24 CSS-Pixel, fett ab 18,66 CSS-Pixel) mindestens 3:1 (WCAG 1.4.3).
- **[verbindlich]** Rahmen von Bedienelementen, Symbole, die Informationen tragen, und Kennzeichnungen von Zuständen mindestens 3:1 gegen die angrenzenden Farben (WCAG 1.4.11).
- **[verbindlich]** Information steckt nie allein in der Farbe (z.B. ausgewählter Reiter, Fehler), sondern zusätzlich in Form, Text oder Symbol (WCAG 1.4.1).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6) — Empfehlung: für Fließtext umsetzen, weil er am meisten gelesen wird.

## Größe

- **[verbindlich]** Die bedienbare Fläche jedes Bedienelements ist mindestens **24 × 24 CSS-Pixel** groß. Ist sie kleiner, passt um ihre Mitte ein Kreis mit 24 CSS-Pixel Durchmesser, der kein anderes Ziel und keinen Kreis eines anderen kleinen Ziels berührt (WCAG 2.5.8). Ausgenommen sind Links im Fließtext.
- **[offen]** AAA: mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5) — Empfehlung: umsetzen, weil sich so auch mit dem Finger sicher treffen lässt.

## Vergrößern und Umbruch

- **[verbindlich]** Bei 200 % Textvergrößerung bleibt alles lesbar und bedienbar (WCAG 1.4.4).
- **[verbindlich]** Bei 320 CSS-Pixel Breite muss man nicht seitlich scrollen, um Text zu lesen; Ausnahmen sind nur Inhalte, die zwei Richtungen brauchen (z.B. Datentabellen, Karten) (WCAG 1.4.10).
- **[verbindlich]** Alles funktioniert im Hoch- und im Querformat, außer eine Ausrichtung ist unbedingt nötig (WCAG 1.3.4).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).
- **[verbindlich]** Text bricht um, statt abgeschnitten zu werden, außer ein Modul erlaubt das Kürzen ausdrücklich und der volle Text bleibt erreichbar, weil sonst Inhalt verloren geht.

## Bewegung und Zeit

- **[verbindlich]** Bewegt sich etwas von selbst länger als fünf Sekunden (z.B. Laufband, Slider, Video), lässt es sich anhalten (WCAG 2.2.2).
- **[verbindlich]** Nichts schließt oder verschwindet nach Ablauf einer Zeit, ohne dass Nutzer die Zeit verlängern oder abschalten können (WCAG 2.2.1).
- **[verbindlich]** Nichts blitzt öfter als dreimal pro Sekunde, außer die Blitze bleiben unter den Schwellen für allgemeine und rote Blitze (WCAG 2.3.1).
- **[verbindlich]** Bei der Systemeinstellung „Bewegung reduzieren" entfallen Animationen und sanftes Scrollen; das Element erreicht trotzdem seinen Endzustand, weil Bewegung manchen Menschen Schwindel verursacht und Inhalte sonst unsichtbar bleiben (geht über WCAG 2.2 AA hinaus). Module, die das genauer regeln (z.B. Laufband), gehen vor.

## Seite und Sprache

- **[verbindlich]** Die Sprache der Seite und Textstellen in anderer Sprache sind für assistive Technologien erkennbar (WCAG 3.1.1, 3.1.2).
- **[verbindlich]** Wiederkehrende Bereiche (z.B. Kopfbereich, Navigation, Fußbereich) stehen auf allen Seiten in derselben Reihenfolge (WCAG 3.2.3) und gleiche Funktionen heißen überall gleich (WCAG 3.2.4).
