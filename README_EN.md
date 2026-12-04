# BlackSector Giveaway – v1.1.8 — RELEASE

## 1. Installation

This resource provides a red/black administrator panel, a transparent player HUD, automatic prize delivery, persistent draw history and separate Discord logs.

1. Requirements: FiveM, ESX Legacy or QBCore, oxmysql, MySQL/MariaDB and a compatible inventory. No target system or ox_lib required.
2. Place the `blacksector_giveaway` folder in your resources directory.
3. Import `install/install.sql` into the existing server database.
4. In server.cfg, add `ensure blacksector_giveaway` after oxmysql, the framework and inventory. No new ACE or license list is necessary.
5. Edit `config.lua`: language (`hu` / `en`), framework (`auto` / `esx` / `qb`), commands, limits, HUD position, result display time and notifications. Auto chooses ESX if both frameworks are running.
6. Edit server-only `config.lua`: two Discord webhook URLs, accounts, inventory adapter and administrator groups. Never share webhook URLs. Empty URLs disable the corresponding logging channel.
7. Restart the resource. The console reports readiness once the database and framework are available.

### Example server.cfg start order

ESX:
```cfg
ensure oxmysql
ensure es_extended
# Start your inventory here, if separate.
ensure blacksector_giveaway
```

QBCore:
```cfg
ensure oxmysql
ensure qb-core
ensure qb-inventory
ensure blacksector_giveaway
```

Use your actual inventory resource and existing database connection. Do not start both frameworks just for this script. Import the SQL before starting; no new inventory items are required.

### Quick configuration

```lua
Config.Framework = 'auto'
Config.Locale = 'en'
Config.AdminCommand = 'giveaway'
Config.JoinCommand = 'giveawayjoin'
Config.ClaimCommand = 'giveawayclaim'
Config.ResultDisplaySeconds = 5
```

The shipped defaults are Hungarian (`hu`) and `nyeremeny`; the example above is an optional English setup. Choose non-conflicting command names. Restart after config changes.

## 2. Usage
- `/giveaway` opens the administrator NUI. Existing ESX admin/superadmin, QB admin/god or optionally existing ACE permissions are checked server-side for every admin action. Custom framework groups are configurable in config.lua; no individual licenses are needed.
- Choose 1/2/5-minute presets or enter custom minutes and seconds, winner count, entry command (without slash), and one or more rewards. Choose full prizes per winner or equal distribution. In split mode, each listed amount is divided among the actual winners; each prize amount must be at least the configured winner count, and leftover whole units go to winners in draw order.
- Search the item list by label or identifier; items are loaded from your inventory/framework registry.
- Players enter using `/nyeremeny` by default, or the chosen entry command. One entry per Rockstar license. Entrants must be online on the same character at draw time. Fewer winners are drawn if there are insufficient eligible entrants. One giveaway at a time.
- Custom entry commands cannot override an existing registered command. Used commands remain registered until resource restart, but only accept entries while active. Default limit: 32 distinct commands per resource session.
- Results appear on a transparent left-side HUD and fade out after the configured delay. Names use the FiveM player display name (often Steam); Discord display name lookup is not included. Discord webhook mentions use available Discord IDs.
- ESC closes the admin panel. The History tab shows previous draws, their duration, rewards, winners and delivery status. Refresh retrieves current history. Clearing history deletes only settled completed/cancelled records, never outstanding rewards.

## Dirty money and inventory
ESX supports money, bank, black_money accounts. QB supports cash, bank and black_money if configured; otherwise uses `markedbills` by default with a single item and `worth` metadata. Verify this matches your server's laundering/inventory implementation. For a stackable dirty-money item, set `QBDirtyItemWorthMetadata` to false and specify your item name. The dirty-money option is omitted when neither a supported account nor item exists. Auto inventory chooses ox_inventory, then qb-inventory where applicable, otherwise framework methods. Other inventory APIs are not supported out of the box; the core server code is protected in the escrowed release.

## Notifications and localization
`Config.Notify = 'auto'` selects ESX ShowNotification or QBCore Notify. Set `custom` and edit the CustomNotify function in `notify/client.lua` to connect another system, returning true when handled. Missing/failed adapters fall back to built-in NUI notifications. All UI labels and messages are in `locales/hu.lua` and `locales/en.lua`.

