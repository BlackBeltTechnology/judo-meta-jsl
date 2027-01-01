# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/runtime`

Java runtime API for parsing and type-checking JSL outside the Eclipse tooling. Entry points are static methods on `JslParser`.

| File | Purpose |
| --- | --- |
| `JslParseException.java` | `RuntimeException` carrying `Map<IParseResult, Collection<Issue>>` from `getErrors()`. `getMessage()` dereferences `errors` after its null check, so a null map throws a NullPointerException. |
| `JslParser.java` | Static parse and load entry points: `loadJslFromStream`, `loadJslFromString`, `loadJslFromFile`, `getModelFromStrings`, `getRootModelDeclarations`. Throws `JslParseException` on validation errors. Injector is created lazily and held statically. |
| `JslStreamSource.java` | Pairs an `InputStream` with a `URI`, returned by `getStream` and `getResourceUri`. Plain holder: does not close the stream. |
| `JslTerminalConverters.java` | Extends `DefaultTerminalConverters` with JSL converters such as `getIDConverter`, `JSLID` and `getStringLiteralConverter`. `valuesToEscape` holds `self`, `true`, `false` and `not`. |
| `TypeInfo.java` | Static type resolver: `getTargetType` overloads for expressions, features, navigation and literals. `isCompatible` and `isOrderable` check results. Null or unresolved inputs often give an `UNDEFINED` type; some unhandled kinds throw `IllegalArgumentException`. `print()` writes to `System.out`. |
