* `loco_global` is a memory addressing technique in OpenLoco for referring to memory locations by their original location in the binary file.
* Eventually all of these will be removed.
* This is a documentation of them in terms of frequency.
* Lines containing a `loco_global` were found with the following regex: `^.*loco_global<([\w\d:\(\)\+ \*\[\]_]+), (0x[a-F0-9]{6,9})>.*` and replaced with `$2`, and then manually cleaned up (make all uppercase, make hex address only chars long, etc)
* To find the `loco_global` in the code, search the code for the memory address listed in the table below.
* Anyone wishing to create a PR to remove a `loco_global` is asked to start with the most-frequently-reused `loco_global` and work their way down the list. Once that `loco_global` has been entirely removed, then update and remove it from this list.

Known Offsets
* The `GameState` struct starts at `0x00525E18`, has a length of `0x004A0644` (or 4,851,268 bytes) and ends at `0x009C645C`.

| address | count | names | pr |
| ------- | ----- | ----- | --- |
| 0x01136073 | 6 | _byte_1136073 | #3407 |
| 0x01135F52 | 5 | _1135F52 | #3383 |
| 0x0112C792 | 5 | _lastConstructedAdjoiningStationCentrePos | #3446 |
| 0x0113612C | 5 | _vehicleUpdate_var_113612C | #3487 |
| 0x0113642A | 5 | _113642A, _lastCreatedVehicleId | #3448 |
| 0x0050D144 | 5 | _50D144, _inUseobjectSelection, _objectSelection | #3452 |
| 0x0112C734 | 5 | _lastConstructedAdjoiningStationId | #3446 |
| 0x01136074 | 4 | _byte_1136074 | #3407 |
| 0x0112C730 | 4 | _lastPlacedTrackStationId | #3446 |
| 0x0112C1C5 | 4 | _objectSelectionMeta | #3452 |
| 0x01136075 | 4 | _byte_1136075 | #3407 |
| 0x01136130 | 4 | _vehicleUpdate_var_1136130 | #3487 |
| 0x0112C826 | 3 | _commonFormatArgs | #3390 |
| 0x00522095 | 3 | _byte_522095 | #3451 |
| 0x00F24948 | 3 | _constructionArrowDirection | #3448 |
| 0x00F24942 | 3 | _constructionArrowLocation, _constructionArrowPos | #3448 |
| 0x00F252A4 | 3 | _hoveredStationId | #3451 |
| 0x01136072 | 3 | _byte_1136072 | #3407 |
| 0x0050C19C | 3 | _time_since_last_tick, _timeSinceLastTick | #3376 |
| 0x009C870C | 3 | _lastTownOption | #3457 |
| 0x01136124 | 3 | _vehicleUpdate_frontBogie | #3464 |
| 0x00508F09 | 3 | _suppressErrorSound | #3453 |
| 0x0112C2E9 | 3 | _alternateTrackObjectId | #3461 |
| 0x01136118 | 3 | _vehicleUpdate_head | #3468 |
| 0x01136128 | 3 | _vehicleUpdate_backBogie | #3464 |
| 0x0050A006 | 3 | _availableObjects | #3445 |
| 0x009C8714 | 2 | _activeOptions | #3347 |
| 0x009C86F8 | 2 | _zoomTicks | #3457 |
| 0x01136237 | 2 | _vehicleUpdate_frontBogieHasMoved | #3464 |
| 0x00F00484 | 2 | _byte_F00484, _map | #3430 |
| 0x01136156 | 2 | _dragVehicleHead | #3459 |
| 0x00525E18 | 2 | _gameState | #3347 |
| 0x01136238 | 2 | _vehicleUpdate_backBogieHasMoved | #3464 |
| 0x0113614E | 2 | _dragCarComponent | #3459 |
| 0x00E0C3C9 | 2 | _industryLastPlacedId | #3448 |
| 0x01136134 | 2 | _vehicleUpdate_var_1136134 | #3469 |
| 0x0113610E | 2 | _vehicleUpdate_collisionCarComponent | #3463 |
| 0x005220BC | 2 | _vehicleManagerIgnoreSignalFlagsMasks | #3438 |
| 0x0112C748 | 2 | _lastPlacedDockStationId, _lastPlacedPortStationId | #3446 |
| 0x011364F0 | 2 | _trackTypesForTab | #3378 |
| 0x011364EC | 2 | _numTrackTypeTabs | #3378 |
| 0x01136470 | 2 | _lastPlacedWall | #3448 |
| 0x004F865C | 2 | _vehicle_arr_4F865C | #3381 |
| 0x0112C744 | 2 | _lastPlacedAirportStationId | #3446 |
| 0x0050D161 | 2 | _isPartialLoaded | #3488 |
| 0x01136120 | 2 | _vehicleUpdate_2 | #3468 |
| 0x01136264 | 2 | _1136264, _ghostAirportNode | #3460 |
| 0x0050BF68 | 2 | _50BF68, _byte_50BF68 | #3451 |
| 0x0050C197 | 2 | _loadErrorCode | #3490 |
| 0x0050C198 | 2 | _loadErrorMessage | #3490 |
| 0x00F003D3 | 2 | _F003D3, _landObjectFlags | #3488 |
| 0x0113625A | 2 | _ghostAirportStationId, _ghostLandTrackAndDirection | #3460 |
| 0x01136496 | 2 | _treeRotation | #3424 |
| 0x01136085 | 1 | _1136085 | #3485 |
| 0x011360D0 | 1 | _vehicleUpdate_manhattanDistanceToStation | #3438 |
| 0x00112C181 | 1 | _tabObjectCounts | #3437 |
| 0x01135FA6 | 1 | _findTrackNetworkFlags | #3485 |
| 0x011360FC | 1 | _11360FC | #3380 |
| 0x0112C7F2 | 1 | _byte_112C7F2 | #3430 |
| 0x0112C7D2 | 1 | _industry | #3430 |
| 0x0112C7A9 | 1 | _112C7A9 | #3448 |
| 0x0112C710 | 1 | _producedCargoTypes | #3430 |
| 0x0112C690 | 1 | _score | #3430
| 0x0112C68C | 1 | _filter | #3430 |
| 0x0112C5A1 | 1 | _createTrackRoadCommandBridge2 | #3349 |
| 0x0112C5A0 | 1 | _createTrackRoadCommandBridge1 | #3349 |
| 0x01135F3E | 1 | _cState | #3383 |
| 0x01136168 | 1 | _vehicleUpdate_targetZ | #3438 |
| 0x01136114 | 1 | _vehicleUpdate_var_1136114 | #3463 |
| 0x0113625E | 1 | _ghostVehiclePos | #3460 |
| 0x0113DC78 | 1 | _113DC78 | #3425 |
| 0x011364E8 | 1 | _buildTargetVehicle | #3378 |
| 0x011364A0 | 1 | __11364A0 | #3452 |
| 0x0113646D | 1 | _vehicleUpdate_helicopterTargetYaw | #3438 |
| 0x0113646C | 1 | _vehicleUpdate_initialStatus | #3443 |
| 0x01136458 | 1 | _1136458 | #3438 |
| 0x0113626A | 1 | _availableVehicles | #3378 |
| 0x01136268 | 1 | _numAvailableVehicles | #3378 |
| 0x01136258 | 1 | _backupZ | #3406 |
| 0x0113611C | 1 | _vehicleUpdate_1 | #3468 |
| 0x01136254 | 1 | _backupY | #3406 |
| 0x01136250 | 1 | _backupX | #3406 |
| 0x0113624C | 1 | _backup2C | #3406 |
| 0x01136248 | 1 | _backup2E | #3406 |
| 0x01136240 | 1 | _backupVeh0 | #3406 |
| 0x0113623B | 1 | _vehicleMangled_113623B | #3489 |
| 0x0113621D | 1 | _headId_113621D | #3380 |
| 0x0112C59E | 1 | _unk3Rot112C59E | #3417 |
| 0x01136140 | 1 | _1136140 | #3380 |
| 0x0112C59F | 1 | _createTrackRoadCommandBridge0 | #3349 |
| 0x0112C3C2 | 1 | _unk1Pos112C3C2 | #3489 |
| 0x0112C59C | 1 | _unk3PosBaseZ112C59C | #3489 |
| 0x00E0C3F4 | 1 | _rt2 | #3437 |
| 0x00E0C3C6 | 1 | _word_E0C3C6 | #3437 |
| 0x009DA3D4 | 1 | _9DA3D4 | #3376 |
| 0x009CCA34 | 1 | _header | #3347 |
| 0x009C870D | 1 | _lastPortOption | #3457 |
| 0x009C645C | 1 | _companyColours | #3379 |
| 0x00525BB0 | 1 | _vehicleUpdate_helicopterAirportMovement | #3438 |
| 0x00523508 | 1 | _523508 | #3376 |
| 0x005233B6 | 1 | _currentModalType | #3376 |
| 0x0052334E | 1 | _thousandthTickCounter | #3376 |
| 0x00522096 | 1 | _ghostVisibilityFlags | #3383 |
| 0x00522093 | 1 | _ghostRemovalTrackObjectId | #3383 |
| 0x0050D5AC | 1 | _50D5AC | #3388 |
| 0x0050D514 | 1 | _unk_50D514 | #3388 |
| 0x0050D148 | 1 | _50D144refCount | #3452 |
| 0x0050C19E | 1 | _last_tick_time | #3376 |
| 0x0050AEAD | 1 | _isFirstTime | #3437 |
| 0x0050A018 | 1 | _mapTooltipFormatArguments | #3390 |
| 0x0050A004 | 1 | _50A004 | #3425 |
| 0x00508F16 | 1 | _screenshotCountdown | #3437 |
| 0x00508F10 | 1 | _flags | #3489 |
| 0x004FE0B8 | 1 | _objectRepository | #3439 |
| 0x004F86B4 | 1 | _4F86B4 | #3382 |
| 0x004F7B5C | 1 | _4F7B5C | #3382 |
| 0x004F720C | 1 | _4F720C | #3382 |
| 0x004F6F8C | 1 | _4F6F8C | #3382 |
| 0x004D9CA4 | 1 | _4D9CA4 | #3382 |
| 0x00113608A | 1 | _113608A | #3383 |
| 0x001135F80 | 1 | _1135F90 | #3383 |
| 0x001135F7C | 1 | _1135F7C | #3383 |
| 0x00112C786 | 1 | _lastSelectedStation | #3437 |
| 0x00E0C3E4 | 1 | _rt1 | #3437 |
| 0x00E3F0B8 | 1 | _gCurrentRotation | #3376 |
| 0x0112C59B | 1 | _queryTrackRoadPlacementFlags | #3417 |
| 0x00F00138 | 1 | _F00138 | #3465 |
| 0x0112C519 | 1 | _trackRoadObjType112C519 | #3349 |
| 0x0112C518 | 1 | _pathFindUndoCount112C518 | #3489 |
| 0x0112C517 | 1 | _unk2PosBaseZ112C517 | #3489 |
| 0x0112C516 | 1 | _unk1Rot112C516 | #3489 |
| 0x0112C515 | 1 | _unk1PosBaseZ112C515 | #3489 |
| 0x0112C4D4 | 1 | _unkTad112C4D4 | #3489 |
| 0x0112C3D2 | 1 | _queryTrackRoadPlacementMinWeighting | #3417 |
| 0x0112C3D0 | 1 | _queryTrackRoadPlacementMinScore | #3417 |
| 0x0112C3CC | 1 | _unk3Pos112C3CC | #3489 |
| 0x0112C3CA | 1 | _unkTad112C3CA | #3489 |
| 0x0112C3C6 | 1 | _unk2Pos112C3C6 | #3489 |
| 0x0112C398 | 1 | _pathFindTotalTrackRoadWeighting | #3489 |
| 0x0112C390 | 1 | _unk112C390 | #3417 |
| 0x0112C38C | 1 | _createTrackRoadCommandRackRail | #3349 |
| 0x0112C388 | 1 | _createTrackRoadCommandMods | #3349 |
| 0x0112C380 | 1 | _numBuildingRequiredDestroyed112C380 | #3417 |
| 0x0112C37C | 1 | _trackRoadPlacementBridgeWeighting | #3417 |
| 0x0112C378 | 1 | _trackRoadPlacementCurrentWeighting | #3417 |
| 0x0112C374 | 1 | _createTrackRoadCommandAiUnkFlags | #3489 |
| 0x0112C36C | 1 | _unk112C36C | #3420 |
| 0x0112C364 | 1 | _unk112C364 | #3420 |
| 0x0112C35C | 1 | _unk112C35C | #3420 |
| 0x0112C358 | 1 | _maxTrackRoadWeightingLimit | #3489 |
| 0x0112C34C | 1 | _unk112C34C | #3420 |
| 0x0112C30C | 1 | _vehicleUpdate_compatibleRoadStationTypes | #3443 |
| 0x0112C209 | 1 | _112C209 | #3439 |
| 0x0112C185 | 1 | _112C185 | #3437 |
| 0x00F00166 | 1 | _constructAtElementPositionFlags | #3465 |
| 0x00F0015C | 1 | _F0015C | #3465 |
| 0x0113E21C | 1 | _totalPhysicalMemory | #3377 |
