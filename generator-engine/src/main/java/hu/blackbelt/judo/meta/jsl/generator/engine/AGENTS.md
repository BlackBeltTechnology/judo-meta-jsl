# AGENTS.md — `generator-engine/src/main/java/hu/blackbelt/judo/meta/jsl/generator/engine`

Generator engine for JSL (Judo Service Language) models: the generator facade, its parameter builder, a buffered logger and the log-level mapping.

| File | Purpose |
| --- | --- |
| `BufferedSlf4jLogger.java` | Slf4j `Logger` buffering into `logEntries`; `flush()`, `close()` or `sendToLogger(Logger)` replay. Formats with `String.format`, not `{}`. Buffers only enabled levels; `warn` with two args or varargs is gated on `isInfoEnabled()`, so lost at WARN level. `error(String)` with null throws NPE. |
| `JslDslGenerator.java` | `@Slf4j` generator facade. `execute(JslDslGeneratorParameter)` wraps a null `log` in `BufferedSlf4jLogger` and closes it afterwards. Also `generateToDirectory`, `resetChecksumsInDirectory`, `cleanGeneratedFromChecksumInDirectory`, `synchronizeGitignoreInDirectory`, `recalculateChecksumForDirectory`. Name helpers: `generalizeName`, `toCamelCase`, `firstToUpper`. |
| `JslDslGeneratorParameter.java` | Lombok builder `jslDslGeneratorParameter()`. Required: `jslDslModel`, `actorTypeTargetDirectoryResolver`, `targetDirectoryResolver`. `validateChecksum` defaults to true; `log` has no default and may stay null. |
| `LogLevel.java` | Enum `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`. `getMatchingLogLevels(LogLevel)` returns the levels it enables. `determinateLogLevel(Logger)` reads the enabled levels of a slf4j logger and falls back to `INFO`. |
