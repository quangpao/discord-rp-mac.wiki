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

Three places hold something, and all three are deleted above: the **app**, the **data directory**
(`Application Support/DiscordRPMac`, including the Giphy upload history) and the **Keychain item** with
your key. The complete inventory, plus what the app talks to on the network, is in
[SECURITY.md](https://github.com/quangpao/discord-rp-mac/blob/main/SECURITY.md).

**Note:** deleting the Keychain item does not revoke the key. If you want it dead, remove the app in the
Giphy dashboard too — that revokes it immediately.

Your Discord application (and its art assets) lives on Discord's side; deleting it is done in the
[Developer Portal](https://discord.com/developers/applications). Deleting the application while the app
still has its ID set will make the status line go red until you enter a different one.
