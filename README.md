# avatars

Persona avatars, hosted so tools (lets-ask, Slack bots, docs, slides) can reference them by URL.

## Layout

One folder per persona: `red`, `blue`, `green`, `purple`, `yellow`, `datum`, `launchwell`, `artifact`. Each holds four variants:

| File | What | Size |
|---|---|---|
| `portrait.png` | Full-body character portrait | 1254×1254 |
| `avatar.png` | Face close-up | 1254×1254 |
| `avatar-512.png` | Face close-up, resized from `avatar.png` (Slack profile photo size) | 512×512 |
| `avatar-60.png` | Small face icon (Slack message icon size) | 60×60 |

`jed/` holds a face-only caricature, so it has no `portrait.png` and its `avatar.png` is 1024×1024 (source size).

Group pictures live in `team/`:

| File | What | Size |
|---|---|---|
| `ede-team.png` | Blue, green, red, purple and yellow posed together | 1753×897 |
| `ede-team-planning.png` | The same five around a blueprint table | 1754×896 |
| `tools-team.png` | Launchwell, Datum and Artifact posed together | 1536×1024 |
| `tools-team-planning.png` | The same three around a blueprint table | 1536×1024 |

## Referencing an image

```
https://raw.githubusercontent.com/jedsmallwood/avatars/main/<persona>/<file>
```

Example: `https://raw.githubusercontent.com/jedsmallwood/avatars/main/datum/avatar-60.png`

The repo must be public for Slack and other services to fetch these URLs.
