# Plan: Convert textimg into a Pure Library

## Goal

Transform this fork into a pure Go library. Remove all CLI code (Cobra, `main.go`, flag handling). The upstream repo keeps the CLI; this repo becomes `import`-able.

## Current State

The repo has clean, decoupled sub-packages (`parser`, `token`, `image`, `color`) that already work independently. The CLI concerns live in:

- `main.go` — entry point
- `root.go` — Cobra command, flag binding, orchestration (`RunRootCommand`)
- `config/` — mixes CLI I/O (stdin, terminal detection, file creation, env vars, OS font detection) with pure logic (color parsing, text normalization, font loading)
- `internal/global/` — app name, version constants for the CLI
- `log/` — stderr logging for CLI warnings
- `completions/` — shell completions

---

## Phase 1: Create the top-level library API

Make the module root (`package textimg`) the library entry point. Today the root is `package main`; it becomes `package textimg`.

### 1a. Define the public API

Create `textimg.go` (replacing `main.go` and `root.go`):

```go
package textimg

// Option configures text-to-image rendering.
type Option struct {
    // Colors
    ForegroundColor color.RGBA
    BackgroundColor color.RGBA

    // Font
    FontFace      font.Face  // required
    EmojiFontFace font.Face  // optional
    EmojiDir      string     // optional, path to emoji image directory
    UseEmojiFont  bool
    FontSize      int        // default: 20

    // Output format: ".png", ".jpg", ".jpeg", ".gif"
    Format string

    // Animation
    Animation          bool
    AnimationDelay     int  // centiseconds between frames
    AnimationLineCount int  // lines per frame

    // Slide animation
    SlideAnimation bool
    SlideWidth     int
    SlideForever   bool

    // Resize (0 = no resize)
    ResizeWidth  int
    ResizeHeight int
}

// Render converts ANSI-colored text lines into an image and writes it to w.
func Render(w io.Writer, texts []string, opt *Option) error
```

`Render` absorbs the orchestration from `RunRootCommand`:
1. Normalize texts (tabs, zero-width chars)
2. Apply slide animation transformation if enabled
3. Parse ANSI via `parser.Parse()`
4. Compute dimensions, handle proportional resize
5. Build `image.ImageParam`, call `NewImage` / `Draw` / `Encode`

### 1b. Expose convenience helpers

```go
// ParseColor converts a color name ("red", "white") or "R,G,B,A" string to RGBA.
func ParseColor(s string) (color.RGBA, error)

// LoadFontFace loads a font face from a TTF/OTC/TTC file.
func LoadFontFace(path string, index int, size float64) (font.Face, error)

// DefaultFontFace returns the built-in Go monospace font at the given size.
func DefaultFontFace(size float64) font.Face
```

These are extracted from `config/config.go` (`optionColorStringToRGBA`) and `config/face.go` (`readFace`).

---

## Phase 2: Delete CLI code

Remove everything that only exists to support the CLI:

| Delete | Reason |
|--------|--------|
| `main.go` | CLI entry point |
| `root.go` | Cobra command + flag binding |
| `root_test.go` | Tests the CLI command |
| `root_common_test.go` | CLI test helpers |
| `root_on_docker_test.go` | Docker-specific CLI tests |
| `config/` (entire package) | CLI config: stdin reading, terminal detection, file creation, env vars, OS font detection, shellgei paths, timestamps, numbered files |
| `internal/global/` | CLI app name + version |
| `log/` | CLI stderr logging |
| `completions/` | Shell completions |
| `scripts/` | CLI utility scripts |
| `Dockerfile`, `docker-compose.yml` | CLI Docker setup |
| `.goreleaser.yml` (if present) | CLI release config |

---

## Phase 3: Absorb pure logic from deleted packages

Before deleting `config/`, extract and relocate the pure functions into the library root:

| Function | Source | Destination | New name |
|----------|--------|-------------|----------|
| `optionColorStringToRGBA` | `config/config.go` | `textimg.go` or `color.go` (root) | `ParseColor` |
| `readFace` | `config/face.go` | `font.go` (root) | `LoadFontFace` |
| `normalizeTexts` | `config/config.go` | `textimg.go` (internal) | `normalizeTexts` (unexported) |
| `removeZeroWidthCharacters` | `config/config.go` | `textimg.go` (internal) | `removeZeroWidthCharacters` (unexported) |
| `toSlideStrings` | `config/config.go` | `textimg.go` (internal) | `toSlideStrings` (unexported) |
| `complementWidthHeight` | `root.go` | `textimg.go` (internal) | `complementWidthHeight` (unexported) |
| `validateInputText` | `config/config.go` | `textimg.go` (internal) | `validateInputText` (unexported) |

