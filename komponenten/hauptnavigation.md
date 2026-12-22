---
type: Modulspezifikation
title: Hauptnavigation
description: Einträge zu den wichtigsten Bereichen der Website, bei Bedarf mit Unterpunkten in weiteren Ebenen. Markenneutrale BaseFramework-Baseline.
tags: [komponente, hauptnavigation, navigation, menü, untermenü, barrierefreiheit, baseframework]
timestamp: 2026-12-16T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/hauptnavigation.md` bzw. `design-wiki/komponenten/hauptnavigation.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Diese Baseline beschreibt die Einträge und ihre Ebenen. Der Menü-Knopf, sein Symbol und das Öffnen und Schließen des ganzen Menüs gehören zum [Kopfbereich](kopfbereich.md); das Öffnen und Schließen der Ebenen und die Fälle, die nur die Hauptnavigation betreffen (z.B. Klick auf die freie Fläche des Menüs), regelt diese Baseline. Teaser und Bilder im Menü, Suche und Sprachwahl sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Die Hauptnavigation besteht aus **Einträgen**. Ein Eintrag ist entweder
- ein **Link** zu einer Seite oder
- ein **Knopf**, der seine Unterpunkte öffnet (Untermenü).

**[verbindlich]** Falls ein Eintrag mit Unterpunkten auch eine eigene Seite hat: Sie ist als Link im Untermenü erreichbar (z.B. „Alles zu Wandern"), weil der Knopf nur öffnet und man sonst nicht zur Seite kommt.

**[verbindlich]** Falls eine Ebene die vorige ersetzt: Ein **Zurück-Knopf** führt zur vorigen Ebene, weil man sonst das ganze Menü schließen müsste.

**[optional]** Zusätzlich:
- **weitere Links** unter den Einträgen (z.B. Kontakt, Presse),
- beim Öffnen des Menüs gleich die Ebene zeigen, in der die aktuelle Seite liegt.

**[offen]** Darstellung der Ebenen — Empfehlung: Im geöffneten Menü ersetzt die nächste Ebene die vorige; sind die Einträge im Kopfbereich sichtbar, klappt das Untermenü darunter auf, weil auf schmalen Bildschirmen nur eine Ebene gut Platz hat.

**[offen]** Anzahl der Ebenen — Empfehlung: höchstens drei, weil man sonst leicht die Übersicht verliert.

**[offen]** Kennzeichen für Unterpunkte — Empfehlung: ein Pfeil am Eintrag, weil man so vor dem Klick sieht, dass sich etwas öffnet.

**[offen]** Aktuelle Seite — Empfehlung: Ihr Eintrag und die Einträge darüber sind hervorgehoben, weil Besucher so sehen, wo sie sind.

Zweck: Besucher sehen, was es auf der Website gibt, und kommen schnell in den passenden Bereich.

### Eintrag-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[verbindlich]` | `Link` (führt zu einer Seite) / `Submenu` (öffnet Unterpunkte). |
| `Text` | TEXT | `[verbindlich]` | Beschriftung des Eintrags. |
| `Current` | BOOLEAN | `[offen]` | Eintrag als aktuelle Seite hervorheben — Empfehlung: an (siehe Aufbau). |

### Hauptnavigation-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Level` | VARIANT | `[verbindlich]` | `Top` (erste Ebene) / `Sub` (Untermenü; mit Link zur Übersichtsseite, falls der Eintrag eine eigene Seite hat). |
| `Back` | BOOLEAN | `[verbindlich]` | Zurück-Knopf, nur bei `Sub`; an, wenn die Ebene die vorige ersetzt. |
| `More links` | BOOLEAN | `[optional]` | Weitere Links anzeigen. |

## Interaktionsmodell

- **[verbindlich]** Links verhalten sich nach [Link](link.md), Knöpfe nach [Button](button.md), mit zwei Abweichungen: Der Zurück-Knopf darf nur aus einem Symbol bestehen (zugänglicher Name siehe Barrierefreiheit), und für die Tabulatortaste gilt bei den Einträgen die Regel unten (ein Tab-Halt, Pfeiltasten zwischen den Einträgen), nicht ein Tab-Halt je Eintrag.
- **[verbindlich]** Ein Untermenü öffnet sich per Klick/Tap, Enter und Leertaste (WCAG 2.1.1). Darüberfahren oder der Fokus allein öffnen nichts, weil sich sonst ungewollt etwas öffnet und es Darüberfahren auf Touch-Geräten nicht gibt.
- **[verbindlich]** Falls das Untermenü unter sichtbaren Einträgen aufklappt: Ein Klick/Tap auf denselben Knopf schließt es wieder. Für Klick daneben, nur einen offenen Bereich und Scrollen gelten die Regeln für offene Bereiche im [Kopfbereich](kopfbereich.md).
- **[verbindlich]** Falls das geöffnete Menü die Seite verdeckt: Ein Klick/Tap auf die freie Fläche neben oder unter den Einträgen schließt es, weil Nutzer das wie beim Klick neben einen offenen Bereich erwarten. Der Klick zählt nur, wenn er auf der freien Fläche beginnt und endet. Scrollen und ein Klick zwischen zwei Einträge schließen es nicht.
- **[verbindlich]** Falls eine Ebene die vorige ersetzt: Der Fokus springt beim Öffnen in die neue Ebene und beim Zurückgehen auf den Eintrag, der sie geöffnet hat (WCAG 2.4.3).
- **[verbindlich]** Die Tabulatortaste führt auf genau einen der Einträge, beim ersten Mal auf den ersten, und danach wieder hinaus, weil man so mit einem Tastendruck an allen Einträgen vorbeikommt.
- **[verbindlich]** Zwischen den Einträgen bewegen die Pfeiltasten den Fokus, jeder sichtbare Eintrag ist damit erreichbar (WCAG 2.1.1):
  - Pfeil hoch/runter: voriger/nächster Eintrag, nach dem letzten geht es beim ersten weiter. Pfeil rechts öffnet Unterpunkte, Pfeil links geht eine Ebene zurück.
  - In einer sichtbaren Zeile von Einträgen: Pfeil links/rechts wechselt den Eintrag, Pfeil runter öffnet das Untermenü und geht hinein. Aus dem Untermenü direkt darunter wechselt Pfeil links zum vorigen Eintrag der Zeile, Pfeil rechts bei Einträgen ohne Unterpunkte zum nächsten.
  - Pos1/Ende: erster/letzter Eintrag.
- **[verbindlich]** Öffnet man ein Untermenü mit der Tastatur, springt der Fokus auf dessen ersten Eintrag. Escape schließt nur die aktuelle Ebene, und der Fokus kehrt zum Eintrag zurück, der sie geöffnet hat (WCAG 2.4.3).
- **[optional]** Ein Buchstabe springt zum nächsten Eintrag, der damit beginnt.
- **[verbindlich]** Weitere Links gehören nicht zu den Einträgen (keine Pfeiltasten) und sind einzeln mit der Tabulatortaste erreichbar.
- **[verbindlich]** Falls das geöffnete Menü die Seite verdeckt: Die Tabulatortaste erreicht die Einträge, die weiteren Links, den Schließen-Knopf und alles, was im Kopfbereich bedienbar sichtbar bleibt, und beginnt danach wieder vorn. Die Seite dahinter ist nicht erreichbar (WCAG 2.4.3, 2.4.11).
- **[verbindlich]** Falls das Menü oder Untermenü nur einen Teil der Seite verdeckt: Verlässt man es mit der Tabulatortaste (weitere Links darin gehören dazu), schließt es sich, damit es das nächste Element nicht verdeckt (WCAG 2.4.11).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Die Einträge sind für assistive Technologien als Einträge einer Navigation erkennbar; Zurück-Knopf und Link zur Übersichtsseite gehören dabei wie Einträge zu ihrer Ebene (auch für die Pfeiltasten), und Untermenüs sind ihrem Eintrag zugeordnet (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Jede Ebene ist für assistive Technologien als eigene Gruppe erkennbar, benannt nach dem Eintrag, der sie öffnet. Darin stehen zuerst der Zurück-Knopf (falls vorhanden), dann der Link zur Übersichtsseite (falls vorhanden), dann die Unterpunkte, und alle werden zusammen gezählt, weil man so hört, wie viele Einträge noch folgen.
- **[verbindlich]** Bei Einträgen mit Unterpunkten ist für assistive Technologien erkennbar, ob das Untermenü offen oder geschlossen ist (WCAG 4.1.2). Geschlossene und ersetzte Ebenen sind weder mit der Tastatur noch mit dem Screenreader erreichbar (WCAG 2.4.3).
- **[verbindlich]** Falls die aktuelle Seite hervorgehoben ist: Nicht allein durch Farbe (WCAG 1.4.1), und assistive Technologien erkennen sie ebenfalls (WCAG 1.3.1).
- **[verbindlich]** Der Zurück-Knopf hat einen zugänglichen Namen (z.B. „Zurück"), auch wenn er nur aus einem Symbol besteht (WCAG 4.1.2). Pfeile an den Einträgen werden nicht vorgelesen (WCAG 1.1.1).
- **[verbindlich]** Links und Knöpfe messen mindestens **24 × 24 CSS-Pixel** oder haben entsprechend Abstand zueinander (WCAG 2.5.8).
- **[offen]** AAA: Links und Knöpfe mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste gegen die Fläche des Menüs: Text mindestens 4,5:1, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3); Pfeile und andere nötige Symbole mindestens 3:1 (WCAG 1.4.11).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7), hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11), und der fokussierte Eintrag ist nicht vollständig verdeckt (WCAG 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[offen]** AAA: Falls animiert, entfällt die Animation bei der Systemeinstellung „Bewegung reduzieren" (WCAG 2.3.3).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen brechen lange Einträge um; nichts wird abgeschnitten oder überdeckt, und das Menü scrollt nicht seitlich (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Website (einmal gepflegt, auf allen Seiten gleich):** Einträge mit Beschriftung, Ziel und Unterpunkten in fester Reihenfolge; optional weitere Links (Beschriftung, Ziel). Welche Seite aktuell ist, ergibt sich aus der aufgerufenen Seite.

**Übersetzbare Texte:** Beschriftungen der Einträge und weiteren Links, „Zurück", Text des Links zur Übersichtsseite (z.B. „Alles zu …").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Einträge `copy/default` oder `copy/lg`, weitere Links `copy/default` oder `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Fläche, Text, Symbol, hervorgehobener Eintrag, Trennlinie, Fokus-Indikator.

**Abstands- und Größenrollen:** Innenabstand des Menüs, Höhe eines Eintrags, Abstand zwischen Einträgen, Abstand zu den weiteren Links.

**Icons:** Pfeil für Unterpunkte, Pfeil für Zurück — als Icon-Dateien der Marke.
