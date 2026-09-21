# Uninstall

## Remove the app

Quit it first (menu bar → **Quit**), then:

```bash
rm -rf "/Applications/Discord RP.app"
```

Also remove it from **System Settings → General → Login Items** if you had launch at login enabled.

## Remove your data

```bash
rm -rf "$HOME/Library/Application Support/DiscordRPMac"   # presets, settings, upload history
rm -rf "$HOME/Library/Logs/DiscordRP"                     # payload log
security delete-generic-password -s dev.quangpao.discordrp.giphy -a api-key 2>/dev/null || true
```

## What was stored, and where

| Data | Location | Secret? |
| --- | --- | --- |
| Presets and settings | `~/Library/Application Support/DiscordRPMac/*.json` | no |
| Upload history (Giphy ids/URLs) | `~/Library/Application Support/DiscordRPMac/giphy-uploads.json` | no |
| Your Giphy API key | macOS Keychain, item `dev.quangpao.discordrp.giphy` / `api-key` | **yes** |
| Last payload sent to Discord + log | `~/Library/Logs/DiscordRP/` | no |

The same inventory, plus what the app talks to on the network, is in
[SECURITY.md](https://github.com/quangpao/discord-rp-mac/blob/main/SECURITY.md).

**Note:** deleting the Keychain item does not revoke the key. If you want it dead, remove the app in the
Giphy dashboard too — that revokes it immediately.

Your Discord application (and its art assets) lives on Discord's side; deleting it is done in the
[Developer Portal](https://discord.com/developers/applications). Deleting the application while the app
still has its ID set will make the status line go red until you enter a different one.
