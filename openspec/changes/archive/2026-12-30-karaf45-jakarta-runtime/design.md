## Context

Part of feature: **karaf45-jakarta-runtime**

## Upstream Changes

## Upstream Module Changes

### cxf-jaxrs-application-manager

**API Surface:**

- `src/main/java/hu/blackbelt/jaxrs/CxfServerManager.java: public void startApplication(final Long applicationId, final Application application, final Bundle registeringBundle, final List<Object> providers)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public class BundleDelegatingClassLoader extends ClassLoader`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public Bundle getBundle()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public void bundleChanged(BundleEvent event)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Object load(ClassLoader cl, Bus b)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Extension cloneNoObject()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public class CxfOsgiActivator implements BundleActivator`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void start(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void stop(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void removedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void modifiedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public HttpService addingService(ServiceReference<HttpService> reference)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: public void updated(Dictionary properties) throws ConfigurationException`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public class CxfServerManagerTest`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void setUp() throws Exception`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bus getBus()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void tearDown()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleThatRegisteredTheApplication()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleOfApplicationClassWhenServiceIsAlreadyUnregistered()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void keepsBundleOnRestart()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Map<String, Object> getProperties()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public String get()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bundle getBundle()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`


**Files changed:** 27

- `AGENTS.md`

- `CHANGELOG.md`

- `README.md`

- `examples/echo/Echo.java`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/application-management/spec.md`

- `.../specs/cxf-server/spec.md`

- `.../specs/providers/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../hu/blackbelt/jaxrs/ApplicationManager.java`

- `.../java/hu/blackbelt/jaxrs/ApplicationStore.java`

- `.../java/hu/blackbelt/jaxrs/CxfServerManager.java`

- `.../java/hu/blackbelt/jaxrs/ServerManager.java`

- `.../hu/blackbelt/jaxrs/SharedProviderStore.java`

- `.../jaxrs/application/BasicApplication.java`

- `.../jaxrs/osgi/BundleDelegatingClassLoader.java`


### karaf-features


**Files changed:** 20

- `AGENTS.md`

- `karaf-features-apache-arrow/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-common/pom.xml`

- `karaf-features-common/src/main/feature/feature.xml`

- `karaf-features-eclipse-emf/pom.xml`

- `karaf-features-google/pom.xml`

- `karaf-features-google/src/main/feature/feature.xml`

- `karaf-features-jackson/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-jasperreports/pom.xml`

- `karaf-features-jxls/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-xdocreport/pom.xml`

- `.../src/main/feature/feature.xml`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### mapper


**Files changed:** 10

- `AGENTS.md`

- `README.md`

- `.../blackbelt/mapper/itest/CoercerServiceTest.java`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/features/spec.md`

- `.../specs/mapper-itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### openapi-generator-cxf-jaxrs-client-osgi-ds

**API Surface:**

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public class JakartaOutputTest`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static final TemporaryFolder OUTPUT = new TemporaryFolder()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static void generate()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedFilesDoNotUseOldApis()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedCodeUsesJakarta()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedPomTargetsCxf4()`


**Files changed:** 17

- `AGENTS.md`

- `README.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/codegen/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../codegen/JavaCXFClientOsgiDsCodegen.java`

- `.../resources/JavaJaxRS/cxf/osgi/ds/api.mustache`

- `.../JavaJaxRS/cxf/osgi/ds/api_test.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/model.mustache`

- `.../cxf/osgi/ds/modelServiceActivator.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pojo.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pom.mustache`

- `.../hu/blackbelt/openapi/JakartaOutputTest.java`


### osgi-asciidoc-converter


**Files changed:** 8

- `AGENTS.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### osgi-configuration-mapper

**API Surface:**

- `src/test/java/hu/blackbelt/configuration/mapper/DefaultTemplatedConfigSetTest.java: public void init() throws IOException, InvalidSyntaxException, InterruptedException`


**Files changed:** 12

- `AGENTS.md`

- `CONTRIBUTING.md`

- `README.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/configuration-mapper/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `src/main/bindings/SkipElementProperties.xjc`

