# VehicleCore: Sound

Custom sound for your car: horn, ignition, gear shifts, doors, hood and trunk. You don't build an engine sound from scratch. You pick a vanilla car whose sound profile is close, VehicleCore copies it for your car, and swaps the events you name. Everything you don't name keeps the source's sound.

## Why it's code and not yaml

The game loads its audio metadata at boot, before TweakDB even exists. A sound profile lives in that metadata, and the only way to add one is to catch the metadata as it loads and push a new entry in. Your yaml can only point a record at a profile by name. It can't describe one. So you describe the copy in your car file, and VehicleCore builds every car's profiles in one pass.

---

## Sound()

One chain in `Build()`:

```swift
this.Sound(n"v_car_villefort_deleon")
    .Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic")
    .Ignition(n"v_car_villefort_deleon_ignition_on", n"v_car_villefort_deleon_ignition_off")
    .Gears(n"v_car_quadra_type_66_gear_up", n"v_car_quadra_type_66_gear_down")
    .Doors(n"v_car_villefort_cortes_door_open", n"v_car_villefort_cortes_door_close")
    .Hood(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close")
    .Trunk(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close");
```

That's the BMW M4 CS: the Deleon's engine with a Type 66 horn and gears, Cortes doors and a Caliburn hood and trunk.

```swift
this.Sound(source: CName, opt trafficSource: CName) -> ref<VehicleAudio>
```

| Argument | What it is |
|---|---|
| `source` | The vanilla player profile to copy |
| `trafficSource` | The vanilla traffic profile to copy (the version NPCs drive). Leave it out and it's `source` plus `_traffic` |

That guess is wrong for some profiles. SDH0's cars on `v_car_archer_hella_jacky` and `v_car_mizutani_hozuki_sport` pass `v_car_archer_hella_traffic` and `v_car_mizutani_hozuki_traffic` as the second argument instead. Get it wrong and the player's car sounds fine while traffic copies of it are silent, and VehicleCore says so in the car's status.

The source doesn't have to be a car. SDH0's Honda Beat runs on a Kusanagi bike profile, `v_mbike_yaiba_asmx_kusanagi_mizuchi`.

VehicleCore names the copies `vc_<id>` and `vc_<id>_traffic`, after the id in your `Car()`. When the game starts, before any save loads, it points your record's `player_audio_resource` and `traffic_audio_resource` at them. Nothing else to name or register.

Only the record in your `Car()` gets the sound. Variants that are their own `VehicleCar` need a `Sound()` each, even with the same chain.

### The event setters

All optional, all chainable. Anything you don't set keeps the source's event.

| Method | Sets | Player | Traffic |
|---|---|---|---|
| `.Horn(on, off, trafficOn)` | Horn start and stop, plus the traffic horn | on, off | trafficOn only |
| `.Ignition(start, end)` | Engine start and stop | Yes | No |
| `.Gears(up, down)` | Gear shift up and down | Yes | No |
| `.Doors(open, close)` | Doors | Yes | Yes |
| `.Hood(open, close)` | Hood | Yes | Yes |
| `.Trunk(open, close)` | Trunk | Yes | Yes |

---

## The yaml names the vanilla profile

This is the bit people get backwards. Your record's yaml names the **source** profiles, not `vc_...`:

```yaml
Vehicle.bmw_m4_cs_base:
  player_audio_resource: v_car_villefort_deleon
  traffic_audio_resource: v_car_villefort_deleon_traffic
```

With VehicleCore installed it doesn't matter, because VehicleCore repoints the record at its copies at startup anyway. Without VehicleCore your car file compiles out and the `vc_` profiles never exist. A record that names one then points at nothing, and the car drives around in silence. Naming the vanilla source means the car falls back to the stock sound you started from. Not your horn, but an engine.

[car_check](VC-Standalone.md#checking-your-car) checks this: a car with `Sound()` needs a yaml in your mod that defines its record, with `player_audio_resource` set to the `Sound()` source and `traffic_audio_resource` to the traffic source.

---

## Finding event names

The event names are the game's audio events (`v_car_<brand>_<model>_horn`, `_door_open`, `_gear_up`...). The quickest way to find good ones is to copy them from a car that already does what you want: every SDH0 car has a `Sound()` chain near the top of its car file.

## Your own audio

`Sound()` only swaps events on a copy of a vanilla profile. A car that brings its own audio metadata doesn't call `Sound()` at all. Without it VehicleCore never touches the record's audio fields, so whatever your yaml or your own script sets stays put.

## Checking it worked

Use your ears. Start the car and rev it.

If the source isn't a vanilla profile (a typo, usually), VehicleCore can't copy it and the car has no sound with VehicleCore installed. It says so in the car's status, `sound source <name> isn't a vanilla profile, the car has no sound`, and the player gets the one on-screen line VehicleCore shows for broken cars. The same goes for the traffic source, which only silences traffic copies. `couldn't point its record at the custom sound` usually means the record in your `Car()` doesn't exist: a typo in the `t"..."`, or a yaml that didn't load. `VehicleCoreApi.Dump()` shows `sound built` or `sound NOT built` per car, see [When something's off](VC-Getting-Started.md#when-somethings-off).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Features.md"><b>VehicleCore: Features</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Standalone.md"><b>VehicleCore: Without VehicleCore</b></a></td>
</tr></table>

<!-- page-nav:end -->
