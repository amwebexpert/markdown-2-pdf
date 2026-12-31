# md2pdf

Markdown → PDF, in Rust, sharable as a native CLI or a WASM module driven from
a Web Worker via OPFS. The reverse direction, PDF → Markdown, ships as the
[`pdf2md`](#pdf--markdown-pdf2md) CLI and as the WASM `pdfToMarkdown` export.

**Repository:** [github.com/amwebexpert/markdown-2-pdf](https://github.com/amwebexpert/markdown-2-pdf)

![WebToolBox PDF export demo](docs/images/demo-webtoolbox-pdf-export.png)

The [WebToolBox](https://amwebexpert.github.io/etoolbox/#/markdown-composer) webapp integrates this PDF export feature in its Markdown Composer route.

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![Rust](https://img.shields.io/badge/Rust-1.98.1-orange.svg?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![cargo test](https://img.shields.io/badge/tested_with-cargo%20test-blue.svg?style=flat-square&logo=rust&logoColor=white)](https://doc.rust-lang.org/book/ch11-00-testing.html)
[![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0.svg?style=flat-square&logo=webassembly&logoColor=white)](https://webassembly.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0-blue.svg?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF.svg?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Bun](https://img.shields.io/badge/Bun-000000.svg?style=flat-square&logo=bun)](https://bun.sh/)
[![wasm-pack](https://img.shields.io/badge/wasm--pack-Rust%20Wasm-654FF0.svg?style=flat-square&logo=webassembly&logoColor=white)](https://rustwasm.github.io/wasm-pack/)

- [md2pdf](#md2pdf)
  - [Layout](#layout)
  - [Prerequisites](#prerequisites)
  - [Just (task runner)](#just-task-runner)
  - [CLI](#cli)
  - [PDF → Markdown (pdf2md)](#pdf--markdown-pdf2md)
  - [WASM module](#wasm-module)
  - [Bump versions](#bump-versions)
  - [Publish the WASM npm package](#publish-the-wasm-npm-package)
  - [Demo](#demo)
  - [Known limitations (v1)](#known-limitations-v1)

## Layout

- [`core/`](core/) — pure conversion logic (Markdown parsing via `pulldown-cmark`,
  hand-rolled text layout and PDF generation via `printpdf`). No I/O, no
  wasm-bindgen. Compiles to both native and `wasm32-unknown-unknown`
  unmodified.
- [`pdf2md-core/`](pdf2md-core/) — the reverse direction: PDF parsing via
  `lopdf`, a minimal content-stream interpreter and layout heuristics that
  rebuild GitHub-flavored Markdown (tables included); images come back as
  in-memory assets (PNG via `png`). No I/O.
- [`cli/`](cli/) — `md2pdf` binary (`clap`), reads a `.md` file, writes a `.pdf` file;
  plus the `pdf2md` binary for the reverse direction.
- [`wasm/`](wasm/) — `wasm-bindgen` wrapper exposing `markdownToPdf(markdown)`,
  `markdownToPdfWithImages(markdown, images)`, `markdownImageSources(markdown)`
  and `pdfToMarkdown(pdf, firstPage?, lastPage?, keepHeaders?)` (in-memory, any
  JS context) and `convert(path)` to JS. This is the only
  crate that touches OPFS; `convert` must run inside a Web Worker (OPFS's
  synchronous access handle is worker-only).
- [`demo/`](demo/) — minimal Vite + TypeScript page exercising the WASM module.

## Prerequisites

- Rust via `rustup` — [`rust-toolchain.toml`](rust-toolchain.toml) pins the exact version and adds
  the `wasm32-unknown-unknown` target automatically on first build.
- [`wasm-pack`](https://rustwasm.github.io/wasm-pack/) — `cargo install wasm-pack`.
- [`bun`](https://bun.sh) — for the demo page only.
- [`just`](https://github.com/casey/just) — `cargo install just` or `brew install just`; all build and dev tasks go through the [`justfile`](justfile).
- Lint tooling for `just lint`: `cargo install --locked cargo-deny cargo-machete`.

## Just (task runner)

From the repo root, run `just` to list recipes. Common entry points:

| Recipe | Purpose |
| ------ | ------- |
| `build-cli` / `build-cli-release` | Native `md2pdf` and `pdf2md` binaries (debug / release). |
| `build-wasm` | Browser WASM package in `wasm/pkg/`. |
| `build-wasm-npm` | Scoped WASM build for npm (`@amwebexpert/md2pdf-wasm`). |
| `convert INPUT` | Convert one Markdown file (optional flags after the path, e.g. `-o out.pdf`). |
| `examples` | Regenerate PDFs for every `cli/examples/*.md`. |
| `pdf2md INPUT` | Convert one PDF to Markdown (optional flags after the path, e.g. `-o out.md --pages 2-5`). |
| `snapshots` | Rewrite the `pdf2md-core` snapshot files to the current output (review the diff before committing). |
| `demo` | WASM build, demo deps, Vite dev server. |
| `demo-build` | WASM build + production static site in `demo/dist/`. |
| `check` / `test` / `clippy` / `fmt` / `fmt-check` | Workspace check, unit tests, lint, format. |
| `clippy-wasm` / `clippy-fix` | Clippy for the WASM crate on `wasm32-unknown-unknown`; apply Clippy's automatic fixes. |
| `deny` / `machete` | `cargo deny check` (licenses, advisories, sources); `cargo machete` (unused dependencies). |
| `lint` | Full quality gate run by CI: format check, Clippy (native + WASM), tests, `cargo deny`, `cargo machete`. |
| `publish-npm` | Scoped WASM build and npm publish. |
| `clean` | Rust target artifacts, `wasm/pkg/`, demo `node_modules` / `dist/`. |

### Lint policy

- Rules live in `[workspace.lints]` ([`Cargo.toml`](Cargo.toml)): Clippy `all` (deny) + `pedantic`, plus selected restriction lints (`unwrap_used`, `expect_used`, `panic`, `indexing_slicing`, `print_stdout`, ...). Tests may unwrap/panic ([`clippy.toml`](clippy.toml)).
- `md2pdf-core` and `pdf2md-core` require docs on their public API (`missing_docs`).
- Justified exceptions use `#[expect(clippy::lint_name, reason = "...")]` locally, never a bare `#[allow]`.
- Dependency policy (licenses, advisories, sources): [`deny.toml`](deny.toml).

## CLI

- Build: `just build-cli` (or `just build-cli-release`).
- Convert: `just convert cli/examples/kitchen-sink.md` — output defaults to the input path with a `.pdf` extension; pass `-o /path/out.pdf` after the input path when needed.
- Images: `![alt](path "title")` standing alone in a paragraph is embedded
  (PNG, JPEG). Relative paths resolve against the Markdown file's folder;
  absolute paths are used as is; URLs (`http:`, `https:`, `data:`, …) are never
  fetched. A missing or unsupported image renders as `[image: alt]` and is
  reported on stderr as a warning; the conversion still succeeds.
- Regenerate all sample PDFs: `just examples`.

See [`cli/examples/`](cli/examples/) for inputs (`simple.md`, `kitchen-sink.md` — core
constructs, `features.md` — strikethrough, task lists, images, footnotes and raw
HTML, `layout.md` — table sizing and multi-page tables and code, `nested-and-long.md` — nested lists and multi-page pagination). Example
PDFs are not committed; see [`.gitignore`](.gitignore).

## PDF → Markdown (pdf2md)

- Convert: `just pdf2md paper.pdf` — output defaults to the input path with a `.md`
  extension. Flags: `-o out.md`, `--pages 3` or `--pages 2-5` (1-based, inclusive),
  `--keep-headers` (keep running headers, footers and page numbers).
- Images: by default written to `<output stem>_assets/` next to the Markdown
  (`paper.md` + `paper_assets/img-001.png`, relative links); the folder is only
  created when there is at least one image, and existing files with the same
  name are overwritten. `--assets-dir PATH` picks another folder (relative to
  the output file's folder); `--images inline` embeds `data:` URIs instead and
  writes no files.
- Pages whose content cannot be parsed are replaced by an
  `<!-- page N: extraction failed -->` comment and reported on stderr; the rest of
  the document is still converted.

How it works: [`pdf2md-core`](pdf2md-core/) runs each page's content stream to
place every glyph (font size, bold/italic/monospace flags, link annotations),
groups glyphs into lines, drops repeated page furniture, reads two-column pages
column by column, then rebuilds Markdown blocks:

| Markdown | Recovered from |
| -------- | -------------- |
| Headings `#`–`######` | Font sizes above the body size (the most common size), largest first. Bold-only lines are not promoted. |
| Paragraphs | Vertical gaps and short closing lines; wrapped lines and end-of-line hyphenation are rejoined. |
| `-` / `1.` lists, nested | Bullet glyphs, vector-drawn bullets (browsers) and `N.` / `N)` markers; nesting from the marker indent. |
| `- [ ]` / `- [x]` task lists | A small stroked square in the marker slot; an open stroke inside it marks the item checked (md2pdf's vector checkboxes). |
| `**bold**`, `*italic*`, `` `code` `` | Font names, font descriptor flags, and equal glyph widths for monospace faces. |
| `[text](url)` | URI link annotations over the text. |
| Fenced code blocks | Runs of monospace lines; indentation recovered from glyph positions. |
| GFM tables | Drawn rulings first: cell grids (borders, line grids; tolerances scale with the text, so slightly misaligned or broken lines still form one grid) and rule-only "booktabs" tables (top/mid/bottom rules; tightly set columns are split at the header words); otherwise ≥ 3 lines whose text columns line up (numbered equations excluded). Column alignment (`:--`, `:-:`, `--:`) from where cell text sits; multi-line cells joined with `<br>`; the first row is the header. A table continued on the next page (same columns, ending near the page bottom and resuming near the next top) is merged into one, its repeated header dropped. |
| `![](img-001.png)` | Raster image XObjects and inline images: JPEG copied as is, other bitmaps re-encoded as PNG (alpha from the soft mask). An image drawn several times (a logo) is stored once; one repeated in the header/footer band is dropped like repeated text. |
| `---` | A long horizontal line with no text on it. |

Tests: [`pdf2md-core/tests/`](pdf2md-core/tests/) round-trips Markdown through
md2pdf and back (exact match for supported constructs) and snapshots output for
PDFs from other producers (Chrome, REVTeX/arXiv) — provenance and licences in
[`pdf2md-core/tests/fixtures/README.md`](pdf2md-core/tests/fixtures/README.md).

Limitations: scanned PDFs (no text layer) and password-protected files are not
supported; rotated text, vector figures/charts and math are not reconstructed
(vector drawings are not rasterised); `JPXDecode` / `CCITTFaxDecode` /
`JBIG2Decode` images become an `<!-- unsupported image (…) -->` comment; image
alt text stays empty; tables are GFM only, so merged cells are flattened (text
in the first cell, reported as a warning); borderless tables are detected
conservatively (a missed table is preferred to a false one; near misses are
reported as warnings);
a hyphen at a line end followed by a lowercase word is always treated as
hyphenation (`document-level` → `documentlevel`).

## WASM module

- Build: `just build-wasm`.

Produces `wasm/pkg/` (gitignored): `md2pdf_wasm.js`, `md2pdf_wasm_bg.wasm`,
and a `.d.ts`. The demo imports this directly.

**Note:** `printpdf` (a dependency of `core`) bundles its own `wasm-bindgen`
API unconditionally for any wasm32 build (`Pdf_HtmlToDocumentSync` and
friends). These extra exports show up in `md2pdf_wasm.d.ts` alongside our own
`init`/`markdownToPdf`/`markdownToPdfWithImages`/`markdownImageSources`/`pdfToMarkdown`/`convert` — harmless, but not part of this project's API; ignore them.
They also add to the ~7.5MB binary size (which includes the `pdf2md-core` PDF parser), on top of the embedded Liberation
fonts (~2.7MB raw, unsubsetted — see [`core/src/fonts.rs`](core/src/fonts.rs)).

## Bump versions

All Rust crates share one semver via the workspace:

| Crate (directory) | Package name  | Version source                                                        |
| ----------------- | ------------- | --------------------------------------------------------------------- |
| [`core/`](core/)  | `md2pdf-core` | [`Cargo.toml`](Cargo.toml) → `[workspace.package] version`            |
| [`cli/`](cli/)    | `md2pdf`      | same (ships the `md2pdf` and `pdf2md` binaries)                       |
| [`pdf2md-core/`](pdf2md-core/) | `pdf2md-core` | same                                                     |
| [`wasm/`](wasm/)  | `md2pdf-wasm` | same (becomes npm `@amwebexpert/md2pdf-wasm` after `just build-wasm`) |

Each member crate sets `version.workspace = true` in its own `Cargo.toml`; do **not**
duplicate a `version = "…"` line there unless you intentionally opt out of the workspace
(default is one bump for everyone).

**Release checklist:**

1. Edit `[workspace.package] version` in the repo-root [`Cargo.toml`](Cargo.toml)
   (e.g. `0.1.1` → `0.1.2`). Use [semver](https://semver.org/) — breaking API or output changes → major; backward-compatible features → minor; fixes → patch.
2. Rebuild what you ship: `just build-cli` and `just build-wasm` (regenerates `wasm/pkg/package.json` with the new version).
3. Commit [`Cargo.toml`](Cargo.toml) and [`Cargo.lock`](Cargo.lock) in a PR; after merge, push a `vX.Y.Z` tag to [publish](#publish-the-wasm-npm-package).

The [`demo/`](demo/) app is private (`demo/package.json` has its own `version`); bump it only if you care about local bookkeeping — it is not published.

## Publish the WASM npm package

`wasm-pack` writes an npm package under `wasm/pkg/` (gitignored). The Rust crate
is `md2pdf-wasm`; we publish to npm as **`@amwebexpert/md2pdf-wasm`** (you must control the `amwebexpert` npm scope).

**Automated (preferred):** [bump versions](#bump-versions) in a PR, merge it, then
tag the merge commit on `master`:

```sh
git checkout master && git pull
git tag v0.2.0   # must equal [workspace.package] version
git push origin v0.2.0
```

The [Release workflow](.github/workflows/release.yml) checks the tag against the
workspace version, runs the tests, builds the scoped package, publishes it to npm
with provenance, and creates a GitHub Release with generated notes. It
authenticates through npm [trusted publishing](https://docs.npmjs.com/trusted-publishers)
(OIDC, no token secret): one-time setup on npmjs.com → package **Settings** →
**Trusted Publisher** → GitHub Actions, repository `amwebexpert/markdown-2-pdf`,
workflow `release.yml`.

**Manual fallback:**

```sh
just publish-npm
```

Requires an [npmjs.com](https://www.npmjs.com/) account and [`npm login`](https://docs.npmjs.com/cli/v11/commands/npm-login).

[`wasm-pack build`](https://rustwasm.github.io/docs/wasm-pack/commands/build.html)
generates `package.json` from the wasm crate's `Cargo.toml` and copies
`LICENSE` and `README.md` into `wasm/pkg/`. npm renders that README on the
package page; `description`, `homepage`, `repository`, and `keywords` in
[`wasm/Cargo.toml`](wasm/Cargo.toml) fill the sidebar (edit [`wasm/README.md`](wasm/README.md) for npm-facing docs).

Consumers install with `npm install @amwebexpert/md2pdf-wasm`, then either call
`markdownToPdf(markdown)` / `pdfToMarkdown(pdf)` from any context (main thread or
worker), or `convert(path)` in a **Web Worker** with **OPFS** — the demo shows both
Markdown → PDF paths, see
[`demo/src/main.ts`](demo/src/main.ts) and [`demo/src/worker.ts`](demo/src/worker.ts).
Bundler notes are in [`wasm/README.md`](wasm/README.md).

## Demo

From the repo root: `just demo` (builds WASM and starts Vite).

Open the printed local URL, edit the Markdown, then pick a path; both offer
the PDF as a download:

- **Convert to PDF (Worker + OPFS)** — writes the text to OPFS, runs `convert`
  in a Worker (sync OPFS access handle) and reads the resulting PDF back from
  OPFS. No large buffer is copied across the JS/WASM boundary directly.
- **Convert to PDF (main thread)** — calls `markdownToPdf(markdown)` and gets
  the PDF bytes back directly.

Production static output: `just demo-build`.

## Known limitations (v1)

- Markdown support:

  | Construct | Rendering |
  | --------- | --------- |
  | Headings, paragraphs, bold/italic, inline code, hard breaks | Supported; styles combine inside a word (`**un**_believ_`). |
  | Lists (ordered, unordered, nested) | Supported. |
  | Task lists `- [ ]` / `- [x]` | Vector checkbox in the marker slot. |
  | Strikethrough `~~x~~` | A line through the text; combines with other styles. |
  | Links | Text + a clickable PDF annotation. |
  | Code blocks | Monospace on a light background, no syntax highlighting. |
  | GFM tables | Columns sized from content (a column keeps its longest word whole; slack goes to columns that want more), alignment, header repeated on every page, rows never split unless taller than a page (then cut between lines). |
  | Blockquotes, thematic breaks | Indented with a side bar / horizontal rule. |
  | Images alone in a paragraph | PNG/JPEG embedded at 96 dpi, shrunk to fit the page (aspect kept), title as caption; otherwise `[image: alt]` + a warning. Images inside running text stay `[image: alt]`. |
  | Footnotes `[^a]` | Superscript numbers; notes listed as **endnotes** after the body (not at the page bottom). |
  | Raw HTML | Never interpreted: blocks shown verbatim in code style, inline tags kept as text, `<br>` breaks the line, comments dropped. |
  | Math `$…$`, definition lists, super/subscript, wiki links | Not parsed: the source text is printed as written. |

  Unsupported syntax never fails the conversion; it falls back to its text.
- Pagination: headings are kept with the first lines of their section,
  paragraphs of 4+ lines keep at least 2 lines on each side of a page break,
  code blocks and blockquotes split line by line (background / bar drawn per
  page), and spacing before a block is dropped at the top of a page. Text is
  left-aligned without hyphenation, kerning or font fallback (glyphs missing
  from Liberation Sans/Mono, e.g. CJK, are not rendered).
- Tests: unit tests in each crate plus the `pdf2md-core` round-trip and
  snapshot suites — run with `just test` (or `cargo test --workspace`). Visual
  output (fonts, spacing) is not checked automatically; inspect it with
  `just examples` or `just demo`.
- Fonts are embedded unsubsetted; OPFS paths are flat filenames (no
  subdirectories).
