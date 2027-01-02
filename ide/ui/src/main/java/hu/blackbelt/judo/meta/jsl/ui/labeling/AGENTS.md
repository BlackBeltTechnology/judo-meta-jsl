# AGENTS.md — `ide/ui/src/main/java/hu/blackbelt/judo/meta/jsl/ui/labeling`

Label providers of the JSL editor, for EObjects and for resource descriptions.

| File | Purpose |
| --- | --- |
| `JslDslDescriptionLabelProvider.xtend` | Extends `DefaultDescriptionLabelProvider` without overrides. The `text` and `image` overrides are commented out, so labels come from the default provider. |
| `JslDslLabelProvider.xtend` | Extends `DefaultEObjectLabelProvider`. `@Inject` constructor takes an `AdapterFactoryLabelProvider` delegate. The `text` and `image` examples are commented out and use `Greeting`. |
