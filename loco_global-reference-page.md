* `loco_global` is a memory addressing technique in OpenLoco for referring to memory locations by their original location in the binary file.
* Eventually all of these will be removed.
* This is a documentation of them in terms of frequency.
* Lines containing a `loco_global` were found with the following regex: `^.*loco_global<([\w\d:\(\)\+ \*\[\]_]+), (0x[a-F0-9]{6,9})>.*` and replaced with `$2`, and then manually cleaned up (make all uppercase, make hex address only chars long, etc)
* To find the `loco_global` in the code, search the code for the memory address listed in the table below.
* Anyone wishing to create a PR to remove a `loco_global` is asked to start with the most-frequently-reused `loco_global` and work their way down the list. Once that `loco_global` has been entirely removed, then update and remove it from this list.

Known Offsets
* The `GameState` struct starts at `0x00525E18`, has a length of `0x004A0644` (or 4,851,268 bytes) and ends at `0x009C645C`.

| address | count | names |
| ------- | ----- | ----- |
| 0x0112CE04 | 7 | _savePath, _scenarioFilename |
| 0x01136073 | 6 | _byte_1136073 |
| 0x0112C792 | 5 | _lastConstructedAdjoiningStationCentrePos |
| 0x01135F52 | 5 | _1135F52 |
| 0x0113612C | 5 | _vehicleUpdate_var_113612C |
| 0x0050D144 | 5 | _50D144, _inUseobjectSelection, _objectSelection |
| 0x0112C734 | 5 | _lastConstructedAdjoiningStationId |
| 0x0113642A | 5 | _113642A, _lastCreatedVehicleId |
| 0x01136130 | 4 | _vehicleUpdate_var_1136130 |
| 0x0112C1C5 | 4 | _112C1C5, _objectSelectionMeta |
| 0x01136075 | 4 | _byte_1136075 |
| 0x01136074 | 4 | _byte_1136074 |
| 0x0050B745 | 4 | _activeSavePath, _currentGameFilePath, _currentScenarioFilename |
| 0x0112C730 | 4 | _lastPlacedTrackStationId |
| 0x00F252A4 | 3 | _hoveredStationId |
| 0x00F24948 | 3 | _constructionArrowDirection |
| 0x0112C826 | 3 | _commonFormatArgs |
| 0x01136128 | 3 | _vehicleUpdate_backBogie |
| 0x01136124 | 3 | _vehicleUpdate_frontBogie |
| 0x009C870C | 3 | _lastTownOption |
| 0x0112C2E9 | 3 | _alternateTrackObjectId |
| 0x0050C19C | 3 | _time_since_last_tick, _timeSinceLastTick |
| 0x01136118 | 3 | _vehicleUpdate_head |
| 0x01136072 | 3 | _byte_1136072 |
| 0x00522095 | 3 | _byte_522095 |
| 0x0050A006 | 3 | _availableObjects |
| 0x00F24942 | 3 | _constructionArrowLocation, _constructionArrowPos |
| 0x0050A002 | 3 | _savePromptType |
| 0x00508F09 | 3 | _suppressErrorSound |
| 0x0112C748 | 2 | _lastPlacedDockStationId, _lastPlacedPortStationId |
| 0x0113614E | 2 | _dragCarComponent |
| 0x01136134 | 2 | _vehicleUpdate_var_1136134 |
| 0x00E0C3C9 | 2 | _industryLastPlacedId |
| 0x009C8714 | 2 | _activeOptions |
| 0x0113610E | 2 | _vehicleUpdate_collisionCarComponent |
| 0x0112C744 | 2 | _lastPlacedAirportStationId |
| 0x00525E18 | 2 | _gameState |
| 0x00F003D3 | 2 | _F003D3, _landObjectFlags |
| 0x01136120 | 2 | _vehicleUpdate_2 |
| 0x005220BC | 2 | _vehicleManagerIgnoreSignalFlagsMasks |
| 0x00F00484 | 2 | _byte_F00484, _map |
| 0x009C86F8 | 2 | _zoomTicks |
| 0x0112A17E | 2 | _customObjectsInIndex |
| 0x01136156 | 2 | _dragVehicleHead |
| 0x0050C198 | 2 | _loadErrorMessage |
| 0x00508F10 | 2 | __508F10, _flags |
| 0x01136264 | 2 | _1136264, _ghostAirportNode |
| 0x0050BF68 | 2 | _50BF68, _byte_50BF68 |
| 0x011364EC | 2 | _numTrackTypeTabs |
| 0x0113625A | 2 | _ghostAirportStationId, _ghostLandTrackAndDirection |
| 0x004F865C | 2 | _vehicle_arr_4F865C |
| 0x01136470 | 2 | _lastPlacedWall |
| 0x0050C197 | 2 | _loadErrorCode |
| 0x011364F0 | 2 | _trackTypesForTab |
| 0x0050D161 | 2 | _isPartialLoaded |
| 0x01136238 | 2 | _vehicleUpdate_backBogieHasMoved |
| 0x01136237 | 2 | _vehicleUpdate_frontBogieHasMoved |
| 0x0112C3CC | 1 | _unk3Pos112C3CC |
| 0x0112C786 | 1 | _lastSelectedStation |
| 0x0112C7A9 | 1 | _112C7A9 |
| 0x0112C7D2 | 1 | _industry |
| 0x0112C3D0 | 1 | _queryTrackRoadPlacementMinScore |
| 0x0112C3D2 | 1 | _queryTrackRoadPlacementMinWeighting |
| 0x0112C7F2 | 1 | _byte_112C7F2 |
| 0x0112C4D4 | 1 | _unkTad112C4D4 |
| 0x0112C519 | 1 | _trackRoadObjType112C519 |
| 0x0112C515 | 1 | _unk1PosBaseZ112C515 |
| 0x0112C516 | 1 | _unk1Rot112C516 |
| 0x0112C517 | 1 | _unk2PosBaseZ112C517 |
| 0x0112C518 | 1 | _pathFindUndoCount112C518 |
| 0x0112C68C | 1 | _filter |
| 0x0112C59B | 1 | _queryTrackRoadPlacementFlags |
| 0x0112C59C | 1 | _unk3PosBaseZ112C59C |
| 0x0112C59E | 1 | _unk3Rot112C59E |
| 0x0112C710 | 1 | _producedCargoTypes |
| 0x0112C59F | 1 | _createTrackRoadCommandBridge0 |
| 0x0112C5A0 | 1 | _createTrackRoadCommandBridge1 |
| 0x0112C5A1 | 1 | _createTrackRoadCommandBridge2 |
| 0x0112C690 | 1 | _score |
| 0x004D9CA4 | 1 | _4D9CA4 |
| 0x011360D0 | 1 | _vehicleUpdate_manhattanDistanceToStation |
| 0x01135F06 | 1 | _1135F06 |
| 0x01135F0A | 1 | _hashMapSize |
| 0x01136248 | 1 | _backup2E |
| 0x0113624C | 1 | _backup2C |
| 0x01136250 | 1 | _backupX |
| 0x01136254 | 1 | _backupY |
| 0x01136258 | 1 | _backupZ |
| 0x0113625E | 1 | _ghostVehiclePos |
| 0x01136268 | 1 | _numAvailableVehicles |
| 0x0113626A | 1 | _availableVehicles |
| 0x01136458 | 1 | _1136458 |
| 0x0113646C | 1 | _vehicleUpdate_initialStatus |
| 0x0113646D | 1 | _vehicleUpdate_helicopterTargetYaw |
| 0x01136496 | 1 | _treeRotation |
| 0x011364A0 | 1 | __11364A0 |
| 0x011364E8 | 1 | _buildTargetVehicle |
| 0x0113DC78 | 1 | _113DC78 |
| 0x01136240 | 1 | _backupVeh0 |
| 0x0113623B | 1 | _vehicleMangled_113623B |
| 0x0113621D | 1 | _headId_113621D |
| 0x01135FA6 | 1 | _findTrackNetworkFlags |
| 0x01135F0E | 1 | _filterFunction |
| 0x01135F12 | 1 | _transformFunction |
| 0x01135F3E | 1 | _cState |
| 0x01135F7C | 1 | _1135F7C |
| 0x01135F80 | 1 | _1135F90 |
| 0x01135F88 | 1 | _routingTransformData |
| 0x01136085 | 1 | _1136085 |
| 0x01136168 | 1 | _vehicleUpdate_targetZ |
| 0x0113608A | 1 | _113608A |
| 0x0112C3C6 | 1 | _unk2Pos112C3C6 |
| 0x011360FC | 1 | _11360FC |
| 0x01136114 | 1 | _vehicleUpdate_var_1136114 |
| 0x0113611C | 1 | _vehicleUpdate_1 |
| 0x01136140 | 1 | _1136140 |
| 0x0112C3CA | 1 | _unkTad112C3CA |
| 0x0112C34C | 1 | _unk112C34C |
| 0x0112C3C2 | 1 | _unk1Pos112C3C2 |
| 0x0050D1EC | 1 | _audioInitialised |
| 0x0050D554 | 1 | _audioIsPaused |
| 0x0050D555 | 1 | _audioIsEnabled |
| 0x0050D5AC | 1 | _50D5AC |
| 0x00522093 | 1 | _ghostRemovalTrackObjectId |
| 0x00522096 | 1 | _ghostVisibilityFlags |
| 0x005230C8 | 1 | _elements |
| 0x0052334E | 1 | _thousandthTickCounter |
| 0x00523390 | 1 | _toolWindowNumber |
| 0x00523392 | 1 | _toolWindowType |
| 0x00523393 | 1 | _toolWindowCursor |
| 0x00523394 | 1 | _toolWidgetIndex |
| 0x00523396 | 1 | _currentScrollArea |
| 0x00523398 | 1 | _currentScrollOffset |
| 0x005233B6 | 1 | _currentModalType |
| 0x00523508 | 1 | _523508 |
| 0x00525BB0 | 1 | _vehicleUpdate_helicopterAirportMovement |
| 0x009C645C | 1 | _companyColours |
| 0x009C68D0 | 1 | _9C68D0 |
| 0x009C68E0 | 1 | _gGameCommandPosition |
| 0x0050D514 | 1 | _unk_50D514 |
| 0x0050D148 | 1 | _50D144refCount |
| 0x0112C398 | 1 | _pathFindTotalTrackRoadWeighting |
| 0x0050D13C | 1 | _installedObjectList |
| 0x004F720C | 1 | _4F720C |
| 0x004F7B5C | 1 | _4F7B5C |
| 0x004F86B4 | 1 | _4F86B4 |
| 0x004FE0B8 | 1 | _objectRepository |
| 0x00508F08 | 1 | _gameCommandNestLevel |
| 0x00508F12 | 1 | _sceneAge |
| 0x00508F14 | 1 | _sceneFlags |
| 0x00508F16 | 1 | _screenshotCountdown |
| 0x00508F17 | 1 | _pausedState |
| 0x00508F19 | 1 | _state |
| 0x00508F1A | 1 | _gameSpeed |
| 0x0050A004 | 1 | _50A004 |
| 0x0050A018 | 1 | _mapTooltipFormatArguments |
| 0x0050AEAD | 1 | _isFirstTime |
| 0x0050BF6C | 1 | _disablePeriodicDefrag |
| 0x0050C190 | 1 | _50C190 |
| 0x0050C195 | 1 | _state |
| 0x0050C196 | 1 | _50C196 |
| 0x0050C19E | 1 | _last_tick_time |
| 0x009C68E6 | 1 | _gGameCommandErrorText |
| 0x009C68E8 | 1 | _gGameCommandErrorTitle |
| 0x009C68EA | 1 | _gGameCommandExpenditureType |
| 0x009C68EB | 1 | _updatingCompanyId |
| 0x00F00168 | 1 | _periodicDefragStartTile |
| 0x01025A88 | 1 | _entitySpatialCount |
| 0x01025A8C | 1 | _entitySpatialIndex |
| 0x0112C181 | 1 | _tabObjectCounts |
| 0x0112C185 | 1 | _112C185 |
| 0x0112C209 | 1 | _112C209 |
| 0x0112C30C | 1 | _vehicleUpdate_compatibleRoadStationTypes |
| 0x004F6F8C | 1 | _4F6F8C |
| 0x0112C358 | 1 | _maxTrackRoadWeightingLimit |
| 0x0112C35C | 1 | _unk112C35C |
| 0x0112C364 | 1 | _unk112C364 |
| 0x0112C36C | 1 | _unk112C36C |
| 0x0112C374 | 1 | _createTrackRoadCommandAiUnkFlags |
| 0x0112C378 | 1 | _trackRoadPlacementCurrentWeighting |
| 0x0112C37C | 1 | _trackRoadPlacementBridgeWeighting |
| 0x0112C380 | 1 | _numBuildingRequiredDestroyed112C380 |
| 0x0112C388 | 1 | _createTrackRoadCommandMods |
| 0x0112C38C | 1 | _createTrackRoadCommandRackRail |
| 0x0112C390 | 1 | _unk112C390 |
| 0x00F00166 | 1 | _constructAtElementPositionFlags |
| 0x00F0015C | 1 | _F0015C |
| 0x00F00158 | 1 | _F00158 |
| 0x00E0C3C6 | 1 | _word_E0C3C6 |
| 0x009C68EE | 1 | _errorCompanyId |
| 0x009C86FC | 1 | _tutorialOffset |
| 0x009C8704 | 1 | _tutorialEnd |
| 0x009C8708 | 1 | _tutorialString |
| 0x009C870A | 1 | _tutorialNumber |
| 0x009C870D | 1 | _lastPortOption |
| 0x009CCA34 | 1 | _header |
| 0x009DA3D4 | 1 | _9DA3D4 |
| 0x00E0C3E4 | 1 | _rt1 |
| 0x00F00156 | 1 | _mtnToolOuterLoopIndex |
| 0x00E0C3F4 | 1 | _rt2 |
| 0x00E3F0B8 | 1 | _gCurrentRotation |
| 0x00E40134 | 1 | _tiles |
| 0x00F00134 | 1 | _elementsEnd |
| 0x00F00138 | 1 | _F00138 |
| 0x00F0014E | 1 | _mtnToolCost |
| 0x00F00154 | 1 | _mtnToolGCFlags |
| 0x00F00155 | 1 | _mtnToolHeightDiff |
| 0x0113E21C | 1 | _totalPhysicalMemory |