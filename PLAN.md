# Plan: Extract textimg into a Library

## Current State

The textimg codebase is organized into focused packages (`parser`, `token`, `image`, `color`, `config`, `log`), but two things prevent it from being usable as a Go library:

1. **The orchestration logic lives in `package main`** (`root.go:RunRootCommand`) — callers can't import it.
2. **`config.Config.Adjust()` mixes CLI/OS concerns with core logic** — it reads stdin, detects terminals, creates files, reads environment variables, and loads fonts all in one method. A library consumer shouldn't need any of that.

The sub-packages (`parser`, `token`, `image`, `color`) are already clean and decoupled. The work is primarily about extracting the glue code into an importable package with a clean API.

---

## Phase 1: Create the `textimg` library package

Create a new top-level package `github.com/jiro4989/textimg/v3/textimg` (or simply reorganize so the module root itself is the library, with `cmd/textimg` for the CLI — but the less disruptive approach is a new sub-package).

### 1a. Define the public API types

Create `textimg/textimg.go` with a clean options struct and render function:

```go
package textimg

// Option configures text-to-image rendering.
type Option struct {
    // Text input (joined with newlines if multiple)
    Texts []string

    // Colors (parsed RGBA values, not strings)
    ForegroundColor color.RGBA
    BackgroundColor color.RGBA

    // Font configuration
    FontFace      font.Face
    EmojiFontFace font.Face // optional
    EmojiDir      string    // optional, path to emoji image directory
    UseEmojiFont  bool
    FontSize      int       // default: 20

    // Output format: "png", "jpg", "jpeg", "gif"
    Format string

    // Animation options
    Animation          bool
    AnimationDelay     int  // centiseconds between frames
    AnimationLineCount int  // lines per frame
    SlideAnimation     bool
    SlideWidth         int
    SlideForever       bool

    // Resize options (0 = no resize)
    ResizeWidth  int
    ResizeHeight int
}
```

### 1b. Implement the core `Render` function

Move the orchestration logic from `root.go:RunRootCommand` into a `Render(w io.Writer, opt *Option) error` function:

```go
// Render converts colored text to an image and writes it to w.
func Render(w io.Writer, opt *Option) error
```

This function will:
1. Normalize texts (tabs, zero-width characters) — extracted from `config`
2. Handle slide animation text transformation — extracted from `config`
3. Parse ANSI sequences via `parser.Parse()`
4. Compute dimensions via `tokens.MaxStringWidth()` / `tokens.StringLines()`
5. Build `image.ImageParam` and call `image.NewImage()` / `Draw()` / `Encode()`

### 1c. Add convenience helpers

```go
// ParseColor converts a color name ("red", "white") or "R,G,B,A" string to RGBA.
// Extracted from config.optionColorStringToRGBA — useful for library consumers.
func ParseColor(s string) (color.RGBA, error)

// LoadFontFace loads a font face from a file path.
// Extracted from config.readFace.
func LoadFontFace(path string, index int, size float64) (font.Face, error)

// DefaultFontFace returns the built-in Go font face at the given size.
func DefaultFontFace(size float64) font.Face
```

---

## Phase 2: Refactor `config` to separate CLI concerns from reusable logic

### 2a. Extract pure functions out of `config`

Move these functions from `config/config.go` into the `textimg` library package (they are pure transformations with no CLI/OS dependency):

| Function | Current location | Why move |
|---|---|---|
| `optionColorStringToRGBA` | `config/config.go` | Pure color parsing, useful to library users |
| `normalizeTexts` | `config/config.go` | Pure text transformation |
| `removeZeroWidthCharacters` | `config/config.go` | Pure text transformation |
| `toSlideStrings` | `config/config.go` | Pure text transformation |
| `readFace` | `config/face.go` | Font loading, useful to library users |

### 2b. Keep CLI-specific logic in `config`

These stay in `config` because they are inherently CLI concerns:

- `readStdin()` — reads from os.Stdin
- `setWriter()` — terminal detection, file creation
- `outputImageDir()` — shellgei-specific path logic
- `addTimeStampToOutPath()` / `addNumberSuffixToOutPath()` — file naming
- `SetFontFileAndFontIndex()` — OS-specific font detection
- `Config.Adjust()` — orchestrates all CLI setup (but will call library helpers where possible)

### 2c. Update `Config.Adjust()` to delegate to library functions

After the extraction, `Config.Adjust()` calls library functions for the pure parts:

```go
func (a *Config) Adjust(args []string, ev EnvVars) error {
    // ... CLI-specific setup (paths, env vars, writer) ...

    a.ForegroundColor, err = textimg.ParseColor(a.Foreground)  // was: optionColorStringToRGBA
    a.Texts = readInputText(args)                               // stays in config (reads stdin)
    a.Texts = textimg.NormalizeTexts(a.Texts)                   // delegates to library
    a.FontFace, err = textimg.LoadFontFace(...)                 // delegates to library
    // ...
}
```

