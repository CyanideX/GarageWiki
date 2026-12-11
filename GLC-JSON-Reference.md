# GarageLocationCreator - JSON Format Reference

All files exported by GLC.

---

## Garage location JSON

Written to `GarageCore/data/garages/locations/<username>.json`.

```json
{
  "garages": [
    {
      "name": "My Garage",
      "filename": "my_garage",
      "region": "Watson",
      "x": 1234.5,
      "y": -567.8,
      "z": 15.0,
      "yaw": 90.0,
      "proximityEnterRadius": 15.0,
      "proximityExitRadius": 5.0,
      "doorEntityHash": "3589234891",
      "maxWidth": 5.0,
      "maxLength": 10.0,
      "maxHeight": 3.0,
      "playerSpawn": {
        "x": 1230.0, "y": -565.0, "z": 15.0, "yaw": 180.0
      },
      "audioEmitter": {
        "x": 1234.5, "y": -567.8, "z": 15.0,
        "minDistance": 3.0,
        "maxDistance": 60.0
      }
    }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display name shown in the garage UI |
| `filename` | Yes | Sanitized identifier used to cross-reference paths and other files |
| `region` | Yes | District name shown in the garage list |
| `x`, `y`, `z` | Yes | World position of the service deck center |
| `yaw` | Yes | Vehicle heading in degrees |
| `proximityEnterRadius` | Yes | Meters from center before the garage prompt appears |
| `proximityExitRadius` | Yes | Meters before the garage deactivates after the player leaves |
| `doorEntityHash` | No | Hash of the door entity to trigger on arrival/departure |
| `maxWidth` | No | Vehicle width limit in meters. Omit to allow any. |
| `maxLength` | No | Vehicle length limit in meters. Omit to allow any. |
| `maxHeight` | No | Vehicle height limit in meters. Omit to allow any. |
| `playerSpawn` | No | Where V stands after warping (`x`, `y`, `z`, `yaw`) |
| `audioEmitter` | No | Where the garage music plays from, and how it sounds. See below. |

### audioEmitter

GarageCore plays its music through Audioware. GLC writes `x`, `y`, `z` and the two distances, and leaves a distance out when it's still at its default.

| Field | Default | What it does |
|-------|---------|--------------|
| `x`, `y`, `z` | the garage position | Where the music comes from |
| `minDistance` | `1.5` | Inner audible radius, in meters |
| `maxDistance` | `80.0` | Outer falloff radius, in meters |

> **Garage location pack authors:** Not needed for vehicle mods - the full field set (`garageTier`, `garageServiceMultiplier`, `maxVehicleTier`, `surchargeClasses`, `blockedClasses`, `cooldownMultiplier`) is documented in the GarageCore source.

---

## Point cloud JSON

Written to `data/pointclouds/<vehicleId>.json` in your GLC folder (`<vehicleId>_1.json` and so on if that file's already there).

```json
{
  "vehicleId": "your_car_base",
  "orbitCenter": { "x": 1234.5, "y": -567.8, "z": 15.5 },
  "boundingBox": {
    "halfWidth": 1.02, "halfDepth": 2.35, "halfHeight": 0.66, "yaw": 90.0
  },
  "positions": [
    {
      "name": "default",
      "x": 1230.0, "y": -570.0, "z": 17.5,
      "yaw": 45.0, "pitch": -10.0, "roll": 0.0, "fov": 55.0,
      "lookAt": { "x": 1234.5, "y": -567.8, "z": 15.5 }
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `vehicleId` | TweakDB record tail (e.g. `your_car_base` from `Vehicle.your_car_base`) |
| `orbitCenter` | World-space center of the vehicle bounding box |
| `boundingBox` | Half-dimensions and yaw for camera positioning math |
| `positions` | One camera position per captured slot |

Each position:

| Field | Description |
|-------|-------------|
| `name` | Matches the slot `id` |
| `x`, `y`, `z` | Camera world position |
| `yaw`, `pitch`, `roll` | Camera orientation in degrees |
| `fov` | Vertical field of view in degrees |
| `lookAt` | World-space DOF focus point. Optional. |

Fixed entries (`default`, `checkout`, `showcase`, `stock`) always appear first in `positions`.

To use in your vehicle mod, copy it over as `data/pointCloud.json`:

```lua
vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
```

---

## Garage paths JSON

Written to `GarageCore/data/garages/paths/<garageFilename>.json`. Bare JSON array of path objects.

```json
[
  {
    "name": "garage_path_01",
    "interpolation": "Cubic",
    "easing": true,
    "playbackDuration": 10,
    "title": true,
    "lookAt": { "x": 1234.5, "y": -567.8, "z": 15.5 },
    "positions": [
      { "x": 1228.0, "y": -572.0, "z": 18.0, "yaw": 30.0, "pitch": -8.0, "roll": 0.0, "fov": 60.0 },
      { "x": 1235.0, "y": -560.0, "z": 17.0, "yaw": 200.0, "pitch": -5.0, "roll": 0.0, "fov": 60.0 }
    ]
  }
]
```

| Field | Description |
|-------|-------------|
| `name` | Path identifier |
| `interpolation` | `"Linear"`, `"Cubic"`, or `"Hermite"` |
| `easing` | Applies smoothstep to overall playback progress |
| `playbackDuration` | Seconds to complete (integer, 1-120) |
| `title` | `true` on the path that plays first when the garage opens |
| `adaptive` | Only present when `true` - scales duration to path length |
| `lookAt` | Path-level DOF target. Fallback when positions have no individual lookAt. Optional. |
| `positions` | Array of keyframes (minimum 2) |

Each keyframe: `x`, `y`, `z`, `yaw`, `pitch`, `roll`, `fov`, optional `lookAt`.

Exactly one path should have `"title": true`. If none is marked, GarageCore treats the first path as the title.

---

## Vehicle paths JSON

Written to `data/paths/<vehicleId>.json` in your GLC folder. Same format as garage paths - a bare array of path objects.

```json
[
  {
    "name": "your_car_path_01",
    "interpolation": "Linear",
    "easing": false,
    "playbackDuration": 8,
    "title": true,
    "positions": [ ... ]
  }
]
```

Copy to your vehicle mod as `data/idlePaths.json` and load it:

```lua
vehicleConfig.idlePaths = loadLocalJson("data/idlePaths.json")
```

Vehicle paths take priority over the garage's generic paths when your vehicle is on deck.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Hotkeys.md"><b>Location Creator: Hotkeys</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Starter-Template.md"><b>Examples: Starter Template</b></a></td>
</tr></table>

<!-- page-nav:end -->
