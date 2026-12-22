---
type: Modulspezifikation
title: Radiobutton
description: Formularelement zur Auswahl genau einer Option aus einer Gruppe sich gegenseitig ausschließender Optionen — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, radiobutton, formular, interaktion, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/radiobutton.md` bzw. `design-wiki/komponenten/radiobutton.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung zur [Checkbox](checkbox.md):** Radiobuttons einer Gruppe schließen sich **gegenseitig aus** — genau eine Option ist gewählt. Dürfen mehrere oder keine Optionen gewählt sein, ist die Checkbox das richtige Modul. Radiobuttons eignen sich für zwei bis fünf Optionen; ab sechs Optionen ist das [Select](select.md) vorzuziehen (Richtwert).

## Aufbau / Funktion

**[verbindlich]** Radiobuttons kommen **nur als Gruppe** vor, mit mindestens zwei Optionen. Ein einzelner Radiobutton ist kein gültiger Einsatz — dafür gibt es die Checkbox.

**[verbindlich]** Jede Option besteht aus einem **Steuerelement** (runder Auswahlpunkt) und einem **Label** (sichtbarer Text). Das Label ist Pflicht.

**[optional]** Ein **Hilfetext** zur Gruppe.

**[verbindlich]** Die Gruppe hat eine sichtbare **Gruppenbezeichnung** (Frage oder Überschrift der Auswahl).

**[optional]** Die Gruppe kann als **Pflicht** markiert sein und zeigt dann im Fehlerfall einen **Fehlerzustand** mit Fehlermeldung als Text. Nicht jede Radio-Gruppe ist Pflicht.

Zweck: Entscheidung für genau eine von mehreren, gleichzeitig sichtbaren Optionen — alle Möglichkeiten sind ohne weitere Interaktion vergleichbar.

### Options-Property (pro Radiobutton)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Unselected` / `Selected` |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` — jeder Wert in Kombination mit jedem `State` darstellbar. |
| `Label` | TEXT | `[verbindlich]` | Sichtbarer Optionstext, ein- oder mehrzeilig. |

### Gruppen-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Group label` | TEXT | `[verbindlich]` | Gruppenbezeichnung. |
| `Help text` | TEXT | `[optional]` | Hilfetext zur Gruppe. |
| `Required` | BOOLEAN | `[optional]` | Eine Auswahl ist erforderlich. Kennzeichnung der Pflicht ist sichtbar und nicht nur farblich (siehe Barrierefreiheit). |
| `Invalid` | BOOLEAN | `[optional]` | Fehlerzustand der Gruppe (z.B. Pflichtauswahl fehlt). Fehler betreffen immer die Gruppe, nie eine einzelne Option. |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf den Auswahlpunkt **oder auf das Label** wählt diese Option; die bisher gewählte Option derselben Gruppe wird automatisch abgewählt.
- **[verbindlich]** Ein erneuter Klick auf die bereits gewählte Option ändert nichts — eine Auswahl lässt sich nicht per Klick zurücknehmen. Muss „keine Angabe" möglich sein, ist das eine eigene, sichtbare Option.
- **[verbindlich]** Per Tastatur ist die Gruppe **ein** Halt in der Tab-Reihenfolge: Der Fokus landet auf der gewählten Option, oder — falls keine gewählt ist — auf der ersten. Pfeiltasten bewegen den Fokus innerhalb der Gruppe und wählen die fokussierte Option dabei aus; nach der letzten Option geht es zur ersten weiter. Die Leertaste wählt die fokussierte Option, falls sie noch nicht gewählt ist (WCAG 2.1.1).
- **[verbindlich]** Das Wählen löst **keinen Kontextwechsel** aus (kein Absenden, kein Seitenwechsel, kein Fokussprung) (WCAG 3.2.2). Da schon die Pfeiltasten-Navigation auswählt, gilt das hier besonders: Beim Durchgehen mit Pfeiltasten wird weder abgesendet noch die Seite gewechselt noch der Fokus verschoben. Sofortige Folgen im selben Bereich (z.B. eingeblendete Folgefelder) sind zulässig, auch beim Durchgehen mit Pfeiltasten, wenn sie vorher erkennbar sind, weil Nutzer sonst nicht merken, dass sich etwas geändert hat.
- **[verbindlich]** Der Zustandswechsel ist sofort sichtbar; der Auswahlpunkt wechselt synchron zum `State`.
- **[offen]** Vorauswahl beim Laden (eine Option vorausgewählt vs. keine) — Empfehlung: keine Vorauswahl bei Angaben mit Folgen für die Person, weil eine Vorauswahl zwar einen Schritt erspart, aber zu unbemerkt falschen Angaben führen kann.
- **[verbindlich]** Falls eine Option zusätzlich etwas kostet: Sie ist beim Laden nie vorausgewählt; die Person wählt sie selbst aus (EU-Verbraucherrechte-Richtlinie 2011/83/EU, Art. 22).
- **[offen]** Falls Pflicht und Fehlerzustand eingesetzt werden: Zeitpunkt der Prüfung — Empfehlung: beim Absenden, weil eine Fehlermeldung sonst schon erscheint, wenn man mit der Tastatur nur an der Gruppe vorbeigeht.
- **[offen]** Falls Pflicht und Fehlerzustand eingesetzt werden: Wann der Fehler verschwindet — Empfehlung: sobald in der Pflichtgruppe eine Option gewählt ist, weil Nutzer so sofort sehen, dass die Angabe jetzt stimmt.
- **[offen]** Übergang zwischen den Zuständen — Empfehlung: ohne oder nur sehr kurze Animation, weil Nutzer sofort sehen wollen, dass ihre Auswahl übernommen wurde.
- **[offen]** AAA: Falls animiert, entfällt die Animation bei der Systemeinstellung „Bewegung reduzieren" (WCAG 2.3.3).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Jedes Label ist programmatisch mit seiner Option verknüpft und bildet ihren zugänglichen Namen; der sichtbare Labeltext ist darin enthalten (WCAG 2.5.3).
- **[verbindlich]** Jedes Label beschreibt seine Option; die Gruppenbezeichnung beschreibt, worum es in der Gruppe geht (WCAG 2.4.6).
- **[verbindlich]** Die Optionen sind für assistive Technologien als zusammengehörige Gruppe erkennbar, mit der Gruppenbezeichnung als Name (WCAG 1.3.1); Position und Anzahl („2 von 4") sind ermittelbar, weil man so hört, wie viele Optionen es gibt.
- **[verbindlich]** Der Zustand (`Unselected` / `Selected`) jeder Option ist für assistive Technologien erkennbar und bleibt synchron zum sichtbaren `State` (WCAG 4.1.2).
- **[verbindlich]** Falls eingesetzt, ist der Fehlerzustand (`Invalid`) der Gruppe für assistive Technologien erkennbar und bleibt synchron zum sichtbaren Fehlerzustand (WCAG 3.3.1).
- **[verbindlich]** Falls eingesetzt: Erscheint eine Fehlermeldung, wird sie assistiven Technologien mitgeteilt, ohne dass der Fokus dafür verschoben wird (WCAG 4.1.3).
- **[verbindlich]** Falls eingesetzt, sind Hilfetext und Fehlermeldung programmatisch mit der Gruppe verknüpft und werden beim Fokus vorgelesen (WCAG 1.3.1).
- **[verbindlich]** Falls eingesetzt, werden Fehler und Pflicht **in Text** benannt, nie nur über Farbe (WCAG 1.4.1, 3.3.1, 3.3.2). Die Fehlermeldung sagt, was zu tun ist (WCAG 3.3.3).
- **[verbindlich]** Die bedienbare Fläche je Option (Auswahlpunkt und Label zusammen) misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8); der sichtbare Auswahlpunkt darf kleiner sein.
- **[offen]** AAA: bedienbare Fläche mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste: Rahmen des Auswahlpunkts und Auswahlmarkierung mindestens 3:1 gegen die angrenzende Fläche (WCAG 1.4.11); Label, Hilfetext und Fehlermeldung mindestens 4,5:1 (WCAG 1.4.3). Der gewählte Zustand ist nicht allein an einer Farbänderung erkennbar, sondern an der Form (gefüllter innerer Punkt).
- **[offen]** AAA: Label, Hilfetext und Fehlermeldung mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Steuerelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält eine Option den Fokus, ist sie nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung und 320 CSS-Pixel Breite bleibt das Label vollständig lesbar und umbricht neben dem Auswahlpunkt, statt abgeschnitten zu werden (WCAG 1.4.4, 1.4.10).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt (siehe Hinweis unten).

