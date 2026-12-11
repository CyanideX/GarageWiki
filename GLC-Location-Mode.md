# GarageLocationCreator - Location Mode

Location mode records everything about the physical garage: position, vehicle, door entity, player spawn, and space dimensions.

Press `Ctrl` + `Mouse4` again to exit GLC at any time.

---

## The overlay

When GLC is active, a Garage panel appears on screen showing live data:

| Field | What it shows |
|-------|--------------|
| Name | Garage name (set in the export popup) |
| Location | District name from the game's prevention system |
| Coords | Live X, Y, Z, and yaw - updates as the vehicle moves |
| Vehicle | Selected vehicle name |
| Door Hash | Captured door entity hash |
| Player Spawn | Committed spawn position and yaw |
| Enter Radius | Current enter proximity radius |
| Exit Radius | Current exit proximity radius |

<img alt="Cyberpunk2077 2026-09-28 10-34-00_469" src="images/glc-location-mode-1.jpg" />

## Selecting your vehicle

**Hold `G`, aim at the vehicle, release.**

A cyan crosshair tracks the surface under the cursor while held. On release, GLC selects whatever vehicle the targeting system finds.

<img alt="Cyberpunk2077 2026-09-28 10-34-07_219" src="images/glc-location-mode-2.jpg" />

### Why vehicle selection matters

Selecting the vehicle does three things:

1. **Registers the vehicleId** - required for Point Cloud mode. Without a selected vehicle, Point Cloud mode is skipped in the mode cycle.
2. **Measures the bounding box** - half-width, half-depth, and half-height are recorded. These feed the default size limits (`maxWidth`, `maxLength`, `maxHeight`) and the orbit center for the 3D color picker camera.
3. **Records starting position** - the vehicle's world position and yaw are stored as the initial garage coordinates.

To clear the selection, middle-click the `G` slot.

---

## Moving the vehicle into position

**Press `M` to attach the vehicle to the freefly camera. Press `M` again to release it.**

While attached, the vehicle rides the camera forward and snaps to the static surface under the crosshair via a raycast. It orients itself flat on that surface automatically.

<img alt="Cyberpunk2077 2026-09-28 10-38-42_066" src="images/glc-location-mode-3.jpg" />

| While moving | Key / Action | Behavior |
|---|---|---|
| Rotate yaw | Scroll | 5 deg/tick. Hold `Ctrl` for 0.5 deg; hold sprint for 15 deg |
| Reset yaw | Middle click | Returns to the yaw it had before you started moving |
| Adjust distance | Hold `R` + scroll | Only active when no static surface is detected within raycast range |

If the vehicle loses floor contact (flying over a gap or too far away), GLC shows a notification and highlights it in cyan. Use `R` + scroll to set the distance manually until it lands again.

When you release (`M`), the vehicle stays where it is and its world position becomes the garage position.

Orient the vehicle so it faces the direction players would expect when parking - this yaw becomes the garage yaw in the exported JSON.

---

## Bounding box visualization

**Press `F`** to toggle the cyan wireframe bounding box drawn around the vehicle. Useful for verifying clearance before running space detection.

**Press `H`** to toggle a cyan see-through highlight on the vehicle body. Both toggle off when the session ends.

<img alt="Cyberpunk2077 2026-09-28 10-35-54_047" src="images/glc-location-mode-4.jpg" />

---

## Targeting the door

**Hold `T`, aim at the door or gate, release.**

A cyan crosshair follows the surface. On release, GLC reads the entity ID from the targeting system and stores its hash. To clear: middle-click the `T` slot. Skip this step if the garage has no door or the door is mesh-only.

### Why door targeting matters

The hash is exported as `doorEntityHash`. GarageCore uses it to trigger the door animation when a player enters or leaves the garage. Without it, the garage works but the door never opens or closes.

Not every visual door or shutter in the game world is a targetable entity. Many are static meshes with no entity backing - aiming at them returns nothing. Only `Device` entities (animated gates, shutters, door panels) can be captured. If targeting returns nothing, that door is mesh-only and cannot be used.

---

## Setting the player spawn

**Hold `P`, aim at the floor, release.**

GLC raycasts against static geometry, terrain, and player blockers simultaneously and uses the closest hit. Green markers appear: a ground sphere, a head-height sphere, a connecting line, and a frustum showing V's facing direction.

Scroll while holding `P` to rotate the spawn direction in 15-degree steps. The frustum rotates to show the new facing before you release.

Set the spawn so V faces the vehicle (or a natural exit path) on arrival.

<img alt="Cyberpunk2077 2026-09-28 10-37-21_805" src="images/glc-location-mode-5.jpg" />

To clear: middle-click the `P` slot.

---

## Detecting garage space

**Release `B`** while the vehicle is on the service deck.

GLC fires a dense grid of raycasts outward from the vehicle's bounding box in all six directions and measures clearance to the nearest static wall or ceiling. A yellow bounding box shows the detected space; red point spheres mark the constraining surfaces on each axis.

<img alt="Cyberpunk2077 2026-09-28 10-37-58_689" src="images/glc-location-mode-6.jpg" />

### Modes

Scroll on the `B` slot to switch between modes.

| Mode | Behavior |
|------|---------|
| Symmetrical | Uses the tighter of each axis pair. A garage that's 3m left and 4m right becomes 3m half-width each side. Conservative and safe. |
| Full | Uses actual asymmetric measurements. A yellow target sphere appears at the space centroid - moving the vehicle close to it snaps to exact center. |

### Fine-tuning

| Key | Adjusts |
|-----|---------|
| `X` (hold + scroll) | Width (0.25m steps) |
| `Y` (hold + scroll) | Depth (0.25m steps) |
| `Z` (hold + scroll) | Height (0.25m steps) |

To reset: middle-click the `B` slot.

### Why size limits matter

GarageCore checks `maxWidth`, `maxLength`, and `maxHeight` before allowing a vehicle into the garage. If the player's vehicle is too large, entry is refused. Space detection sets these automatically from real geometry instead of guessing.

Omit detection and leave no size limits in the JSON to accept any vehicle size.

---

## Proximity radii

These control how close a player needs to be to trigger or dismiss the garage.

Hold `I` + scroll to adjust the enter radius. Hold `O` + scroll to adjust the exit radius. A green sphere shows the current radius while either key is held.

| Radius | Default | Purpose |
|--------|---------|---------|
| Enter | 15.0m | Player must be within this range for the garage prompt to appear |
| Exit | 5.0m | Player must move beyond this range before the garage deactivates |

The enter radius must be larger than the exit radius.

<img alt="Cyberpunk2077 2026-09-28 10-37-00_100" src="images/glc-location-mode-7.jpg" />

---

## Gridlines

**Press `L`** to cycle the guideline overlay: Off, Crosshair, Thirds, Cinematic.

Thickness and opacity are configurable in Mod Settings.

---

## Export

**Press `Enter`** to open the unified export popup. Enter the garage name and your username. The popup shows a summary of everything captured and lets you choose which outputs to write.

The garage filename is auto-generated from the name (lowercased, spaces to underscores, non-alphanumeric stripped).

All outputs write in one step on confirmation.

<img alt="Cyberpunk2077 2026-09-28 10-44-32_627" src="images/glc-location-mode-8.jpg" />

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Guide.md"><b>Location Creator: Guide</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Point-Cloud.md"><b>Location Creator: Point Cloud Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->
