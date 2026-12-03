# CLAUDE.md — kassane.github.io

Personal portfolio/blog for Matheus Catarino (@kassane), a systems programmer. Built with **Zine 0.14.1** (prebuilt binary), deployed to GitHub Pages.

- Live: https://kassane.github.io  
- Contacts: [GitHub](https://github.com/kassane) · matheus-catarino@hotmail.com · [LinkedIn](https://www.linkedin.com/in/matcf/) · [@theucatarino](https://twitter.com/theucatarino)

---

## Stack

| Layer | Tech |
|---|---|
| Build | Prebuilt `zine` binary v0.14.1 (official action) |
| SSG | Zine 0.14.1 (prebuilt) |
| Content | `.smd` (SuperMD — Markdown + Ziggy frontmatter) |
| Templates | `.shtml` (SuperHTML — HTML + `:text`/`:html`/`:loop`/`:attr-*` directives) |
| CSS | Srcery palette, CSS custom properties, `assets/style.css` |
| RSS | `tools/gen_rss.py` → `public/feed.xml` |

---

## Repo layout

```
content/          # .smd source pages
  index.smd       # homepage (layout: index.shtml)
  about.smd       # about page (layout: about.shtml)
  blog/           # posts (layout: article.shtml)
layouts/          # .shtml templates
assets/           # CSS, favicon (served as-is)
tools/gen_rss.py  # generates RSS feed
zine.ziggy        # Zine site config (v0.14)
```

---

## Frontmatter (every `.smd`)

```
---
.title = "Post Title",
.date = .date("2026-01-01T00:00:00"),
.authors = ["Matheus Catarino"],
.draft = false,
.layout = "article.shtml",
.description = "Concrete TL;DR of the finished article.",
.tags = ["article", "zig", "en-US"]
---
```

- Language convention: include `"en-US"` or `"pt-BR"` in `.tags`
- `.draft = true` hides the page from the build output
- `description` must be a concrete TL;DR reviewed against the final article before publishing

Do **not** use `.custom = .{ ... }` — Zine's Ziggy parser rejects struct literals in frontmatter.

---

## SuperHTML directives

| Directive | Purpose |
|---|---|
| `:text="expr"` | Set element text content |
| `:html="expr"` | Render HTML (e.g. `$page.content()`) |
| `:loop="expr"` | Repeat element for each item; use `$loop.it` / `$loop.idx` |
| `:if="expr"` | Conditional render; unwrapped value via `$if` |
| `:attr-name="expr"` | Set arbitrary HTML attribute dynamically |

### Key Scripty variables

| Variable | Value |
|---|---|
| `$site.title` | Site title |
| `$site.asset('f').link()` | URL to asset in `assets/` |
| `$site.page('foo/bar').link()` | Link to another content page |
| `$site.pages()` | All pages, for listing |
| `$page.title` | Frontmatter `.title` |
| `$page.authors.at(0)` | First author from Frontmatter `.authors` |
| `$page.description` | Frontmatter `.description` |
| `$page.date.format('January 02, 2006')` | Formatted date |
| `$page.link()` | Canonical URL |
| `$page.content()` | Rendered page body HTML |
| `$page.tags` | Array of tag strings (use with `:loop`) |
| `$page.locale?(...)` / `$page.locales()` | Localized variants (i18n) |

---

## CSS conventions

- **Always use CSS variables** — `var(--color-*)` semantic aliases or `var(--srcery-*)` raw palette; never hardcode colors.
- Semantic aliases: `--color-bg`, `--color-text`, `--color-link`, `--color-accent`, `--color-muted`, `--color-border`, `--color-code-bg`, `--color-code-text`.
- Layout tokens: `--content-max-width: 860px`, `--page-padding: clamp(1rem, 4vw, 2.5rem)`.
- Responsive breakpoints at `640px` and `420px`.

### Tag badges (`.tag` in `article.shtml`)

Tags rendered via `:loop="$page.tags"` with `:attr-data-tag="$loop.it"`. Language tags get distinct colours:
- `.tag[data-tag="pt-BR"]` → green badge
- `.tag[data-tag="en-US"]` → blue badge

---

## Adding a blog post

1. Create `content/blog/<slug>.smd` with complete frontmatter (all fields required).
2. Add link in `content/index.smd` under Recent Posts.
3. Build: `zine release` (or `zine` for the dev server), then optionally `python3 tools/gen_rss.py`.

---

## Layouts

| File | Used by |
|---|---|
| `index.shtml` | `content/index.smd` |
| `about.shtml` | `content/about.smd` |
| `article.shtml` | All `content/blog/*.smd` |

Every layout must keep:
- `<a class="skip-link" href="#main">` at top of `<body>`
- `id="main"` on the main content element
- Nav links: Home (`/`), About (`/about/`), RSS (`/feed.xml`)
- `<link rel="alternate" ...>` for RSS in `<head>`
- OpenGraph + Twitter Card meta tags in `<head>`

Shared page shell (all layouts): `div.home_page > div.container > (header.site-header, main.main-content#main, footer.site-footer)`.

Article layout adds: `article > h1#article-title`, `.article-meta` (author/date), `.article-tags`, and `.article-tldr` (frontmatter `description`) before `.article-content`.

Homepage layout adds: `.hero` (`.hero-title`, `.hero-tagline`, `.hero-summary`, `.hero-actions`) before `$page.content()`; content renders as the Recent Posts list below it.

---

## Existing posts

| File | Lang | Date | Topic |
|---|---|---|---|
| `blog/qt_for_windows.smd` | pt-BR | 2019-07-07 | Qt on Windows |
| `blog/zig_pkg.smd` | en-US | 2023-05-02 | Zig package manager |
| `blog/vibe_coding_with_claude.smd` | en-US | 2026-02-21 | AI-assisted dev |
| `blog/local_llm_ollama.smd` | pt-BR | 2026-03-04 | Local LLMs / Ollama |
| `blog/zig_mos_6502.smd` | en-US | 2026-04-24 | Zig on the MOS 6502 |
| `blog/zig_mos_6502_pt.smd` | pt-BR | 2026-04-24 | Zig no MOS 6502 |

---

## Key rules

**Do:**
- Use `.smd` for content, `.shtml` for templates
- Keep all frontmatter fields present
- Reference assets via `$site.asset('name').link()`
- Use `var(--color-*)` in CSS

**Do not:**
- Push to `main` directly — use PRs
- Pin the Zine version via `.zine_version` in `zine.ziggy`
- Add Node.js/npm, Jekyll config, or JS frameworks
- Hardcode colors or asset paths
- Use `.custom = .{ ... }` struct syntax in frontmatter (Zine rejects it)
- Enable Giscus comments until the GitHub App is installed

---

## Author

**Matheus Catarino** (@kassane) — Systems/embedded developer, focus on Zig, C/C++, Rust.  
Notable projects: [qml-zig](https://github.com/kassane/qml_zig), [zig-esp-idf-sample](https://github.com/kassane/zig-esp-idf-sample), [llvm-zig](https://github.com/kassane/llvm-zig), [libvlc-zig](https://github.com/kassane/libvlc-zig), [openssl-zig](https://github.com/kassane/openssl-zig).
