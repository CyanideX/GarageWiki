# GarageLocationCreator - Paths Mode

Records keyframed camera paths for idle animations when a vehicle is on the service deck. Paths can be scoped to a specific garage (plays for any vehicle) or to a specific vehicle (overrides the garage's generic paths when that vehicle is on deck).

---

## The overlay

The Path Capture panel shows the state of the active path:

| Field | What it shows |
|-------|--------------|
| Path | `[current/total]` path index |
| Name | Path name (unnamed until finalized or explicitly named) |
| Keyframes | Number of captured positions |
| Duration | Playback duration in seconds |
| Interpolation | Linear / Cubic / Hermite |
| Easing | On / Off |
| Title | On / Off - whether this path plays first on garage open |
| Adaptive | On / Off |
| Scope | Garage / Vehicle |
| Playback | Stopped / Playing |
| Target | Focal point distance, or `--` if not set. Shows `[live]` while `Z` is held |

<img alt="Cyberpunk2077 2026-09-28 10-42-30_412" src="images/glc-paths-1.jpg" />

---

## Capturing keyframes

1. Fly the camera to a position you want in the animation
2. **Release `X`** to record a keyframe

GLC captures the current camera position, orientation, roll, and FOV. A path needs at least 2 keyframes to preview or export. GLC autosaves after every capture.

---

## Navigating and creating paths

**`E` - Next / Finalize**

If the active path has 2 or more keyframes, `E` finalizes it (names it `path_01`, `path_02` and so on) and creates a new empty path.

**`Q` - Previous**

Steps back to the previous path to review or add keyframes.

---

## Path properties

| Key | Property | Default | Notes |
|-----|----------|---------|-------|
| `O` hold+scroll | Duration | 6s | 1-120 seconds. Middle click resets to 6s |
| `I` | Interpolation | Linear | Cycles: Linear / Cubic / Hermite |
| `U` | Easing | Off | Slows the camera at path start and end |
| `V` | Adaptive | Off | Scales duration based on total path length |
| Middle click `T` | Title | Off | Marks this as the title path. Only one per garage/vehicle |

### Interpolation

- **Linear** - straight interpolation between keyframes, predictable
- **Cubic** - smooth spline, better for sweeping arcs around the vehicle
- **Hermite** - smooth spline with tighter control around keyframes, best for complex motion

When adaptive is on, the engine scales playback speed so the camera moves at a consistent pace regardless of keyframe spacing.

The title path plays first when the garage opens, before the loop begins. Exactly one path per garage and per vehicle should be marked. If none is marked, GarageCore falls back to the first path.

---

## Focal point

**Hold `Z`, aim at a point, release to commit.**

A green sphere shows the focal target while held. On release, it stays as a committed marker for the active path.

<img alt="Cyberpunk2077 2026-09-28 10-42-58_255" src="images/glc-paths-2.jpg" />

### Why it matters

GarageCore drives DOF focus from this point during path playback. Without it, the game uses autofocus - which hunts, drifts, or lands on the wrong surface. Set it to lock DOF to the vehicle body, a wheel, a hood, or wherever the shot needs it.

Scroll while holding `Z` to adjust the distance instead of relying on the raycast. The target distance shown in the overlay updates live. Middle-click the `Z` slot to clear; the path falls back to autofocus during playback.

---

## Scope

**Press `J`** to toggle the scope of the active path between **Garage** and **Vehicle**.

| Scope | Where it exports | Who plays it |
|-------|-----------------|-------------|
| Garage | `GarageCore/data/garages/paths/<garageFilename>.json` | Any vehicle on deck at this garage |
| Vehicle | `data/paths/<vehicleId>.json` in your GLC folder | Only this specific vehicle |

### Why scope matters

Generic garage paths work for any vehicle - good for garages that serve many mods. Vehicle-scoped paths let you tailor the animation to a specific car's proportions. When a vehicle with its own paths is on deck, they override the garage's generic paths.

To use vehicle paths in your mod, copy the exported file to your vehicle mod as `data/idlePaths.json`:

```lua
vehicleConfig.idlePaths = loadLocalJson("data/idlePaths.json")
```

You can mix scopes within a session - some paths as Garage, some as Vehicle.

---

## Naming a path

**Press `K`** to open a text popup and give the active path a custom name. The name appears in the overlay and becomes the `name` field in the exported JSON.

If you never name a path, it auto-names on finalization using `path_01`, `path_02`, etc. Finalizing renames a path you already named too, so name it after you press `E` (go back to it with `Q`).

---

## Preview playback

**Press `T`** to preview the active path at the configured duration, interpolation, and easing. Press `T` again to stop. Loops continuously until stopped. If a focal point is set, DOF tracks it during playback.

---

## Deleting a path

**Press `Delete`** to remove the entire active path and all its keyframes. The next path (or previous, if it was the last) becomes active. Autosave files are preserved until export.

There is no per-keyframe undo. If you captured a bad position or added too many keyframes, delete the path and recapture it. Per-keyframe deletion is planned for a future version.

---

## Roll and FOV

Roll and FOV are recorded per keyframe. Adjust them before capturing.

| Key | Action |
|-----|--------|
| `R` hold + scroll | Adjust roll |
| Middle click `R` | Reset roll to 0 |
| `F` hold + scroll | Adjust FOV |
| Middle click `F` | Reset FOV to default |

---

## Exporting

**Press `Enter`** to open the unified export popup. The popup has separate checkboxes for garage paths and vehicle paths. Only paths with 2 or more keyframes are included.

Garage paths:
```
GarageCore/data/garages/paths/<garageFilename>.json
```

Vehicle paths (copy to your vehicle mod):
```
data/paths/<vehicleId>.json  -->  your mod/data/idlePaths.json
```

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Point-Cloud.md"><b>Location Creator: Point Cloud Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Hotkeys.md"><b>Location Creator: Hotkeys</b></a></td>
</tr></table>

<!-- page-nav:end -->
