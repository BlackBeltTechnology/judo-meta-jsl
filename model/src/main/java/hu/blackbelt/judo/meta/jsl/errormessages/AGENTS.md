# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/errormessages`

Xtext message providers for JSL: syntax errors and unresolved-reference diagnostics. Both rely on the Xtext defaults for the message text.

| File | Purpose |
| --- | --- |
| `JslDslLinkingDiagnosticMessageProvider.xtend` | Extends `LinkingDiagnosticMessageProvider`. Overrides `getUnresolvedProxyMessage` only to return the default diagnostic unchanged; adds no JSL-specific text. |
| `JslDslSyntaxErrorMessageProvider.xtend` | Implements `ISyntaxErrorMessageProvider`. Value-converter errors with a range (`hasRange`) get `SYNTAX_DIAGNOSTIC_WITH_RANGE` and `offset:length` as data. Other errors get `SYNTAX_DIAGNOSTIC`. `createRangedSyntaxErrorMessage` builds the ranged one. |
