# Security Policy

## Scope & Threat Model

`pincer-blood` is a terminal client that fetches and renders untrusted third-party content from Lobsters, Hacker News, Algolia, custom RSS/Atom feeds, linked web articles, PDFs, and images.

### Built-in Protections

- **SSRF & Transport Policy:** Built on Blood's `http.Client.Host`, which fails closed by default: cleartext `http://` and RFC 6890 private/loopback IP ranges are blocked, and `http.Client.Redirects` rejects `https://` → `http://` downgrades. HTTP decompression (`http.Client.Decompress`) runs before redirect handling with a 16 MiB cap.
- **Terminal Escape Sanitization:** All untrusted text from feeds, comments, articles, and local state/cache files is sanitized through `terminal.push_sanitized` before display, stripping ANSI/CSI/OSC/DCS/control sequences and BiDi overrides.
- **Bounded Resource Limits:**
  - HTTP responses, article bodies (8 MiB), images (5 MiB, 9.4M pixels, resized to max 240×160), and PDF text output (2 MiB) are strictly bounded.
  - Local config, state, and disk-cache reads verify `lstat` (`kind is .File` and size ≤ limit) before reading into memory, preventing symlink/FIFO reads and unbounded allocations.
  - Disk cache filenames validate story IDs (`is_valid_short_id`) to prevent path traversal.
- **URL & Error Hygiene:** Browser launch validates `http://`/`https://` URLs, rejects control and shell-metacharacter hazards, and invokes `rundll32.exe url.dll,FileProtocolHandler` directly on Windows instead of `cmd.exe /c`. HTTP error banners redact URL query strings and fragments.
- **Main-Thread OSC 52 Writes:** Clipboard fallback OSC 52 escape sequences are emitted on the main UI thread between frame draws rather than from background worker threads.

### Trust Boundaries & Known Caveats

- **Pre-alpha Toolchain & Unaudited TLS:** `pincer-blood` targets Blood `v0.0.26` (pre-alpha). Blood's pure-Blood `pkg/tls` implementation is explicitly unaudited. Do not rely on `pincer-blood` for high-stakes or regulated security workloads.
- **Optional External `pdftotext`:** When `pdftotext` (Poppler) is available on `PATH`, PDF bytes are piped to `pdftotext - -` over stdin/stdout with a 10-second timeout (no temporary files).
- **OS Browser & Clipboard Tools:** Opening links delegates to `open` (macOS), `xdg-open` (Linux/BSD), or `rundll32.exe url.dll,FileProtocolHandler` (Windows). Clipboard copies use `pbcopy`/`wl-copy`/`xclip`/`xsel`/`clip` with OSC 52 fallback over SSH/tmux.

## Reporting a Vulnerability

If you discover a security vulnerability in `pincer-blood`, please report it privately via **GitHub Security Advisories** on this repository (or open an issue without sensitive exploit details if advisories are disabled). Please include a minimal reproduction and affected commit SHA.
