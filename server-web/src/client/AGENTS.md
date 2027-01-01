# AGENTS.md — `server-web/src/client`

Vite browser playground (`JSL Playground`) for the JSL language server: Monaco editor talking over WebSocket. Two lock files exist, `package-lock.json` and `pnpm-lock.yaml`.

| File | Purpose |
| --- | --- |
| `.gitignore` | Git ignore list: excludes `node_modules` and `node` from the client directory. Two entries, no comments. |
| `.npmrc` | npm/pnpm config: `auto-install-peers=true`, so peer dependencies install automatically. |
| `README.md` | Client README: `pnpm i` and `pnpm run dev`. Notes that `jsl.tmLanguage.json` was converted by hand in VS Code from `jsl.tmLanguage`. |
| `index.html` | Page titled `JSL Playground` with `#container` for the Monaco editor and `#download-app` button. Module script imports `startJSLClient` from `./src/index.ts` and `JSZip`. |
| `package-lock.json` | npm lock file, `lockfileVersion` 2, for the `package.json` dependencies. Sits beside `pnpm-lock.yaml`, so two lock files describe one dependency set. |
| `package.json` | Package `client`, ESM. Scripts `dev`, `build` (runs `tsc --noEmit` then vite), `postinstall` (`monaco-treemending`), `preview`. Depends on `monaco-languageclient` and the `vscode` alias. |
| `pnpm-lock.yaml` | Generated pnpm lock file, `lockfileVersion: '6.0'`. Lists top-level `dependencies` with `specifier` and pinned `version`. |
| `tsconfig.json` | TypeScript config for `src`: `strict`, `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns` and `noEmit` are on. `baseUrl` is `.`. |
| `vite.config.ts` | Vite config: `base: './'`, `manualChunks` for `vscode`, `monaco-languageclient`, `jszip` and others. An `optimizeDeps` plugin rewrites `new URL(..., import.meta.url)` in dev. `define.rootDirectory` comes from `__dirname`. |
