---
type: Modulspezifikation
title: Video
description: Einzelnes Video mit Vorschaubild, Abspiel-Knopf, optionaler Bildunterschrift und Urheberangabe in wählbarem Format — markenneutrale BaseFramework-Baseline, Grundlage aller Module mit Video.
tags: [komponente, video, medien, untertitel, bildunterschrift, urheberangabe, barrierefreiheit, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/video.md` bzw. `design-wiki/komponenten/video.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt ein einzelnes Video. Vorschaubild, Bildunterschrift und Urheberangabe folgen dem [Bild](bild.md). Mediengalerie, Slider, [Lightbox](lightbox.md) und Hero sind eigene Module, die das Video verwenden können. Dieses Modul regelt das Abspielen an Ort und Stelle; öffnet sich das Video groß über der Seite, regelt die [Lightbox](lightbox.md) das Fenster, das Video darin folgt weiter diesem Modul. Reine Tonaufnahmen (Audio, Podcast) sind kein Video.

## Aufbau / Funktion

**[verbindlich]** Ein Video hat ein **Vorschaubild**, das vor dem Abspielen zu sehen ist, und einen **Abspiel-Knopf** (startet es von selbst und läuft länger als fünf Sekunden: einen Knopf zum **Anhalten**, siehe Interaktionsmodell); während ein angeklicktes Video läuft, gibt es Bedienelemente mindestens zum **Abspielen/Anhalten**, für den **Ton**, falls das Video Ton hat, und für die **Untertitel**, falls vorhanden.

**[offen]** Eigene Bedienleiste statt der des Browsers oder Anbieters — Empfehlung: die vorhandene nutzen, weil sie meist schon per Tastatur bedienbar und benannt ist und nicht gestaltet werden muss; die Regeln unter Barrierefreiheit (Namen, Zustand, Größe, Kontrast, Tastatur) gelten für jede Bedienleiste, auch für die vorhandene; ob sie sie erfüllt, prüft das Projekt.

**[optional]** Eine **Bildunterschrift** und eine **Urheberangabe** nach [Bild](bild.md).

**[verbindlich]** Falls das Video ganz oder teilweise mit KI erzeugt oder verändert wurde und gekennzeichnet werden muss: **KI-Kennzeichnung** nach [Bild](bild.md) (EU AI Act, Art. 50).

**[offen]** Format (z.B. 16:9, 4:3, 1:1, 9:16 Hochformat) — welche Formate es gibt, legt das Projekt fest. Empfehlung: Das Format des Platzes entspricht dem Format des Videos, weil sonst schwarze Balken entstehen.

**[optional]** Ein Video in **mehreren Fassungen** (z.B. breit für große, hoch für kleine Bildschirme) — angezeigt wird die Fassung, die zum Platz passt.

**[verbindlich]** Falls es mehrere Fassungen gibt: Nur die angezeigte ist für Tastatur und assistive Technologien erreichbar; das Video erscheint einmal, nicht einmal pro Fassung (WCAG 1.3.1, 2.4.3).

**[verbindlich]** Das Video passt sich der Breite seines Platzes an und wird dabei nicht verzerrt.

**[verbindlich]** Falls das Video erst nach einer Einwilligung lädt (z.B. bei Videos fremder Anbieter): An seiner Stelle stehen das Vorschaubild, ein Hinweis auf den Anbieter und ein Bedienelement, das die Einwilligung gibt und das Video lädt; Hinweis und Bedienelement sind lesbar, per Tastatur bedienbar und benannt (WCAG 2.1.1, 4.1.2). Ob eine Einwilligung nötig ist, entscheidet das Projekt (DSGVO Art. 6 Abs. 1 lit. a und Art. 7; ePrivacy-Richtlinie 2002/58/EG Art. 5 Abs. 3), nicht diese Baseline.

Zweck: Inhalte zeigen, die sich besser in Bewegung und Ton vermitteln lassen — für alle zugänglich, auch ohne Ton oder ohne Bild.

### Video-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Format` | VARIANT | `[offen]` | Seitenverhältnis — welche Werte es gibt, legt das Projekt fest (Empfehlung siehe Aufbau). |
| `Autoplay` | BOOLEAN | `[optional]` | Video startet von selbst ohne Ton (bewegtes Bild) — statt Abspiel-Knopf ein Knopf zum Anhalten, falls es länger als fünf Sekunden läuft; bei „Bewegung reduzieren" der Abspiel-Knopf (siehe Interaktionsmodell). |
| `Caption` | BOOLEAN | `[optional]` | Bildunterschrift anzeigen. |
| `Caption text` | TEXT | `[optional]` | Text der Bildunterschrift. |
| `Copyright` | VARIANT | `[optional]` | Urheberangabe: `Aus` (keine) / `Zu` (nur ©-Zeichen) / `Offen` (©-Zeichen mit Text) — wie `AI label`. Den Text ändert der Designer direkt in der Ebene. |
| `AI label` | VARIANT | `[verbindlich]` | KI-Kennzeichnung `Aus` / `Zu` / `Offen` (siehe [Bild](bild.md)). |

Das Vorschaubild wechselt der Designer über die Füllung in Figma. Die Bedienleiste beim Abspielen ist nicht in Figma abgebildet (vorhandene oder eigene, siehe oben). Untertitel, Titel und Videodatei sind keine Figma-Properties — sie kommen aus der Redaktion (CMS).

## Interaktionsmodell

- **[verbindlich]** Ein Klick/Tap oder Enter auf den Abspiel-Knopf startet das Video; alle Bedienelemente sind auch per Tastatur bedienbar (WCAG 2.1.1).
- **[verbindlich]** Ein Video startet nie mit Ton von selbst, weil Ton ohne Vorwarnung stört und die Sprachausgabe von Screenreadern übertönt — Ton erst nach einem Klick (WCAG 1.4.2).
- **[verbindlich]** Falls ein Video von selbst und ohne Ton startet (z.B. als bewegtes Bild): Läuft es länger als fünf Sekunden, gibt es ein sichtbares Bedienelement zum Anhalten (WCAG 2.2.2); bei der Systemeinstellung „Bewegung reduzieren" startet es nicht von selbst und zeigt stattdessen den Abspiel-Knopf, weil Bewegung Menschen mit Schwindel oder Konzentrationsproblemen stören kann.
- **[offen]** Selbst startende Videos — Empfehlung: in Schleife und mit sichtbarem Knopf zum Anhalten (wie in allen drei Beispielprojekten, z.B. als bewegtes Bild in Hero oder Teaser), weil ein bewegtes Bild so ohne harten Schnitt weiterläuft und sich trotzdem jederzeit anhalten lässt.
- **[verbindlich]** Bevor das Video geladen ist, ist sein Platz bereits reserviert — der Inhalt darum springt nicht; die Videodatei lädt erst, wenn sie gebraucht wird.
- **[verbindlich]** Es spielt immer höchstens ein Video **mit Ton** gleichzeitig: Startet ein Video mit Ton, hält jedes andere Video mit Ton auf der Seite an, weil sich der Ton sonst überlagert. Videos ohne Ton dürfen gleichzeitig laufen.
- **[verbindlich]** Wird ein laufendes Video weggeblättert (z.B. im Slider oder in der Lightbox), hält es an, weil Blättern zum nächsten Inhalt wechselt und das Video sonst unbemerkt weiterläuft. Für Wegscrollen auf der Seite gilt die Regel unten.
- **[verbindlich]** Verlässt ein selbst startendes Video den sichtbaren Bereich, hält es an, weil es sonst unbemerkt weiterläuft.
- **[offen]** Vom Nutzer gestartetes Video beim Wegscrollen — Empfehlung: Es läuft weiter, weil der Nutzer es bewusst gestartet hat und z.B. weiter zuhören will; anhalten kann er es jederzeit.
- **[verbindlich]** Hat der Nutzer ein Video selbst angehalten, startet es nicht wieder von selbst — auch nicht beim Zurückscrollen oder Zurückblättern, weil sein Anhalten sonst wirkungslos wäre (WCAG 2.2.2).
- **[offen]** Wieder sichtbar — Empfehlung: Ein selbst startendes Video, das nur wegen Scrollen oder Blättern angehalten wurde, läuft weiter, sobald es wieder sichtbar ist (wie im Slider aller drei Beispielprojekte), weil der Nutzer es nicht selbst angehalten hat.

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Videos mit gesprochenem Text oder wichtigen Geräuschen haben Untertitel (WCAG 1.2.2).
- **[verbindlich]** Was nur im Bild zu sehen ist und für das Verständnis nötig ist, wird per **Audiodeskription** beschrieben (WCAG 1.2.3, 1.2.5); ist alles Nötige schon im Ton enthalten, entfällt sie. Ein Text in der Nähe allein reicht nur für Stufe A, nicht für AA.
- **[verbindlich]** Videos ohne Ton, die Inhalt vermitteln, haben eine Beschreibung als Text; Videos, die nur Gestaltung sind, werden von assistiven Technologien übergangen (WCAG 1.1.1, 1.2.1).
- **[offen]** AAA: Gebärdensprache, erweiterte Audiodeskription, vollständige Textfassung (WCAG 1.2.6–1.2.8).
- **[verbindlich]** Der Abspiel-Knopf und alle Bedienelemente haben einen Namen, der das Video nennt (z.B. „Video abspielen: Rundflug über den See"), und melden ihren Zustand (spielt/angehalten, Ton an/aus, Untertitel an/aus) (WCAG 4.1.2); die Texte sind übersetzbar.
- **[verbindlich]** Bedienelemente messen mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8); Symbole darauf und ihre Fläche haben mindestens 3:1 Kontrast gegen das Vorschaubild bzw. Video (WCAG 1.4.11).
- **[offen]** AAA: Bedienelemente mindestens 44 × 44 CSS-Pixel (WCAG 2.5.5).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar, hat mindestens 3:1 Kontrast gegen die angrenzenden Farben und ist nicht vollständig verdeckt (WCAG 2.4.7, 1.4.11, 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Untertitel sind lesbar: genug Kontrast zum Video, auch bei hellen Szenen (WCAG 1.4.3).
- **[verbindlich]** Nichts im Video blitzt mehr als dreimal pro Sekunde, oder die Blitze bleiben unter den Schwellen für allgemeine und rote Blitze (WCAG 2.3.1).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleiben Bildunterschrift, Urheberangabe und Hinweis zur Einwilligung vollständig lesbar; die Bedienelemente bleiben erreichbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Video:** Videodatei oder Adresse beim Anbieter, Titel, Vorschaubild mit Alternativtext nach [Bild](bild.md), Format; Untertitel, falls gesprochen wird; Beschreibung bzw. Audiodeskription, falls nötig; optional Bildunterschrift, Urheberangabe, Fassungen in mehreren Formaten, Angabe, ob das Video mit KI erzeugt oder verändert wurde.

**Übersetzbare Texte:** Namen der Bedienelemente („Video abspielen: …", Anhalten, Ton, Untertitel), Hinweis zur Einwilligung.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Bildunterschrift und Urheberangabe in `copy/sm`, Hinweis zur Einwilligung in `copy/default`.

**Farbrollen** (aus `color/map` der Marke): Abspiel-Knopf (Fläche, Symbol), Bedienelemente einer eigenen Bedienleiste (Fläche, Symbol), Fokus-Indikator, Text von Bildunterschrift und Urheberangabe, optional Fläche des Einwilligungs-Hinweises.

**Abstands- und Größenrollen:** Größe des Abspiel-Knopfs, Größe der Bedienelemente, Abstand Video–Bildunterschrift, optional Eckenradius.
