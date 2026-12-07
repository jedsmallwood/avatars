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

## Referencing an image

```
https://raw.githubusercontent.com/jedsmallwood/avatars/main/<persona>/<file>
```

Example: `https://raw.githubusercontent.com/jedsmallwood/avatars/main/datum/avatar-60.png`

The repo must be public for Slack and other services to fetch these URLs.
