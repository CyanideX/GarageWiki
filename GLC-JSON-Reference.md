# Garage Location Creator: JSON Reference

GLC doesn't have a file format of its own. It saves Garage's files through Garage, so every field is documented on [Garage Data](GC-Data.md). This page is the GLC side: which files it writes, which fields it fills in and from where.

You shouldn't need to hand-edit any of this, but when a garage misbehaves it helps to know what you're looking at.

---

## Where it writes

**Save** writes into Garage's user folder, `red4ext/plugins/XUtils/data/Garage/`. **Pack for Release** writes the same files laid out the way a mod ships them, into `red4ext/plugins/XUtils/data/GarageLocationCreator/release/<id>/`.

| What | Save | Pack for Release |
|------|------|------------------|
| The location | `garages/locations/<id>.json` | `r6/scripts/Garage/data/garages/locations/<id>.json` |
| Garage paths | `garages/paths/<id>/<name>.json` | `r6/scripts/Garage/data/garages/paths/<id>/<name>.json` |
| The garage's own shots (from a car with no VehicleCore schema) | `garages/clouds/<id>.json` | `r6/scripts/Garage/data/garages/clouds/<id>.json` |
| A car's shots | `vehicles/<vehicleId>/cloud.json` | `r6/scripts/<CarFolder>/data/cloud.json` |
| A car's paths | `vehicles/<vehicleId>/paths/<name>.json` | `r6/scripts/<CarFolder>/data/paths/<name>.json` |

`<id>` is the garage's id, `<vehicleId>` the car's VehicleCore id, and `<CarFolder>` whatever the car passes to `.Data("...")`. A car whose schema has no data folder gets left out of the release.

Save keeps the last three versions of every file it replaces or deletes, as `.bak1` (newest) to `.bak3` next to it. Pack just writes and never deletes.

