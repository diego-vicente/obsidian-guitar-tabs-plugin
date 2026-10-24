# Obsidian community plugin

## Project overview

- **Guitar Tabs plugin**: renders guitar tablature and music notation from ` ```vextab ` code blocks using the [VexTab](https://github.com/0xfe/vextab) library (v4.0.5) with VexFlow v5.
- Target: Obsidian Community Plugin (TypeScript → bundled JavaScript).
- Entry point: `main.ts` compiled to `main.js` and loaded by Obsidian.
- Required release artifacts: `main.js`, `manifest.json`, and `styles.css`.
- Plugin ID: `vextab` (matches the vault folder name under `.obsidian/plugins/`).

## Environment & tooling

- Node.js: use current LTS (Node 18+ recommended).
- **Package manager: npm** (required for this sample - `package.json` defines npm scripts and dependencies).
- **Bundler: esbuild** (required for this sample - `esbuild.config.mjs` and build scripts depend on it). Alternative bundlers like Rollup or webpack are acceptable for other projects if they bundle all external dependencies into `main.js`.
- Types: `obsidian` type definitions.

**Note**: This sample project has specific technical dependencies on npm and esbuild. If you're creating a plugin from scratch, you can choose different tools, but you'll need to replace the build configuration accordingly.

### Install

```bash
npm install
```

### Dev (watch)

```bash
npm run dev
```

### Production build

```bash
npm run build
```

## Linting

- To use eslint install eslint from terminal: `npm install -g eslint`
- To use eslint to analyze this project use this command: `eslint main.ts`
- eslint will then create a report with suggestions for code improvement by file and line number.
- If your source code is in a folder, such as `src`, you can use eslint with this command to analyze all files in that folder: `eslint ./src/`

## File & folder conventions

- **Organize code into multiple files**: Split functionality across separate modules rather than putting everything in `main.ts`.
- Source lives in `src/`. Keep `main.ts` small and focused on plugin lifecycle (loading, unloading, registering commands).
- **Example file structure**:
  ```
  src/
    main.ts           # Plugin entry point, lifecycle management
    settings.ts       # Settings interface and defaults
    commands/         # Command implementations
      command1.ts
      command2.ts
    ui/              # UI components, modals, views
      modal.ts
      view.ts
    utils/           # Utility functions, helpers
      helpers.ts
      constants.ts
    types.ts         # TypeScript interfaces and types
  ```
- **Do not commit build artifacts**: Never commit `node_modules/`, `main.js`, or other generated files to version control.
- Keep the plugin small. Avoid large dependencies. Prefer browser-compatible packages.
- Generated output should be placed at the plugin root or `dist/` depending on your build setup. Release artifacts must end up at the top level of the plugin folder in the vault (`main.js`, `manifest.json`, `styles.css`).

## Manifest rules (`manifest.json`)

- Must include (non-exhaustive):  
  - `id` (plugin ID; for local dev it should match the folder name)  
  - `name`  
  - `version` (Semantic Versioning `x.y.z`)  
  - `minAppVersion`  
  - `description`  
  - `isDesktopOnly` (boolean)  
  - Optional: `author`, `authorUrl`, `fundingUrl` (string or map)
- Never change `id` after release. Treat it as stable API.
- Keep `minAppVersion` accurate when using newer APIs.
- Canonical requirements are coded here: https://github.com/obsidianmd/obsidian-releases/blob/master/.github/workflows/validate-plugin-entry.yml

## Testing

- Manual install for testing: copy `main.js`, `manifest.json`, `styles.css` (if any) to:
  ```
  <Vault>/.obsidian/plugins/<plugin-id>/
  ```
- Reload Obsidian and enable the plugin in **Settings → Community plugins**.

## Commands & settings

- Any user-facing commands should be added via `this.addCommand(...)`.
- If the plugin has configuration, provide a settings tab and sensible defaults.
- Persist settings using `this.loadData()` / `this.saveData()`.
- Use stable command IDs; avoid renaming once released.

## Versioning & releases

- Bump `version` in `manifest.json` (SemVer) and update `versions.json` to map plugin version → minimum app version.
- Create a GitHub release whose tag exactly matches `manifest.json`'s `version`. Do not use a leading `v`.
- Attach `manifest.json`, `main.js`, and `styles.css` (if present) to the release as individual assets.
- After the initial release, follow the process to add/update your plugin in the community catalog as required.

## Security, privacy, and compliance

Follow Obsidian's **Developer Policies** and **Plugin Guidelines**. In particular:

- Default to local/offline operation. Only make network requests when essential to the feature.
- No hidden telemetry. If you collect optional analytics or call third-party services, require explicit opt-in and document clearly in `README.md` and in settings.
- Never execute remote code, fetch and eval scripts, or auto-update plugin code outside of normal releases.
- Minimize scope: read/write only what's necessary inside the vault. Do not access files outside the vault.
- Clearly disclose any external services used, data sent, and risks.
- Respect user privacy. Do not collect vault contents, filenames, or personal information unless absolutely necessary and explicitly consented.
- Avoid deceptive patterns, ads, or spammy notifications.
- Register and clean up all DOM, app, and interval listeners using the provided `register*` helpers so the plugin unloads safely.

## UX & copy guidelines (for UI text, commands, settings)

- Prefer sentence case for headings, buttons, and titles.
- Use clear, action-oriented imperatives in step-by-step copy.
- Use **bold** to indicate literal UI labels. Prefer "select" for interactions.
- Use arrow notation for navigation: **Settings → Community plugins**.
- Keep in-app strings short, consistent, and free of jargon.

## Performance

- Keep startup light. Defer heavy work until needed.
- Avoid long-running tasks during `onload`; use lazy initialization.
- Batch disk access and avoid excessive vault scans.
- Debounce/throttle expensive operations in response to file system events.

## Coding conventions

- TypeScript with `"strict": true` preferred.
- **Keep `main.ts` minimal**: Focus only on plugin lifecycle (onload, onunload, addCommand calls). Delegate all feature logic to separate modules.
- **Split large files**: If any file exceeds ~200-300 lines, consider breaking it into smaller, focused modules.
- **Use clear module boundaries**: Each file should have a single, well-defined responsibility.
- Bundle everything into `main.js` (no unbundled runtime deps).
- Avoid Node/Electron APIs if you want mobile compatibility; set `isDesktopOnly` accordingly.
- Prefer `async/await` over promise chains; handle errors gracefully.

## Mobile

- Where feasible, test on iOS and Android.
- Don't assume desktop-only behavior unless `isDesktopOnly` is `true`.
- Avoid large in-memory structures; be mindful of memory and storage constraints.

## Agent do/don't

**Do**
- Add commands with stable IDs (don't rename once released).
- Provide defaults and validation in settings.
- Write idempotent code paths so reload/unload doesn't leak listeners or intervals.
- Use `this.register*` helpers for everything that needs cleanup.

**Don't**
- Introduce network calls without an obvious user-facing reason and documentation.
- Ship features that require cloud services without clear disclosure and explicit opt-in.
- Store or transmit vault contents unless essential and consented.

## Common tasks

### Organize code across multiple files

**main.ts** (minimal, lifecycle only):
```ts
import { Plugin } from "obsidian";
import { MySettings, DEFAULT_SETTINGS } from "./settings";
import { registerCommands } from "./commands";

