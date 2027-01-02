# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/generator`

Xtext generator for JSL. It turns a `ModelDeclaration` into PlantUML text. The generator entry point currently writes no file.

| File | Purpose |
| --- | --- |
| `JslDslGenerator.xtend` | `doGenerate` builds a `.plantuml` filename from the resource URI and writes nothing. The `fsa.generateFile` call is commented out, and the injected `JsldslDefaultPlantUMLDiagramGenerator` is unused. |
| `JslDslOutputConfigurationProvider.xtend` | Provides one output configuration, `IFileSystemAccess.DEFAULT_OUTPUT`, with directory `./diagram`. Sets override, create-directory and clean-derived flags to true. |
| `JsldslDefaultPlantUMLDiagramGenerator.xtend` | Renders a `ModelDeclaration` as PlantUML: `generate(ModelDeclaration, String style)`, plus entity, transfer, enum, data type and actor fragments. `defaultStyle()` holds the skin. Bodies were not read line by line. |
