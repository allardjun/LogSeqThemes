# LogSeqThemes

**base-v1** — a Dracula-based, always-dark theme for [Logseq](https://logseq.com), ported from
[roam_colors/base-v1](https://allardjun.github.io/roam_colors/).

The CSS is layered so a reskin only touches the palette:

1. **PALETTE** — raw hues (`--col-*`)
2. **APPLICATIONS** — semantic UI roles (`--bg-*`, `--text-*`, …)
3. **LOGSEQ BRIDGE** — map roles onto Logseq's own tokens (`--lx-*` and legacy `--ls-*`)
4. **COMPONENTS** — rules on Logseq's DOM, using only the semantic vars

See [TIPS.md](TIPS.md) for hard-won notes on Logseq theming (variable fallback
chains, selector names that actually exist, Roam→Logseq translation).

## DEPLOY

Copy the theme into the graph's `logseq/` directory, then in Logseq use `⋯` → **Reload**:

```bash
cp ~/git/pub/LogSeqThemes/custom.css ~/logseq/logseq/custom.css
```