- `.../OsgiTemplatedConfigurationSetHandler.java`

- `.../mapper/DefaultTemplatedConfigSetTest.java`


### java-embedded-compiler


**Files changed:** 22

- `AGENTS.md`

- `CONTRIBUTING.md`

- `README.md`

- `java-embedded-compiler-ecj/pom.xml`

- `.../compiler/ecj/EclipseCompilerUtilTest.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../src/test/resources/jakarta.ws.rs-api-4.0.0.jar`

- `.../src/test/resources/javax.ws.rs-api-2.1.1.jar`

- `java-embedded-compiler-jdt/pom.xml`

- `.../api/filemanager/JdtCompilerUtilTest.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../rest/northwind/services/CategoryInfo.java`

- `.../src/test/resources/jakarta.ws.rs-api-4.0.0.jar`

- `.../src/test/resources/javax.ws.rs-api-2.1.1.jar`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/integration-tests/spec.md`


### osgi-email


**Files changed:** 14

- `AGENTS.md`

- `README.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/integration-tests/spec.md`

- `.../specs/karaf-features/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `osgi-email-itest/pom.xml`

- `.../src/test/resources/test-features.xml`

- `osgi-email-karaf-features/pom.xml`

- `.../src/main/feature/feature.xml`

- `pom.xml`



## Module: judo-meta-jsl

### Module Architecture (from AGENTS.md)

# judo-meta-jsl — Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-meta-jsl
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4 with Tycho 4.0.13

