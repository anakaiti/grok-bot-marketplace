# Grok Bot Marketplace archive

Public recipes archived from the [Grok Bot marketplace](https://x.ai/bot/marketplace).

## Layout

- `catalog.json` — currently listed bots, all archived bots (`categories`, `creator`), `pluginReferences` (keyed by `pluginId`); paths relative to repo root
- `bots/<slug>/`
  - `recipe.json` — published profile, `memory`, `gettingStarted`, `plugins`, `listing` (`categories`, `creator`, timestamps, `shareId`), skill/routine refs (`contentFile` relative to this dir)
  - `skills/<name>.md` — verbatim skill markdown *(omitted if none)*
  - `routines/<name>.md` — verbatim routine markdown *(omitted if none)*

## Update

```bash
python3 sync.py [--output DIR]
```