# BaseFramework — Log

Chronologisches Protokoll aller Änderungen an den hier abgelegten Baseline-Modulspezifikationen.

## Format

```markdown
## 2026-MM-DD
* **Update**: Kurzbeschreibung.
```

## 2026-11-09

* **Erster Eintrag**: [Akkordeon](komponenten/akkordeon.md) als erste BaseFramework-Baseline-Modulspezifikation angelegt — bewusst neu und abstrakt verfasst (nicht von einer bereits konkret gebauten Marken-Version abgeleitet), um als sauberer, figma-freier Baseline-Kandidat zu dienen. Erster produktiver Testlauf des Expert-Wiki-Musters in einem Beispielprojekt: Komponente → konkreter Figma-Build → UseCases.

## 2026-11-10

* **Konkreter Figma-Build in einem Beispielprojekt abgeschlossen**: Akkordeon in einer Test-Kopie einer Figma-Datei gebaut (Component Set `Akkordeon / Panel`, Variant `State=Closed/Open`, Container-Demo mit 3 Instanzen). Ergebnis bestätigt den Grundsatz "Wiederverwendung vor Neuerfindung": **keine neuen Tokens** nötig, alle Farb-/Größen-/Typografie-Rollen über bestehende marken­eigene Tokens abgedeckt. Einzige dokumentierte Konvention statt Token: 1px literale Trennlinienstärke (kein Stärke-Token im Projekt vorhanden). Details zum konkreten Build liegen im Design Wiki des jeweiligen Projekts, nicht in diesem Repo.

## 2026-12-02

* **Statusmarkierungs-Konvention eingeführt**: Jede normative Aussage in einer Baseline-Spezifikation trägt jetzt `[verbindlich]`, `[offen]` oder `[optional]`. Zweck: Umsetzungsebene (Techstack-Skills) und externe Guidance sollen mechanisch entscheiden können, was sie füllen dürfen und was sie bei Widerspruch nur melden — ohne Mustererkennung auf einzelne Komponententypen. Definition in [standards/statusmarkierungen.md](standards/statusmarkierungen.md), zusammen mit der Achsenregel (Spezifikation beschreibt *was*, Techstack-Ebene beschreibt *wie*).
* **[Akkordeon](komponenten/akkordeon.md) auf die Konvention umgestellt**: Markierungen in Aufbau, Property-Tabellen, Interaktionsmodell, Barrierefreiheit und Datenbedarf ergänzt. Zwei inhaltliche Folgen: (1) Der bisherige Abschnitt „Offene Punkte" entfällt — er duplizierte, was jetzt direkt an der jeweiligen Aussage steht. (2) Die Barrierefreiheits-Vorgaben nannten bisher konkretes Markup (`role="button"`, `aria-controls`, `role="region"`, `aria-labelledby`); das sind Aussagen der Umsetzungsebene und verletzten die Achsenregel. Sie sind durch die dahinterliegenden Anforderungen ersetzt (Tastaturbedienbarkeit, erkennbarer Zustand, erkennbare Header-Content-Zugehörigkeit, sichtbarer Fokus). Welches Muster diese erfüllt — natives Disclosure-Element oder selbstgebautes Widget — entscheidet künftig die Techstack-Sammlung.

* **Statusmarkierungs-Konvention nach `standards/` verschoben**: Sie galt zunächst als Hausregel für BaseFramework-Spezifikationen und stand deshalb in der README. Da sie jetzt auch projektspezifische Komponenten erfasst — solche, die in der Konzeptphase entstehen und keine Baseline-Entsprechung haben — und aus den Projekt-Wikis heraus referenziert wird, liegt sie als eigener Standard neben dem Token-Namensstandard: [standards/statusmarkierungen.md](standards/statusmarkierungen.md). Verweise in `komponenten/akkordeon.md` und `standards/token-naming-standard.md` nachgezogen; README verweist nur noch.

## 2026-12-07

* **Grid-Tokens auf die Pfadregel umgestellt**: `v-grid`/`h-grid` waren eigene Properties und standen damit nicht am Pfadende — gewachsen, bevor die „Property steht hinten"-Regel galt. `v-grid`/`h-grid` bleiben als **Familiennamen** erhalten, rücken aber von der Property- an die Familienposition: `size/map/v-grid/<stufe>/<property>` und `size/map/h-grid/<stufe>/<property>`. Dadurch ist das letzte Segment wieder ein reguläres Glossar-Property, und zu einer Rasterstufe lassen sich später `padding`/`margin` ergänzen, ohne den Namen umzubauen. Neues Property `width` im Size-Glossar (CSS-Entsprechung, auch außerhalb des Rasters nutzbar).
* **Pfadstruktur in §1.2 präzisiert**: Sub-Elemente sind ausdrücklich **mehrstufig** zulässig (`article/copy/default/listitem/lineheight` war gängige Praxis, vom Standard aber nicht gedeckt). Neu beschrieben ist außerdem der **Achsen-Qualifier** hinter dem Property, als geschlossene Liste nach CSS-Vorbild (`top`/`right`/`bottom`/`left`, `inline`/`block` samt `-start`/`-end`, dazu `horizontal`/`vertical` als eingebürgerte Kurzform). Abgrenzung: Ist die Angabe Einschränkung eines Properties, steht sie dahinter (`padding/left`); ist sie Teil dessen, worüber geredet wird, gehört sie in den Familiennamen (`v-grid`).
* **Hinweis zur Migration:** Umbenennungen nach §1.5 sind Breaking Changes. Betroffen sind in einem bestehenden Projekt die Grid-Tokens sowie `gap/pageheader`. Der Generator braucht dafür `width` in den `DIMENSION_MARKERS` von `lib/classify.js` — sonst fällt jedes `width`-Token auf `dimension:unklassifiziert`.

## 2026-12-09

* **Zwei Formular-Baselines ergänzt**: [Checkbox](komponenten/checkbox.md) und [Radiobutton](komponenten/radiobutton.md) als neue BaseFramework-Modulspezifikationen. Barrierefreiheit: WCAG-AA-Anforderungen `[verbindlich]`, AAA-Verschärfungen `[offen]`. Label und sichtbarer Fokus sind `[verbindlich]`; Pflicht, Fehlerzustand, Hover und Disabled `[optional]`.
* **Testlauf in zwei Beispielprojekten**: Beide Spezifikationen gegen die bestehende Code-Umsetzung und die bestehende Figma-Bibliothek gehalten und in je einer Test-Kopie der Figma-Datei konkret gebaut. Ergebnis: Die Spezifikationen tragen; **keine neuen Tokens** nötig, alle Rollen über bestehende markeneigene Tokens abgedeckt. Konventionen statt Token: 1 px Rahmen, Fokus-Ring 2 px mit 2 px Abstand. Darstellung im Browser nicht geprüft. Details im Design Wiki des jeweiligen Projekts, nicht in diesem Repo.
