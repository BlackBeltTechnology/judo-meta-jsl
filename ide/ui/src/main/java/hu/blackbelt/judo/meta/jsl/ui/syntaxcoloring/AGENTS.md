# AGENTS.md — `ide/ui/src/main/java/hu/blackbelt/judo/meta/jsl/ui/syntaxcoloring`

Syntax colouring of the JSL editor: token colour styles and the semantic highlighting calculator.

| File | Purpose |
| --- | --- |
| `HighlightingConfiguration.java` | `IHighlightingConfiguration` with `configure` that registers eight style ids (`DEFAULT_ID`, `KEYWORD_ID`, `FEATURE_ID`, `ATTRIBUTE_ID`, `OPERATOR_ID`, `CONSTANT_ID`, `COMMENT_ID`, `ANNOTATION_ID`). Colours are hard-coded RGB values in the `TextStyle` methods. |
| `JslDslSemanticHighlightCalculator.java` | Semantic highlighter: `provideHighlightingFor` walks the parse tree and maps rule names to style ids through sets like `declarartions` and `constants`. `KW_ENUM` is in `declarartions` and `constants`, `KW_CREATE` in `attributes` and `constants`; `attributes` needs a `type` assignment, `declarartions` model level; the first matching check wins. |