1. **JSL (JUDO Specification Language)** is an XText-based domain-specific language for defining data models, business logic, and UI specifications on the JUDO platform.
2. The repository provides the full language toolchain: grammar definition, parser, scope resolver, validator, code formatter, and error message generator.
3. A Handlebars-based code generation engine transforms validated JSL models into output code using YAML-controlled template descriptors.
4. Eclipse IDE integration (editor, content assist, PlantUML preview) and Language Server Protocol servers (embedded fat JAR and web-based Monaco editor) provide developer tooling.
5. OSGi bundle packaging enables deployment into standard OSGi containers (Apache Karaf) for use in transformation pipelines.

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-meta-jsl/
├── model/                    # XText grammar, scoping, validation, formatting
├── model-test/               # JUnit 5 parser and model loading tests
├── generator-engine/         # Handlebars template-based code generation engine
├── generator-maven-plugin/   # Maven plugin wrapping the generator engine
├── generator-maven-plugin-test/ # Integration tests for the Maven plugin
├── ide/                      # Eclipse IDE support (parent module)
│   ├── ide-common/           # Content assist and shared IDE features
│   ├── ui/                   # Eclipse editor plugin
│   ├── preview-plantuml/     # PlantUML diagram preview
│   └── feature/              # Eclipse feature packaging
├── osgi/                     # OSGi bundle repackaging for non-Eclipse containers
├── osgi-itest/               # Karaf-based OSGi integration smoke tests
├── server-embedded/          # Standalone LSP fat JAR (Maven Shade)
├── server-web/               # Web-based Monaco editor with WebSocket LSP
├── feature/                  # Eclipse feature repository
├── site/                     # Eclipse P2 update site
├── docs/                     # AsciiDoc language documentation pages
└── images/                   # Diagrams and images
```

## Core Modules

### Language Definition

| Module | Type | Purpose |
|--------|------|---------|
| `model/` | eclipse-plugin | XText grammar (`JslDsl.xtext`), scoping providers, `JslDslValidator.xtend` (~99KB), formatting rules, error messages, and runtime support (`JslParser`, `TypeInfo`, `JslTerminalConverters`) |
| `model-test/` | jar | JUnit 5 tests for parsing (`JslDslParserTest`) and model loading (`JslDslModelLoaderTest`) using XText testing framework |

### Code Generation

| Module | Type | Purpose |
|--------|------|---------|
| `generator-engine/` | bundle (OSGi) | `JslDslGenerator` drives Handlebars templating with SpEL expressions. Loads YAML descriptors defining template-to-output mappings. Supports parallel processing. |
| `generator-maven-plugin/` | maven-plugin | Maven plugin wrapping the generator engine with `generate` goal. Supports layered template URIs, helper classes, and `@TemplateHelper`/`@ContextAccessor` annotation scanning. |
| `generator-maven-plugin-test/` | jar | Integration tests for the Maven plugin |

### Eclipse IDE

| Module | Type | Purpose |
|--------|------|---------|
| `ide/ide-common/` | eclipse-plugin | Content assist proposals and shared IDE functionality |
| `ide/ui/` | eclipse-plugin | Eclipse editor plugin with syntax highlighting |
| `ide/preview-plantuml/` | eclipse-plugin | PlantUML diagram generation from JSL models |
| `ide/feature/` | eclipse-feature | Packages IDE plugins as an installable Eclipse feature |

### OSGi & Distribution

| Module | Type | Purpose |
|--------|------|---------|
| `osgi/` | bundle | Repackages model for OSGi containers. `JslDslModelBundleTracker` tracks model bundles. |
| `osgi-itest/` | jar | Karaf smoke tests (Pax Exam) verifying OSGi deployability |
| `feature/` | eclipse-feature | Eclipse feature repository |
| `site/` | eclipse-repository | P2 update site with version-specific URLs |

### LSP Servers

| Module | Type | Purpose |
|--------|------|---------|
| `server-embedded/` | jar (fat JAR) | Standalone LSP server via Maven Shade. Main class: `org.eclipse.xtext.ide.server.ServerLauncher` |
| `server-web/` | jar (fat JAR) | WebSocket LSP server + Monaco editor frontend. Configurable host, port, context path, and WebSocket path. |

## Technology Stack

### Core Technologies

- **XText 2.39.0** — Language framework (grammar, parser, scoping, validation, serialization, LSP)
- **Xtend** — JVM language used for scoping, validation, and formatting implementations (compiles to Java)
- **Eclipse Modeling Framework (EMF)** — Ecore metamodel infrastructure for the JSL model
- **MWE2** (emf-mwe2-launch 2.15.0) — Model workflow engine that generates XText infrastructure from grammar

### Generation & Runtime

- **Handlebars** — Template engine for code generation
- **Spring 6.2.7 / SpEL** — Expression language for template parameter evaluation
- **Jackson 2.17.2** — JSON processing
- **SLF4J 2.0.16 / Logback 1.5.12** — Logging
- **Lombok 1.18.48** — Used in non-Eclipse modules only (Tycho incompatible)

### Build & Quality

- **Maven 3.9.4** with Maven Wrapper (`./mvnw`)
- **Tycho 4.0.13** — Maven-Eclipse bridge for OSGi/plugin builds
- **Surefire 3.5.1** — Test runner
- **JUnit 5.9.1** (Jupiter + Vintage engines)
- **Apache Karaf 4.4.7 / Pax Exam** — OSGi integration testing
- **Google Guice 5.1.0** — Dependency injection (XText runtime)

## Build Commands

```bash
# Full build and install (uses Maven Wrapper)
./mvnw clean install

# Run all tests
./mvnw clean test

# Run a single test class
./mvnw -pl model-test test -Dtest=JslDslParserTest

# Run a single test method
./mvnw -pl model-test test -Dtest=JslDslParserTest#testSpecificMethod

# Build a specific module
./mvnw -pl generator-engine clean install

# Update Eclipse P2 site category versions
./mvnw clean install -P update-category-versions -f site/pom.xml

