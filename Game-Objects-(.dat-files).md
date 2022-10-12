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
      - id: obj_type
        type: b6
      - id: unused
        type: u2
      - id: original_loco
        type: u1
    

```