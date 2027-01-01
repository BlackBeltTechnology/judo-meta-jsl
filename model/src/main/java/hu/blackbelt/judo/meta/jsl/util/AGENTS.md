# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/util`

Shared Xtend extension methods over the JSL AST, used by scoping, the runtime and the generator.

| File | Purpose |
| --- | --- |
| `JslDslModelExtension.xtend` | Extension methods, 648 lines. Entity, transfer and relation accessors (`getStoredRelations`, `getAllOppositeRelations`, `getAllMembers`). Lookups `entityByName`, `memberByName`. Flags `isRequired`, `isAbstract`, `isEager`, `isAggregation`. `getMaxFileSizeValue` and `parentContainer(EObject, Class)`. |
