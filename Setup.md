# Setup

You need your own Discord application — that is what makes the activity card possible. It takes about
two minutes and it is free.

## 1. Create the application

1. Open <https://discord.com/developers/applications> and click **New Application**.
2. Pick a name. This is *your* application, so use whatever you like (e.g. `Discord RP`, or your
   handle). The name only shows when the activity has no `name` override — see *What maps to what*.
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

## 3. Enter the ID in the app

1. Menu bar icon → **Edit This Preset…**
2. **Connection → Application ID**: paste the number, then press **Apply**.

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
