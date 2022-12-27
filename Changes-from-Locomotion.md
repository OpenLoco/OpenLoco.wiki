Currently, OpenLoco development is focused on reimplementing the entire game in C++. This is a huge undertaking, most of which takes place behind the scenes. However, a few changes to gameplay have been made already. A categorised list can be found below.

Please note that, while increasing the in-game limitations is high on our wishlist, we are not yet at a stage in the implementation for us to do so.

## Cheats
Issue(s)                                                | Description
--------                                                | -----------
|                                                       | Vehicle breakdowns can now be disabled (As seen in OpenTTD).
[#125](https://github.com/OpenLoco/OpenLoco/issues/125) | Allow construction while paused using a new optional cheats/debugging menu.
[#184](https://github.com/OpenLoco/OpenLoco/issues/184) | Implement cheats window with financial, company, vehicle, and town cheats.
[#569](https://github.com/OpenLoco/OpenLoco/issues/569) | Option/cheat to disable AI companies entirely.
[#796](https://github.com/OpenLoco/OpenLoco/issues/796) | Allow users to toggle sandbox mode in-game using the cheats menu.

## Gameplay
Issue(s)                                                | Description
--------                                                | -----------
|                                                       | Allow player to remove roads that are in use.
|                                                       | Towns can now always be renamed (As seen in OpenTTD).
[#122](https://github.com/OpenLoco/OpenLoco/issues/122) | Allow vehicles to be cloned from the vehicle window.
[#163](https://github.com/OpenLoco/OpenLoco/issues/163) | Remove terraforming limits outside of scenario editor.
[#366](https://github.com/OpenLoco/OpenLoco/issues/366) | Fix people and mail cargo incorrectly delivered to far away stations (Original Bug).
[#523](https://github.com/OpenLoco/OpenLoco/issues/523) | Holding the construction window's build or remove button will keep repeating the action.
[#690](https://github.com/OpenLoco/OpenLoco/issues/690) | Automatically save the game at regular intervals.
[#760](https://github.com/OpenLoco/OpenLoco/issues/760) | Allow following a vehicle on the main viewport.
[#1170](https://github.com/OpenLoco/OpenLoco/issues/1170) | Add option to disable train reversing at signals.

## GUI
Issue(s)                                                | Description
--------                                                | -----------
|                                                       | Playable in a resizable window or fullscreen at desktop resolution.
[#77](https://github.com/OpenLoco/OpenLoco/issues/77)   | Add "Exit OpenLoco" to the main menu.
[#178](https://github.com/OpenLoco/OpenLoco/issues/178) | Allow zooming to cursor position instead of viewport centre.
[#192](https://github.com/OpenLoco/OpenLoco/issues/192) | The option window now includes OpenLoco-specific settings.
[#203](https://github.com/OpenLoco/OpenLoco/issues/203) | Support multiple languages by loading text strings from YAML files.
[#237](https://github.com/OpenLoco/OpenLoco/issues/237) | Allow nearest neighbour scaling the game on integer intervals.
[#279](https://github.com/OpenLoco/OpenLoco/issues/279) | Use OpenLoco logo for window icon. (Logo created by [Zcooger](https://github.com/Zcooger))
[#275](https://github.com/OpenLoco/OpenLoco/issues/275) | Allow disabling the title screen music.
[#347](https://github.com/OpenLoco/OpenLoco/issues/347) | Screenshots are now saved in PNG format.
[#451](https://github.com/OpenLoco/OpenLoco/issues/451) | Optionally show an FPS counter at the top of the screen.
[#762](https://github.com/OpenLoco/OpenLoco/issues/762) | The vehicle window now uses buttons for local/express mode.
[#831](https://github.com/OpenLoco/OpenLoco/issues/831) | Add a tile inspector, allowing inspection of tile element data (read-only).
[#853](https://github.com/OpenLoco/OpenLoco/issues/853) | Allow unlocking FPS by detaching game logic from rendering.
[#856](https://github.com/OpenLoco/OpenLoco/issues/856) | Allow filtering the vehicle list by station or cargo type.
[#857](https://github.com/OpenLoco/OpenLoco/issues/857) | Remember last save directory in configuration variable.
[#923](https://github.com/OpenLoco/OpenLoco/issues/923) | Tween (linear interpolate) entities when frame limiter is uncapped for smoother movement.

## Shortcuts
[#380](https://github.com/OpenLoco/OpenLoco/issues/380) | Make keypad enter work the same as normal enter.
[#784](https://github.com/OpenLoco/OpenLoco/issues/784) | Optional keyboard shortcuts for construction window.
[#1079](https://github.com/OpenLoco/OpenLoco/issues/1079) | Allow rotating buildings in town list by keyboard shortcut.

## Technical
Issue(s)                                                | Description
--------                                                | -----------
[#12](https://github.com/OpenLoco/OpenLoco/issues/12), [#14](https://github.com/OpenLoco/OpenLoco/issues/14), [#50](https://github.com/OpenLoco/OpenLoco/issues/50) | Support for Linux and macOS.
[#20](https://github.com/OpenLoco/OpenLoco/issues/20)   | Support graphics data files from Stream distribution.
[#79](https://github.com/OpenLoco/OpenLoco/issues/79)   | Disable file existence and size checks.<br>Store `game.cfg`, `plugin.dat` and `scores.dat` in: <br>Linux: `~/.config/openloco`<br>macOS: `~/Library/Application Support/OpenLoco`<br>Windows: `%APPDATA%\OpenLoco`
[#690](https://github.com/OpenLoco/OpenLoco/issues/690) | Default saved game directory is now in OpenLoco user directory.
[#1600](https://github.com/OpenLoco/OpenLoco/issues/1600) | Allow running OpenLoco through Wine on Apple Silicon Macs
