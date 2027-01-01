# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/jsl/osgi/itest`

PAX Exam integration tests for the JSL OSGi bundle running in Karaf, with shared Karaf setup helpers.

| File | Purpose |
| --- | --- |
| `JslModelLoadITest.java` | PAX Exam test `JslModelLoadITest`: `config()` installs Karaf and the `hu.blackbelt.judo.meta.jsl.osgi` maven bundle. `testBundleActive` asserts the bundle state is `Bundle.ACTIVE`. The injected `LogService log` is never used. |
| `KarafFeatureProvider.java` | Static Karaf and PAX helpers: `karafUrl`, `karafConfig`, `getFreePort`, `getOsgiService`, `waitWebPage`, `assertBundleStarted`. `SERVICE_TIMEOUT` is 30000. `getFreePort` closes its `ServerSocket(0)` before returning, so the port can be taken by another process. |
