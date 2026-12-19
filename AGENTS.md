# The Terminal Notebook (blog)

Single-author Jekyll blog for GitHub Pages dressed in the `glitch-console` design-pack look.

## Where Things Live

| Path | Purpose |
| :--- | :--- |
| `_config.yml` | Jekyll site config, permalinks, baseurl |
| `README.md` | Front door, publish steps, post format, gate commands |
| `ALIGN.md` | Scope contract: what the blog is and what it deliberately is not |
| `index.html` | Home page: latest three posts |
| `blog/index.html` | Full post archive with counts |
| `_layouts/` | Page and post layouts (`default.html`, `post.html`) |
| `_posts/` | Posts as `YYYY-MM-DD-slug.md` with frontmatter |
| `assets/css/tokens.css` | Design-pack colour/type tokens — read-only contract |
| `assets/css/blog.css` | Blog layout and component styles built on tokens |
| `assets/favicon.svg` | Site favicon |
| `readme-check.json` | Profile for the `readme-check` docs-drift gate |

## Route by Task

| Intent | Route / Contract | Rule |
| :--- | :--- | :--- |
| New post | Add `_posts/YYYY-MM-DD-slug.md` with frontmatter | Follow the frontmatter shape in `README.md`; no new template needed |
| Styling change | Edit `assets/css/blog.css` using variables from `assets/css/tokens.css` | `tokens.css` is read-only — never edit it; no new design look |
| Design verification | `design-pack verify` (static) and `design-pack check` (runtime) | Both gates must pass against the rendered site |
| Scope question | Read `ALIGN.md` | No CMS, comments, newsletter, analytics, or web controls; off-scope work is a separate project |
| Docs drift | `readme-check` using `readme-check.json` | Keep `README.md` links and paths valid; run before committing docs |
| Schema / conventions | No `CONTEXT.md` in this repo | Decision recorded here: conventions live in `README.md` and `_config.yml`; add `CONTEXT.md` only if normative schema appears |
