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
