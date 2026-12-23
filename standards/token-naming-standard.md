---
type: Standard
title: Design-Token-Namensstandard (Easy-Designsystem)
description: Verbindlicher, projektübergreifender Namensstandard für Design Tokens — universelle Grundsätze (Teil 1) und Regeln je Token-Familie (Teil 2). Projektspezifische Historie und Ausnahmen gehören nicht hierher, sondern ins jeweilige Projekt.
tags: [tokens, figma, standard, konventionen, easy-designsystem, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Standard** — dies ist die gepflegte Quelle des Namensstandards für das **Easy-Designsystem**. Projekte binden ihn über das BaseFramework-Submodule ein und kopieren ihn nicht. Konkrete Zahlenwerte (Basiswerte, Breakpoints, Hex-Codes) und die Historie eines einzelnen Projekts gehören in das jeweilige Projekt-Wiki, nicht hierher.

> **Statusmarkierungen** — sofern nicht ausdrücklich anders markiert, ist **jede Aussage in Teil 1 und Teil 2 `[verbindlich]`**. Explizit markiert sind nur die Abweichungen: `[offen]` (bewusst nicht entschieden, von Projekt oder Umsetzungsebene zu füllen und dort zu dokumentieren) und `[optional]` (mögliche Erweiterung, kein Konfliktfall). Bedeutung und Regeln siehe [Statusmarkierungen](statusmarkierungen.md).

---

# Teil 1 — Universelle Grundsätze (familienübergreifend)

## 1.1 Zweistufige Architektur: Base ist flach, Map ist eine Matrix

Jede Token-Familie (Color, Size, Fontstyle, …) trennt zwei Ebenen:

```
Primitive Tokens (*/base)   →   Semantische Tokens (*/map)
```

- **`*/base` ist immer flach.** Primitive Tokens sind rohe, kontextfreie Werte (ein Hex-Code, eine px-Zahl, ein Schriftschnitt) — sie kennen ihre Verwendung nicht und haben per Definition genau einen Modus. Es gibt hier keine Werte-Matrix und nichts zu vergleichen. Der Figma-interne Mode-Name dieses einen Modus (z.B. `Value`, `Mode 1`) ist reines Werkzeug-Rauschen ohne inhaltliche Bedeutung und muss **nicht** dokumentiert werden — nur der Fakt „flach, ein Wert je Token".
- **`*/map` ist immer eine Matrix.** Semantische Tokens aliasen auf Primitive und benennen eine *Rolle* (`cta/primary/surface`, `default/border`). Sie haben **echte, bedeutungstragende Modes** — diese Modes bilden einen konkreten Anwendungsfall ab (z.B. Farbmodus, Breakpoint) und werden im Frontend über einen entsprechenden technischen Mechanismus umgesetzt. Nur semantische Tokens werden in Komponenten gebunden — **nie Primitive direkt**.

Für die Dokumentation einer Token-Familie gilt entsprechend: **Base-Tabellen brauchen keine Mode-Spalte**, nur die Werte selbst. **Map-Tabellen brauchen die Mode-Namen UND — mindestens als Verweis oder offenen Punkt — ihre jeweilige Umsetzung im Code.**

**Referenzen innerhalb einer `*/base`-Collection sind erlaubt, über ihre Grenze hinaus nicht.** Ein Primitiv darf auf ein anderes Primitiv **derselben** Collection verweisen — so lässt sich dieselbe Palette unter mehreren Benennungen führen, ohne Werte zu duplizieren. Ein Verweis aus einer `*/base`-Collection in eine andere Collection ist nicht zulässig; damit bleibt jede Primitivebene für sich geschlossen.

## 1.2 Pfadstruktur

Ein Tokenname ist ein `/`-getrennter Pfad in fester Reihenfolge:

```
<domain>/<family-or-variant>/[<sub-element>/…]<property>[/<achse>]
```

- **domain** — grobe Kategorie: `color`, `size`, `fontstyle` …
- **family-or-variant** — Komponente, Kontext oder Stufe: `cta/primary`, `teaser/900`, `v-grid`
- **sub-element** (optional, **mehrstufig zulässig**) — Teil-Element innerhalb der Familie: `title`, `roofline`, `copy/default/listitem`
- **property** — was genau beschrieben wird, **immer aus dem Glossar der jeweiligen Familie (Teil 2)**, nie frei erfunden
- **achse** (optional) — Seiten-/Achsenangabe, die *das Property* einschränkt. Steht immer **hinter** dem Property: `padding/left`, `padding/vertical`.

**Zulässige Achsenangaben** — abgeleitet aus CSS, bewusst als geschlossene Liste (wie die Properties selbst, §1.3):

| Angabe | CSS-Entsprechung |
|---|---|
| `top`, `right`, `bottom`, `left` | physische Seiten (`padding-left` …) |
| `inline`, `block` | logische Achsen (`padding-inline`, `padding-block`) |
| `inline-start`, `inline-end`, `block-start`, `block-end` | logische Seiten |
| `horizontal`, `vertical` | eingebürgerte Kurzform für `inline` bzw. `block` |

`horizontal`/`vertical` sind streng genommen keine CSS-Schlüsselwörter — CSS kennt dafür `inline`/`block`. Sie bleiben zulässig, weil sie verbreitet und unmissverständlich sind; in neuen Tokens sind `inline`/`block` vorzuziehen.

Ist die Achse nicht Einschränkung, sondern **Teil dessen, worüber geredet wird**, gehört sie nicht hinter das Property, sondern in den Familiennamen — so bei `v-grid`/`h-grid` (siehe §2.2). Faustregel: Gäbe es dasselbe Property auch ohne die Angabe, ist es eine Achse; sonst ist es Teil der Familie.

## 1.2a Collection-Präfix im Variablennamen

In Figma trägt jede Variable den Collection-Namen als Top-Level-Gruppe im eigenen Namen (z.B. `color/base/light/primary/default`, `size/map/v-grid/section/gap`). Grund: Figma zeigt den Collection-Namen beim Zuweisen einer Variablen nicht an — ohne Präfix im Namen ist die Zuordnung dort nicht erkennbar.

**In der Wiki-Dokumentation wird dieser Präfix in Tabellen weggelassen**, um Redundanz zu vermeiden: Jede Tabelle steht unter einer Überschrift, die die Collection bereits benennt (z.B. „Farben — `color/base`"); der Tabellenname gilt implizit als Präfix jeder Zeile. Beispiel: Der Eintrag `light/primary/default` unter dieser Überschrift meint den vollständigen Figma-Namen `color/base/light/primary/default`. Die Konvention gilt einheitlich für alle Collections.

> Für den CSS-Generator gilt die Kurzform **nicht** — dort wird immer der volle, aus dem Figma-Namen abgeleitete Bezeichner verwendet.

## 1.3 Familienübergreifendes Glossar

Diese Begriffe gelten in **jeder** Familie gleich — im Gegensatz zu den familienspezifischen Begriffen (z.B. `fontsize`, `gap`), die nur in einer Familie Sinn ergeben und deshalb in Teil 2 bei der jeweiligen Familie stehen.

| Begriff | Bedeutung | Nie verwechseln mit |
|---|---|---|
| `base` | Primitive, kontextfreie Werteebene, immer flach (siehe 1.1) | `map` |
| `map` | Semantische, rollenbasierte Werteebene, immer eine Matrix (siehe 1.1) | `base` |
| `default` | Neutraler/Standard-Zustand — kein Platzhaltername, taucht in jeder Familie als Mode oder Rollenname auf | — |

Wird ein familienspezifischer Begriff gebraucht, der noch nicht existiert (z.B. `radius`, `elevation`, `duration`, `easing`), zuerst im Glossar der zuständigen Familie in Teil 2 ergänzen (oder eine neue Familie gemäß Teil 3 eröffnen) — **nicht stillschweigend im Tokennamen einführen**.

## 1.4 Component-Tokens sind bedarfsgerecht, nicht vollständig

Nicht jede Komponente/Variante braucht das komplette Set an Property-Typen einer Familie. Eine Komponente kann z.B. nur `gap` zwischen Kindelementen benötigen, eine andere zusätzlich `padding`, eine dritte keines von beidem. **Das ist beabsichtigtes Design, kein Fehler** — solange die tatsächlich vorhandenen Tokens die reservierten Begriffe korrekt verwenden. Fehlende Tokens sind nur dann ein Problem, wenn sie in einer abgeleiteten/parallelen Datei fehlen, in der sie vorhanden sein sollten (siehe 1.6).

## 1.5 Umbenennungen sind Breaking Changes

Jede Umbenennung eines bestehenden Tokens ist ein Breaking Change für alle, die diesen Namen referenzieren (Code, Wiki-Seiten, andere Marken-/Projektdateien). Deshalb:

- Umbenennungen **immer mit Datum und altem→neuem Namen protokollieren** (Änderungsprotokoll der jeweiligen Token-Seite im Projekt).
- Nie eine Umbenennung stillschweigend vornehmen, ohne die Konsequenzen für abgeleitete Dateien zu prüfen (siehe 1.6).

## 1.6 Source-of-Truth bei mehreren Dateien/Marken

Wenn mehrere Figma-Dateien (z.B. mehrere Marken) ein gemeinsames Tokengerüst teilen:

- Eine Datei wird explizit als **Basisfile** benannt (Source of Truth für Struktur/Namen, nicht zwingend für Werte).
- Strukturelle Änderungen (neue Tokens, Umbenennungen) werden zuerst in der Basisfile vorgenommen, protokolliert und dann **manuell** in allen abgeleiteten Dateien nachgezogen — es gibt keine automatische Synchronisation zwischen separaten Figma-Dateien.
- Ein periodischer Abgleich (Diff der Variablennamen zwischen Basisfile und abgeleiteten Dateien) deckt Abweichungen auf: fehlende Tokens, abweichende Namen, abweichende Werte.

## 1.7 Checkliste vor dem Anlegen eines neuen Tokens

1. Gibt es bereits ein passendes Property im Glossar der zuständigen Familie (Teil 2)? Wenn nein: Glossar zuerst erweitern, dann Token anlegen.
2. Folgt der Name der Pfadstruktur aus 1.2?
3. Ist der Token primitiv (`*/base`, flach) oder semantisch (`*/map`, Matrix) — und liegt er in der richtigen Collection?
4. Falls semantisch: Welcher Frontend-Mechanismus setzt seine Modes um, und ist das dokumentiert?
5. Falls der Token in mehreren Marken-/Projektdateien existieren soll: Wurde er in der Basisfile zuerst angelegt?
6. Wurde die Änderung im Änderungsprotokoll der Token-Seite des Projekts dokumentiert?

---

# Teil 2 — Regeln je Token-Familie

Das Easy-Designsystem hat drei Familien: **Color**, **Size**, **Fontstyle**. Jede folgt dem Base/Map-Prinzip aus §1.1.

## 2.1 Familie: Color

- **`color/base`** — flach, Primitivfarben (Hex-Werte), keine Mode-Betrachtung nötig. Gliederung siehe „Aufbau von `color/base`" weiter unten.
- **`color/map`** — Matrix mit den Standard-Modes `light` / `dark` / `highlight`.

**Reservierte Begriffe dieser Familie** (Rollen-Suffixe in `color/map`):

| Begriff | Bedeutung | Nie verwechseln mit |
|---|---|---|
| `surface` | Hintergrundfläche eines Containers/Elements | `border` |
| `border` | Rahmen-/Konturfarbe | `surface` |
| `text` | Textfarbe für Fließtext | `title` |
| `title` | Textfarbe für Überschriften (kann von `text` abweichen) | `text` |
| `icon` | Farbe für Icon-/Grafikelemente | `text` |
| `link` | Farbe für textuelle Links | `text` |
| `focus` | Farbe des Fokus-Indikators (Tastaturbedienung) | `border` |

`[verbindlich]` Jedes Projekt legt mindestens eine Fokusfarbe als `focus` fest (z.B. `default/focus`), weil jedes Modul einen sichtbaren Fokus-Indikator braucht und er sonst aus einer beliebigen Rahmenfarbe abgeleitet wird; Kontrast siehe [Barrierefreiheit](barrierefreiheit.md).

`[verbindlich]` **Bedienzustände sind keine Rollen.** Nicht zu verwechseln mit den Funktions- und Zustandsfarben (`state/…`, weiter unten). Ausgewählt, aktuell, hervorgehoben oder deaktiviert ändern eine bestehende Rolle und stehen als Sub-Element davor (§1.2), z.B. `tab/selected/surface` oder `button/disabled/text` — nie als eigener Rollenname wie `selected` oder `disabled`, weil die Liste der Rollen sonst mit jeder Komponente wächst.

`[offen]` Abdeckung der Seite hinter Dialog, Lightbox oder geöffnetem Menü — Empfehlung: `overlay/surface`, weil sie eine eigene Fläche über der Seite ist und in allen Modulen gleich aussehen soll.

`[offen]` Trennlinien (z.B. zwischen Tabellenzeilen, unter der Reiterleiste, zwischen Akkordeon-Panels) — Empfehlung: `divider/border`, weil sie keinen Container umranden und sich sonst mit der Rahmenfarbe von Feldern mitändern.

**Bedeutung der Modes:** `light`/`dark` bilden den systemseitigen Farbmodus ab. `highlight` ist **kein** Systemzustand, sondern ein bewusst gesetzter Akzentbereich innerhalb einer Seite (z.B. ein hervorgehobenes Modul).

- `[offen]` Mit welchem konkreten Mechanismus die Modes im Frontend umgesetzt werden, entscheidet die Umsetzungsebene des jeweiligen Techstacks und wird dort dokumentiert. Für `highlight` ist zu beachten, dass es sich nicht aus einer Systempräferenz ableiten lässt und daher eine eigene Selektor-/Scoping-Strategie braucht.

### Aufbau von `color/base`: Light-/Dark-Zweig und die 60/30/10-Regel

`color/base` gliedert sich in zwei Zweige, `light/` und `dark/`. Das sind **keine Modes** — die Collection bleibt flach (§1.1); es ist eine reine Namensgruppierung.

Grund: Das Farbsystem folgt der 60/30/10-Regel, und die Verteilung unterscheidet sich zwischen Light- und Dark-Mode. Die Rollennamen kodieren den Anteil:

| Rolle | Anteil | Funktion |
|---|---|---|
| `primary` | ~60 % | dominante Fläche |
| `secondary` | ~30 % | tragende Sekundärfarbe |
| `tertiary` | ~10 % | Akzent |

Dieselbe Farbe nimmt je nach Modus eine andere Rolle ein — eine helle Grundfläche ist im Light-Mode `primary`, im Dark-Mode rückt sie auf `secondary` und die dunkle Fläche wird `primary`.

Die beiden Zweige führen in der Regel **dieselbe Palette unter verschiedener Rollenzuordnung**, nicht zwei getrennte Farbsätze: Ein Zweig hält die Werte, der andere referenziert sie (collection-intern, siehe §1.1) und ordnet sie den Rollen zu, die sie im jeweiligen Modus einnehmen. So bleibt jede Farbe an genau einer Stelle gepflegt.

`[offen]` Welcher Zweig die Werte hält, legt das Projekt fest — üblich ist der `light/`-Zweig. Wo die Modi sich nicht als Umverteilung derselben Palette abbilden lassen, dürfen beide Zweige auch eigene Werte führen; die Einschränkung aus §1.1 (keine Verweise über die Collection-Grenze) gilt unverändert.

**Abstufungen** je Farbrolle, nach Bedarf (§1.4): `default` sowie `lighter-1`, `lighter-2`, `darker-1`, `darker-2`.

### Funktions- und Zustandsfarben

Ampel-/Zustandsfarben (positiv, Warnung, Fehler) stammen in der Regel **nicht** aus dem Corporate Design. Sie gehören deshalb **nicht** in `color/base`: Dort liegt die Markenpalette, und rein funktionale Werte ohne CD-Grundlage würden sie verwässern.

Sie werden stattdessen direkt in `color/map` geführt, z.B. `color/map/state/positive/default`. Das letzte Segment bleibt dabei Pflicht (§1.2); `default` ist dafür ein zulässiger Rollenname (§1.3), ein Pfad, der auf `.../positive` endet, ist es nicht.

**Rohwerte sind in `color/map` für solche Tokens zulässig** — eine benannte Ausnahme zur Regel aus §1.1, dass semantische Tokens auf Primitive aliasen. Begründung: Es gibt kein Primitiv, auf das sie sinnvoll zeigen könnten. Die Modes der Collection tragen weiterhin — ein Zustandston darf im `light`- und im `dark`-Mode verschiedene Werte haben.

Sobald derselbe Wert in **mehr als einem** `color/map`-Eintrag gebraucht wird (etwa als Fläche *und* als Rahmen desselben Zustands), wird dafür doch ein Primitiv angelegt — dann in einem eigenen, von der Markenpalette getrennten Zweig (`color/base/state/…`), nicht innerhalb von `light/` oder `dark/`. Maßstab ist nicht die Regel um ihrer selbst willen, sondern: **eine Quelle je Wert**.

Zustandsfarben stehen **außerhalb** der 60/30/10-Verteilung — sie sind funktional, nicht distributiv, und zählen nicht als `primary`/`secondary`/`tertiary`.

`[offen]` Welche konkreten Werte eine Marke für Zustandsfarben verwendet, ist eine bewusste Festlegung und gehört in die `design-rules.md` der Marke — gerade weil sie sich nicht aus dem CD ableiten lässt.

## 2.2 Familie: Size

- **`size/base`** — flach, primitive Größenwerte nach einer Multiplikationsfaktor-Logik: Ein Tokenname kodiert direkt den Faktor (`dimension/[Zehnerstelle]/[Einerstelle]`, `typo/[Zehnerstelle]/[Einerstelle]`), multipliziert mit einem Basiswert. **Das Namensmuster ist der verbindliche Teil des Standards.**
  - `[offen]` Die konkreten Basiswerte (`dimension/base`, `typo/base`) sind pro Projekt/Marke frei wählbar und dort zu dokumentieren.
- **`size/map`** — Matrix mit den Standard-Modes `sd` (Small Display / Mobile) / `ld` (Large Display / Desktop).

**Reservierte Begriffe dieser Familie:**

| Begriff | Bedeutung | Nie verwechseln mit |
|---|---|---|
| `padding` | Innenabstand zwischen Container-Kante und Inhalt | `gap`, `margin` |
| `gap` | Abstand zwischen Geschwister-/Kindelementen (z.B. Flexbox/Grid-Gap) | `padding`, `margin` |
| `margin` | Außenabstand eines Elements zu seiner Umgebung | `padding`, `gap` |
| `fontsize` | Schriftgröße in px (vor Umrechnung durch Basiswert-Funktion) | `lineheight` |
| `lineheight` | Zeilenhöhe in px oder % | `fontsize` |
| `letterspacing` | Laufweite | — |
| `dimension` | Primitiver Abstands-/Größenwert nach Faktor-Logik | `typo` |
| `typo` | Primitiver Schriftgrößenwert nach Faktor-Logik (gleiches Muster wie `dimension`) | `dimension` |
| `width` | Breite eines Elements (CSS-Entsprechung `width`) | `gap`, `padding` |
| `v-grid` | **Familienname** (kein Property): vertikales Raster — Abstände übereinander | `h-grid` |
| `h-grid` | **Familienname** (kein Property): horizontales Raster — Spalten | `v-grid` |

`[optional]` `margin` wird nur verwendet, wo ein Außenabstand tatsächlich gebraucht wird — `padding`/`gap` decken die Mehrzahl der Fälle ab.

### Grid-Tokens

`v-grid` und `h-grid` sind **Familiennamen**, keine Properties. Das letzte Segment ist wie überall ein reguläres Glossar-Property:

| Zweck | Form | Beispiel |
|---|---|---|
| Vertikales Raster (Abstände übereinander) | `size/map/v-grid/<stufe>/<property>` | `size/map/v-grid/section/gap` |
| Horizontales Raster (Spalten) | `size/map/h-grid/<stufe>/<property>` | `size/map/h-grid/full/width` |

Die Stufe (`section`, `element`, `module`, `full`, `half`, `quarter` …) ist Sub-Element. Dadurch lassen sich zu einer Rasterstufe später weitere Properties ergänzen (`padding`, `margin`), ohne den Namen umzubauen — was mit `v-grid` als Property nicht möglich war, weil der Pfad dort mit der Stufe endete.

- `[offen]` Wie `sd`/`ld` im Frontend interpoliert werden (fluide Zwischenwerte vs. harte Breakpoints), entscheidet und dokumentiert die Umsetzungsebene des jeweiligen Techstacks.

## 2.3 Familie: Fontstyle

- **`fontstyle/base`** — flach, primitive Schriftschnitte (z.B. `<Schriftfamilie>/700`, `<Schriftfamilie>/400i`).
- **`fontstyle/map`** — Matrix mit den Standard-Modes `default` / `highlight` / `info`.

**Reservierte Begriffe dieser Familie:** keine eigenen — Schriftschnitt-Bezeichner (`400`, `700i`, …) sind keine Glossar-Properties, sondern Primitiv-Werte.

> **Diese Familie ist eine Figma-Hilfskonstruktion.** `fontstyle/map` existiert, damit Texte **innerhalb von Figma** in unterschiedlichen Schriftstilen dargestellt werden können, ohne Text-Styles zu detachen oder eine Explosion eigener Styles anzulegen (z.B. `copy/default/bold` als eigener Style neben `copy/default`). Der Schriftstil wird stattdessen über die Variable Modes gesteuert — ein Style, drei mögliche Schriftschnitte je nach aktivem Mode.
>
> `[offen]` Ob und wie diese Modes im Frontend eine Entsprechung bekommen, ist nicht Teil dieses Standards. Solange es keine gibt, werden Schriftstile im Frontend eigenständig umgesetzt, ohne 1:1-Bezug zu `default`/`highlight`/`info`.

**Komponenten-/Kontext-Familien ohne eigenes Glossar-Property** (gelten übergreifend): `article`, `teaser`, `button`, `cta`.

Welche Rollen die Familie `article` standardmäßig enthält (`title/h1` … `title/h6`, `copy/default`, `copy/sm` …), legt [Typografie-Rollen](typografie.md) fest. Abstände zwischen Textteilen liegen in derselben Familie: `size/map/article/copy/gap` (zwischen Absätzen und Listen) und `size/map/article/section/gap` (vor einer Zwischenüberschrift) — siehe [Textblock](../komponenten/textblock.md).

---

# Teil 3 — Standard erweitern

**Neue Familie oder neues Property ergänzen** (z.B. `radius`, `elevation`, `motion`):

1. Prüfen, ob der Begriff wirklich familienspezifisch ist oder in eine bestehende Familie passt.
2. Bei neuer Familie: eigenen Abschnitt nach dem Muster von §2.1–2.3 anlegen (Base/Map-Struktur, Standard-Modes, reservierte Begriffe).
3. Bei neuem Begriff in bestehender Familie: Glossar-Tabelle der Familie ergänzen, inklusive Abgrenzung „nie verwechseln mit".
4. Änderung im `log.md` dieses Repos festhalten.

**Was nicht hierher gehört:** konkrete Zahlenwerte, markenspezifische Hex-Codes, Breakpoint-Zahlen, Basiswerte, bekannte Ausnahmen oder korrigierte Fehler eines einzelnen Projekts. Diese Historie wird im jeweiligen Projekt-Wiki geführt. Ein Projekt darf den Standard für sich überschreiben — dann gilt die Override-Kette wie bei Modulspezifikationen, und die Abweichung wird im Projekt dokumentiert, nicht hier.
