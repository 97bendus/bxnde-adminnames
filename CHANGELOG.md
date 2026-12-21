# Changelog

## [0.2.2] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.2.1] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.2.0] - 2026-12-19

### Added
- Every player sees the IDs above the other players and above their own character. No permission is needed. Names and jobs are still only for staff.
- `/idkapcsolo` opens a panel for the player: IDs on or off, own ID, distance and size.
- New settings page "Player IDs": on or off for the server, command, defaults, largest distance, colour, through walls, and what the players may change.
- Invisible staff are not shown to players.
- New client exports: `OpenIdPanel`, `GetIdSettings`, `SetIdSettings`. New client event: `bxnde-adminnames:client:idsChanged`.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/api.lua`, `client/modules/ids.lua` (new), `client/modules/nui.lua`, `client/modules/tags.lua`, `client/modules/toggle.lua`
- `locales/*.json`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/adminnames.lua`
- `web/*`

## [0.1.0] - 2026-12-19

### Added
- First version. Staff see the ID, Discord name, job, gang and restaurant above the players.
- `/names` switches the names on and off, `/namesconfig` opens the settings.
- Permissions, colours, distance, size and Discord logs in the settings panel. 15 languages.
- Needs bxnde-bridge 0.24.0 or newer.

### Files
- Every file is new.
