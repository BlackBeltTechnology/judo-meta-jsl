# AGENTS.md — `ide/ui/src/main/java/hu/blackbelt/judo/meta/jsl/ui`

Eclipse UI layer of the JSL Xtext editor. Holds the UI module; features sit in its sub-packages.

| File | Purpose |
| --- | --- |
| `JslDslUiModule.xtend` | Xtend UI module with constructor `new(AbstractUIPlugin)`. `bindIHighlightingConfiguration()` returns `HighlightingConfiguration`; `bindSemanticHighlightingCalculator()` returns `JslDslSemanticHighlightCalculator`. |
