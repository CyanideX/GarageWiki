# GarageLocationCreator - Guide

GarageLocationCreator (GLC) is an in-game authoring tool for creating the data files a garage mod needs. It runs inside Cyber Engine Tweaks and provides a freefly camera with a heads-up overlay.

**Requirements:** XUtils, Codeware, Mod Settings, GarageCore, a vehicle registered with VehicleCore.

---

## What GLC produces

| Output | Written to | Used by |
|--------|-----------|---------|
| Garage location JSON | `GarageCore/data/garages/locations/<username>.json` | GarageCore - registers the garage on the map |
| Point cloud JSON | `data/pointclouds/<vehicleId>.json` in your GLC folder | Copy to your vehicle mod as `data/pointCloud.json` for the 3D color picker camera |
| Garage paths | `GarageCore/data/garages/paths/<garageFilename>.json` | GarageCore - idle camera animations |
| Vehicle paths | `data/paths/<vehicleId>.json` in your GLC folder | Copy to your vehicle mod as `data/idlePaths.json` |

The garage location JSON is required. Everything else is optional.

---

## Activating GLC

Hold `Ctrl` then press `Mouse4` (the side button on most mice). The freefly camera starts and the Location mode overlay appears.

Press the same combination again to deactivate.

<img alt="Cyberpunk2077 2026-09-28 10-34-00_469" src="images/glc-guide-1.jpg" />

---

## Modes

Press `Tab` to cycle modes. A notification banner confirms the switch.

| Mode | Purpose |
|------|---------|
| **Location** | Vehicle selection, positioning, garage name, door entity, size limits, player spawn |
| **Point Cloud** | One camera position per part category for the 3D color picker |
| **Paths** | Record keyframe paths for idle camera animations |
| **Audio** | Place the garage music emitter and set how far it carries (min and max distance) |

Point Cloud mode is only available when a vehicle is selected. The cycle is:

Location, Point Cloud (if vehicle selected), Paths, Audio, then back to Location.

If no vehicle is selected, Location jumps directly to Paths.

---

## Typical workflow

1. Spawn your vehicle near the target garage location
2. Activate GLC (`Ctrl` + `Mouse4`)
3. **Location mode** - hold `G` and aim at the vehicle, release to select it
4. Press `M` to move it - fly it onto the service deck, orient it with scroll, release with `M` again
5. Hold `T` to ping the door entity (skip if no door)
6. Hold `P` to set the player spawn point
7. Press `B` to detect garage space dimensions from the vehicle's bounding box
8. **Point Cloud mode** - navigate slots with `E`/`Q`, fly to position, hold `X` to capture each slot
9. **Paths mode** - fly camera, press `X` to record keyframes; press `E` to finalize and start a new path
10. **Audio mode** - hold `G` and aim at the floor to place an emitter override if needed
11. Press `Enter` to open the export popup and confirm

---

## Loading vehicle paths in your mod

Vehicle paths captured in Paths mode (with Vehicle scope) are written to `data/paths/<vehicleId>.json` in your GLC folder. Copy that file to your vehicle mod as `data/idlePaths.json`:

```lua
vehicleConfig.idlePaths = loadLocalJson("data/idlePaths.json")
```

GarageCore reads `schema.idlePaths` at runtime. If not set, the garage plays its own generic paths for that vehicle.

---

See each mode's page for full detail:
- [Location mode](GLC-Location-Mode.md)
- [Point Cloud mode](GLC-Point-Cloud.md)
- [Paths mode](GLC-Paths.md)
- [Hotkey reference](GLC-Hotkeys.md)
- [JSON reference](GLC-JSON-Reference.md)

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GC-Services.md"><b>GarageCore: Services</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Location-Mode.md"><b>Location Creator: Location Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->