# Set version across all modules (Maven + Eclipse)
./mvnw versions:set -DnewVersion=<VERSION>
./mvnw tycho-versions:update-eclipse-metadata
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Default active profile; includes all submodules |
| `sign-artifacts` | GPG-sign artifacts for release |
| `release-dummy` | Deploy to local dummy repository (testing) |
| `release-judong` | Deploy to JUDO Nexus repository |
| `release-central` | Deploy to Maven Central with Nexus staging |
| `generate-github-asciidoc-diagrams` | Generate PlantUML diagrams for GitHub rendering |
| `update-source-code-license` | Update license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Root POM defining all modules, dependency versions, and build profiles |
| `model/src/main/java/.../JslDsl.xtext` | The complete JSL grammar definition (~43KB) |
| `model/src/main/java/.../validation/JslDslValidator.xtend` | All language validation rules (~99KB) |
| `model/src/workflow/generateModel.mwe2` | MWE2 workflow for regenerating XText infrastructure |
| `logback-test.xml` | Shared test logging configuration (console appender, INFO level) |
| `Generate JSL.launch` | Eclipse launcher: regenerate language model |
| `Launch JSL.launch` | Eclipse launcher: test JSL in Eclipse runtime |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use `./mvnw`)

**Eclipse IDE (for language development):**
- m2e (Maven integration)
- Modeling Tools (EMF)
- XText, Xtend, MWE, MWE2 features

**Regenerating language infrastructure after grammar changes:**
1. In Eclipse: run `Generate JSL.launch`
2. Or run MWE2 workflow: `hu.blackbelt.judo.meta.jsl.model project src/workflow/generateModel.mwe2`
3. Generated code goes to `src/main/xtext-gen/`, `src/main/xtend-gen/`, `model/generated/` — do not edit manually

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master` (latest released version)
- **Versioning:** `1.0.3-SNAPSHOT` (current), uses semantic versioning
- **Branching Model:** GitFlow — see [CIFLOW.md](.github/CIFLOW.md) for details
- **CI/CD:** GitHub Actions (`build.yml` → `merge-pr-tagged.yml` → `create-release-on-master.yml`)
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)

## Important Notes

1. **No Lombok in Eclipse/Tycho modules.** Tycho does not support Lombok generation. Only non-Eclipse modules (generator-engine, osgi-itest) may use Lombok.
2. **Version duality.** Maven `1.0.0-SNAPSHOT` equals Eclipse `1.0.0.qualifier`. The Tycho Versions Plugin synchronizes these during builds.
3. **Generated code is extensive.** `src/main/xtext-gen/`, `src/main/xtend-gen/`, and `model/generated/` are all generated. Never edit these directories — they are regenerated by the MWE2 workflow.
4. **The validator is the largest file.** `JslDslValidator.xtend` at ~99KB contains all semantic validation rules. Changes here require careful testing.
5. **Template layering.** The generator engine supports layered template URIs — later URIs override earlier ones. Templates can be replaced, decorated (via `.override.hbs`), or excluded.
6. **P2 update sites are version-specific.** Each version gets its own update site URL at `https://nexus.judo.technology/repository/p2/judo-meta-jsl/{version}`.
7. **OSGi integration tests** use Karaf + Pax Exam and require a full `install` phase before running.

## Related Documentation

- [README.md](README.md) — Project introduction and quick start
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup, code structure, and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — Branch strategy, version policy, and CI/CD workflow details
- [generator-maven-plugin/README.md](generator-maven-plugin/README.md) — Generator plugin configuration reference
- [server-web/README.md](server-web/README.md) — Web editor setup and parameters
- [docs/pages/](docs/pages/) — JSL language reference documentation (AsciiDoc)


## Design

## Context

The largest and riskiest step of the Java 25 work. It is done on Java 21, so that it can be released and used on its own.

## Goals / Non-Goals

**Goals:** the same application behaviour on Karaf 4.5, proven by the same tests.
**Non-Goals:** supporting `javax` and `jakarta` applications in one container.

