# sm_combat_stats

Combat XP, rank, reward, and leaderboard resource using `sm_bridge`.

## Features
- Tracks player combat kills, deaths, headshots, kill streaks, XP, and rank.
- Tracks favorite weapons, top server weapon, killed-player history, and leaderboard stats.
- Gives configurable money, bank, or item rewards at rank milestones.
- Opens an in-game NUI panel with `/combatstats`.
- Uses `sm_bridge` for framework, notifications, inventory rewards, callbacks, and weapon helpers.
- Supports ESX, QBCore, Qbox, or standalone through `sm_bridge`.

## Dependencies
- `sm_bridge`
- `oxmysql`

Start order:

```cfg
ensure oxmysql
ensure sm_bridge
ensure sm_combat_stats
```

## Install
1. Put `sm_bridge` and `sm_combat_stats` in your resources folder.
2. Ensure `oxmysql` is installed and configured.
3. Add the start order above to `server.cfg`.
4. Edit `shared/config.lua`.
5. Restart the server or run `refresh` and `ensure sm_combat_stats`.

The database tables are created automatically on resource start:

```sql
sm_combat_stats_players
sm_combat_stats_weapon_kills
sm_combat_stats_player_kills
sm_combat_stats_player_profiles
```

## Configuration
Main settings are in `shared/config.lua`.

```lua
Config.Command = 'combatstats'
Config.LeaderboardSize = 10
Config.XpPerKill = 1
Config.HeadshotXpBonus = 2
Config.AllowSuicides = false
```

Rank curve:

```lua
Config.RankBaseXp = 100
Config.RankGrowth = 175
```

Rewards:

```lua
Config.RankRewards = {
    [10] = { label = '10 Rank Reward', type = 'money', amount = 25000 },
    [20] = { label = '20 Rank Reward', type = 'bank', amount = 50000 },
    [30] = { label = '30 Rank Reward', type = 'item', item = 'example_item', count = 5 }
}
```

Reward types:
- `money`
- `bank`
- `item`

For item rewards, make sure the item exists in your inventory system.

## Weapon Images
By default, the resource uses a transparent placeholder image.

To use weapon image files, set:

```lua
Config.WeaponImagePath = 'nui://your_resource/images/%s.png'
```

The `%s` is replaced with the lowercase weapon name.

## Discord Avatars
Discord avatar lookup is optional.

Leave these blank to use the default Discord embed avatar:

```lua
Config.DiscordBotToken = ''
Config.DiscordGuildId = ''
```

If you add a bot token, the bot should be in the guild if you want guild-specific avatars.

## Version Checker
The script prints its started version in txAdmin/server console through `sm_bridge`.

Current local version:

```lua
version '1.0.0'
```

To enable update checks, add a URL in `sm_bridge/config.lua`:

```lua
SMBridgeConfig.VersionCheck.Resources.sm_combat_stats = {
    url = 'https://raw.githubusercontent.com/YourName/sm_combat_stats/refs/heads/main/sm_combat_stats.txt'
}
```

The URL can return plain text:

```text
1.0.1
```

Or JSON:

```json
{ "version": "1.0.1", "url": "https://example.com/releases" }
```

## Notes
- Player stats are stored by framework identifier from `sm_bridge`.
- Combat events are recorded from the client kill detection flow.
- Keep `sm_bridge` updated first when adding support for new frameworks, inventories, notification systems, dispatch systems, progress bars, or targets.
