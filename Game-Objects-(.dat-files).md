## Technical Info
- Locomotion DAT files are little-endian
- https://www.walter1940.de/links/locomotion/
- https://freerct.github.io/RCTTechDepot-Archive/index.html
- https://www.tt-wiki.net/wiki/ObjectFiles:Original
- https://www.tt-wiki.net/wiki/Loco:Main_Page
- https://www.tt-wiki.net/wiki/Variable:List

## Tools
- https://www.locomotiondepot.net/amitrains/tools
- LocoTool
  - https://www.tt-forums.net/viewtopic.php?t=38073
  - https://www.walter1940.de/tutorial/xml-modding/english/

## Sources
- https://www.walter1940.de/downloads/
- https://cache.locomotiondepot.net/objects.php
- https://www.tt-wiki.net/wiki/Releases
- https://www.tt-forums.net/viewtopic.php?t=19614
- https://www.locomotiondepot.net/amitrains/ (see sidebar underneath AMI Trains header)
- https://drive.google.com/drive/folders/16MV6ikk-dTDDD_bREjZncsFwlbB2fAbu (contains more than just custom objects)

## Aggregators
- http://seelenquell.125mb.com/
- https://www.loco-dat-directory.site/
- http://datcrawler.panzerairlines.nl/ (seems to be non-functioning)

## Binary Visualisation/Investigation Tools
- https://hexinator.com/
- https://codisec.com/veles/
- https://kaitai.io/
- https://hexed.it/
- http://binvis.io/#/

## Kaitai Struct (WIP)
```
meta:
  id: loco_dat
  file-extension: dat
  endian: le

seq:
  - id: dat_header
    type: dat_header

types:
  dat_header:
    seq:
      - id: flags
        type: dat_header_flags
      - id: filename
        type: str
        size: 8
        encoding: ASCII
      - id: checksum
        type: u4
  dat_header_flags:
    seq:
      - id: custom_obj
        type: b2
        enum: custom_obj
      - id: obj_type
        type: b6
        enum: obj_type
      - id: unused
        type: u2
      - id: original_loco_file
        type: u1
        enum: original_loco_file
enums:
  custom_obj:
    0x00: custom
    0x02: original
    
  original_loco_file:
    0x11: original
    
  obj_type:
    0x00: interface
    0x01: sound
    0x02: currency
    0x03: exhaust #/spark/steam
    0x04: rock #(vertical face)
    0x05: water
    0x06: grass #/rock/sand
    0x07: town_name
    0x08: resource
    0x09: fence #/wall
    0x0A: train_signal
    0x0B: level_crossing
    0x0C: street_light
    0x0D: tunnel
    0x0E: bridge
    0x0F: train_station
    0x10: track_extra # (3rd rail, electric, etc)
    0x11: track # (narrow/standard)
    0x12: road_station
    0x13: road_extra # (overhead, electric, etc)
    0x14: road
    0x15: airport
    0x16: dock
    0x17: vehicle
    0x18: tree
    0x19: snow
    0x1A: climate
    0x1B: hill_shape
    0x1C: building
    0x1D: scaffolding
    0x1E: industry #v(factory, farm, etc)
    0x1F: region # (US/UK/ALP)
    0x20: competitors
    0x21: scenario
    

```