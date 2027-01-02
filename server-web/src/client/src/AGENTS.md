# AGENTS.md — `server-web/src/client/src`

TypeScript sources of the JSL playground: entry point, WebSocket and TextMate integration, and shared constants. The `theme` subdirectory holds colour data.

| File | Purpose |
| --- | --- |
| `config.ts` | Constants: `languageId` (`jsl`), `websocketPort` (5051), `grammarPath`, `modelFileName` (`example.jsl`), `grammars` map for `source.jsl`, `extension` VS Code manifest, `monacoWorkspaceFilePath`. |
| `declarations.d.ts` | Ambient module declaration for `*.wasm?url` imports, default export typed `any`. Any wasm URL import is untyped. |
| `index.ts` | Entry point: top-level `await` loads `example.jsl` and the language configuration, then exports `startJSLClient`. Registers the extension, the themes and the TextMate tokens provider, and connects via `createWebSocket`. |
| `textmate-support.ts` | Builds the vscode-textmate `Registry`; exports `getGrammar(scopeName, encodedLanguageId)` and `createEncodedTokensProvider`. Uses `VsCodeDarkTheme` from `./theme/vs-dark-plus-theme`. |
| `types.ts` | Types `LanguageId`, `JSLScopeNameInfo`, `ScopeNameInfo`, `TextMateGrammar` (`type` is `json` or `plist`). Type-only, no runtime code. |
| `useWorker.ts` | Sets `self.MonacoEnvironment.getWorker` to load `monaco-editor/esm/vs/editor/editor.worker`. The `switch` has only a `default` branch, so every label gets the editor worker. |
| `utils.ts` | `createUrl(hostname, port, path, searchParams, secure)` builds `ws` or `wss` URLs; array values are joined with commas and falsy values are skipped. `getScopeNameForLanguage` maps a language id to its scope name or `null`. |
| `vite-env.d.ts` | Reference to the `vite/client` types. No code. |
| `websocket-integration.ts` | `createWebSocket(url)` returns a browser `WebSocket`; `createLanguageClient(transports)` returns a `MonacoLanguageClient`. Uses `languageId` and `monacoWorkspaceFolder` from `./config`. |