export default class MyPlugin extends Plugin {
  settings: MySettings;

  async onload() {
    this.settings = Object.assign({}, DEFAULT_SETTINGS, await this.loadData());
    registerCommands(this);
  }
}
```

**settings.ts**:
```ts
export interface MySettings {
  enabled: boolean;
  apiKey: string;
}

export const DEFAULT_SETTINGS: MySettings = {
  enabled: true,
  apiKey: "",
};
```

**commands/index.ts**:
```ts
import { Plugin } from "obsidian";
import { doSomething } from "./my-command";

export function registerCommands(plugin: Plugin) {
  plugin.addCommand({
    id: "do-something",
    name: "Do something",
    callback: () => doSomething(plugin),
  });
}
```

### Add a command

```ts
this.addCommand({
  id: "your-command-id",
  name: "Do the thing",
  callback: () => this.doTheThing(),
});
```

### Persist settings

```ts
interface MySettings { enabled: boolean }
const DEFAULT_SETTINGS: MySettings = { enabled: true };

async onload() {
  this.settings = Object.assign({}, DEFAULT_SETTINGS, await this.loadData());
  await this.saveData(this.settings);
}
```

### Register listeners safely

```ts
this.registerEvent(this.app.workspace.on("file-open", f => { /* ... */ }));
this.registerDomEvent(window, "resize", () => { /* ... */ });
this.registerInterval(window.setInterval(() => { /* ... */ }, 1000));
```

## Architecture

### Source files

| File | Responsibility |
|---|---|
| `src/main.ts` | Plugin lifecycle only: loads settings, registers the code block processor and settings tab. |
| `src/renderer.ts` | VexTab parsing, VexFlow SVG rendering, theme colour replacement, readable-text tagging, edit button. |
| `src/settings.ts` | Settings tab UI (render scale, stave width). |
| `src/types.ts` | Shared types (`GuitarTabsSettings`), defaults (`DEFAULT_SETTINGS`), and constants (`CODEBLOCK_LANGUAGE`, `CSS_PREFIX`). |
| `src/vextab.d.ts` | Ambient type declarations for the untyped `vextab` npm package. |
| `src/playback.ts` | Web Audio API playback engine: converts grid data to MIDI notes, synthesises pluck-like tones, schedules playback. Zero external dependencies. |
| `src/editor/types.ts` | Editor data model: `TabColumn`, `BarlineColumn`, `GridEntry`, `Stave`, `StaveOptions`, durations, time signatures, constants. |
| `src/editor/grid.ts` | Interactive 6-string tablature grid: click-to-edit fret slots, duration dropdown, column actions (delete/subdivide), drag-and-drop reordering. |
| `src/editor/serializer.ts` | Converts grid data → VexTab source string. Chains consecutive same-string notes into compact notation. Outputs `options tempo=N` when non-default. |
| `src/editor/parser.ts` | Parses VexTab source → array of `Stave` objects. Handles chained frets, dotted durations, stave options, and `options tempo=N`. |
| `src/editor/modal.ts` | Obsidian Modal: grid + toolbar (durations, barlines, tempo slider) + stave navigation + live preview + code view + playback controls. |
| `styles.css` | Layout-only CSS for rendered blocks (colours applied in JS) and all editor modal styles. |

### Rendering pipeline (Obsidian)

1. Obsidian encounters a ` ```vextab ` code block and calls the registered processor.
2. `renderVexTab()` creates a VexTab `Artist` at a fixed `RENDER_WIDTH` (687 px), parses the source, and renders SVG via VexFlow's SVG backend.
3. `fitSvgToContent()` (deferred to `requestAnimationFrame`) expands the `viewBox` to the actual bounding box, removes fixed `width`/`height` attributes, and sets `width: 100%; height: auto` so CSS scales it to the container.
4. `applyTextClass()` walks all `<text>` elements and tags those containing printable ASCII (fret numbers, annotations) with `.guitar-tabs-readable-text`. Music-notation glyphs (Unicode PUA codepoints from Bravura) are left untouched.
5. `applyThemeColors()` replaces all hardcoded VexFlow colours (black strokes, white fills, `#444` ledger lines, etc.) with the active Obsidian theme's `--text-normal` and `--background-primary` values imperatively on every SVG element.
6. `addEditButton()` adds a subtle "Edit" button (top-left, appears on hover) that opens the tab editor modal pre-filled with the current source. On insert, it locates the code block via `ctx.getSectionInfo()` and replaces it in the file.