## Persistence and delivery recovery
Giveaway metadata is saved at creation. Results and each winner's reward lines are stored in one SQL transaction. Entries live in memory: an interrupted active giveaway is cancelled on resource/server restart, not resumed. Drawn but undelivered rewards persist. If the inventory is full or the winner disconnects, `/giveawayclaim` retries delivery on the same character. A conditional SQL reservation sets each reward to `delivering` before calling the framework. If the framework throws or the server crashes during delivery, the reward may stay `delivering` for manual review to avoid duplicate automatic payouts. After checking actual delivery, an operator can set the row to `delivered` (received) or `pending` (certainly not received). Generic framework APIs and SQL cannot provide a fully atomic cross-system inventory/money grant.

## Discord logging

Create a webhook in each intended Discord channel under channel settings → Integrations → Webhooks, then paste the URLs into the existing block in `config.lua`:

```lua
ServerConfig.Webhooks = {
    admin = '',   -- paste the admin webhook URL
    winners = ''  -- paste the results webhook URL
}
ServerConfig.PingWinners = true
ServerConfig.ShowInitiator = true
ServerConfig.DateOffsetMinutes = nil
```

The public package intentionally ships with empty URLs. Both logs use formatted Discord Components V2 cards, with no separate mention message. The two URLs may point to different channels; if they are the same, both logs go to the same channel.

`ServerConfig.Webhooks.admin`: start, cancel, clear history and uncertain deliveries. `ServerConfig.Webhooks.winners`: draw results, prize list, entry duration, winners, date and optional initiator. Winner mentions appear directly inside the log; there is no separate ping message. PingWinners controls whether winners are notified. Initiator mentions do not notify them; everyone/here mentions are disabled. Dates use the server local timezone by default, with optional fixed UTC offset. HTTP failures are logged in the console; one bounded retry on HTTP 429. Webhooks are best-effort; SQL is authoritative.

## Performance
No permanent Lua tick, client polling or per-second server broadcast. One server timeout per draw, event-driven entries, local JavaScript countdown updating only its text node. Winner text is independent. SQL queries occur on admin requests and draw/reward lifecycle events. No countdown timer while idle. Measure actual resmon performance on your FiveM test server.

## Asset Escrow
The following files remain editable:

| Path | Purpose |
| --- | --- |
| `config.lua` | All settings and private webhook URLs |
| `locales/*.lua` | English, Hungarian and locale helper |
| `notify/client.lua` | Custom notification adapter |
| `html/*` | NUI layout, CSS and JavaScript |
| `install/install.sql` | Database installation |
| `README_EN.md`, `README_HU.md` | Documentation |

`client/main.lua` and `server/main.lua` are designated for protection. The ZIP is prepared for Asset Escrow; Cfx Portal performs the actual encryption. NUI HTML/CSS/JS are not supported by Asset Escrow and remain editable. See https://docs.fivem.net/docs/server-manual/asset-escrow/.

## Troubleshooting

- **Admin command does not open:** verify your existing framework admin group or ACE permission, check `Config.AdminCommand`, and confirm the player is logged into a character.
- **Database error / resource unavailable:** confirm oxmysql is started, the configured database is reachable and both tables from `install/install.sql` exist. Check the server console.
- **No Discord log:** ensure the appropriate URL is populated in server-only `config.lua`. Check console HTTP status (401/403/404 may indicate invalid or deleted webhooks; 429 indicates rate limiting). Never post the token in a support message.
- **No Discord mention:** the player must have a Discord identifier available to FiveM; otherwise the log uses their player name. Check `PingWinners` for winner notifications.
- **Reward not received:** retry the claim command on the same character after freeing inventory space. For `delivering` records, see the recovery section above before changing SQL.
- **Changes not visible:** restart the resource and verify that the server is using the correct resource directory.

## Updating an existing installation
Replace the resource files, preserving your config.lua settings. No SQL migration is necessary: distribution is recorded in existing prize JSON, and actual amounts in existing reward rows. Older draws are treated as full prizes. Finish any active giveaway before updating.

Upgrade from 1.1.4: replace the complete resource and migrate any custom settings to the new config.lua. Both webhook URLs are in the server-only config.lua; legacy discordapp.com URLs are normalized to discord.com. Separate URLs can be used, and empty values disable a channel. No SQL migration.

Upgrade to 1.1.7: stop the resource, remove its old directory and copy the new resource. No SQL migration is required.

For the tested v1.1.8 private build → public v1.1.8 release, stop the resource, replace the complete folder, then transfer your own configuration values into the new config. No SQL changes. Webhook URLs are deliberately empty in the public package.
