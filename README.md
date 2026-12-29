# pi-ui

Personal Pi appearance/UI extensions. Install everything at once:

```bash
pi install git:github.com/sjet47/pi-ui
```

Utility extensions live in [sjet47/pi-utils](https://github.com/sjet47/pi-utils).

## Included Extensions

| Directory | Description | Source |
|-----------|-------------|--------|
| `pi-footer/` | Input box top border: session name (`/name`) at the right edge plus a live TPS stats line, sharing the line with pi's native status spinners | [local] + [summertime-wu/pi-tps](https://github.com/summertime-wu/pi-tps) |
| `pi-mr/` | Show the current branch's MR/PR in the bottom status line: state, `glab`/`gh` link, CI status, conflicts | [local] |
| `pi-execution-time/` | Show prompt execution time in the footer | [lukaspanni/pi-execution-time](https://github.com/lukaspanni/pi-execution-time) |
| `pi-compact-calls/` | Fold consecutive built-in tool calls into one compact block (`Ctrl+O` expands per-tool result previews) | [local] |
| `pi-inline-skill/` | Highlight `$skill` aliases and route inline skill references via `/skill:name` | [pi-inline-skill-identifier](https://github.com/kaushikgopal/pi-kaush/tree/main/extensions/pi-inline-skill-identifier) |
| `pi-wordle/` | Play Wordle: `/wordle` activates the (hidden-by-default) wordle tools & the model plays the daily puzzle, tracking streak/stats | [local] |
| `pi-recap/` | One-line session recap on demand, on resume, or after five idle minutes; preserves the existing model config | [tifandotme/pi-extensions](https://github.com/tifandotme/pi-extensions/tree/master/packages/pi-recap) |

### Migrating pi-recap

After installing pi-ui, remove the standalone package to avoid loading two copies:

```bash
pi remove npm:@tifan/pi-recap
```

Then run `/reload`. The existing `$PI_CODING_AGENT_DIR/extensions/pi-recap.json` (by default `~/.pi/agent/extensions/pi-recap.json`) and saved session recaps remain compatible. `/recap`, `/recap status`, `/recap config`, and automatic recap behavior are unchanged. See [pi-recap](extensions/pi-recap/README.md) for details.

### Migrating pi-tps

`pi-footer` absorbed [pi-tps](https://github.com/summertime-wu/pi-tps): the live TPS stats line now renders in the input box's top border, and the multi-line waterfall timeline was dropped. Remove the standalone package so two TPS displays don't run at once:

```bash
pi remove npm:pi-tps
```

Then run `/reload`. `~/.pi/agent/pi-tps.json` is no longer read — border settings live in `~/.pi/agent/pi-footer.json` and are edited with `/pi-footer` (`showStats` / `showTtft` / `colorPreset`). See [pi-footer](extensions/pi-footer/README.md) for the layout, the narrow-terminal degradation order and the stats definitions.

## Selective Loading

Only want specific extensions? Filter in `settings.json`:

```json
{
  "packages": [{
    "source": "git:github.com/sjet47/pi-ui",
    "extensions": ["extensions/pi-footer/index.ts", "extensions/pi-mr/index.ts"],
    "skills": []
  }]
}
```

## Development

```bash
npm install
npm run typecheck
npm test
pi -e . -p "ping"
```