---

## Phase 4: Clean up dependencies

### 4a. Remove CLI-only dependencies from `go.mod`

| Remove | Reason |
|--------|--------|
| `github.com/spf13/cobra` | CLI framework |
| `golang.org/x/term` | Terminal detection (`isTerminal`) |

### 4b. Keep library dependencies

| Keep | Reason |
|------|--------|
| `golang.org/x/image` | Font rendering, image scaling |
| `github.com/mattn/go-runewidth` | Character width calculation |
| `github.com/oliamb/cutter` | Animation frame cropping |
| `github.com/stretchr/testify` | Testing |

### 4c. Update module path (optional, decide later)

The module is currently `github.com/jiro4989/textimg/v3`. Since this is a fork, the module path may need to change to match the fork's GitHub path. This is a separate decision.

---

## Phase 5: Preserve and adapt tests

### 5a. Keep sub-package tests unchanged

Tests in `parser/`, `token/`, `image/`, `color/` are already independent of the CLI and continue to work as-is.

### 5b. Port relevant config tests

Some tests in `config/config_test.go` exercise pure logic that moves to the library root:

- `optionColorStringToRGBA` tests → `ParseColor` tests
- `normalizeTexts` tests → keep as-is (test the unexported function in same package)
- `toSlideStrings` tests → keep as-is
- `removeZeroWidthCharacters` tests → keep as-is

Discard tests for CLI-only logic (stdin reading, file path manipulation, env vars, writer setup).

### 5c. Add new library-level tests

- `Render` end-to-end: plain text → valid PNG bytes
- `Render` with ANSI colors → verify output is valid image
- `Render` with animation → valid GIF
- `Render` error cases: empty input, unsupported format
- `ParseColor` with named colors, RGBA strings, invalid input
- `LoadFontFace` with valid/missing/invalid files

---

## Phase 6: Documentation

### 6a. Package doc comment

Add a doc comment to `textimg.go` with a usage example showing `Render`.

### 6b. Testable example

Add `Example_render` in `example_test.go` that appears in `go doc`.

### 6c. Update README

Replace the CLI-focused README with library usage documentation.

---

## Final file layout

```
textimg/
├── textimg.go            # Render(), Option{} — main library API
├── color.go              # ParseColor() — extracted from config
├── font.go               # LoadFontFace(), DefaultFontFace() — extracted from config/face.go
├── normalize.go          # normalizeTexts, removeZeroWidthCharacters, toSlideStrings (unexported)
├── textimg_test.go       # Library-level tests
├── example_test.go       # Testable examples for go doc
├── go.mod                # Updated (cobra + term removed)
├── go.sum                # Updated
│
├── parser/               # Unchanged — ANSI escape sequence parsing
│   ├── parser.go
│   ├── grammar.peg
│   ├── grammar.peg.go
│   └── parser_test.go
│
├── token/                # Unchanged — token types
│   ├── token.go
│   └── token_test.go
│
├── image/                # Unchanged — image rendering + encoding
│   ├── image.go
│   ├── encode.go
│   └── util.go
│
├── color/                # Unchanged — color palettes
│   └── color.go
│
├── testdata/             # Trimmed to files needed by remaining tests
│   ├── in/
│   └── out/
│
└── README.md             # Rewritten for library usage
```

## Dependency direction

```
textimg (library root)
    ├── parser
    ├── token
    ├── image
    │     ├── token
    │     └── color
    └── color
```

No circular dependencies. All arrows point downward.

## Risks and considerations

- **Module path**: If the fork lives at a different GitHub path (e.g., `github.com/cboone/textimg`), the module path in `go.mod` and all internal imports need updating. This is mechanical but touches every file.
- **`go 1.17` compatibility**: Nothing in this plan requires newer Go features. Consider bumping the minimum to a supported Go version as a separate decision.
- **Sub-package API stability**: The `parser`, `token`, `image`, and `color` packages retain their existing APIs. No breaking changes for anyone importing those directly.
- **PEG parser regeneration**: `grammar.peg.go` is generated. The `grammar.peg` file and generation instructions should be preserved.
