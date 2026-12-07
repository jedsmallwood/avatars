# avatars

Persona avatars, hosted so tools (lets-ask, Slack bots, docs, slides) can reference them by URL.

## Layout

One folder per persona. Each holds up to three variants:

| File | What | Size |
|---|---|---|
| `portrait.png` | Full-body character portrait | 1254×1254 |
| `avatar.png` | Face close-up | 1254×1254 |
| `avatar-60.png` | Small face icon (Slack message icon size) | 60×60 |

| Persona | portrait | avatar | avatar-60 |
|---|---|---|---|
| red | ✓ | ✓ | ✓ |
| blue | ✓ | ✓ | ✓ |
| green | ✓ | ✓ | ✓ |
| purple | ✓ | ✓ | ✓ |
| yellow | ✓ | ✓ | ✓ |
| datum | ✓ | ✓ | ✓ |
| launchwell | ✓ | ✓ | ✓ |
| artifact | ✓ | ✓ | ✓ |

## Referencing an image

```
https://raw.githubusercontent.com/jedsmallwood/avatars/main/<persona>/<file>
```

Example: `https://raw.githubusercontent.com/jedsmallwood/avatars/main/datum/avatar-60.png`

The repo must be public for Slack and other services to fetch these URLs.
