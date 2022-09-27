# Proposed Audio Enhancements

## Volume config/sliders for all channels
  * `bgm`
  * `title`
  * `vehicle`
  * `ambient`
  * `sfx`

### Current State
* `bgm` has existing volume config/slider
* no other channels do

### Proposed State
* merge bgm/title channels, reuse existing config/slider
* add config/slider for `ambient`
* add config/slider for `vehicles`
* add config/slider for `sfx`

### Considerations
* merge title/bgm channels - https://github.com/OpenLoco/OpenLoco/pull/1623
* `vehicle` has 10 channels - infeasible to add 10 sliders, so routing all 10 to a virtual channel, and routing that virtual channel to `vehicle` channel would solve this
  * could potentially allow unlimited channels, or at least expand the number to 64, 128, etc
  * has a subclass VehicleChannel that does extra work so any channel changes need to accomodate this
* `sfx` has unlimited channels, but doesn't have an enum value in Audio::channelId (it may be intended to be the `unk` value???)
  * add a virtual channel for these as well

## Keeping track of which sounds are playing
Is is useful in some scenarios to know the soundIds of the currently playing sounds, so we should add a mechanism to allow this.