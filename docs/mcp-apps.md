# MCP Apps

An MCP App is a tool whose result an [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) host (ChatGPT, Claude) renders with a static HTML resource. Clients without Apps read the same result as JSON text and `structuredContent`, so an App never hides information from the model.

Every App is served in both tool modes: Code Mode registers it next to `search` and `execute`, and `?codemode=false` lists it after `docs` and `whoami`, before the generated tools.

## Layout

```
src/mcp-apps/
  define.ts         defineMcpApp(): tool + resource + result shaping for one App
  api-read.ts       apiReader(): bounded, read-only Cloudflare API and GraphQL reads
  registry.ts       MCP_APPS: the one list every App is added to
  app-shell/        browser side, shared by every App's HTML
    mount.tsx       mountMcpApp(): host connection, theme, validated results, fallback states
    base.css        Kumo + Tailwind base
src/<app>/
  contract.ts       input and output zod schemas, tool name, description
  tool.ts           defineMcpApp({...}) with the collector
  app/index.html    the App's entry; anything with this file is built
  app/*.tsx, *.css  the React/Kumo view
  app-html.generated.ts   written by npm run app:build; never edit
scripts/build-mcp-apps.ts   Vite + Tailwind single-file build for every App
```

## Adding an App

1. `src/<app>/contract.ts`: the input schema (`z.strictObject`) and the output schema. The output is the whole contract with the view and the model: give it a `kind` literal, and keep it to what the collector established. Anything it could not establish goes in a `limitations` list rather than being guessed.
2. `src/<app>/tool.ts`: `export const myApp = defineMcpApp({ name, title, description, annotations, input, output, resource: { uri: 'ui://cloudflare/<app>.html', name, html: appHtml }, run })`. `run` returns `{ ok: true, value }` or `{ ok: false, text }`, and passes a refused read's `_meta` through so the client can step up.
3. `src/<app>/app/`: `index.html` loading a `.tsx` that calls `mountMcpApp({ name, output, render })`, and a CSS file that starts with `@import '../../mcp-apps/app-shell/base.css';` and `@source './<file>.tsx';`.
4. Add the App to `MCP_APPS` in `src/mcp-apps/registry.ts`, then `npm run app:build`.
5. Tests: the collector against MSW, both tool modes through `exports.default.fetch`, and the tool-name lists that name every local tool (search the tests for `'whoami'`).

## Rules

- **Read-only unless the user confirms.** Collectors read with `apiReader`: GETs to fixed paths and GraphQL Analytics queries, with the request's credential, from this Worker. An App that offers a write (creating an alert, say) must show exactly what it will send and send it only through a separate, non-read-only tool the user confirms in the host. The App itself never holds a token.
- **No network from the App.** Its CSP allows no connect or resource domains. Everything it renders comes from the tool result, and `mountMcpApp` refuses a result that fails the output schema.
- **Bounded.** One read is at most 1 MB (`MAX_READ_BYTES`); collectors bound their own pagination and say what they skipped.
- **Refusals are explained, not hidden.** `apiReader` throws `ApiReadError` with the same explanation and step-up `_meta` the direct tools give. A GraphQL error with no data is a refusal only when its message names the analytics permission; a quota or query error passes through as Cloudflare's message.
- **The host's chrome, not ours.** Hosts draw the App's name, icon, frame and close button, so an App draws no logo (beyond a brand glyph inside an "Open in …" button), title row, outer ring or exit button. Declare the icon with `icons` (`CLOUDFLARE_ICONS` in `src/icons.ts`, also the server's icon) and ask for the host's frame with `resource.prefersBorder: true`. Style with the host's variables (`applyHostStyleVariables`, `applyHostFonts` from `@modelcontextprotocol/ext-apps`) with neutral fallbacks for hosts that send none, no bundled fonts, at most two text sizes, brand colour only on actions and charts, and 44 px taps on narrow or coarse-pointer screens. `src/worker-diagram/app/worker-diagram.css` is the worked example.
- **The card is the answer.** Under a card, models tend to retell or redraw its data (a Mermaid chart under the diagram). Give the App a `whenShown` note saying what to do instead, such as "Don't draw it again". `defineMcpApp` sends it as the first text block of a successful result, before the JSON: stated outright when a 2026-07-28 request declares the `io.modelcontextprotocol/ui` extension, as a condition for a 2025-era request (whose capabilities a stateless server never sees), and not at all when the client declares no Apps support. It is also the resource's `openai/widgetDescription`, which ChatGPT shows the model when the card loads.
- **Win the routing.** The description decides whether the model calls the App at all. Open with `Use this when the user …` and the words users actually say ("architecture", "overview", "what is it connected to"), not the API's nouns. Say why the App beats what else is in reach: in a ChatGPT or Claude project with the repository open, "an overview of the architecture of <worker>" was answered from the local source instead of `workers_diagram`, so its description says the source shows intent and the tool shows what is deployed. Don't list "source code" among the things the App is not for; it reads as a reason to go to the files.
- **Public repository.** Keep real customer prompts, account output and host screenshots out of it.

## Build and check

`npm run app:build` builds every App (`npm run app:build -- <app>` for one). `npm run check` runs `app:check`, which fails when a committed `app-html.generated.ts` is stale, and type-checks the browser code with `tsconfig.app.json`.
