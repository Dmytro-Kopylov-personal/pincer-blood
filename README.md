# pincer-blood

A clean-slate v2 rewrite of [`pincer-cli`](https://github.com/Dmytro-Kopylov-personal/pincer-cli) written in **[Blood](https://blood-lang.org)** (`v0.0.26`), with full functional and visual parity.

Terminal client for **Lobsters**, **Hacker News**, and custom **RSS/Atom** feeds — built with Blood's typed effects, declarative `tui` runtime, pure-Blood HTTP/TLS client, streaming XML scanner, pure-Blood PDF text extractor, inline truecolor images, and sub-second incremental tests.

## Screenshots

### Compact Story List (`dark` theme)

![Compact story list with badges, read markers, bookmarks, and semantic 2-line status bar](assets/pincer-blood-main.png)

### Cozy 2-Line Cards & Unified `All` Feed (`pincer` theme)

![Cozy card density with heat bars, tag chips, unified All feed, and floating toast overlay](assets/pincer-blood-cozy.png)

### Live Split-Pane Preview (`tokyo-night` theme)

![Split-pane preview alongside the story list showing cached comments and metadata](assets/pincer-blood-split.png)

### Threaded Comments (`catppuccin` theme)

![Threaded comments with rainbow guide rails, OP badge, selected author pill, folding, blockquote, underlined URL, dashed root dividers, and progressive loading gauge](assets/pincer-blood-comments.png)

### Article & PDF Reader (`dark` theme)

![Centered article reader with hero metadata, reading progress bar, inline truecolor halfblock chart, and fenced code block with accent rail](assets/pincer-blood-article.png)

### Visual Theme Picker (`dracula` live preview)

![Theme picker modal displaying all 10 built-in palettes with color swatches and descriptions](assets/pincer-blood-themes.png)

> All screenshots are captured directly from `pincer-blood`'s declarative `tui` frame renderer (`draw_app`).

## Why Blood?

Rewriting `pincer-cli` in Blood demonstrates several architectural improvements over v1:

- **Explicit typed effects (`needs { ... }`):**
  - `App` (`app.blood`) has **zero** `needs` — 100% pure state machine emitting typed `Effect` commands.
  - All pure network providers in `api.blood` only declare `needs { http.Client }` (with only the optional `pdftotext` helper adding `std.sys.Process`) — zero global `Mutex<Option<Client>>` singletons, and 100% network-free unit tests via `http.Client.Stub`.
  - Config, state, and disk-cache persistence (`persistence.blood`) declares `needs { std.sys.Fs, std.sys.Env }` — tested purely in memory via `std.sys.MemFs` + `std.sys.Env.Test`.
  - UI rendering (`ui.blood`) is purely declarative over `tui.View<Msg>` — tested headlessly via `tui.TestApp` without a TTY.
- **Built-in SSRF & terminal safety:**
  - `http.Client.Host` fails closed by default: cleartext `http://` and RFC 6890 private IPs are refused (`http://`-only RSS feeds or articles fail closed by design; `https://` is required), `http.Client.Decompress` runs with a 16 MiB cap before `http.Client.Redirects` (which blocks HTTPS downgrades), and `http.Client.Retry` handles exponential backoff with jitter and `Retry-After` honoring `network.*` settings.
  - `terminal.push_sanitized` neutralizes ANSI/CSI/OSC/control hazards on untrusted feed, comment, article, and local state/cache text.
- **First-party batteries included:**
  - `tui` + `terminal` (declarative retained-frame TUI, mouse hit-testing, `WakeChannel`, `TestApp`)
  - `http` (`Client.Host`, `Client.execute_all` parallel keep-alive fetching, `Client.Redirects`, `Client.Decompress`, `Client.Stub`)
  - `xml` (streaming XML 1.0 scanner for RSS 2.0 & Atom)
  - `pdf` (pure-Blood PDF text extraction, with optional `pdftotext` fallback)
  - `image` (pure-Blood PNG/JPEG/GIF/WebP decoding, alpha flattening, and resizing for truecolor halfblock inline images & lightbox)
  - `std.json` (`@derive(std.Json)` + allocation-free `std.json.Cursor`)
  - `std.tasks` (`scope`/`fork` + typed `Channel`/`Sink` worker pool)

## Features

- **Feeds:** Unified `All` (parallel Lobsters + HN interleave, fail-soft), Lobsters (`Hottest`, `Newest`), Hacker News (`Top`, `New`, `Ask`, `Show`), and custom **RSS/Atom** feeds (`1`–`8`, `Tab`, clickable tab bar). Out-of-range pages fall back to page 1 automatically.
- **Views & Layout:** Compact (1-line) & Cozy (2-line cards with score heat bars & tag chips, `v`), live **debounced Split-Pane Preview** (`w` on `100+` col terminals, cached article preview + top comments, `{`/`}` or wheel scroll), Paged & Infinite scroll with auto-preload (`m`, `[`/`]`), animated shimmer skeleton loader, truecolor brand gradient, and source chips (`[L] LOBSTERS`, `[H] HN`, `[R] RSS`, `[A] ALL`, `[S] SAVED`).
- **Keymaps & Chrome:** `vim` (default) & `plain` keymap presets (`--keymap`, `config.json`, `PINCER_KEYMAP`), function keys (`F1` Help, `F3` Search, `F4` Next Match, `F5` Reload), profiling telemetry (`p`), 2-line semantic status bar (`[INFO]`/`[LOADING]`/`[WARN]`/`[ERROR]` + `[SRC:*]`), and floating bottom-right toast overlays.
- **Search, Bookmarks & Read Tracking:** Local live filter (`/`) with inline match highlighting, Global **HN Algolia search** (`S`), bookmarks (`s` save, `B` view), read markers (`✓`, `u` hide read), per-feed tab state caching, and serve-while-revalidate **disk cache** (`~/.cache/pincer`, hydrated on startup & pruned automatically). State persists atomically to `~/.local/state/pincer/state-v2.json` with 5s dirty autosave and selection identity restore.
- **Threaded Comments:** Progressive HN comment streaming with live progress gauge (`loaded/expected`), rainbow vertical guide rails (`│`), `OP` badge, selected author pill, dashed root-thread dividers (`╌`), underlined URLs, subtree folding (`z`), root jumps (`J`/`K`), parent jump (`P`), high-score jump (`H`), comment search (`/` + `n`), full-thread inline link picker (`L`), permalink open/copy (`c`/`y`).
- **Article & PDF Reader (`a`):** Centered 86-column reading view with hero metadata, reading time & `%` progress (`~Nm left`), HTML/plain-text/PDF extraction (`pdftotext` when installed + pure-Blood `pkg/pdf`), fenced/indented **code blocks** with accent rails, `H1`/`H2`/`H3` hierarchy, Windows-1252 fallback decoding, `og:image`/`twitter:image` hero extraction, **inline truecolor halfblock images** (live toggle `I`) + **full-screen image lightbox** (`i`, step with `h`/`l` or `←`/`→`, `o` browser, `y` copy URL), bot-challenge/binary/MIME safety, in-article search (`/` + `n`), and link picker (`L`).
- **10 Built-in Themes (`T`):** `dark`, `pincer`, `catppuccin`, `tokyo-night`, `gruvbox`, `rose-pine`, `nord`, `dracula`, `light`, `ansi` (strictly 16-color) + high-contrast accessibility mode, with a live-preview Theme Picker modal featuring color swatches & descriptions.
- **Native OS Integration:** Open links/threads in browser (`o`/`b`/`c` globally) and copy URLs via native OS clipboard (`pbcopy`/`wl-copy`/`xclip`/`xsel`/`clip`) with **OSC 52** fallback over SSH/tmux (`y`/`Y`).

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

```text
pincer-blood 0.2.0-blood — Terminal client for Lobsters, Hacker News, and RSS/Atom feeds

Usage:
  pincer-blood [OPTIONS]

Options:
  --theme <slug>     Start with theme (dark, pincer, catppuccin, tokyo-night, gruvbox, rose-pine, nord, dracula, light, ansi)
  --feed <name>      Start with feed (all, hot, new, hn, hn-new, ask, show, rss)
  --keymap <preset>  Keymap preset (vim, plain)
  --high-contrast    Enable high-contrast accessibility palette
  --smoke            Run live end-to-end API + headless TUI smoke check and exit
  -V, --version      Print version
  -h, --help         Print this help
```

### Test & Verify

```bash
blood check
blood test
blood lint
```

## Keybindings

Both `vim` (default) and `plain` keymap presets are supported (`--keymap <vim|plain>`, `config.json`, or `PINCER_KEYMAP`). Arrow keys and clickable tabs/stories work in both modes.

### List View

| Key | Action |
|---|---|
| `j` / `k` (or `↑` / `↓`) | Move selection |
| `1`–`8` / `Tab` | Switch feed tabs (`1:All`, `2:Hot`, `3:New`, `4:HN`, `5:HN New`, `6:Ask`, `7:Show`, `8:RSS`) |
| `Enter` / `a` | Open comments / Article reader (RSS opens article directly) |
| `o` / `b` / `y` | Open story URL / discussion thread in browser / copy story URL |
| `s` / `B` | Toggle bookmark / Saved stories view |
| `v` / `w` / `u` | Toggle Cozy cards / Split-pane preview / Hide read |
| `{` / `}` | Scroll split-pane preview up / down (3 lines) |
| `/` / `S` | Local live filter / Global HN Algolia search |
| `[` / `]` / `r` | Previous page / Next page / Reload feed |

### Comments View

| Key | Action |
|---|---|
| `j` / `k` (or `↑` / `↓`) | Move selected comment |
| `z` | Fold / unfold subtree |
| `J` / `K` | Jump to next / previous root comment |
| `P` / `H` | Jump to parent / next high-score comment |
| `/` / `n` | Search comments / next match |
| `L` / `c` / `y` | Open link picker / open permalink / copy permalink |
| `[` / `]` | Page comments up / down |
| `a` / `r` / `Esc` | Open article reader / reload thread / back to list |

### Article & PDF Reader

| Key | Action |
|---|---|
| `j` / `k` / `Space` | Scroll / page down |
| `g` / `G` | Jump to top / bottom |
| `i` / `I` | Open image lightbox (`h`/`l` or `←`/`→` to step, `o`/`y`) / toggle inline images |
| `o` / `L` / `y` | Open in browser / link picker / copy URL |
| `/` / `n` | Search article / next match |
| `r` / `Esc` | Reload article / back |

### Global & Overlays

| Key | Action |
|---|---|
| `T` | Visual Theme Picker (live preview, `10` themes) |
| `m` / `p` | Toggle Paged / Infinite scroll / toggle profiling telemetry |
| `o` / `b` / `Y` | Open story / open thread / copy URL (clipboard or OSC 52) |
| `?` / `F1` | Toggle Help overlay |
| `F3` / `F4` / `F5` | Find / Next match / Reload |
| `q` / `Ctrl-C` | Quit |

## Configuration & Environment Variables

### File Paths

| Purpose | Path (override) |
|---|---|
| Config | `$XDG_CONFIG_HOME/pincer/config.json` or `~/.config/pincer/config.json` (`PINCER_CONFIG`) |
| Legacy config fallback | `~/.config/pincer-cli/config.json` (read-only fallback when unset) |
| Persisted state | `$XDG_STATE_HOME/pincer/state-v2.json` or `~/.local/state/pincer/state-v2.json` (`PINCER_STATE`) |
| Disk cache | `$XDG_CACHE_HOME/pincer` or `~/.cache/pincer` (`PINCER_CACHE`) |

### Example `config.json`

`pincer-blood` accepts both flat top-level keys (`theme`, `default_feed`, `density`, `split_pane`, `high_contrast`, `keymap`, `nav_mode`, `images`, `feeds`) and nested `pincer-cli` sections:

```json
{
  "keymap": "vim",
  "startup": {
    "feed": "all",
    "page": 1,
    "restore_feed_page": false,
    "nav_mode": "paged"
  },
  "ui": {
    "theme": "dark",
    "density": "compact",
    "split_pane": false,
    "images": true,
    "high_contrast": false
  },
  "performance": {
    "prefetch_max_pages": 20,
    "hn_progressive_initial_comments": 10,
    "hn_progressive_step_comments": 20,
    "hn_comments_fetch_concurrency": 12
  },
  "network": {
    "connect_timeout_ms": 5000,
    "request_timeout_ms": 12000,
    "retry_attempts": 2,
    "retry_backoff_ms": 200
  },
  "feeds": [
    { "name": "Blood News", "url": "https://example.com/feed.xml" }
  ]
}
```

Invalid values are clamped to safe bounds and surfaced as startup warnings without failing launch.

### Environment Overrides

| Group | Variables |
|---|---|
| Paths | `PINCER_CONFIG`, `PINCER_STATE`, `PINCER_CACHE` |
| UI & Startup | `PINCER_KEYMAP`, `PINCER_THEME`, `PINCER_FEED`, `PINCER_STARTUP_FEED`, `PINCER_STARTUP_PAGE`, `PINCER_STARTUP_RESTORE_FEED_PAGE`, `PINCER_DENSITY`, `PINCER_IMAGES`, `PINCER_SPLIT_PANE`, `PINCER_HIGH_CONTRAST` |
| Performance | `PINCER_PREFETCH_MAX_PAGES`, `PINCER_HN_PROGRESSIVE_INITIAL_COMMENTS`, `PINCER_HN_PROGRESSIVE_STEP_COMMENTS`, `PINCER_HN_COMMENTS_FETCH_CONCURRENCY` |
| Network | `PINCER_HTTP_CONNECT_TIMEOUT_MS`, `PINCER_HTTP_REQUEST_TIMEOUT_MS`, `PINCER_HTTP_RETRY_ATTEMPTS`, `PINCER_HTTP_RETRY_BACKOFF_MS` |

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `model.blood` | Core domain types (`Feed`, `KeymapPreset`, `Story`, `Comment`, `StoryDetail`, `ArticleText`, `ThemeId`, `ApiRuntimeConfig`, `Effect`, `Msg`, `PersistedState`, `UserConfig`) |
| `sanitize.blood` | Terminal hazard sanitization, Windows-1252 fallback decoding, HTML entity decoding, HTML-to-plain-text extraction with fenced code blocks, URL extraction |
| `theme.blood` | 10 built-in color palettes + high-contrast mode, source colors, brand gradient, swatches, tag color hashing, score heat bars |
| `persistence.blood` | Flat & nested config loader with warning reporting, atomic state persistence, env overrides, legacy fallback, and pruned on-disk story/comment cache |
| `api.blood` | Effect-typed Lobsters, HN Firebase (progressive streaming), Algolia search, RSS/Atom (`xml.Scanner`), HTML/PDF (`pdf`) fetchers, retry/backoff, bot-challenge/binary guards |
| `app.blood` | Pure `App` state machine (`handle_key`, `handle_scroll`, `apply_msg`, per-feed tab cache, serve-while-revalidate TTL, debounced split-pane preview, folding, overlays) |
| `ui.blood` | Declarative `tui.View<Msg>` renderer (List, Split-pane, Comments, Article/PDF, inline halfblock images, toast/Help/Theme/Link/Lightbox overlays) |
| `main.blood` | CLI entry, `tui.run` event loop, `WakeChannel`, dual `io_jobs`/`bg_jobs` worker pools, startup disk-cache hydration, parallel `All` fetch, browser launch, native clipboard & OSC 52 helpers |

### Test Suite (`85` unit & headless UI tests)

| File | Tests |
|---|---|
| `app_tests.blood` | 20 |
| `api_tests.blood` | 18 |
| `ui_tests.blood` | 15 |
| `sanitize_tests.blood` | 11 |
| `persistence_tests.blood` | 10 |
| `model_tests.blood` | 6 |
| `theme_tests.blood` | 5 |

## Caveats

Blood is pre-alpha (`v0.0.26`), and its `pkg/tls` implementation is explicitly unaudited — intended for personal / experimental use rather than hardened production workloads. When `pdftotext` (Poppler) is available on `PATH`, it is used as an optional external PDF text extractor over stdin/stdout (10s timeout) with pure-Blood `pkg/pdf` fallback. See [SECURITY.md](SECURITY.md) for the full threat model and reporting guidance.

## License

Licensed under the [MIT License](LICENSE).
