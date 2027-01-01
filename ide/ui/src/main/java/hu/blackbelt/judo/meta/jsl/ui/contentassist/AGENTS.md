# AGENTS.md — `ide/ui/src/main/java/hu/blackbelt/judo/meta/jsl/ui/contentassist`

Eclipse content-assist provider of the JSL editor.

| File | Purpose |
| --- | --- |
| `JslDslProposalProvider.xtend` | Xtend `JslDslProposalProvider` extending `AbstractJslDslProposalProvider`. `completeKeyword` skips `FILTERED_KEYWORDS` only when the current model is a `ModelDeclaration`, and `FILTERED_TERMINALS` always. `completeNamed_Name` offers Transfer, View and Table snippets built from the model's entities and transfers. The UIMenu snippet is commented out. |
