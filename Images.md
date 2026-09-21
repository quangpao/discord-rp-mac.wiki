# Images and assets

An image key in the app can be one of two things.

## 1. An asset name from your own Discord application

Upload the image in the portal (*Rich Presence → Art Assets → Add Image(s)*) and use the **asset name**
as the key — e.g. `logo`. Press **Load from Discord** in the app to list them.

Ready-made files are in the repository:
[`dist/discord/`](https://github.com/quangpao/discord-rp-mac/tree/main/dist/discord)

| File | Where it goes |
| --- | --- |
| `0-app-icon-square-1024.png` | Portal → *General Information* → App Icon |
| `2-asset-logo-1024.png` | Portal → *Art Assets*, as a large image key |
| `3-asset-small-512.png` | Portal → *Art Assets*, as a small image key |
| `discord-rp-animated-logo.gif` | Upload to Giphy (or any public host) and paste the URL as an external key |

## 2. An https URL

Paste any public https image URL directly into the image key field.

- Discord's **external-image budget is 256 characters**. Short URLs win — a Giphy media URL is 58.
- **Animation only works this way.** Discord animates GIF/MP4 keys when the image comes from an
  external URL; an uploaded asset renders as a still frame in most clients.
- Host it anywhere public (Giphy, GitHub raw, your own site). The app previews what it can and shows the
  detected size and byte count.

## What Discord renders

- **Large image** — a square, shown large on the card. 1024×1024 is plenty.
- **Small image** — a small circle in the corner of the large image, roughly 20 px. Anything detailed
  is wasted; a simple mark or logo works best.

The app's editor shows both previews next to the fields, so you can see what you are about to send
before pressing **Apply**.

## Making your own assets

The logo pipeline is documented for contributors:
[docs/ui/README.md](https://github.com/quangpao/discord-rp-mac/blob/main/docs/ui/README.md) — SVG →
`AppIcon.icns`, the menu bar template image, and the PNG set above, all via scripts in `scripts/`.
