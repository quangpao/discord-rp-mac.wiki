# Setup

## Do you need your own Discord application?

Not necessarily. An Application ID is always sent to Discord — the app cannot connect without one —
but it does not have to be *yours*:

| What you set | What happens |
| --- | --- |
| **Nothing** (field empty) | Nothing is sent to Discord at all. No presence. |
| **The default** — press *Use the default application* | The activity goes through this project's application: the card reads **Discord RP** and can use the assets uploaded to it. Zero setup. |
| **Your own Application ID** | Your own name, icon and art assets on the card. About two minutes, free — below. |

A fresh install starts on the default, so the app works the moment you open it. Setting your own is
worth it if you want the card to be unmistakably yours.

## 1. Create your own application (optional)

1. Open <https://discord.com/developers/applications> and click **New Application**.
2. Pick a name. It only shows when the activity has no `name` override — see *What maps to what*.
3. Copy the **Application ID** (a long number). You will paste it into the app.

![General Information](https://raw.githubusercontent.com/quangpao/discord-rp-mac/main/dist/discord/0-app-icon-square-1024.png)

## 2. Optional: images

Two ways to get images into the activity card:

- **Upload them to the portal.** *Rich Presence → Art Assets → Add Image(s)*, then use the **asset
  name** (e.g. `logo`) as the image key in the app. Ready-made files are in the repository under
  [`dist/discord/`](https://github.com/quangpao/discord-rp-mac/tree/main/dist/discord).
- **Paste an https URL** straight into the image key field. Discord's external-image budget is
  **256 characters**, so short URLs win. Animated GIF/MP4 keys are only animated when they come from an
  external URL — see [Images and assets](Images).

Art assets belong to the application, so on the default application you get that application's assets;
your own application is what lets you add your own.

## 3. Enter the ID in the app

1. Menu bar icon → **Settings…** → **Presets** (or `⌘E`)
2. **Connection → Application ID**: paste the number, then press **Apply**. Press **Use the default
   application** to go back to the built-in one; hovering the field shows a tooltip naming the state you
   are in.

Apply (or **Reconnect**) is what pushes the activity to Discord. Nothing else is needed — no token, no
login, no bot.

## What maps to what

The app's fields land in Discord's own activity fields:

| In the app | Discord field | Example |
| --- | --- | --- |
| Shown as | the activity `name` (overrides the portal application name) | `Discord RP` |
| Type | `type` — **Playing / Listening / Watching / Competing only** | `Playing` |
| Show as | `status_display_type`: name, details or state | `Details` |
| Details / State | the two text lines, each optionally a link | `Editing a preset` |
| Time | the elapsed/remaining timer (five modes) | since Discord connect |
| Large / Small image | image key **or** an https URL, plus hover text and a link | `logo` |
| Buttons | up to two label/URL pairs | `Website` |

## Two things that are by design

- **You cannot see your own buttons.** Discord only shows activity buttons to *other* users. If a
  friend can see them, the payload is correct.
- **Discord shows one activity in the compact status slot**, and an auto-detected game (League, Steam…)
  wins that slot. Your Rich Presence is still there — open your own profile to see it.

Both are covered in the [FAQ](FAQ).