---

## Phase 3: Slim down `root.go` to a thin CLI wrapper

After Phases 1-2, `RunRootCommand` becomes a thin adapter:

```go
func RunRootCommand(c config.Config, args []string, envs config.EnvVars) error {
    if c.PrintEnvironments {
        config.PrintEnvs()
        return nil
    }
    if err := c.Adjust(args, envs); err != nil {
        return err
    }
    defer c.Writer.Close()

    opt := &textimg.Option{
        Texts:           c.Texts,
        ForegroundColor: c.ForegroundColor,
        BackgroundColor: c.BackgroundColor,
        FontFace:        c.FontFace,
        EmojiFontFace:   c.EmojiFontFace,
        FontSize:        c.FontSize,
        Format:          c.FileExtension,
        // ... remaining fields ...
    }
    return textimg.Render(c.Writer, opt)
}
```

The image dimension calculation and `complementWidthHeight` logic currently in `root.go` moves into `textimg.Render()`.

---

## Phase 4: Add library-level tests

### 4a. Unit tests for `textimg` package

Test the `Render` function end-to-end with known inputs:

- Plain text to PNG (verify output is valid PNG)
- ANSI-colored text to PNG
- Animation to GIF
- Resize options
- Error cases (empty input, invalid format)

### 4b. Test the extracted helpers

- `ParseColor` with named colors, RGBA strings, invalid input
- `LoadFontFace` with valid/missing/invalid font files
- `NormalizeTexts` with tabs, zero-width characters

### 4c. Preserve existing tests

Existing tests in `config/`, `parser/`, `token/`, `image/`, and `root_test.go` should continue to pass. The `root_test.go` integration tests validate the full CLI pipeline and serve as regression tests.

---

## Phase 5: Documentation and examples

### 5a. Package documentation

Add a package doc comment to `textimg/textimg.go` with a usage example:

```go
// Package textimg converts text with ANSI color escape sequences into images.
//
// Example:
//
//     face := textimg.DefaultFontFace(20)
//     opt := &textimg.Option{
//         Texts:           []string{"\x1b[31mHello\x1b[0m World"},
//         ForegroundColor: color.RGBA{255, 255, 255, 255},
//         BackgroundColor: color.RGBA{0, 0, 0, 255},
//         FontFace:        face,
//         FontSize:        20,
//         Format:          "png",
//     }
//     f, _ := os.Create("output.png")
//     defer f.Close()
//     textimg.Render(f, opt)
package textimg
```

### 5b. Testable example

Add an `Example` function in `textimg/example_test.go` that appears in `go doc` output.

---

## Summary of file changes

| Action | Path | Description |
|--------|------|-------------|
| **Create** | `textimg/textimg.go` | Main library API: `Option`, `Render()` |
| **Create** | `textimg/color.go` | `ParseColor()` — extracted from `config` |
| **Create** | `textimg/font.go` | `LoadFontFace()`, `DefaultFontFace()` — extracted from `config/face.go` |
| **Create** | `textimg/normalize.go` | `NormalizeTexts()`, `toSlideStrings()` — extracted from `config` |
| **Create** | `textimg/textimg_test.go` | Library unit tests |
| **Create** | `textimg/example_test.go` | Testable usage example |
| **Modify** | `config/config.go` | Remove moved functions, delegate to `textimg` package |
| **Modify** | `config/face.go` | Remove `readFace`, delegate to `textimg.LoadFontFace` |
| **Modify** | `root.go` | Replace inline orchestration with `textimg.Render()` call |
| **No change** | `parser/`, `token/`, `image/`, `color/`, `log/` | Already clean, no modifications needed |

## Dependency direction

```
cmd (main) → config → textimg (library)
                         ↓
                   parser, token, image, color
```

The `textimg` library package depends only on the existing sub-packages (`parser`, `token`, `image`, `color`) and the standard library. The `config` package depends on `textimg` for helpers. The `main` package depends on both.

## Risks and considerations

- **Import cycle prevention**: The new `textimg` package must not import `config`. The dependency flows one way: `config` → `textimg` → `parser/token/image/color`.
- **Breaking changes**: The sub-packages (`parser`, `token`, `image`, `color`) retain their existing APIs. No breaking changes for anyone importing those directly.
- **`go 1.17` compatibility**: The plan uses no language features beyond Go 1.17.
- **Alternative: `cmd/textimg` layout**: A more idiomatic Go approach would move the CLI into `cmd/textimg/` and make the module root the library. This is more disruptive (changes import paths for all sub-packages) and could be done as a follow-up if desired.
