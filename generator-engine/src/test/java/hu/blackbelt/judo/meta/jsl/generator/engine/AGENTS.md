# AGENTS.md — `generator-engine/src/test/java/hu/blackbelt/judo/meta/jsl/generator/engine`

Unit tests and test helpers of the engine package `hu.blackbelt.judo.meta.jsl.generator.engine`.

| File | Purpose |
| --- | --- |
| `JslDslGeneratorTest.java` | Single JUnit 5 test `testFileIgnore` of `getIgnoredFileMatcher` from `JslDslGenerator`. Patterns `pom.xml` and `**/pom.xml` match at root and nested paths; `readme.txt` must not match. Covers only these patterns. |
| `TestHelper.java` | Template helper `TestHelper` (`@TemplateHelper`, extends `StaticMethodValueResolver`) with static name helpers `plainName`, `pathName`, `path`, `packageName`, `fQName(TransferDeclaration)`, `modelName`, `fqClass` (`@Deprecated`), `fqClassWithoutModel`. `packageName` returns `null` when the name has two or fewer `::` tokens. |
| `TestModel2TemplateTest.java` | JUnit test `testCreateApplication` generates the northwind model with `JslDslGenerator` and checks actor files with `linesOf`. Its three `assertThat(!new File(...).exists())` calls have no matcher, so they check nothing. `tearDown` saves `<name>-jsl.model` under `target/test-classes`. |
