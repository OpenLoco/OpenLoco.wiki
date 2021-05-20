Currently, OpenLoco development is focussed on reimplementing the entire game in C++. This is a huge undertaking, most of which takes place behind the scenes. However, a few changes to gameplay have been made already. A categorised list can be found below.

Please note that, while increasing the in-game limitations is high on our wishlist, we are not yet at a stage in the implementation for us to do so.

## Cheats

- Vehicle breakdowns can now be disabled (As seen in OpenTTD).
- [#125] Allow construction while paused using a new optional cheats/debugging menu.
- [#184] Implement cheats window with financial, company, vehicle, and town cheats.
- [#569] Option/cheat to disable AI companies entirely.
- [#796] Allow users to toggle sandbox mode in-game using the cheats menu.

## Gameplay

- Allow player to remove roads that are in use.
- Towns can now always be renamed (As seen in OpenTTD).
- [#122] Allow vehicles to be cloned from the vehicle window.
- [#163] Remove terraforming limits outside of scenario editor.
- [#523] Holding the construction window's build or remove button will keep repeating the action.
- [#690] Automatically save the game at regular intervals.
- [#760] Allow following a vehicle on the main viewport.

## GUI

- Playable in a resizable window or fullscreen at desktop resolution.
- [#77] Add "Exit OpenLoco" to the main menu.
- [#178] Allow zooming to cursor position instead of viewport centre.
- [#192] The option window now includes OpenLoco-specific settings.
- [#203] Support multiple languages by loading text strings from YAML files.
- [#237] Allow nearest neighbour scaling the game on integer intervals.
- [#279] Use OpenLoco logo for window icon. (Logo created by [Zcooger](https://github.com/Zcooger))
- [#275] Allow disabling the title screen music.
- [#347] Screenshots are now saved in PNG format.
- [#380] Make keypad enter work the same as normal enter.
- [#451] Optionally show an FPS counter at the top of the screen.
- [#762] The vehicle window now uses buttons for local/express mode.
- [#831] Add a tile inspector, allowing inspection of tile element data (read-only).
- [#853] Allow unlocking FPS by detaching game logic from rendering.
- [#857] Remember last save directory in configuration variable.
- [#923] Tween (linear interpolate) entities when frame limiter is uncapped for smoother movement.

## Technical

- [#12, #14, #50] Support for Linux and macOS.
- [#20] Support graphics data files from Stream distribution.
- [#79] Disable file existence and size checks.
- [#79] Store `game.cfg`, `plugin.dat` and `scores.dat` in:
  - Linux: `~/.config/openloco`
  - macOS: `~/Library/Application Support/OpenLoco`
  - Windows: `%APPDATA%\OpenLoco`
- [#690] Default saved game directory is now in OpenLoco user directory.