### Tab editor

The editor is an Obsidian Modal opened by clicking the "Edit" button on a rendered code block. It provides a visual interface for composing guitar tablature without writing VexTab syntax manually.

#### Editor features

- **6-string grid**: clickable slots at each string position; click to type a fret number (0–24)
- **Duration selector**: click the duration badge above each column to choose from a dropdown (Whole, Half, Quarter, 8th, 16th, 32nd) with a dotted toggle
- **Column actions**: `···` button below each column opens a dropdown with Delete and Subdivide options (split into 2×, 4×, 8× sub-units)
- **Drag-and-drop reordering**: drag columns and barlines to rearrange them
- **Barline insertion**: toolbar button adds a `|` separator
- **Multi-stave support**: stave navigation bar with Previous/Next, Play stave, New stave, Delete stave, and per-stave time signature selector
- **Tempo control**: slider (40–240 BPM) in the toolbar; serialized as `options tempo=N` in VexTab source
- **Live preview**: rendered notation updates on every change
- **Code view**: shows the generated VexTab code block
- **Playback**: Play stave (current stave only), Play all, Play ×0.5, Play ×0.75 speed variants
- **Insert**: writes the code block back into the note, replacing the original

#### Playback engine

Audio synthesis uses the Web Audio API with zero external dependencies:

- **Note mapping**: standard guitar tuning MIDI numbers (`E2=40, A2=45, D3=50, G3=55, B3=59, E4=64`) + fret offset
- **Synthesis**: two detuned oscillators (triangle + sawtooth) with a pluck envelope (sharp attack, quick decay) per note
- **Scheduling**: all notes scheduled upfront via `AudioContext.currentTime` for sample-accurate timing
- **Duration**: converted from VexTab duration IDs using `(4 / divisor) × (60 / BPM)`, with ×1.5 for dotted notes

