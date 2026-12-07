# Prehistoric Hunt: Player Progress

A small, unofficial companion app for **Prehistoric Hunt** that shows your hunter's progress outside the game.

![Screenshot](screenshot.png)

## Download

Get the latest version from the **[Releases page](https://github.com/smallwilliams/ph_player_info/releases/latest)**. Unzip it anywhere and run `Prehistoric Hunt - Player Progress.exe`. Nothing needs installing.

## What it shows

- **Hunter summary:** name, level and title, XP to the next level, coins, total trophies with a medal breakdown, dinosaurs killed, contracts completed and Steam achievements.
- **Lodge Trophy List:** every trophy with skin type, medal, weight, score, integrity, sex, map, difficulty and date taken. Filter by species, skin type or medal, and sort by any column.
- **Lodge Trophy Checklist:** which skin types you have collected for each dinosaur, which are still missing, and each dinosaur's best medal. Double-click a tick to see those trophies.
- **Steam Achievements:** every achievement, what you've unlocked and when, and how close your best trophy is to each Legendary you still need.
- Light and dark mode.

## It never changes your game

The app only **reads** files. It doesn't write to your save, your game folder or Steam, so it's safe to run while the game is open. It reads:

- your save file: `...\steamapps\common\Prehistoric Hunt\Prehistoric_Hunt_Data\player.txt`
- Steam's local copy of your achievements: `...\Steam\appcache\stats\`
- your player name from the game's Windows settings

If the game isn't in the default Steam folder, click **Game folder...** and choose the folder that contains `Prehistoric_Hunt.exe`. Click **Refresh** after a hunt to see new trophies.

## Medals

Medals use the same cut-offs as the game itself, based on each trophy's rank (where its score sits between that species' lowest and highest possible score):

| Rank | Medal |
|---|---|
| 90% and above | Legendary |
| 75% – 90% | Diamond |
| 58% – 75% | Gold |
| 42% – 58% | Silver |
| 17% – 42% | Bronze |
| below 17% | No medal |

## Windows SmartScreen

The app isn't code-signed, so the first time you run it Windows may show *"Windows protected your PC"*. Click **More info**, then **Run anyway**.

You can check your download is genuine by comparing the exe's SHA-256 checksum, listed on each release, with the output of this PowerShell command:

```powershell
Get-FileHash ".\Prehistoric Hunt - Player Progress.exe" -Algorithm SHA256
```

## Requirements

Windows 10 or 11 (64-bit) and Prehistoric Hunt on Steam.

## Disclaimer

Prehistoric Hunt is made by Antiproto. This is an unofficial fan tool and is not affiliated with or endorsed by Antiproto or Valve.

## Licence

[MIT](LICENSE)
