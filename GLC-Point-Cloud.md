# GarageLocationCreator - Point Cloud Mode

One camera position per part category. GarageCore moves the 3D color picker camera to the stored position when a player opens that category in the aftermarket menu, or hovers it if **Switch Camera on Hover** is on in the Garage settings.

---

## Prerequisites

- A vehicle must be **selected** in Location mode (`G`) before entering Point Cloud mode
- The vehicle must be registered with VehicleCore so GLC can read its schema

If no vehicle is selected, Point Cloud mode is skipped in the Tab cycle. If no schema is found, GLC falls back to a built-in default slot list.

---

## The overlay

The Point Cloud panel shows the active slot:

| Field | What it shows |
|-------|--------------|
| Progress | `[index/total]` position in the queue |
| Part ID | Slot identifier |
| Part Name | Display name from the schema |
| Status | `Captured` or `Empty` |
| Captured | Count of captured slots |
| Target | Distance to the committed lookAt point, or `--` |

<img alt="Cyberpunk2077 2026-09-28 10-40-31_937" src="images/glc-point-cloud-1.jpg" />

---

## The capture queue

GLC builds the queue from your vehicle's `pointCloudSlots`. If none are defined, it builds from all schema categories.

The queue always starts with four fixed entries before your vehicle-specific slots:

| Slot ID | Purpose |
|---------|---------|
| `default` | Default / idle camera when nothing is selected |
| `checkout` | Camera shown when the purchase cart is open |
| `showcase` | Showcase view camera |
| `stock` | Camera when browsing stock (unmodified) options |

---

## Navigating slots

| Key | Action |
|-----|--------|
| `E` | Next slot |
| `Q` | Previous slot |
| `T` | Apply - flies the freefly camera to the stored position for the current slot |

Use `T` to jump to the stored position for the current slot. Teleports the camera to the exact stored position, orientation, roll, and FOV.

<img alt="Cyberpunk2077 2026-09-28 10-41-11_852" src="images/glc-point-cloud-2.jpg" />

---

## Capturing a position

1. Navigate to the target slot with `E` / `Q`
2. Fly to a framing angle for that part
3. **Hold `X`** - a yellow sphere appears showing where the raycast will focus
4. Scroll while holding to push or pull the focal target if the auto-aim landed on the wrong surface
5. **Release `X`** to commit

<img alt="Cyberpunk2077 2026-09-28 10-40-35_814" src="images/glc-point-cloud-3.jpg" />

After capture, GLC autosaves and advances to the first uncaptured slot. If all slots are captured, it stays on the current slot.

The yellow sphere position becomes the `lookAt` field in the exported JSON. GarageCore uses it to set the DOF focus for that color picker position.

---

## Adjusting camera framing

Use these before committing a capture to dial in the shot:

| Key | Action |
|-----|--------|
| `R` hold + scroll | Adjust camera roll |
| Middle click `R` | Reset roll to 0 |
| `F` hold + scroll | Adjust FOV |
| Middle click `F` | Reset FOV to default |
| `L` | Cycle guideline overlay (crosshair, thirds, cinematic) |
| Scroll (nothing held) | Adjust camera fly speed |

---

## Updating individual slots

Navigate to any slot with `E` / `Q`, fly to a new angle, and capture again. The old position is replaced. Uncaptured slots remain untouched.

When entering Point Cloud mode, GLC loads existing positions for this vehicle from the schema's `pointCloud` field, a WIP file, or an autosave. Previously captured slots show `Captured`; uncaptured show `Empty`.

---

## pointCloudSlots in your schema

Define these in your vehicle's `init.lua` to control which slots appear and what they map to:

```lua
vehicleConfig.pointCloudSlots = {
    { id = "paint_body",   displayName = "Paint - Body",  maps = { "car_paint", "car_secpaint", "livery" } },
    { id = "bumper_front", displayName = "Front Bumper",  maps = { "bumper_front", "splitter_front" } },
    { id = "hood",         displayName = "Hood",          maps = { "hood" } },
    { id = "wheel_front",  displayName = "Wheel - Front", maps = { "front_wheel", "wheel_f_color" } },
}
```

- `id` becomes the `name` field in the exported JSON
- `maps` lists subcategory IDs that share this camera position - GarageCore moves the camera here when any listed subcategory is opened (or hovered)
- Slots with no matching schema category are filtered out automatically

---

## Exporting

**Press `Enter`** to open the unified export popup and check the Point Cloud box.

Written to your GLC folder:
```
data/pointclouds/<vehicleId>.json
```

If that file already exists, GLC writes `<vehicleId>_1.json`, `<vehicleId>_2.json` and so on instead of overwriting it.

To use in your vehicle mod, copy it over as `data/pointCloud.json` and load it in `init.lua`:

```lua
vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
```

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Location-Mode.md"><b>Location Creator: Location Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Paths.md"><b>Location Creator: Paths Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->