#### Parser ↔ serializer round-trip

The parser (`parser.ts`) and serializer (`serializer.ts`) are designed for lossless round-tripping of the VexTab subset the editor supports:

- Chained fret notation (`0-0-2-0/1`) is expanded to individual grid columns by the parser, and re-collapsed by the serializer
- Stave boundaries (`tabstave` directives) and options (`notation`, `tablature`, `time`) are preserved
- Dotted durations (`:qd`, `:hd`) are parsed and serialized correctly
- `options tempo=N` is extracted and re-emitted when non-default
- Directives the editor doesn't handle (`text`, `voice`, `options` other than `tempo`) are silently skipped

### Obsidian Publish companion

The plugin's rendering is also available on Obsidian Publish sites via a companion script embedded in the vault's `publish.js`. The companion:

- Registers a code block processor for `vextab` via `publish.registerMarkdownCodeBlockProcessor()`.
- Loads VexTab v4.0.5 from jsDelivr CDN (`https://cdn.jsdelivr.net/npm/vextab@4.0.5/dist/main.prod.js`) — the same build as the npm bundle (byte-identical).
- **Waits for the Bravura and Academico fonts** to finish loading (`document.fonts.load()`) before rendering. This is critical: VexFlow measures glyph widths to calculate note spacing, and measuring with fallback fonts produces different (incorrect) layout.
- Runs the same `fitSvgToContent`, `applyThemeColors`, and `applyTextClass` pipeline.
- Matching CSS rules live in `publish.css`.

The Publish companion section in `publish.js` sits between a header comment and the YouTube Highlighter IIFE.

### Obsidian Publish companion

The plugin's rendering is also available on Obsidian Publish sites via a companion script embedded in the vault's `publish.js`. The companion:

### Theme integration

Colours are applied **entirely in JS** (`applyThemeColors`), not CSS. This is deliberate: Obsidian themes apply their own styles that can override CSS rules on SVG presentation attributes, even with `!important`. The JS approach directly rewrites every `fill` and `stroke` attribute on every SVG element after rendering:

- Any `stroke` that isn't `"none"` → `--text-normal`
- Any `fill` in `DARK_FILLS` (`black`, `#000`, `#000000`) → `--text-normal`
- Any `fill` in `WHITE_FILLS` (`white`, `#fff`, `#ffffff`, `ffffff`) → `--background-primary`
- Any other `rect` fill (except `opacity="0"` hit-targets) → `--background-primary`

CSS only handles layout (container overflow, inline-block, width scaling) and the `.guitar-tabs-readable-text` font override.

### Key design decisions

| Decision | Rationale |
|---|---|
| Fixed `RENDER_WIDTH = 687` | Both Obsidian and Publish render at the same width so output is identical. CSS `width: 100%` scales the SVG to fit any container. Marked as TODO for a future user setting. |
| Font wait on Publish | VexFlow loads Bravura/Academico via the async FontFace API. Without waiting, glyph measurements use system font fallbacks, producing wrong note spacing and overflow. |
| JS colour replacement | Obsidian themes interfere with CSS-only overrides on SVG attributes. Direct attribute rewriting is the only reliable approach. |
| `fitSvgToContent` as safety net | Expands the SVG viewBox if any content exceeds the nominal Artist width, preventing clipping. With matched fonts this rarely activates. |
| Readable-text class via content inspection | VexFlow uses the same `font-family` (Bravura) for both music glyphs and fret numbers. The only differentiator is `textContent`: printable ASCII for numbers/text vs Unicode PUA for glyphs. |

## Troubleshooting

- Plugin doesn't load after build: ensure `main.js` and `manifest.json` are at the top level of the plugin folder under `<Vault>/.obsidian/plugins/<plugin-id>/`. 
- Build issues: if `main.js` is missing, run `npm run build` or `npm run dev` to compile your TypeScript source code.
- Commands not appearing: verify `addCommand` runs after `onload` and IDs are unique.
- Settings not persisting: ensure `loadData`/`saveData` are awaited and you re-render the UI after changes.
- Mobile-only issues: confirm you're not using desktop-only APIs; check `isDesktopOnly` and adjust.

## References

- Obsidian sample plugin: https://github.com/obsidianmd/obsidian-sample-plugin
- API documentation: https://docs.obsidian.md
- Developer policies: https://docs.obsidian.md/Developer+policies
- Plugin guidelines: https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines
- Style guide: https://help.obsidian.md/style-guide
