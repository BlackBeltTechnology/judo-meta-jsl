# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/scoping`

Xtext scoping for JSL: which names a reference may resolve to, how imports and the synthetic `judo::types` and `judo::functions` models are exposed, and the resource index.

| File | Purpose |
| --- | --- |
| `JslDslGlobalScopeProvider.xtend` | Extends `DefaultGlobalScopeProvider`. Import references get judo function and type models. For other references, indexed objects and judo types pass only if they match an import; judo function objects are added unfiltered. `typeOnly` is defined but not used in this file. |
| `JslDslImportNormalizer.xtend` | `ImportNormalizer` with an optional alias. With an alias, `resolve` maps only a two-segment `alias::name` to the imported namespace; with a null alias it prefixes any non-empty name. `deresolve` returns null for names outside the import prefix. |
| `JslDslImportedNamespaceAwareLocalSocpeProvider.xtend` | Local scope provider. Adds implicit wildcard import `judo::functions` and one `JslDslImportNormalizer` per `allImports` entry. `getScope` walks up to the resource scope. Class name keeps the `Socpe` typo. |
| `JslDslIndex.xtend` | Index helpers over `IResourceDescriptions`: model declarations, `getAllImports` (parses `imports` user data), visible containers. `getImportedModelDeclarationFullyQualifiedName` ignores its `model` argument. |
| `JslDslQualifiedNameConverter.xtend` | Qualified-name converter with delimiter `::`. Returns null for null input in both directions. |
| `JslDslScopeProvider.xtend` | Scope provider, 511 lines. Dispatches per reference type to `scope_*` helpers such as `scope_Navigation`, `scope_Containments` and `scope_FilterByForm`. Many `UI*` and transfer cases are commented out. |
| `JslResourceDescriptionStrategy.xtend` | Extends `DefaultResourceDescriptionStrategy`. `indexInfo` stores `fullyQualifiedName`, `imports` and `oppositeName` as user data. `oppositeName` is set only when `opposite` is an `EntityRelationOppositeInjected`, then cast to it. |
| `JudoFunctionsProvider.xtend` | Builds synthetic `judo::functions` model text in `model()` and caches descriptions in static fields `descriptions` and `judoFunctions`. Caches are never reset. |
| `JudoTypesProvider.xtend` | Same pattern for `judo::types`, synthetic resource `_synthetic.jsl`, static caches `descriptions` and `judoTypes`. `getScope(parent, reference, filter)` filters the cached descriptions on each call. |
| `ResourceDescriptionsWrapper.xtend` | Wraps `IResourceDescriptions` and adds one extra `IResourceDescription` (`provider`) to `getAllResourceDescriptions`, `getResourceDescription` and the no-argument `getExportedObjects`; the by-type, by-name and by-object queries skip it. `getResourceSet` prefers the wrapped set, else the fallback. |
