# VehicleCore - Component Reference

Everything VehicleCore interacts with in WolvenKit. Mesh components live in your `.app` file's appearance definitions. A small set of components require exact names; everything else is yours to name.

## Quick rules

- Most component names are yours to choose freely. Use the same names in your `meshconfig.reds`.
- A small set of names are fixed. If your vehicle has those components, they must use exact names.
- Your `.app` file must have at least one appearance whose name matches `config.baseAppearance` exactly.

---

## Fixed component names

### Widget components (`worlduiWidgetComponent`)

VehicleCore toggles these off and on after every customization apply to force them to re-render.

| Name | Purpose |
|------|---------|
| `wheel_ui` | Wheel indicator widget |
| `interior_ui` | Interior HUD widget |
| `interior_t_ui` | Interior top HUD widget |
| `door_ui` | Door status widget |

If your vehicle doesn't have these, nothing breaks - they're just skipped.

### Light components (`vehicleLightComponent`)

| Name | Purpose |
|------|---------|
| `head_light_left_03` | High beam - left |
| `head_light_right_03` | High beam - right |

---

## Free-named components (`MeshComponent`)

Every component VehicleCore swaps meshes or appearances on is a `MeshComponent` inside your `.app` appearance definition. You choose the names. They must match exactly what you pass to `AddPart`, `AddAppearance`, etc.

```swift
// Component named "hood_mesh_01" in the .app appearance:
config.AddPart(n"hood_mesh_01", n"hood", "hood_00");
//              ^ must match exactly
```

**Naming conventions used by SDH0:**
- Numeric suffix for multiple components of the same type: `hood_01`, `hood_02`
- Shadow companion: `bumper_f_01` / `bumper_f_shadow`
- Painted layer: `bumper_f_paint`
- Structural (unpainted) layer: `bumper_f_struct`
- Sticker/livery layer: `bumper_f_st`

---

## What to put in your .app

Every mesh VehicleCore will ever touch needs a `MeshComponent` in the `.app` appearance. VehicleCore only swaps `mesh` and `meshAppearance` on existing components - it never creates new ones.

If a part can be hidden (via `OptionNone`), its component must still exist. VehicleCore calls `TemporaryHide(true)` on it.

### Minimum setup: paint only

One `MeshComponent` for the body. VehicleCore only changes `meshAppearance`.

```
body_paint    [MeshComponent]   mesh = vehicles\mods\yourcar\body.mesh
```

The mesh needs a material appearance for each color in lowercase.

### Part swap setup

One `MeshComponent` per component the config references. Assign the `_a` (first) variant - only `_a` needs to be in the `.app`. VehicleCore constructs the other letter variants at runtime.

Having a default mesh prevents the part from flashing invisible during the brief 0.1s deferred apply window after spawn.

```
hood_01              [MeshComponent]   mesh = .../hood_a.mesh
bumper_f_01          [MeshComponent]   mesh = .../bumper_a.mesh
bumper_f_paint       [MeshComponent]   mesh = .../bumper_paint_a.mesh
bumper_f_shadow      [MeshComponent]   mesh = .../bumper_shadow_a.mesh
bumper_f_st          [MeshComponent]   mesh = .../bumper_st_a.mesh
```

### Wheel setup

```
wheel_01_fl_a   [MeshComponent]   mesh = .../wheel_face_fl.mesh
wheel_01_fr_a   [MeshComponent]   mesh = .../wheel_face_fr.mesh
wheel_02_fl_a   [MeshComponent]   mesh = .../wheel_rim_fl.mesh
wheel_02_fr_a   [MeshComponent]   mesh = .../wheel_rim_fr.mesh
```

---

## Appearances in your .app file

Your `.app` file has one or more `appearanceResource` entries. The one VehicleCore uses to detect your entity must match `config.baseAppearance` exactly.

```
.app appearance name: "your_car_base"
                           ^
               config.baseAppearance = n"your_car_base"
```

VehicleCore registers an `Entity/Attach` callback filtered by that name. A mismatch means your vehicle never triggers customization. This is the most common setup mistake.

---

## Material appearances on meshes

VehicleCore lowercases every color name before setting `meshAppearance`.

| Palette entry | `meshAppearance` set to |
|--------------|------------------------|
| `Metallic_red` | `metallic_red` |
| `Matt_Blue` | `matt_blue` |
| `Chrome` | `chrome` |
| `DarkBlue` | `darkblue` |

If an appearance is missing from the mesh, `LoadAppearance()` falls back to `default`. No crash, just wrong color.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Getting-Started.md"><b>VehicleCore: Getting Started</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Mapping-Reference.md"><b>VehicleCore: Mapping Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->
