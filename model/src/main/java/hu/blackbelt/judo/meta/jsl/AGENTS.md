# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl`

Xtext language root for `jsl`: grammar, MWE2 workflow, Guice bindings and project-config glue. Parser, scope and type code lives in the subdirectories.

| File | Purpose |
| --- | --- |
| `GenerateJslDsl.mwe2` | Xtext MWE2 workflow for `hu.blackbelt.judo.meta.jsl.JslDsl`. First `XtextGenerator` enables only `eclipsePlugin` (`hu.blackbelt.judo.meta.jsl.ide.ui`); `runtime`, `runtimeTest`, `genericIde`, `eclipsePluginTest` and `web` are disabled there, and `web` alone has `overwriteSrc = true`. A second component, `Generate runtime`, enables `runtime`. |
| `JslDsl.xtext` | Xtext grammar, 1624 lines. Root rule `ModelDeclaration`; `Expression` starts at line 768. Keywords are mostly `KW_*` terminals (130); `'self'` and `'oldselector'` are literals in parser rules. |
| `JslDslRuntimeModule.xtend` | Guice module. Binds the delegate scope provider to `JslDslImportedNamespaceAwareLocalSocpeProvider` and the qualified-name converter to `JslDslQualifiedNameConverter`. Binds `IOutputConfigurationProvider` as singleton; `JslTerminalConverters` is the value converter. |
| `JslDslStandaloneSetup.xtend` | `JslDslStandaloneSetup.doSetup()` creates the injector and registers EMF resources. Extends the generated `JslDslStandaloneSetupGenerated`. |
| `JslXtextProjectConfig.java` | Extends `StandardProjectConfig`; overrides `computeSrcGen` and `computeName`. With Maven layout, generic IDE sources go to `../ide-common`; Eclipse plugin sources go to `../ui` in any layout. Sub-project names are `ide/ide-common` and `ide/ui`. |
