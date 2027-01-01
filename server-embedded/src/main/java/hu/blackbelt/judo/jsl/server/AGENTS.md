# AGENTS.md — `server-embedded/src/main/java/hu/blackbelt/judo/jsl/server`

Embedded Xtext language server for JSL: a Guice module override and a socket launcher.

| File | Purpose |
| --- | --- |
| `CustomServerModule.java` | `CustomServerModule` extends `AbstractModule`; `configure` binds `IMultiRootWorkspaceConfigFactory` to `MultiRootWorkspaceConfigFactory`. Passed to `Modules.override` over `ServerModule` in `CustomSocketServerLauncher.main`. |
| `CustomSocketServerLauncher.java` | `main` serves one client on `localhost:5007`. `createSocketLauncher` returns `null` on `InterruptedException` or `ExecutionException` (only printed), and `main` then dereferences it. The `Launcher.createLauncher` result is discarded. |