## Decisions

**D1 One coordinated branch.** All modules move on one feature branch in rank order. Merging half of it would leave `develop` without a working platform. Pull requests merge upstream first, in one session.

**D2 Mechanical conversion first.** One commit per module contains only the scripted package change. Manual fixes follow in separate commits, so that reviewers can skip the first one. The script is `convert-jakarta.py`. Run on all 39 modules on 2026-12-30 it left two places for a manual change, and a second run changed nothing. It also removes the CXF features from `test-features.xml`: the tests of the model modules install them without need, and do not start on Karaf 4.5 with them.

**D3 Convert three APIs only.** `javax.ws.rs`, `javax.servlet` and `javax.xml.bind` become `jakarta`. The trial ran with everything else on `javax`: `annotation`, `inject`, `mail`, `json`, `validation`, `transaction`. OSGi `Import-Package` ranges, SCR descriptors, `feature.xml` files, templates (`*.hbs`) and string literals are converted too.

**D4 Old JAXB for libraries.** A library that needs `javax.xml.bind` gets it from the ServiceMix bundles, as in the trial. docx4j is the known open case (finding F13).

**D5 No maintenance of the old line.** Decided by Robert Csakany on 2026-12-30: no support for the old Karaf, so there are no maintenance branches. Published `javax` releases stay available, but get no fixes. Because of that, `develop` must stay releasable until all pull requests are ready: they are merged together, and the last release before the merge is named in the migration guide. The 18 modules whose published result changes get the next major version. The 20 script-only modules and `judo-meta-jsl` change only their tests and keep their version, because a new major version of a model would force everything that uses it to be rebuilt.

**D6 JNG-6488 step 3 comes first.** Guice 6 and Guava 33 change the same Karaf features. JNG-6488 is done.

**D7 One variant.** Only the Jakarta variant is published, no `javax` twin per release. `guice-cxf` and `guice-jetty` move to CXF 4 and Jetty 12 together with the rest, coordinated with `standalone-guice-runtime`, which is developed at the same time.

**D9 What the script alone is enough for.** Tried on JDK 21 with the published versions of the other modules: 20 modules build and pass their tests after the script. In 17 of them the log confirms Karaf 4.5.1. `judo-meta-query` and `mapper` pass, but keep no Karaf log. `judo-rdbms-schema` has no test in Karaf. `osgi-email`, `judo-tatami` and `judo-meta-jsl` need more, see their module tasks.

**D10 CXF features belong to `karaf-features`.** All other feature files for third-party libraries are there. The repository is `mvn:hu.blackbelt.karaf.features/apache-cxf-features/${karaf-features-version}/xml/features`; it replaces `mvn:org.apache.cxf.karaf/apache-cxf/...` and needs `jackson-features` next to it. The feature names stay the same, but only the ones JUDO uses exist.

**D11 Branch versions.** The local build uses the snapshots of the other modules, but CI uses the versions in `pom.xml`. After each group of ranks, the `<name>-version` properties of the next modules are set to the versions published from this branch (`..._feature_JNG_6548_Karaf45Jakarta`). Otherwise their CI runs with the old `develop` versions and fails. The release after the merge replaces them.

**D8 Known start problem.** Starts of Northwind sometimes stall, also on Karaf 4.4 (JNG-6526). A stalled start is repeated and counted, not treated as a failure of this change.

## Risks / Trade-offs

- Spring stays on 5.3, which gets no free updates any more. Spring 6 needs Jakarta transactions, but Pax TransX is still `javax`.
- PostgreSQL, the reference projects, frontends and performance were not part of the trial.
- Missing `Import-Package` changes only show at runtime. Integration tests must start every feature, not only compile.
- 39 modules on one branch drift from `develop`. The branch should be short-lived.

## Batch run

JDK 21. Expect stops: this change is not mechanical everywhere.

