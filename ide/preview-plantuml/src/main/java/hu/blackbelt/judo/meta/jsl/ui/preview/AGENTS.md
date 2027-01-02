# AGENTS.md — `ide/preview-plantuml/src/main/java/hu/blackbelt/judo/meta/jsl/ui/preview`

PlantUML diagram preview for JSL models in the Eclipse editor: the diagram intent and its intent provider.

| File | Purpose |
| --- | --- |
| `JslDslDiagramIntent.java` | `AbstractDiagramIntent<ModelDeclaration>` whose `getDiagramText()` calls `generator.generate(source, null)`. An exception is printed with `printStackTrace` and `getDiagramText()` returns `null`. |
| `JslEditorDiagramIntentProvider.java` | Extends `AbstractDiagramIntentProvider`, supports only `jsl` paths. `modelExtractor` returns the root `ModelDeclaration` only when its resource has no errors, else `null`. `getDiagramInfos` returns `null` for a non-`XtextEditor` part or a `null` model. |
