# pincer-blood

A clean-slate v2 rewrite of [`pincer-cli`](https://github.com/Dmytro-Kopylov-personal/pincer-cli) written in **[Blood](https://blood-lang.org)** (`v0.0.26`).

Terminal client for **Lobsters**, **Hacker News**, and custom **RSS/Atom** feeds — built with Blood's typed effects, declarative `tui` runtime, pure-Blood HTTP/TLS client, streaming XML scanner, pure-Blood PDF text extractor, and sub-second incremental tests.

## Why Blood?

Rewriting `pincer-cli` in Blood demonstrates several architectural improvements over v1:

- **Explicit typed effects (`needs { ... }`):**
  - `App` (`app.blood`) has **zero** `needs` — 100% pure state machine emitting typed `Effect` commands.
  - All network providers (`api.blood`) only declare `needs { http.Client }` — zero global `Mutex<Option<Client>>` singletons, and 100% network-free unit tests via `http.Client.Stub`.
  - Config & state persistence (`persistence.blood`) declares `needs { std.sys.Fs, std.sys.Env }` — tested purely in memory via `std.sys.MemFs` + `std.sys.Env.Test`.
  - UI rendering (`ui.blood`) is purely declarative over `tui.View<Msg>` — tested headlessly via `tui.TestApp` without a TTY.
- **Built-in SSRF & terminal safety:**
  - `http.Client.Live` refuses cleartext `http://` and RFC 6890 private IPs by default, and `http.Client.Redirects` blocks HTTPS downgrades.
  - `terminal.push_sanitized` neutralizes ANSI/CSI/OSC/control hazards on untrusted feed, comment, and article text.
- **First-party batteries included:**
  - `tui` + `terminal` (declarative retained-frame TUI, mouse hit-testing, `WakeChannel`, `TestApp`)
  - `http` (`Client.Host`, `Client.execute_all` parallel keep-alive fetching, `Client.Redirects`, `Client.Decompress`, `Client.Stub`)
  - `xml` (streaming XML 1.0 scanner for RSS 2.0 & Atom)
  - `pdf` (pure-Blood PDF text extraction, with optional `pdftotext` fallback)
  - `image` (pure-Blood PNG/JPEG/GIF/WebP decoding, alpha flattening, and resizing for truecolor halfblock inline images & lightbox)
  - `std.json` (`@derive(std.Json)` + allocation-free `std.json.Cursor`)
  - `std.tasks` (`scope`/`fork` + typed `Channel`/`Sink` worker pool)

## Features

- **Feeds:** Unified `All` (interleaved Lobsters + HN), Lobsters (`Hottest`, `Newest`), Hacker News (`Top`, `New`, `Ask`, `Show`), and custom **RSS/Atom** feeds (`1`–`8`, `Tab`, clickable tab bar).
- **Views & Layout:** Compact (1-line) & Cozy (2-line cards with heat bars & tag chips, `v`), live **Split-Pane Preview** (`w` on `100+` col terminals, `{`/`}` or wheel scroll), Paged & Infinite scroll (`m`, `[`/`]`).
- **Search, Bookmarks & Read Tracking:** Local live filter (`/`), Global **HN Algolia search** (`S`), bookmarks (`s` save, `B` view), read markers (`✓`, `u` hide read), persisted to `~/.local/state/pincer/state-v2.json`.
- **Threaded Comments:** Rainbow vertical guide rails (`│`), `OP` badge, subtree folding (`z`), root jumps (`J`/`K`), parent jump (`P`), high-score jump (`H`), comment search (`/` + `n`), inline link picker (`L`), permalink copy/open (`y`/`c`).
- **Article & PDF Reader (`a`):** Centered 86-column reading view with metadata header, reading time & `%` progress, HTML/plain-text/PDF extraction (`pdftotext` when installed + pure-Blood `pkg/pdf`), **inline truecolor halfblock images** (live toggle `I`) + **full-screen image lightbox** (`i`, step with `h`/`l` or `←`/`→`, `o` browser, `y` copy URL), in-article search (`/` + `n`), and link picker (`L`).
- **10 Built-in Themes (`T`):** `dark`, `pincer`, `catppuccin`, `tokyo-night`, `gruvbox`, `rose-pine`, `nord`, `dracula`, `light`, `ansi` (strictly 16-color) + high-contrast mode, with a live-preview Theme Picker modal with color swatches.
- **Native OS Integration:** Open links/threads in browser (`o`/`b`/`c`) and copy URLs to system clipboard (`y`/`Y`).

## Quick Start

### Requirements

- [Blood toolchain](https://blood-lang.org) `v0.0.26` (`export PATH="$HOME/.blood/bin:$PATH"`)
- Clang 16+ (macOS 15+ Apple Silicon or Linux x86-64-v3 / arm64)

### Run

```bash
blood run
```

### Build release binary

```bash
blood build -o pincer-blood
./pincer-blood
```

### CLI Options

```bash
./pincer-blood --help
./pincer-blood --version
./pincer-blood --theme pincer --feed all
```

### Test & Verify

```bash
blood test
blood check
blood lint
```

## Module Map

| File | Responsibility |
|---|---|
| `model.blood` | Core domain types (`Feed`, `Story`, `Comment`, `StoryDetail`, `ArticleText`, `ThemeId`, `Effect`, `Msg`, `PersistedState`, `UserConfig`) |
| `sanitize.blood` | Terminal hazard sanitization, HTML entity decoding, HTML-to-plain-text extraction, URL extraction |
| `theme.blood` | 10 built-in color palettes + high-contrast mode, swatches, tag color hashing, score heat bars |
| `persistence.blood` | Config (`~/.config/pincer/config.json`) & state (`~/.local/state/pincer/state-v2.json`) with env overrides |
| `api.blood` | Effect-typed Lobsters, HN Firebase, Algolia, RSS/Atom (`xml.Scanner`), and HTML/PDF (`pdf`) fetchers |
| `app.blood` | Pure `App` state machine (`handle_key`, `handle_scroll`, `apply_msg`, caching, folding, overlays) |
| `ui.blood` | Declarative `tui.View<Msg>` renderer (List, Split-pane, Comments, Article, Help/Theme/Link modals) |
| `main.blood` | CLI entry, `tui.run` event loop, `WakeChannel`, structured `scope`/`fork` worker pool, browser & clipboard helpers |

## Caveats

Blood is pre-alpha (`v0.0.26`), and its `pkg/tls` implementation is explicitly unaudited — intended for personal / experimental use rather than hardened production workloads.
