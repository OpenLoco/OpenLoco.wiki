## Cheats
Unless otherwise specified, these cheats can be accessed via the cheat/debugging menu which can enabled from the game options window (`Options - Miscellaneous: Enable cheats/debugging toolbar menu`).

Pull                                                      | Description
--------                                                  | -----------
|                                                         | Disable vehicle breakdowns by toggling a checkbox in the game options.
[#184](https://github.com/OpenLoco/OpenLoco/pull/184)     | Implement cheats window with financial, company, vehicle, and town cheats.
[#569](https://github.com/OpenLoco/OpenLoco/pull/569)     | Disable AI companies entirely by toggling a checkbox in the game options.
[#796](https://github.com/OpenLoco/OpenLoco/pull/796)     | Enable sandbox mode in-game.
[#796](https://github.com/OpenLoco/OpenLoco/pull/796)     | Allow construction while paused.
[#938](https://github.com/OpenLoco/OpenLoco/pull/938)     | Allow modifying object selection in-game.
[#1278](https://github.com/OpenLoco/OpenLoco/pull/1278)   | Change the in-game date.
[#1316](https://github.com/OpenLoco/OpenLoco/pull/1316)   | Allow building locked vehicles.
[#1354](https://github.com/OpenLoco/OpenLoco/pull/1354)   | Display locked vehicles.
[#1664](https://github.com/OpenLoco/OpenLoco/pull/1664)   | Allow modifying scenario options in-game.
[#1745](https://github.com/OpenLoco/OpenLoco/pull/1745)   | Instantly win any scenario/challenge.
[#2151](https://github.com/OpenLoco/OpenLoco/pull/2151)   | Disable the loading penalty at stations when vehicle length exceeds station length.
[#3270](https://github.com/OpenLoco/OpenLoco/pull/3270)   | Routes planned by AI companies can now be made visible via a checkbox in the rendering options tab of the game options window.
[#3591](https://github.com/OpenLoco/OpenLoco/pull/3591)   | Keep cargo when picking up a vehicle or modifying a vehicle's components.

## Gameplay
Pull(s)                                                   | Description
--------                                                  | -----------
|                                                         | Allow player to remove roads that are in use.
|                                                         | Towns can now always be renamed (As seen in OpenTTD).
[#122](https://github.com/OpenLoco/OpenLoco/pull/122)     | Allow vehicles to be cloned from the vehicle window.
[#126](https://github.com/OpenLoco/OpenLoco/pull/126), [#358](https://github.com/OpenLoco/OpenLoco/issues/358) | Station size limitations ("Station too spread out!") can now be disabled (though still max 80 tiles per station).
[#127](https://github.com/OpenLoco/OpenLoco/pull/127)     | Enable use of the mountain tool outside of the scenario editor.
[#163](https://github.com/OpenLoco/OpenLoco/pull/163)     | Remove terraforming limits outside of scenario editor.
[#163](https://github.com/OpenLoco/OpenLoco/pull/163)     | Enable placing forests outside of scenario editor.
[#163](https://github.com/OpenLoco/OpenLoco/pull/163), [#3473](https://github.com/OpenLoco/OpenLoco/issues/3473) | Enable placing/removing walls and fences outside of scenario editor.
[#523](https://github.com/OpenLoco/OpenLoco/pull/523)     | Holding the construction window's build or remove button will keep repeating the action.
[#690](https://github.com/OpenLoco/OpenLoco/pull/690)     | Automatically save the game at regular intervals.
[#760](https://github.com/OpenLoco/OpenLoco/pull/760)     | Allow following a vehicle on the main viewport.
[#1170](https://github.com/OpenLoco/OpenLoco/pull/1170)   | Add option to disable train reversing at signals.
[#1180](https://github.com/OpenLoco/OpenLoco/pull/1180)   | Separate trees/buildings/scenery see-through toggles.
[#1238](https://github.com/OpenLoco/OpenLoco/pull/1238)   | Mountain tool is now a toggle, making it possible to specify the mountain table size.
[#1284](https://github.com/OpenLoco/OpenLoco/pull/1284)   | Added automatic loan repayment option in company finances window.
[#1435](https://github.com/OpenLoco/OpenLoco/pull/1435)   | Separate landscape height tool from landscape paint tool.
[#1666](https://github.com/OpenLoco/OpenLoco/pull/1666)   | Allow saving giant (full map) screenshots.
[#1736](https://github.com/OpenLoco/OpenLoco/pull/1736)   | Allow disabling town renewal/expansion/growth (options menu).
[#1973](https://github.com/OpenLoco/OpenLoco/pull/1973)   | Allow reversing a vehicle's route order table.
[#2234](https://github.com/OpenLoco/OpenLoco/pull/2234)   | Max terraform tool sizes have been increased from 10x10 to 64x64.
[#2578](https://github.com/OpenLoco/OpenLoco/pull/2569)   | Removing overhead or third rail track mods now takes selected section mode into account.
[#2589](https://github.com/OpenLoco/OpenLoco/pull/2589)   | See-Through Bridges are now part of the viewing options.
[#3073](https://github.com/OpenLoco/OpenLoco/pull/3073)   | Track/road/station construction can now be done by dragging the construction marker.
[#3080](https://github.com/OpenLoco/OpenLoco/pull/3080)   | The station window can now list vehicles stopping at the station by vehicle type.
[#3087](https://github.com/OpenLoco/OpenLoco/pull/3087)   | Allow replacing existing station elements directly in the station construction tool.
[#3052](https://github.com/OpenLoco/OpenLoco/pull/3052), [#3268](https://github.com/OpenLoco/OpenLoco/issues/3268) | Added refunds for bridges when removing elevated roads and tram tracks owned by your company.
[#3323](https://github.com/OpenLoco/OpenLoco/pull/3323)   | Refitting a vehicle or removing components from it now asks for confirmation if the vehicle contains any cargo.

## GUI
Pull(s)                                                   | Description
--------                                                  | -----------
|                                                         | Playable in a resizable window or fullscreen at desktop resolution.
[#2](https://github.com/OpenLoco/OpenLoco/pull/2)         | The window limit has been increased from 12 to 64.
[#77](https://github.com/OpenLoco/OpenLoco/pull/77)       | Add "Exit OpenLoco" to the main menu.
[#132](https://github.com/OpenLoco/OpenLoco/pull/132)     | Allow setting a preferred owner face to be used for new games.
[#178](https://github.com/OpenLoco/OpenLoco/pull/178)     | Allow zooming to cursor position instead of viewport centre.
[#192](https://github.com/OpenLoco/OpenLoco/pull/192)     | The option window now includes OpenLoco-specific settings.
[#203](https://github.com/OpenLoco/OpenLoco/pull/203)     | Support multiple languages by loading text strings from YAML files.
[#237](https://github.com/OpenLoco/OpenLoco/pull/237)     | Allow nearest neighbour scaling the game at integer and fractional intervals.
[#279](https://github.com/OpenLoco/OpenLoco/pull/279)     | Use OpenLoco logo for window icon. (Logo created by [Zcooger](https://github.com/Zcooger))
[#275](https://github.com/OpenLoco/OpenLoco/pull/275)     | Allow disabling the title screen music.
[#347](https://github.com/OpenLoco/OpenLoco/pull/347)     | Screenshots are now saved in PNG format.
[#451](https://github.com/OpenLoco/OpenLoco/pull/451)     | Optionally show an FPS counter at the top of the screen.
[#762](https://github.com/OpenLoco/OpenLoco/pull/762)     | The vehicle window now uses buttons for local/express mode.
[#831](https://github.com/OpenLoco/OpenLoco/pull/831), [#3095](https://github.com/OpenLoco/OpenLoco/pull/3095) | Add a tile inspector, allowing inspection of tile element data (read-only) during scenario play and in the scenario editor when cheat/debug tools are enabled.
[#853](https://github.com/OpenLoco/OpenLoco/pull/853)     | Allow unlocking FPS by detaching game logic from rendering.
[#856](https://github.com/OpenLoco/OpenLoco/pull/856)     | Allow filtering the vehicle list by cargo type.
[#857](https://github.com/OpenLoco/OpenLoco/pull/857)     | Remember last save directory in configuration variable.
[#923](https://github.com/OpenLoco/OpenLoco/pull/923)     | Tween (linear interpolate) entities when frame limiter is uncapped for smoother movement.
[#1271](https://github.com/OpenLoco/OpenLoco/pull/1271)   | Vehicles display their total capacity in the cargo window.
[#1273](https://github.com/OpenLoco/OpenLoco/pull/1273)   | Added option to toggle visibility of cash pop-ups.
[#1291](https://github.com/OpenLoco/OpenLoco/pull/1291)   | Modified the time panel date format to display day.
[#1350](https://github.com/OpenLoco/OpenLoco/pull/1350)   | Show vehicle obsolete date in build vehicle window.
[#1433](https://github.com/OpenLoco/OpenLoco/pull/1433)   | For tracked vehicles, show the length in the vehicle details window and object selection.
[#1457](https://github.com/OpenLoco/OpenLoco/pull/1457), [#2457](https://github.com/OpenLoco/OpenLoco/pull/2457) | Added option to invert right-mouse panning the game view and scroll views.
[#1543](https://github.com/OpenLoco/OpenLoco/pull/1543)   | For multi-car vehicles, show the car count in vehicle details window.
[#1608](https://github.com/OpenLoco/OpenLoco/pull/1608)   | Added character limit label in text input windows.
[#1623](https://github.com/OpenLoco/OpenLoco/pull/1623)   | Title screen music volume is now bound to the music volume setting.
[#1696](https://github.com/OpenLoco/OpenLoco/pull/1696)   | Display filename in object selection window.
[#1837](https://github.com/OpenLoco/OpenLoco/pull/1837)   | Add search/filter functionality to object selection window.
[#1934](https://github.com/OpenLoco/OpenLoco/pull/1934)   | Present a list of objects that failed to load, instead of just the last one.
[#1963](https://github.com/OpenLoco/OpenLoco/pull/1963)   | Make news sound effects optional through message settings window.
[#2019](https://github.com/OpenLoco/OpenLoco/pull/2019)   | Allow mouse scrolling on +/- stepper widgets to change their values.
[#2078](https://github.com/OpenLoco/OpenLoco/pull/2078)   | Building construction ghosts now show finished buildings instead of scaffolding.
[#2036](https://github.com/OpenLoco/OpenLoco/pull/2036)   | Vehicle object selection is now split into tabs by vehicle subtype.
[#2116](https://github.com/OpenLoco/OpenLoco/pull/2116)   | Allow hiding vanilla and/or custom objects in object selection window.
[#2148](https://github.com/OpenLoco/OpenLoco/pull/2148)   | Build vehicle window: add search box and filters for cargo and powered/unpowered.
[#2228](https://github.com/OpenLoco/OpenLoco/pull/2228)   | Landscape painting is now a separate mode of the adjust land tool, toggled by a paintbrush icon.
[#2328](https://github.com/OpenLoco/OpenLoco/pull/2328)   | In the landscape generation window, water options are now presented in a separate tab.
[#2578](https://github.com/OpenLoco/OpenLoco/pull/2578)   | Scrollbars are now hidden if the scrollable widget is not actually overflowing.
[#2579](https://github.com/OpenLoco/OpenLoco/pull/2579)   | Reworked error window to improve text contrast.
[#2600](https://github.com/OpenLoco/OpenLoco/pull/2600)   | The landscape can now be regenerated from all tabs in the Landscape Generation window.
[#2629](https://github.com/OpenLoco/OpenLoco/pull/2629)   | The object selection window now groups relevant object tabs together. The landscape can now be regenerated from all tabs in the Landscape Generation window.
[#2666](https://github.com/OpenLoco/OpenLoco/pull/2666)   | The charts in the company list window can now be resized.
[#2897](https://github.com/OpenLoco/OpenLoco/pull/2897)   | Individual vehicle components can now be repainted from the Vehicle Details tab.
[#3104](https://github.com/OpenLoco/OpenLoco/pull/3104)   | Landscape generation confirmation prompts are now modal.
[#1682](https://github.com/OpenLoco/OpenLoco/pull/1682)   | Scroll views of object selection window can now list more than 1365 objects.
[#3193](https://github.com/OpenLoco/OpenLoco/pull/3193), [#3413](https://github.com/OpenLoco/OpenLoco/pull/3413) | Changed minimum and maximum dimensions of map window.
[#3274](https://github.com/OpenLoco/OpenLoco/pull/3274)   | Add a button to rotate company headquarters when building them.
[#1625](https://github.com/OpenLoco/OpenLoco/pull/1625)   | The "Sound" and "Music" options have been merged into one "Audio" tab that is now always accessible.
[#3384](https://github.com/OpenLoco/OpenLoco/pull/3384)   |  Music selection window is now resizable, sortable, and displays the time period associated with each track.
[#3405](https://github.com/OpenLoco/OpenLoco/pull/3405)   | The object selection window is now resizeable, making room for longer object names.
[#3531](https://github.com/OpenLoco/OpenLoco/pull/3531)   |  The vehicle list window can now be resized more flexibly, allowing more vehicles to be listed.

## Keyboard shortcuts
Issue/Pull                                                | Description
--------                                                  | -----------
[#56](https://github.com/OpenLoco/OpenLoco/issues/56)     | Fix yellow build direction arrows & construction marker ghosts being left behind when closing windows with a shortcut.
[#61](https://github.com/OpenLoco/OpenLoco/issues/61)     | Placing headquarters now respects the building rotation shortcut.
[#380](https://github.com/OpenLoco/OpenLoco/pull/380)     | Make keypad enter work the same as normal enter.
[#784](https://github.com/OpenLoco/OpenLoco/pull/784)     | Optional keyboard shortcuts for construction window.
[#1079](https://github.com/OpenLoco/OpenLoco/pull/1079)   | Allow rotating buildings in town list by keyboard shortcut.
[#1310](https://github.com/OpenLoco/OpenLoco/pull/1310)   | Added keyboard shortcuts for changing the game simulation speed.
[#1484](https://github.com/OpenLoco/OpenLoco/pull/1484)   | Hold shift when placing a vehicle to start it immediately.
[#2509](https://github.com/OpenLoco/OpenLoco/pull/2509)   | The options window can now be opened with a keyboard shortcut (unassigned by default).

## Technical
Pull(s)                                                   | Description
--------                                                  | -----------
[#12](https://github.com/OpenLoco/OpenLoco/pull/12), [#14](https://github.com/OpenLoco/OpenLoco/pull/14), [#50](https://github.com/OpenLoco/OpenLoco/pull/50) | Support for Linux and macOS.
[#20](https://github.com/OpenLoco/OpenLoco/pull/20)       | Support graphics data files from Steam distribution.
[#79](https://github.com/OpenLoco/OpenLoco/pull/79)       | Disable file existence and size checks.<br>Store `game.cfg`, `plugin.dat` and `scores.dat` in: <br>Linux: `~/.config/openloco`<br>macOS: `~/Library/Application Support/OpenLoco`<br>Windows: `%APPDATA%\OpenLoco`
[#690](https://github.com/OpenLoco/OpenLoco/pull/690), [#2324](https://github.com/OpenLoco/OpenLoco/pull/2324) | Default saved game and landscapes directories are now in OpenLoco user directory.
[#1600](https://github.com/OpenLoco/OpenLoco/pull/1600)   | Allow running OpenLoco through Wine on Apple Silicon Macs
[#1668](https://github.com/OpenLoco/OpenLoco/pull/1668)   | Crash when setting preferred currency to an object that no longer exists. (original bug)
[#1687](https://github.com/OpenLoco/OpenLoco/pull/1687)   | Objects can be placed in sub folders in new custom object folder.
[#3288](https://github.com/OpenLoco/OpenLoco/pull/3288), [#3523](https://github.com/OpenLoco/OpenLoco/pull/3523) | Native, independent 64-bit architecture builds for Windows, Linux, and macOS.
[#3413](https://github.com/OpenLoco/OpenLoco/pull/3413)   | Allow windows to be wider than vanilla limits.

## Landscape creation
Pull                                                      | Description
--------                                                  | -----------
[#1941](https://github.com/OpenLoco/OpenLoco/pull/1941)   | Landscapes can now be generated directly from 384x384 PNG images.
[#2597](https://github.com/OpenLoco/OpenLoco/pull/2597)   | The map generator now allows carving rivers through the landscape.

## Fixed bugs from the original game
Issue                                                     | Description
--------                                                  | -----------
[#56](https://github.com/OpenLoco/OpenLoco/issues/56)     | Yellow build direction arrows & construction marker ghosts are left behind when closing windows with a shortcut.
[#130](https://github.com/OpenLoco/OpenLoco/issues/130)   | Changing cargo between vehicles messes up delivery time calculation.
[#366](https://github.com/OpenLoco/OpenLoco/issues/366)   | People and mail cargo incorrectly delivered to far away stations.
[#1668](https://github.com/OpenLoco/OpenLoco/issues/1668) | Crash when setting preferred currency to an object that no longer exists.
[#2007](https://github.com/OpenLoco/OpenLoco/issues/2007) | Fix perpetual motion wagons.
[#2741](https://github.com/OpenLoco/OpenLoco/issues/2741) | Tree, fence, and wall ghosts can be left behind when using Terraform keyboard shortcuts.
[#2956](https://github.com/OpenLoco/OpenLoco/issues/2956) | Roads drawn over cliffs can have a visible gap.
[#3013](https://github.com/OpenLoco/OpenLoco/pull/3013)   | Fix issue causing AI to potentially miscalculate town cargo types.
[#3032](https://github.com/OpenLoco/OpenLoco/issues/3032) | Toggling "Play Music" from the top toolbar does not refresh the status in the options window.
[#3096](https://github.com/OpenLoco/OpenLoco/pull/3096)   | Buildings are removed over time in the scenario editor.
[#3155](https://github.com/OpenLoco/OpenLoco/pull/3849)   | Last land object variation sprites are never used.
[#3858](https://github.com/OpenLoco/OpenLoco/pull/3858)   | Save file details overflowing the browse prompt window at minimum height.
[#3888](https://github.com/OpenLoco/OpenLoco/pull/3888)   | Bridges can be drawn over tall buildings, industries and stations.

## Assets
Pull/Commit                                               | Description
--------                                                  | -----------
[Various](https://github.com/OpenLoco/OpenGraphics)       | OpenGraphics custom assets.
[#1](https://github.com/OpenLoco/OpenLoco/pull/1)         | Add Dutch localisation.
[#26](https://github.com/OpenLoco/OpenLoco/pull/26)       | Add Korean localisation.
[#29](https://github.com/OpenLoco/OpenLoco/pull/29)       | Add Brazilian Portuguese localisation.
[#214](https://github.com/OpenLoco/OpenLoco/pull/214)     | Add Polish localisation.
[#333](https://github.com/OpenLoco/OpenLoco/pull/333)     | Add Slovak localisation.
[#979](https://github.com/OpenLoco/OpenLoco/pull/979)     | Add Simplified Chinese localisation.
[#2816](https://github.com/OpenLoco/OpenLoco/pull/2816)   | Add Swedish localisation.
[fb0067b](https://github.com/OpenLoco/OpenLoco/commit/fb0067b) | Add Czech localisation.
[#3515](https://github.com/OpenLoco/OpenLoco/pull/3515)   | Add Turkish localisation.
[#3891](https://github.com/OpenLoco/OpenLoco/pull/3891)   | Add Catalan localisation.
[#4007](https://github.com/OpenLoco/OpenLoco/pull/4007)   | Add Azerbaijani localisation.
