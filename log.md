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

* **Neues Modul [Checkbox](komponenten/checkbox.md)**: Optionen einzeln an- und abwählen.
* **Neues Modul [Radiobutton](komponenten/radiobutton.md)**: genau eine Option aus einer Gruppe wählen.
* **Neues Modul [Select](komponenten/select.md)**: eine Option aus einer aufklappbaren Liste wählen.
* **Neues Modul [Eingabefeld](komponenten/eingabefeld.md)**: Text in einer Zeile eingeben.
* **Neues Modul [Textfeld mehrzeilig](komponenten/textarea.md)**: längeren Text eingeben.
* **Barrierefreiheit in Formularen**: Die Stufe AA der WCAG 2.2 ist verbindlich. Über die strengere Stufe AAA entscheidet jedes Projekt selbst.

## 2026-12-10

* **Neues Modul [Button](komponenten/button.md)**: löst eine Aktion aus oder führt zu einem Ziel.
* **Neues Modul [Link](komponenten/link.md)**: Text mit optionalem Icon, der zu einem Ziel führt oder eine Aktion auslöst.
* **Neues Modul [Tabelle](komponenten/tabelle.md)**: Daten in Zeilen und Spalten.
* **Neues Modul [Brotkrumen](komponenten/brotkrumen.md)**: Weg von der Startseite bis zur aktuellen Seite.
* **Abgleich mit aktuellen Web-Empfehlungen** (modern-web-guidance): Wo WCAG mehrere Lösungen erlaubt, geben sie den Ausschlag.

## 2026-12-11

* **Neues Modul [Textblock](komponenten/textblock.md)**: Text mit optionaler Überschrift, Listen und Links.
* **Neues Modul [Bild](komponenten/bild.md)**: einzelnes Bild mit Alternativtext, optional mit Bildunterschrift und Urheberangabe.
* **Neues Modul [Teaser](komponenten/teaser.md)**: Karte, die auf ein Ziel verweist.
* **Neues Modul [Slider](komponenten/slider.md)**: Reihe gleichartiger Elemente zum Blättern.
* **Neues Modul [Mediengalerie](komponenten/mediengalerie.md)**: mehrere Bilder und Videos zu einem Thema.
* **Neues Modul [Video](komponenten/video.md)**: einzelnes Video mit Vorschaubild und Abspiel-Knopf.
* **Neuer Standard [Typografie-Rollen](standards/typografie.md)**: Er legt fest, welche Textarten es gibt und wie ihre Tokens heißen. Wie groß eine Überschrift aussieht, ist unabhängig von ihrer Ebene in der Gliederung.
* **Abstände in Texten**: Zwei neue Tokens sind verbindlich, `size/map/article/copy/gap` zwischen Absätzen und `size/map/article/section/gap` vor Zwischenüberschriften.
* **Verbindlich oder offen**: Die [Statusmarkierungen](standards/statusmarkierungen.md) erklären jetzt, wann eine Regel verbindlich ist und wann das Projekt entscheidet. Danach wurden alle Module geprüft und fehlende Regeln zur Barrierefreiheit ergänzt.
* **[Button](komponenten/button.md) und [Link](komponenten/link.md)**: Das Icon wird über eine einzige Auswahl gesetzt: `Icon` = `None`/`Start`/`End`.
* **[Teaser](komponenten/teaser.md)**: Text und Überschrift dürfen gekürzt werden, wenn man die Kürzung sieht und Screenreader den ganzen Text vorlesen.
* **Hover entfernt** (Teaser, Slider): Das ist reine Gestaltung und Sache des Projekts.

## 2026-12-14

