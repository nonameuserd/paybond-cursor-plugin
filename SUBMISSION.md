# Cursor Marketplace submission

Values for the [Cursor Marketplace publish form](https://cursor.com/marketplace/publish). Copy-paste as-is after the repository is public.

| Field | Value |
| --- | --- |
| Organization name | `Paybond` |
| Organization handle | `paybond` |
| Contact email | `support@paybond.ai` |
| Logotype URL | `https://raw.githubusercontent.com/nonameuserd/paybond-cursor-plugin/main/assets/logo.svg` |
| Description | `Agents don't get paid until the work is proven. Paybond gates settlement on completion evidence, with budget and policy checks before every purchase.` |
| GitHub repository | `https://github.com/nonameuserd/paybond-cursor-plugin` |
| Website URL | `https://paybond.ai` |

## Logotype URL

The Cursor plugin manifest already references the logo with a relative path (`assets/logo.svg`), which is the preferred approach — Cursor resolves it to a `raw.githubusercontent.com` URL automatically once the repo is public. For the marketplace **form's** logotype field specifically (separate from the plugin manifest), use the resolved raw URL after pushing:

```text
https://raw.githubusercontent.com/nonameuserd/paybond-cursor-plugin/main/assets/logo.svg
```

The logo is a square SVG with a dark rounded background plate. It is the same mark as Paybond's public app icon (`apps/admin/public/icon.svg` / `icon-512.png` in the main monorepo), so it satisfies the marketplace's 1:1-with-background-plate requirement. The SVG's vector `viewBox` makes it suitable beyond its nominal 32×32 coordinate system.

**Note:** this URL resolves after the repository and asset are pushed to GitHub.

## GitHub repository

Publish this plugin from:

```text
https://github.com/nonameuserd/paybond-cursor-plugin
```

## Next steps

1. Create the public GitHub repository and push the contents of this `paybond-cursor-plugin/` directory as its repository root (i.e. `.cursor-plugin/plugin.json` at the repo root, not nested under `paybond-cursor-plugin/`).
2. Confirm `assets/logo.svg` renders correctly from `raw.githubusercontent.com`.
3. Submit the repository link at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
4. Every submission is manually reviewed by the Cursor team — expect review turnaround before the "Add Paybond" suggestion appears in chat.
