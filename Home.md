# Discord RP — wiki

A native macOS menu bar app that sets a **custom Discord Rich Presence**: your activity, images, an
elapsed timer and up to two link buttons, kept alive while you work. Written from scratch in Swift —
a ~2 MB app bundle, no Electron, no runtime to install.

![The preset editor](https://raw.githubusercontent.com/quangpao/discord-rp-mac/main/docs/screenshots/editor.png)

## Start here

1. **Install** — take the `.dmg` from [Releases](https://github.com/quangpao/discord-rp-mac/releases/latest),
   or build from source (`git clone` + `./scripts/build-app.sh --install --run`).
2. **Optional:** [set up your own Discord application](Setup) to get your own name, icon and art
   assets. Without one the app uses this project's application and the card reads *Discord RP*.
3. Press **Apply** in the app. That is what pushes the activity to Discord.

## Wiki pages

| Page | What it covers |
| --- | --- |
| **[Setup](Setup)** | Built-in application or your own, the Developer Portal walkthrough, art assets, and what maps to what in the activity card |
| **[FAQ](FAQ)** | The questions that come up most: nothing showing, invisible buttons, empty asset list, Gatekeeper, safety, Giphy errors |
| **[Giphy key](Giphy-key)** | Bring your own key: where to get one, how it is stored, quota, private uploads |
| **[Images and assets](Images)** | Image keys, external URLs vs uploaded assets, animated GIF/MP4, hosting |
| **[Uninstall](Uninstall)** | Removing the app, its data and its Keychain item |

## What it is not

- **No telemetry, no account, no bundled keys.** Presence travels over the local Discord IPC socket;
  the only network calls are the ones you trigger. See
  [SECURITY.md](https://github.com/quangpao/discord-rp-mac/blob/main/SECURITY.md).
- **Not affiliated** with Giphy or Discord. See
  [THIRD_PARTY_NOTICES.md](https://github.com/quangpao/discord-rp-mac/blob/main/THIRD_PARTY_NOTICES.md).
- **Not notarized**: the released build is ad-hoc signed, so macOS asks once before the first launch.

## For developers

The wiki is for users. The code, conventions, architecture and release process live in the repository:
[README](https://github.com/quangpao/discord-rp-mac#readme) ·
[CONTRIBUTING](https://github.com/quangpao/discord-rp-mac/blob/main/CONTRIBUTING.md) ·
[docs/architecture.md](https://github.com/quangpao/discord-rp-mac/blob/main/docs/architecture.md) ·
[docs/release.md](https://github.com/quangpao/discord-rp-mac/blob/main/docs/release.md).
