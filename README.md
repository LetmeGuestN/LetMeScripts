# LetMeScripts

Single-loadstring multi-game Roblox script hub.

## Files

- `loader.lua` - Auto-detects `game.PlaceId` or `game.GameId` and runs the matching script.
- `games/southwest_florida.lua` - Southwest Florida (Revamp) script (`PlaceId: 5104202731`).
- `games/snipe_for_animals.lua` - Snipe For Animals script (`PlaceId: 134649509355224`, `GameId: 10776692342`).
- `games/mojave_valley.lua` - Mojave Valley script (`PlaceId: 94539932414164`, `GameId: 8618660961`).
- `games/throw_an_egg.lua` - Throw An Egg Into Space script (`PlaceId: 128516664027669`, `GameId: 10775691788`).
- `games/driving_empire.lua` - Driving Empire script (`PlaceId: 3351674303`, `GameId: 1202096104`).
- `games/anime_pixel_legends.lua` - Anime Pixel Legends script (`PlaceId: 127888232241302`, `GameId: 10774764208`).

## Quick Setup

1. Open `loader.lua` (already set to `LetmeGuestN`).
2. Create a **Public** repository named `LetMeScripts` on GitHub.
3. Upload `loader.lua` and the `games/` folder to the `main` branch.
4. Run this single loadstring in any supported game:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/LetmeGuestN/LetMeScripts/main/loader.lua"))()
```

## Adding a New Game

1. Place the new script inside `games/<game_name>.lua`.
2. In-game, run `print("PlaceId:", game.PlaceId, "GameId:", game.GameId)` to get the ID.
3. Add an entry to `PLACES` (single place) or `GAMES` (whole universe) inside `loader.lua` and upload both changes to GitHub.
