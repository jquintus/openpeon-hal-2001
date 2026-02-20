# HAL 9000 — Peon Voice Pack

A [peon-ping](https://peonping.com) voice pack featuring HAL 9000 from *2001: A Space Odyssey*.

Plays HAL audio clips during Claude Code sessions — session start, task complete, errors, and more.

## Links

- **Peon Packs registry:** https://openpeon.com/packs
- **Peon Ping (Claude Code extension):** https://peonping.com
- **Pack format docs:** https://openpeon.com/docs

## How to update the pack

Edit `openpeon.json` and bump `version`, then add/remove sound files in `sounds/` and update the categories in the JSON to match.

**Categories:** `session.start`, `task.acknowledge`, `task.complete`, `task.error`, `input.required`, `user.spam`

Each sound entry:
```json
{ "file": "sounds/filename.wav", "label": "Description" }
```

To publish an update, push to this repo — the registry entry points here, so changes are live automatically.

See the [contributing guide](https://github.com/PeonPing/registry/blob/main/CONTRIBUTING.md) for the full entry format.