**Pro Gruppe:**
- Gruppenbezeichnung
- Optional: Hilfetext zur Gruppe
- Liste der Optionen (mindestens zwei)
- Optional: vorausgewählte Option
- Optional: Fehlermeldung(en) je Prüfregel (nur bei Pflicht bzw. Prüfregel)

**Pro Option:**
- Label (Kurztext, darf umbrechen)
- Wert, der beim Absenden übermittelt wird (nicht sichtbar)

**Farbrollen** (aus `color/map` der Marke zu konkretisieren):
- Fläche Auswahlpunkt `Unselected` / `Selected` (falls abweichend)
- Rahmen Auswahlpunkt `Unselected` / `Selected`
- Auswahlmarkierung (innerer Punkt)
- Textfarbe Label, Hilfetext, Gruppenbezeichnung
- Fokus-Indikator
- Fehlerzustand (falls eingesetzt): Rahmen und Fehlertext — Zustandsfarbe nach Token-Namensstandard §2.1 („Funktions- und Zustandsfarben", `color/map/state/…`)

**Übersetzbare Texte:** Pflicht-Kennzeichnung (z.B. „Pflichtfeld"), Fehlermeldungen.

**Typografie-Rollen:**
- Label (Fließtext-Rolle der Marke)
- Hilfetext und Fehlermeldung (kleinere Fließtext-Rolle)
- Gruppenbezeichnung (Rolle hängt von der Einbettung im Formular ab — keine pauschale Vorgabe)

**Abstands- und Größenrollen:**
- Durchmesser des Auswahlpunkts (`width`)
- Durchmesser der Auswahlmarkierung (`width`)
- Abstand Auswahlpunkt–Label
- Abstand Gruppenbezeichnung–Hilfetext
- Abstand zwischen Optionen
- Abstand Gruppenbezeichnung–erste Option
- Rahmenstärke Auswahlpunkt

> **Hinweis zu neu entstehenden Tokens:** Abstands- und Größenwerte für ein Modul wie dieses existieren oft noch nicht als vorab getroffene Markenentscheidung — sie entstehen erst durch den konkreten Bau. Beim projektspezifischen Override gilt: zuerst prüfen, ob ein bestehender `size/base`-Primitivwert der Marke passt (Wiederverwendung vor Neuerfindung); nur wenn keiner passt, einen neuen Wert konsistent zur bestehenden Skala vorschlagen, in Figma als Entwurf kennzeichnen (z.B. Description-Feld der Variable: „Entwurf — Review ausstehend") und im markenspezifischen Override sowie im `log.md` der Marke dokumentieren, statt ihn im BaseFramework-Eintrag selbst festzuschreiben. Radiobutton und [Checkbox](checkbox.md) teilen sich in der Regel Label-, Hilfetext-, Fehler- und Abstandsrollen — gemeinsame Tokens bevorzugen.
