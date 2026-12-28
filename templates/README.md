# Site templates

Jinja2 templates and static assets used by [build.py](build.py) to generate
the static site published to GitHub Pages. For the original site-building
plan and completion record (moved from the repository root), see
[DONE.md](DONE.md). For the completed four-language commentary merge,
review, and cross-canto pass record, see [../PLAN.md](../PLAN.md).

file|description
----|----
[canto.html](canto.html) | per-canto page: the canto's full Italian/Japanese text, side by side line by line, grouped under the commentary's section headings — each section holds one or more units: an annotated unit merges a quoted line range with the commentary prose that follows it into one block, a plain unit (no quote in that section covers those lines) shows the lines alone, dimmed
[part_index.html](part_index.html) | per-canticle index page (`{canticle}/index.html`): links to every canto, with its commentary's title
[index.html](index.html) | landing page (with the note on LLM generation and post-review against printed commentaries, the links to the three canticles, and links to the related projects [dante-la-el](https://7shi.github.io/dante-la-el/index-ja.html) and [dante-gemini-25](https://7shi.github.io/dante-gemini-25/))
[_lang_tabs.html](_lang_tabs.html) | the language tabs of every page (English, Modern Greek, Esperanto, Japanese): the other three (marked ↗, being on another site) link to the same page in the appendix of dante-la-el (`LA_EL_COMMENTARY_URL` in build.py), whose tabs link back here; the paths of the cantos are the same on both sites, and a canto page carries the line of its URL over (`#L12` here, `#v12` there)
[_sidebar.html](_sidebar.html) | shared sidebar/navigation include
[static/](static/) | CSS copied as-is into `dist/`

**`build.py` reads the Italian source from dante-corpus and, per canto, the
sibling `astra/{canticle}/NN.md` (commentary) and `astra/{canticle}/NN.txt`
(translation, one line per verse).** It never touches `astra/README.md` or
any other model's output directory (`fable/`, `gemma4-26b/`).

Each `## ` section in a commentary file (other than the closing `## 結び`
section) gives the line range it covers either in a comment right below
the heading (`<!-- lines 1-12 -->`) or at the end of the heading itself
(e.g. `## 1. 人生の半ばの「暗い森」……（1～3行）`). Across every `astra/*/*.md`
file these ranges tile the canto's lines with no gaps and no overlap, so
`build.py` uses them directly as the page's block boundaries — there is no
separate segmentation data to keep in sync. A canto whose headings don't
tile cleanly (a future model's output, say) falls back to one unannotated
block holding the whole text, with a warning at build time, rather than
mis-attributing commentary to the wrong lines.

Within a section, the commentary quotes the original either by line-number
reference (`<!-- quote it 1-3 -->`) or in one or more `> N text` /
`> （trans）` runs, each immediately followed by the prose discussing it. `build.py` pairs each run with that prose into one unit,
spanning from the run's first to last quoted line (so a couple of
unquoted lines between two quotes in the same run stay inside that unit,
shown dimmed); any line range the section's commentary never quotes at
all becomes its own plain unit. Because a commentary occasionally quotes
out of poem order (drawing an earlier line in as an example after
discussing a later one), units are placed by line position, not by where
their quote appears in the file.

Line numbers (`#L12`) and section headings (`#s1`) are anchors, so other
cantos or off-site commentary can link straight to a specific line or
section.

## Build and Deploy

### Local build

```bash
# Build the HTML pages into dist/
make build

# Serve dist/ locally for a preview (localhost:8000)
make serve

# Remove build artifacts
make clean-dist
```

### Deploying to GitHub Pages

```bash
# Build, then push dist/ to the gh-pages branch
make deploy
```

`deploy.sh` checks out the `gh-pages` branch into `.gh-pages-worktree/` via
`git worktree`, replaces its contents with `dist/`, and commits and pushes.
It is a no-op when there is nothing to deploy.

### First-time setup

The `gh-pages` branch is created automatically on the first `make deploy`.

In the GitHub UI:

1. Open **Settings → Pages** on the repository
2. Set **Source** to `Deploy from a branch`
3. Set **Branch** to `gh-pages` / `/ (root)` and **Save**
