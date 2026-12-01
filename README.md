# Guitar tabs for Obsidian

> **Archived.** The author's vault renders VexTab code blocks with the community plugin [Vextab](https://github.com/luigman/obsidian-vextab) instead. The VexTab rendering logic may move into an Arbor extension for the author's published Digital Garden site.

An Obsidian plugin that renders guitar tablature and music notation from `vextab` code blocks, using [VexTab](https://github.com/0xfe/vextab) 4.

## What it did

- **Rendering.** Each `vextab` code block is drawn as SVG notation and tablature. The SVG scales to the width of the note pane and uses the colours of the active theme, so it works in light and dark themes. A parse error shows a "VexTab error" box with the message instead of the block.
- **Settings.** A render scale from 0.5 to 3.0, and a default stave width in pixels.
- **Grid editor.** An **Edit** button on each rendered block opens a modal editor that writes the block back to the note when you click **Insert**. In the editor you can:
  - type fret numbers (0 to 24) on a six-string grid in standard tuning, one column per note or chord;
  - choose the note length (whole to 32nd, optionally dotted), add barlines, split a column into shorter notes, delete columns, and drag columns to reorder them;
  - add, delete and move between staves, and set the time signature of each stave;
  - see a live preview and the generated VexTab code.
- **Playback.** The editor plays the tab through the Web Audio API with a simple synthesised pluck, at the tempo slider's value (40 to 240 BPM) or at 0.5x and 0.75x speed. **Play stave** plays only the current stave.

The editor reads and writes a subset of VexTab: `tabstave` options (`notation`, `tablature`, `time`), `options tempo=`, note lengths, single notes, chords, rests and barlines. It skips `text` and `voice` lines and other notation, so editing a block that uses them drops them from the result.

## Code block syntax

````markdown
```vextab
options tempo=90

tabstave notation=true tablature=true time=4/4
notes :q 0-2-3/5 (0/1.1/2.0/3) | :8 0-2/4 :h ##
```
````

`fret/string` is a note (string 1 is high E), `0-2-3/5` chains notes on one string, `(0/1.1/2)` is a chord, `:q` sets the note length, `##` is a rest and `|` is a barline. Any VexTab that the library accepts renders.

## Build from source

```bash
npm ci && npm run build
```

Copy `main.js`, `manifest.json` and `styles.css` to `<vault>/.obsidian/plugins/vextab/`, then enable **Guitar tabs** under Settings → Community plugins.

> **Warning.** The manifest id is `vextab`, the same id as the community [Vextab](https://github.com/luigman/obsidian-vextab) plugin. Both use the folder `.obsidian/plugins/vextab/`, so you cannot install both at once: installing one replaces the other.

## License

0BSD. See [LICENSE](LICENSE).
