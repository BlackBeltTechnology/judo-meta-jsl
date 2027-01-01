# AGENTS.md — `generator-maven-plugin/src/main/java/hu/blackbelt/judo/meta/jsl/generator/maven/plugin`

Maven mojos of the JSL generator (`create`, `generate`, `clean`, `checksum`, `resetChecksum`, `synchronizeGitignore`) and their shared base class and resolver.

| File | Purpose |
| --- | --- |
| `AbstractJslDslProjectMojo.java` | Abstract base of all mojos. `execute()` loads JSL from `sources`, `scanSources` or `jslModel`, validates with `checkErrors`, saves `<name>-jsl.model` to `srcModelTarget`, then calls `performExecutionOnJslDslParameters`. Fails on zero or several root models; the several-models message joins names with no separator. |
| `ArtifactResolver.java` | `@Builder` resolver for `mvn:` URLs and local paths: `getArtifact` only warns for a missing file, `getResolvedTemplateDirectory` throws. `mvn:...!/sub/path` extracts that entry from .jar, .zip, .tgz, .tar.gz, .bz2 or .tar.bzip2. Its IOException catch reads `fileFromArchive`, which is still `null` there. |
| `JslDslCreateMojo.java` | Mojo `create` (`requiresProject = false`): writes `<modelName>.jsl` into `modelDirectory`, loads `versionProperties` into `uris` and template variables, then calls `generateToDirectory`. `provideUriMap` resolves every `uris` entry as a template directory. Calls `sources.clear()` on the inherited list. |
| `JslDslProjectCalculateChecksumMojo.java` | Mojo `checksum` (`GENERATE_RESOURCES`): calls `recalculateChecksumForDirectory` on `destination`, default `${project.basedir}`. `provideUriMap` returns `null`, so no template URIs are loaded. |
| `JslDslProjectCleanMojo.java` | Mojo `clean` (`CLEAN`): passes the builder to `cleanGeneratedFromChecksumInDirectory`. `destination` defaults to `${project.basedir}`. `provideUriMap` returns `null`. |
| `JslDslProjectGenerateMojo.java` | Mojo `generate` (`GENERATE_RESOURCES`): builds template variables in `variablePrecedence` order from project properties, `templateParameters`, `parameterFiles`, and environment. The `systemVariables` branch reads `System.getenv()`. Default list names `systemProperties`, which has no branch, so system properties are never read. |
| `JslDslProjectResetChecksumMojo.java` | Mojo `resetChecksum` (`CLEAN`): calls `resetChecksumsInDirectory` on `destination`. `provideUriMap` returns `null`, so no template URIs are loaded. |
| `JslDslProjectSynchronizeGitignoreMojo.java` | Mojo `synchronizeGitignore` (`PROCESS_RESOURCES`): calls `synchronizeGitignoreInDirectory` with `ignoredFiles` on `destination`. `ignoredFiles` has an empty default. `provideUriMap` returns `null`. |
| `ResourceList.java` | Classpath scanner `getResources(Log, Set<URL>, Pattern)`: lists files in `file:` directories and entries in JAR/ZIP files matching a regex. Non-`file` URLs are logged and skipped. A corrupt JAR throws `Error`; `listFiles()` result is not null-checked. |
