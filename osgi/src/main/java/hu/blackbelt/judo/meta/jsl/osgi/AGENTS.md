# AGENTS.md — `osgi/src/main/java/hu/blackbelt/judo/meta/jsl/osgi`

OSGi declarative-services component that loads JSL models from bundles that carry the `JslDsl-Models` manifest header.

| File | Purpose |
| --- | --- |
| `JslDslModelBundleTracker.java` | DS component `JslDslModelBundleTracker`: registers a `JslDslModel` service per header entry with `bundleContext.registerService`, from a callback given to `BundleTrackerManager`. A duplicate model name is logged and skipped. Only `IOException` and `JslDslValidationException` are caught, so a missing `file` entry (null stream) throws an NPE. `jslModels` is a plain `HashMap`. |
