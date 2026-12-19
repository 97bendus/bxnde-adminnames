<div align="center">

# bxnde-adminnames

**IDs above every player with an own panel — and Discord name, job and gang for staff.**

![version](https://img.shields.io/badge/version-0.2.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Every player sees the server ID above the other players (and above their own character) and sets it up on an own panel. Staff also see the Discord name, job, gang and restaurant. Built to cost nothing while it is off and very little while it is on. No config file: everything is set in game and stored in the database.

## Features

- **One clean tag per player**: ID and Discord name in the first line, then job, gang and restaurant with the rank. Lines without data are left out.
- **IDs for every player**: no permission needed, only the ID is shown. `/idkapcsolo` opens the panel of the player: on / off, own ID, distance, size. The choice is remembered.
- **The server decides**: player IDs on or off, the defaults, the largest distance, the colour, through walls, and which settings the players may change.
- Invisible staff stay hidden from the players.
- **On / off command**: `/names` (configurable name, optional key). The choice is remembered.
- **Optimized**: switched off there is no client thread and no server work. Switched on the client draws one ready picture per player in range, and the server only sends what changed. Gang and restaurant are read for all players in one go.
- **Private**: the data is only sent to players with the permission, and the server checks it again and again.
- Every line can be switched off and has its own colour. Distance, size, through walls, most tags at once, refresh time.
- Discord logs: who switched the names on or off, settings changes, security.
- In-game settings panel (`/namesconfig`) with preview and tutorial, 15 languages.

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.24.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core (or none, for the standalone parts)
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-adminnames` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-adminnames`. Keep the folder name `bxnde-adminnames`: exports and events use it.
3. **Install bxnde-bridge** 0.24.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-adminnames
   ```
5. **Permissions**: the panel and the names are for players with the `command` ACE (`bxnde-adminnames.admin` always). Add your staff groups on the Permissions page.
6. **Start the server.** No SQL import: the `bxnde_adminnames_settings` table is created automatically. The console shows `[bxnde-adminnames] started (v0.2.0)`.
7. **Set it up in game**: `/namesconfig` → **Permissions** → "Use the names": add your staff groups. `/names` switches the names on and off.

**Updating**: download the new version, replace the `bxnde-adminnames` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Commands

| Command | Description |
|---|---|
| `/namesconfig` | Settings panel (name configurable) |
| `/idkapcsolo` | Panel of the player: IDs on/off, own ID, distance, size (name configurable) |
| `/names` | Names on/off for staff with the permission (name configurable) |
| `bxnde-adminnames:resetperms` | Server console: resets the panel permission |

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE.

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `use` | See the names and switch them on and off. |

The `bxnde-adminnames.admin` ACE and the server console may always do everything. `bxnde-adminnames:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-adminnames.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-adminnames:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

| Hook | Side | Description |
|---|---|---|
| `Custom.CanUse(src)` | server | `false` denies the names even if a rule allows them (e.g. only on duty) |
| `Custom.CanShow(serverId, ped)` | client | `false` hides the tag of a player |
| `Custom.OnToggle(state)` | client | called after a switch |
| `Custom.OnSecurityViolation(src, kind, detail, count)` | server | after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`) |

## Server exports

```lua
exports['bxnde-adminnames']:GetSettings()          -- current settings (without webhook links)
exports['bxnde-adminnames']:OpenSettings(source)   -- opens the panel (permission checked)
exports['bxnde-adminnames']:IsAllowed(source)      -- may see the names
exports['bxnde-adminnames']:IsWatching(source)     -- has the names switched on
exports['bxnde-adminnames']:GetWatchers()          -- server ids with the names switched on
exports['bxnde-adminnames']:Refresh(source?)       -- read one player or everybody again (e.g. after a gang change)
```

## Client exports

```lua
exports['bxnde-adminnames']:IsOpen()               -- a window of this resource is open
exports['bxnde-adminnames']:Close()                -- closes it
exports['bxnde-adminnames']:IsAllowed()            -- this player may see the names
exports['bxnde-adminnames']:IsActive()             -- names switched on
exports['bxnde-adminnames']:SetActive(state, quiet?) -- switch them (the server checks the permission)
exports['bxnde-adminnames']:OpenIdPanel()          -- panel of the player
exports['bxnde-adminnames']:GetIdSettings()        -- active, { on, self, distance, size }
exports['bxnde-adminnames']:SetIdSettings(prefs?)  -- change them (limited by the server), nil = defaults
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-adminnames:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-adminnames:server:toggled', function(src, state) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-adminnames:client:menuOpened', function(view) end)
AddEventHandler('bxnde-adminnames:client:menuClosed', function(view) end)
AddEventHandler('bxnde-adminnames:client:refresh', function() end)              -- settings synced
AddEventHandler('bxnde-adminnames:client:accessChanged', function(allowed) end)
AddEventHandler('bxnde-adminnames:client:toggled', function(state) end)
AddEventHandler('bxnde-adminnames:client:idsChanged', function(settings) end) -- the player changed the IDs
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
