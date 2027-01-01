# AGENTS.md — `server-web/src/main/java/hu/blackbelt/judo/meta/jsl/web`

Web setup of the JSL language server: Xtext injector for the web, a JSR-356 WebSocket endpoint, and an embedded Jetty launcher.

| File | Purpose |
| --- | --- |
| `JslDslWebSetup.xtend` | `JslDslWebSetup` extends `JslDslStandaloneSetup`; `createInjector` mixes the runtime, IDE and web modules with `Modules2.mixin`. |
| `JslLanguageServerEndpoint.java` | JSR-356 `Endpoint` `JslLanguageServerEndpoint`. `onOpen` builds a `WebSocketLauncherBuilder` for `LanguageClient`; `configure` serves the `LanguageServer` from a static Guice injector; `connect` wires `LanguageClientAware` services. |
| `JslWebsocketServer.java` | Embedded Jetty server: `main` and `launch(String[])`. Flags `-host`, `-port`, `-trace`, `-contextPath`, `-websocketPath`, `-noValidate`; `-trace` and `-noValidate` do nothing (their methods are uncalled). Defaults `0.0.0.0`, port 5051, path `/jsl`. A non-numeric `-port` silently gives 5051. Startup errors (outer catch in `launch`) call `System.exit(1)`. Has a TODO to pass xtext launch parameters. |
