# Giphy key (bring your own key)

The app ships **no API key of any kind**. The *Upload to Giphy…* buttons work with **your own** free
Giphy key — which is why they are greyed out until you add one.

## Get a key

1. Open <https://developers.giphy.com/dashboard/?create=true> and create an app (free).
2. Copy the API key.

## Save it

**In the app:** *Edit This Preset…* → card **“Giphy — bring your own key”** → paste → **Save to
Keychain**. The field is masked and the key is stored in your macOS Keychain.

**From a terminal** (reads the key from stdin, never from the command line, so it cannot end up in your
shell history):

```bash
BIN="/Applications/Discord RP.app/Contents/MacOS/DiscordRPMac"
cat ~/.giphy/api_key | "$BIN" --giphy-key set
"$BIN" --giphy-key status      # reports which source supplied the key, never the key itself
"$BIN" --giphy-key clear
```

## Where the key is looked up

| Order | Source | Set by |
| --- | --- | --- |
| 1 | macOS Keychain (`dev.quangpao.discordrp.giphy`) | the app, from the card above |
| 2 | `$GIPHY_API_KEY` | your shell or CI |
| 3 | `~/.giphy/api_key` | a hand-written file, for scripting |

The first source that has a key wins. The key is **never** logged, never written into the repository and
never shown back to you — the UI only reports *which source* supplied it.

## What an upload does

Pressing *Upload to Giphy…* sends the file you chose, your API key, and the *Private on Giphy* flag if
you ticked it. It sends **no tags and no source URL**, so the upload is attributable only to you.

- Uploads use **your** Giphy account and are **public and searchable** unless you tick *Private on
  Giphy*.
- A dashboard key allows **10 uploads per day** (HTTP 429 means you used them).
- The app keeps a local history of what it uploaded
  (`~/Library/Application Support/DiscordRPMac/giphy-uploads.json`), because Giphy's API cannot list
  your own uploads — especially not private ones. The **From my uploads** menu reuses an earlier URL
  without spending quota.

The resulting URL (`https://media.giphy.com/media/<id>/giphy.gif`, 58 characters) is short enough to fit
Discord's 256-character external-image budget — see [Images and assets](Images).
