# FAQ

## Do I need my own Discord application?

No. An Application ID is always sent to Discord — the app cannot connect without one — but a fresh
install starts on **this project's application**, so it works the moment you open it. The card then
carries that application's name and can use the assets uploaded to it.

Set your own Application ID (two minutes, free — see [Setup](Setup)) when you want your own name, icon
and art assets. Clearing the field entirely means nothing is sent at all; the *Use the default
application* button brings the built-in one back.

## Can I show more than one activity at once?

Yes — one card per Discord application. Discord renders a single card per application, so a second
activity needs a **second Discord application**: create one in the Developer Portal, and upload that
card's images to *that* application (asset names only exist in the application they were uploaded to).

Add it in **Settings → Cards** with `+ Add card`, give it its own Application ID, tick it on, and press
*Verify* — which also tells you the application's name, because that is what the card will be called.

Give each card its own **Shown as** value as well — Discord renders one activity per name (see the next question).

Two things worth knowing:

- The members list shows **one** activity: Discord prefers a game it auto-detects over a Rich Presence
  card even when several are live. Your profile popout shows all of them.
- A card stays off while its Application ID is empty, and two cards cannot share one application id.

## Why does only one of my cards show?

Discord renders **one activity per activity name**. Two enabled cards whose presets share the value in
the editor's **Shown as** field collide, and only one of them appears — the client keeps whichever
arrived last, so the card you see can even change between restarts.

Give each card its own `Shown as` value. Settings → Cards warns when two enabled cards collide and the
**Make unique** button appends that card's name for you. This is worth knowing because it looks exactly
like a broken app: both cards connect, both push, and only one shows.

## The activity does not show up

**Something is showing but not mine.** Discord puts **one** activity in the compact status slot, and a
game Discord auto-detects (League of Legends, Steam titles…) takes that slot. Your Rich Presence is
still set — open your own profile (or a second account) to see it.

**Nothing is showing at all.** Check, in order:

1. **Discord is running.** Presence goes over the local IPC socket; if the client is closed there is
   nowhere to send it.
2. **The status line in the app.** Green means connected. Red usually means a wrong Application ID or
   Discord not running.
3. **The Application ID** is the long number from your application — or the built-in default — not a
   bot token.
4. Press **Apply** once. It also recovers a connection Discord dropped.

## "Invalid Client ID" / the status stays red

Discord answers an unknown Application ID with a close frame carrying `{"code":4000,"message":"Invalid
Client ID"}`. Copy the ID again from *General Information* — trailing spaces count.

## My buttons are invisible

By Discord's design: **activity buttons are shown only to other users, never to the account that set
them.** A missing button on your own profile is not a payload bug. To confirm, have someone else open
your profile, or sign in with a second account on the web/mobile client.

## The image asset list is empty

Assets are per-application. Upload them under *Rich Presence → Art Assets* in **your** application, then
press **Load from Discord** in the app. Until then, paste an https URL as the image key instead.

## An animated image key shows a still frame

Discord animates GIF/MP4 keys only when the image comes from an **external URL** (for example a Giphy
`media.giphy.com` URL), not when it is an uploaded asset. See [Images and assets](Images).

## "Upload to Giphy…" is greyed out

That is deliberate: the button needs **your own** Giphy API key. Add one in the *Giphy — bring your own
key* card, then it becomes clickable. See [Giphy key](Giphy-key).

## Giphy upload fails with 401 / 403 / 429

- **401 / 403** — the key was revoked, is mistyped, or belongs to a deleted app. Save a new one.
- **429** — the daily quota of a dashboard key: **10 uploads per day**.

## Nothing happens after the Mac wakes from sleep

The app reasserts the socket when the system wakes. If Discord was restarted while asleep, press
**Reconnect** — with unchanged settings it still re-establishes the connection and re-pushes the active
preset.

## macOS refuses to open the app ("could not verify" / "damaged")

The released build is **not notarized** (that needs a paid Apple Developer account). Open it once, then
allow it in **System Settings → Privacy & Security → Open Anyway**, or run:

```bash
xattr -dr com.apple.quarantine "/Applications/Discord RP.app"
```

Building from source avoids this entirely:
`git clone https://github.com/quangpao/discord-rp-mac && cd discord-rp-mac && ./scripts/build-app.sh --install --run`.

## Is it safe? Does it need my Discord token?

It never asks for a token and never automates your account. Presence is set over the local Discord IPC
socket with your Application ID. There is no telemetry, no analytics, no auto-update and no server run
by this project. Exactly what is stored, and where, is listed in
[SECURITY.md](https://github.com/quangpao/discord-rp-mac/blob/main/SECURITY.md).

## Does it need Nitro?

No. Rich Presence is free; only Discord's own custom *status* emoji/typing-indicator features are
Nitro-gated, and this app does not touch those.

## Can I use it commercially / fork it?

Yes — MIT. See [LICENSE](https://github.com/quangpao/discord-rp-mac/blob/main/LICENSE).

## What are the limitations?

- **Memory** — around 75 MB resident. That is the SwiftUI/AppKit baseline rather than a leak; getting
  under 30 MB would mean rebuilding the menu with a raw `NSStatusItem`/`NSMenu`.
- **The card's name and icon come from your Discord application** — the app only fills the fields
  Discord exposes.
- **Out of scope on purpose:** party size, join/spectate secrets, and game auto-detection.

## How do I update?

Take the newer `.dmg` from [Releases](https://github.com/quangpao/discord-rp-mac/releases/latest) and
replace the app in Applications — or press **Check for Updates…** in the menu, which tells you the
version you are on and offers the download page.

Your presets, settings and Giphy key live outside the app bundle (Application Support and the Keychain),
so they survive the replacement. Quit the app first; nothing else is needed.

## Where are the logs?

`~/Library/Logs/DiscordRP/discord-rp.log` (and `last-presence.json`, the exact payload Discord
received). They never contain your API key. Attach the last lines when reporting a
[bug](https://github.com/quangpao/discord-rp-mac/issues).
