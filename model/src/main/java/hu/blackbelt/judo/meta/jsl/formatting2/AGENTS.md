# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/formatting2`

Xtext formatter for JSL, built on the `formatting2` API. Only a small part of the grammar is covered.

| File | Purpose |
| --- | --- |
| `JslDslFormatter.xtend` | Extends `AbstractFormatter2`. Dispatch `format` methods exist only for `TernaryOperation` and `BinaryOperation`. They format operands but set no spacing or line rules, so other nodes use Xtext defaults. |
