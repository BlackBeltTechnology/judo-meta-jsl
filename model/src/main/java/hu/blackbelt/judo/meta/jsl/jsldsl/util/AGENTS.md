# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/jsldsl/util`

EMF resource classes for the JSL model. Both are thin wrappers over the XMI base classes.

| File | Purpose |
| --- | --- |
| `JsldslResourceFactoryImpl.java` | Extends `XMIResourceFactoryImpl` with an empty body. Adds no JSL-specific resource handling. |
| `JsldslResourceImpl.java` | Extends `XMIResourceImpl`. Only the constructor `JsldslResourceImpl(URI)` exists, and it delegates to `super`. |