* **Neues Modul [Lightbox](komponenten/lightbox.md)**: zeigt Bilder und Videos groß über der Seite.
* **EU-Recht wird mitgeprüft**: Was das Gesetz verlangt, ist verbindlich. Neu ist: Eine Einwilligung ist nie vorab angehakt ([Checkbox](komponenten/checkbox.md)), der Bestell-Button nennt die Zahlungspflicht ([Button](komponenten/button.md)), und bezahlte Inhalte sind als „Anzeige“ gekennzeichnet ([Teaser](komponenten/teaser.md)).
* **KI-Kennzeichnung und Urheberangabe** ([Bild](komponenten/bild.md), [Video](komponenten/video.md), [Teaser](komponenten/teaser.md), [Slider](komponenten/slider.md), [Mediengalerie](komponenten/mediengalerie.md)): Eine nötige KI-Kennzeichnung ist immer sichtbar und lässt sich nicht abschalten. Ob die Urheberangabe erscheint, entscheidet das Projekt.
* **[Video](komponenten/video.md)**: Hat jemand ein Video angehalten, startet es nicht wieder von selbst. Für selbst startende Videos gibt es die neue Property `Autoplay`.
* **[Teaser](komponenten/teaser.md)**: Das Projekt entscheidet, ob die ganze Karte klickbar ist oder nur der Button. Empfohlen ist die ganze Karte.
* **Module vereinfacht**: Entfallen sind
  * `Inverted` im Button,
  * Read-only, Zeichenzähler und `Disabled` in Formularfeldern, Checkbox und Radiobutton,
  * Dachzeile, Einleitung und Zitat im Textblock,
  * automatisches Weiterblättern im Slider,
  * stehende Kopfzeile und gestapelte Darstellung in der Tabelle.
* **[Akkordeon](komponenten/akkordeon.md)**: Standardmäßig können mehrere Bereiche gleichzeitig offen sein. Beim Laden der Seite sind alle geschlossen.
* **Alle Module einheitlich aufgebaut**: Zu jeder offenen Entscheidung gibt es eine Empfehlung mit Begründung. Jedes Modul nennt die Texte, die übersetzt werden müssen.

## 2026-12-15

* **Neues Modul [Kontakt](komponenten/kontakt.md)**: Kontaktangaben einer Person, einer Stelle oder eines Orts.
* **Neues Modul [Skiplinks](komponenten/skiplinks.md)**: Sprunglinks am Seitenanfang für Tastatur und Screenreader.
* **Neues Modul [Dialog](komponenten/dialog.md)**: Fenster über der Seite mit Überschrift und freiem Inhalt.

## 2026-12-16

* **Neues Modul [Laufband](komponenten/laufband.md)**: kurze Meldungen, die von selbst durchlaufen.
* **Neues Modul [Fußbereich](komponenten/fussbereich.md)**: Bereich am Ende jeder Seite.
* **Neues Modul [Kopfbereich](komponenten/kopfbereich.md)**: Bereich am Anfang jeder Seite mit Logo und Zugang zur Navigation.
* **Neues Modul [Hauptnavigation](komponenten/hauptnavigation.md)**: Einträge zu den wichtigsten Bereichen der Website.

## 2026-12-21

* **Widersprüche behoben**: Alle 24 Module geprüft und angeglichen.
* **Module unabhängig von der Technik beschrieben**: Technik- und Markennamen sind entfernt. WCAG-Nummern stehen nur noch dort, wo WCAG die Regel wirklich verlangt.
* **[Tabelle](komponenten/tabelle.md)**: Ob der Tabellentitel beim Scrollen stehen bleibt, entscheidet jetzt das Projekt.
* **Property umbenannt**: `Legend` heißt jetzt `Group label` ([Checkbox](komponenten/checkbox.md), [Radiobutton](komponenten/radiobutton.md)).

## 2026-12-22