Who reads what, and which copy wins, is on [Garage Data](GC-Data.md#where-files-live).

---

## The location file

GLC writes the whole file every time, every section included, so a garage it saved looks like this:

```json
{
    "format": "garage.location",
    "version": 1,
    "id": "joes_garage",
    "enabled": true,
    "name": "Joe's Garage",
    "region": "Watson",
    "deck": { "x": 1234.5, "y": -567.8, "z": 15.0, "yaw": 90.0 },
    "zone": { "enter": 15, "exit": 5, "service": 0, "arrival": 0, "events": true },
    "door": { "nodeRef": "", "entityHash": "8637817427283168016" },
    "limits": { "width": 2.76, "length": 6.22, "height": 1.9 },
    "playerSpawn": { "x": 1230.0, "y": -565.0, "z": 15.0, "yaw": 180.0 },
    "audio": {
        "x": 1234.5, "y": -567.8, "z": 16.2,
        "type": "auto", "gain": 1, "reverb": "revb_interior_factory_medium__medium", "reverbLevel": 0.35,
        "lowPass": 0, "highPass": 0, "occlusion": true, "occlusionHz": 1200, "occlusionLevel": 0.9, "playlist": "pool"
    },
    "camera": { "idleShake": "breathe", "partViewShake": "drift", "maxIdleSeconds": 6 },
    "economy": {
        "tier": "Standard", "serviceMultiplier": 1, "maxVehicleTier": "", "maxPool": 0, "cooldownMultiplier": 1,
        "saleDelay": null, "region": "Heywood"
    },
    "card": {
        "show": true, "at": { "x": 1239.1, "y": -567.8, "z": 16.6, "yaw": 270.0 }, "onDoor": false, "width": 4.2,
        "lines": [{ "left": "tier", "right": "status" }]
    }
}
```

| Field | Where GLC gets it |
|-------|-------------------|
| `id` | Made from the name on the first save, then kept. A new garage within 10 m of another takes that garage's id instead |
| `name` | The save screen |
| `region` | The district you were in when you started a new garage. A loaded garage keeps its own |
| `deck` | The selected car: where it sits and which way it faces |
| `zone.enter`, `zone.exit` | `I` and `O`, raised to clear the door when there is one. A new garage starts at 15 and 5 |
| `door.entityHash` | `T`. As a string, since it's too big for a JSON number |
| `limits` | Space detection and `X` / `Y` / `Z`, rounded to the centimeter |
| `playerSpawn` | `P` |
| `audio` | Audio mode. An emitter you never placed is saved on the deck, which is where Garage plays it anyway |
| `card` | Door Card mode, see [below](#card) |

Anything you cleared is written as `null` (`"door": null`, `"limits": null`, `"playerSpawn": null`, `"card": null`), which Garage reads as none.

GLC doesn't edit `enabled`, `zone.service`, `zone.arrival`, `zone.events`, `door.nodeRef`, `audio.playlist`, `camera` or `economy`. A loaded garage keeps whatever its file had, and Garage carries over any section GLC doesn't know about, like `app`. A new garage gets Garage's defaults: `0` for `service` and `arrival` means 80% of the exit radius and 2 m. The economy defaults price it as Heywood, so set `economy.region` by hand if that matters.

`enabled` is the garage's [off switch](GC-Data.md#switching-garages-off), which Garage's XOS window writes for your own garages. GLC loads switched-off garages too and saves them still switched off. Pack for Release copies it as well, so switch a garage back on before you pack it, or the release ships it off for good.

### card

Door Card mode fills it in. What each field does is on [Garage Data](GC-Data.md#card).

| Field | Where GLC gets it |
|-------|-------------------|
| `show` | `H`. Placing or snapping the card turns it on |
| `at` | `G` or `T`, then `R` for its `yaw` and `Z` for its `z` |
| `onDoor` | Never set by GLC, only kept. A card that only has `onDoor` gets the door's spot written into `at` the first time you nudge it |
| `width` | `T` sets it to 90% of the door, `X` scrolls it, middle-click puts `0` back |
| `lines` | `I` cycles GLC's sets, and Garage's default saves as `[]`. The sets never use `loyalty` or `cred`, so write those by hand |

---

## Cloud files

A car's shots, or the garage's own. XUtils v3 point clouds, with Garage's extras under `app.garage`:

```json
{
    "version": 3,
    "cloud": 2,
    "center": [1234.5, -567.8, 15.63],
    "box": { "half": [1.02, 2.35, 0.66], "yaw": 90.0, "offset": [0, 0, 0] },
    "points": [
        { "id": 1, "x": 1230.0, "y": -570.0, "z": 17.5, "yaw": 45.0, "pitch": -10.0, "roll": 0,
          "hasRotation": true, "fov": 55.0, "hasFov": true, "name": "default" },
        { "id": 2, "x": 1236.1, "y": -564.2, "z": 17.0, "yaw": 160.0, "pitch": -30.0, "roll": 4,
          "hasRotation": true, "fov": 50.0, "hasFov": true, "name": "hood", "lookAt": [1235.0, -566.0, 16.0] }
    ],
    "app": {
        "garage": {
            "frame": { "center": [1234.5, -567.8, 15.63], "yaw": 90.0, "halfHeight": 0.66 },
            "vehicleId": "your_car"
        }
    }
}
```

| Field | What GLC puts there |
|-------|---------------------|
| `center` | The deck's x and y, and the middle of the car's box for z |
| `box` | The car's half size in meters, and the deck's yaw |
| `points` | One per captured slot, numbered in queue order. Empty slots are left out |
| `points[].name` | The slot id, in lowercase |
| `points[].roll` | Whole degrees |
| `points[].fov` | The camera's FOV. `hasFov` is false if it couldn't read one |
| `points[].lookAt` | Only when you scrolled the focus point while capturing |
| `app.garage.frame` | Where the car was, so Garage can move the shots onto a car parked anywhere |
| `app.garage.vehicleId` | Car clouds only |
| `app.garage.slots` | Garage clouds only, kept from the file GLC replaced. GLC doesn't edit slots |

---

## Path files

One path per file, and the file name is the path's name. XUtils v3 paths, with Garage's extras under `app.garage`:

```json
{
    "version": 3,
    "motion": 1,
    "curve": "catmullRom",
    "alpha": 0,
    "ends": "extrapolate",
    "stopAtKeys": "none",
    "rotMode": "squad",
    "fovMode": "monotone",
    "closed": false,
    "timing": "uniform",
    "duration": 6,
    "ease": "linear",
    "loop": "once",
    "loopCount": 2,
    "preroll": 0,
    "postroll": 0,
    "hasRot": true,
    "hasFov": true,
    "keys": [
        { "id": 1, "x": 1228.0, "y": -572.0, "z": 18.0, "yaw": 30.0, "pitch": -8.0, "roll": 0.0, "fov": 60.0,
          "turns": 0, "name": "", "kb": [0, 0, 0], "time": 0, "pass": "auto", "hold": 0 },
        { "id": 2, "x": 1235.0, "y": -560.0, "z": 17.0, "yaw": 200.0, "pitch": -5.0, "roll": 0.0, "fov": 60.0,
          "turns": 0, "name": "", "kb": [0, 0, 0], "time": 0, "pass": "auto", "hold": 0 }
    ],
    "app": {
        "garage": { "name": "garage_orbit", "title": true, "adaptive": false, "focus": { "point": [1234.5, -567.8, 15.5] } }
    }
}
```

The interpolation you pick sets the curve fields:

| GLC | `curve` | `alpha` | `ends` | `stopAtKeys` | `rotMode` | `fovMode` |
|-----|---------|---------|--------|--------------|-----------|-----------|
| Linear | `linear` | 0.5 | `clamped` | `none` | `slerp` | `linear` |
| Cubic | `linear` | 0.5 | `clamped` | `cubic.inOut` | `slerp` | `linear` |
| Hermite | `catmullRom` | 0 | `extrapolate` | `none` | `squad` | `monotone` |

| Field | What GLC puts there |
|-------|---------------------|
| `duration` | The path's duration, whole seconds from 1 to 120 |
| `ease` | `smoother.inOut` with Easing on, else `linear` |
| `closed`, `loop`, `loopCount`, `preroll`, `postroll` | A loaded path keeps its file's. A new one gets the values above |
| `timing` | `uniform` on a new path. A loaded one keeps its own as long as every key came from the file |
| `keys` | The keyframes, numbered from 1. A key with no usable FOV gets 70. A key from a loaded file keeps its `time`, `pass`, `hold` and the rest, GLC only rewrites where it sits and where it looks |
| `app.garage.name` | The path's name. Matches the file name |
| `app.garage.title` | `true` on one path per set |
| `app.garage.adaptive` | The Adaptive toggle. Always `false` on a car path |
| `app.garage.focus` | `{ "point": [x, y, z] }` from the focus point. A loaded path that focused per keyframe keeps `{ "keys": { ... } }` until you set a point |
| `app.garage.frame` | Car paths: where the car stood at the first keyframe. An adaptive garage path you edited: the deck, with its height from the garage's cloud |

A loaded path you didn't touch is written back exactly as it was, apart from its name and title, so anything GLC doesn't edit (like `shake`) survives. Edit it and GLC builds it again, keeping `shake` and the file's own values listed above.

---

## GLC's own files

GLC's own folder is `red4ext/plugins/XUtils/data/GarageLocationCreator/`, and the only thing it writes there is `release/<id>/`, what Pack for Release made. Copy the `r6` folder out of it into your mod.

Everything else GLC keeps in memory until you save, so there's nothing to clean up and nothing to recover after a crash.

---

## Files from the old GLC

GLC 1.x wrote different files: arrays of garages per username, its own `pointclouds/` and `paths/` exports, and autosaves. Garage doesn't read those as they are, but it converts them. See [Converting old files](GC-Data.md#converting-old-files).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Hotkeys.md"><b>Location Creator: Hotkeys</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Starter-Template.md"><b>Examples: Starter Template</b></a></td>
</tr></table>

<!-- page-nav:end -->
