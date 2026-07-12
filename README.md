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

## Journals Calendar plugin

The [journals-calendar](https://github.com/xyhp915/logseq-journals-calendar) popup
renders inside a sandboxed plugin **iframe**, so `custom.css` cannot reach it.
Instead it is themed through the plugin's settings file: the plugin spreads a
`props` settings key onto the v-calendar component, which lets us override its
hardcoded `color: 'orange'` accent (reads as red). `purple` is v-calendar's
closest built-in ramp to Dracula purple `#bd93f9`, and the container background
settings are pointed at the theme's panel color `#333545`.

Deploy (backs up the live settings first; then restart Logseq or toggle the plugin):

```bash
cp ~/.logseq/settings/logseq-journals-calendar.json ~/.logseq/settings/logseq-journals-calendar.json.bak && cp ~/git/pub/LogSeqThemes/plugin-settings/logseq-journals-calendar.json ~/.logseq/settings/logseq-journals-calendar.json
```

Revert (from the pristine copy kept in this repo):

```bash
cp ~/git/pub/LogSeqThemes/plugin-settings/logseq-journals-calendar.original.json ~/.logseq/settings/logseq-journals-calendar.json
```