* **Neues Modul [Reiter](komponenten/reiter.md)**: zwischen Inhalten an derselben Stelle umschalten.
* **Neues Modul [Sprachwahl](komponenten/sprachwahl.md)**: dieselbe Seite in einer anderen Sprache aufrufen.
* **Neues Modul [Suche](komponenten/suche.md)**: Suchfeld mit Trefferseite.
* **Barrierefreiheit an einem Ort**: Die gemeinsamen Regeln stehen jetzt im neuen Standard [Barrierefreiheit](standards/barrierefreiheit.md). In den Modulen steht nur noch, was dort zusätzlich gilt.
* **Verhalten ist festgelegt**: Regeln zum Verhalten sind jetzt verbindlich statt offen. Auch „Bewegung reduzieren“ ist verbindlich.
* **Figma-Properties vereinheitlicht**: Ein BOOLEAN blendet nur etwas ein oder aus, eine VARIANT ändert das Aussehen.
* **Farben einheitlich benannt**: Farbrollen heißen in allen Modulen gleich. Jedes Projekt braucht eine Fokusfarbe mit dem Namen `focus`. Zustände stehen im Namen vor der Rolle ([Token-Namensstandard](standards/token-naming-standard.md)).
* **[Hauptnavigation](komponenten/hauptnavigation.md)**: Sie wird als Menüleiste nach einem Beispiel des W3C gebaut. Nur hier gibt das Base Framework auch die Bauweise vor.
* **[Akkordeon](komponenten/akkordeon.md)**: Die Titel müssen keine Überschriften mehr sein, weil WCAG es nicht verlangt.
* **Lücken geschlossen**: Alle 27 Module durchgesehen und fehlende Regeln zu Bedienung und Barrierefreiheit ergänzt.
* **Fertige Browser-Elemente sind erlaubt**: Regeln, die strenger als WCAG sind und sie ausschließen würden, gelten nur noch für selbst gebaute Elemente.
* **Abgleich mit aktuellen Web-Empfehlungen** (modern-web-guidance): 12 Punkte übernommen.

## 2026-12-23

* **Neues Modul [Hero](komponenten/hero.md)**: großer Einstieg am Anfang einer Seite, mit Bild, Video oder Slider.
* **Neues Modul [Filter](komponenten/filter.md)**: eine Liste auf passende Einträge eingrenzen.
* **Neues Modul [Zitat](komponenten/zitat.md)**: Aussage einer Person oder aus einer Quelle hervorheben.
* **Neues Modul [Datumsfeld](komponenten/datumsfeld.md)**: ein Datum oder einen Zeitraum eintippen oder im Kalender wählen.
* **Standards vereinfacht**: [Statusmarkierungen](standards/statusmarkierungen.md), [Barrierefreiheit](standards/barrierefreiheit.md), [Typografie-Rollen](standards/typografie.md) und die Farbregeln im [Token-Namensstandard](standards/token-naming-standard.md) sind kürzer und einfacher geschrieben.
* **[Barrierefreiheit](standards/barrierefreiheit.md)**: Zwei Regeln der WCAG ergänzt, zu Inhalten beim Darüberfahren und zu Hoch- und Querformat. Neu geregelt ist auch, wohin der Fokus geht, wenn ein Element verschwindet, und was Escape bei verschachtelten Bereichen zuerst schließt.
* **[Typografie-Rollen](standards/typografie.md)**: Die eigene Rolle für Zitate ist entfallen, weil die vorhandenen Textrollen reichen. Der Token-Pfad für den Schriftschnitt ist korrigiert.
* **[Reiter](komponenten/reiter.md)**: Die Seitensuche im Browser findet jetzt verbindlich auch Text in verborgenen Bereichen.
* **[Dialog](komponenten/dialog.md), [Lightbox](komponenten/lightbox.md), [Video](komponenten/video.md)**: Der Fokus geht nicht mehr verloren, wenn ein Knopf verschwindet. Ein Video hält auch an, wenn sein Reiter oder Akkordeon geschlossen wird.
* **[Slider](komponenten/slider.md)**: Blättert er von selbst weiter, wird das nicht angesagt. Angehalten bleibt er stehen, bei „Bewegung reduzieren“ startet er im Stillstand.
* **[Kopfbereich](komponenten/kopfbereich.md)**: Eine Sprachwahl im geöffneten Menü schließt das Menü nicht. Beim Öffnen des Menüs bleibt der Fokus auf dem Menü-Knopf.
* **[Teaser](komponenten/teaser.md)**: Lädt eine Liste weitere Teaser nach, springt der Fokus auf den ersten neuen, und die neue Anzahl wird vorgelesen.
* **[Übersicht der Komponenten](komponenten/komponenten.md)**: Sie zeigt zu jedem Modul nur noch den Status.
* **Praxistest**: Mit dem Base Framework wurden Testseiten für vier echte Projekte gebaut: eine Themenseite, eine Landingpage, eine Liste mit Filter und ein Formular. Alle vier ließen sich umsetzen. Zwei fehlende Regeln fielen dabei auf und sind oben bei Kopfbereich und Teaser ergänzt.
