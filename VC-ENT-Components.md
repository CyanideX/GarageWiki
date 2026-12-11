# VehicleCore: Component Reference

What VehicleCore touches in WolvenKit. The mesh components live in your `.app` appearances. A handful of names are fixed, everything else is yours to pick.

## Quick rules

- Most component names are up to you. Use the same names in your car file.
- A few names are fixed. If your car has those components, use the exact names.
- Your `.app` needs an appearance named exactly like the last argument of `Car()`.

---

## Fixed component names

### Widget components (`worlduiWidgetComponent`)

VehicleCore switches these off and on after every customization so they redraw.

| Name | What it is |
|------|---------|
| `wheel_ui` | Wheel indicator widget |
| `interior_ui` | Interior HUD widget |
| `interior_t_ui` | Interior top HUD widget |
| `door_ui` | Door status widget |

Missing ones are skipped.

### High beams (`vehicleLightComponent`)

| Name | What it is |
|------|---------|
| `head_light_left_03` | High beam, left |
| `head_light_right_03` | High beam, right |

VehicleCore turns these on when the player switches to high beams and off for any other light mode.

### Animation slots

Popups, roofs, air brakes and `Pose()` don't use components. They drive animation slots in your car's anim graph, the same kind doors and windows use (SDH0 cars borrow spare ones like `seat_back_left_window`). See [Features](VC-Features.md).

---

## Your own components (`MeshComponent`)

Every component VehicleCore swaps a mesh or color on is a `MeshComponent` in your `.app` appearance (or the `.ent`). You pick the names, but they have to match what you pass to `AddPart`, `AddAppearance` and the rest, character for character.

```swift
// Component named "hood_mesh_01" in the .app appearance:
this.AddPart(n"hood_mesh_01", n"hood", "hood_00");
```

**Naming conventions SDH0 uses:**
- Numbered when there are several of a kind: `hood_01`, `hood_02`
- Shadow companion: `bumper_f_01` / `bumper_f_shadow`
- Painted layer: `bumper_f_paint`. The unpainted part keeps the plain name
- Sticker/livery layer: `bumper_f_st`

Keep a name the way it is in the `.ent`, typos included. The F40 maps `exhuast_01_shadow` because that's what its `.ent` calls it.

---

## What to put in your .app

VehicleCore only changes `mesh` and `meshAppearance` on components that already exist, and hides or shows them. It never creates components. So every mesh it will ever touch needs a `MeshComponent` in the appearance, including parts that can be removed: `OptionNone` hides the component, it doesn't delete it.

A component VehicleCore can't find on the spawned car gets logged as `no component <name> on the car`, once per car per session, and skipped. `car_check.js` catches it earlier: its `comps` rule fails any mapped component that isn't in the `.app` appearance or the `.ent`.

Parts that come as their own `.app` files, the way a lot of installer options do, can stay that way. Patch them into the car's `.app` from your `.xl` with ArchiveXL and the components are there for VehicleCore to show and hide. For a car whose spoiler and rear kit came as their own `.app` files:

```yaml
resource:
  patch:
    yourmod\cars\your_car\parts\your_car_spoiler.app:
      - yourmod\cars\your_car\your_car.app
    yourmod\cars\your_car\parts\your_car_kit_rear.app:
      - yourmod\cars\your_car\your_car.app
```

### Paint only

One `MeshComponent` for the body. VehicleCore only changes its `meshAppearance`.

```
body_paint    [MeshComponent]   mesh = yourmod\cars\your_car\mesh\your_car_body.mesh
```

The mesh needs one material appearance per color, in lowercase.

### Swappable parts

One `MeshComponent` per component your car file names. Give it the variant your `Default()` picks (usually `_a`). The other letters load from the archive at runtime, so they don't go in the `.app`.

VehicleCore paints the mapped meshes and colors on while the game builds the car, so the first frame already shows the player's build. Show/hide parts and anything `Override()` sets land with the full apply about 0.1 s later. Without VehicleCore none of that happens and players see the `.app` as it is, so give it a sensible default mesh and the car looks right either way. [Without VehicleCore](VC-Standalone.md#the-default-look) has a tool that writes all your defaults into the `.app` for you, and `Baked()` then lets VehicleCore skip that work on a fresh spawn.

```
hood_01              [MeshComponent]   mesh = .../your_car_hood_00_a.mesh
bumper_f_01          [MeshComponent]   mesh = .../your_car_bumper_f_00_a.mesh
bumper_f_paint       [MeshComponent]   mesh = .../your_car_bumper_f_paint_00_a.mesh
bumper_f_shadow      [MeshComponent]   mesh = .../your_car_bumper_f_shadow_00_a.mesh
bumper_f_st          [MeshComponent]   mesh = .../your_car_bumper_f_st_00_a.mesh
```

### Wheels

```
wheel_01_fl_a   [MeshComponent]   mesh = .../your_car_wheel_f_00_a.mesh   (face)
wheel_01_fr_a   [MeshComponent]   mesh = .../your_car_wheel_f_00_a.mesh   (face)
wheel_01_fl_b   [MeshComponent]   mesh = .../your_car_wheel_f_01_a.mesh   (rim)
wheel_01_fr_b   [MeshComponent]   mesh = .../your_car_wheel_f_01_a.mesh   (rim)
```

### Show/hide parts

`AddVisiblePart` components keep the mesh you gave them in the `.app`. VehicleCore only hides or shows them.

### Collision

Strip the collision from meshes that hide or swap: wings, splitters, body kits. A hidden component still collides, so a removed wing would still be there to hit. And a mesh with collision swapped onto a moving car can launch it.

---

## The base appearance

Your `.app` has one or more appearances. The one VehicleCore watches for is the last argument of `Car()`, and it has to match exactly:

```
.app appearance name: "your_car_base"
this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
```

VehicleCore spots your car when an entity with that appearance attaches to the world. Get the name wrong and nothing happens at all, no errors in game, no customization. It's the most common setup mistake. `car_check.js` fails the car when no `.app` in your archive has that appearance.

---

## Material appearances on meshes

VehicleCore lowercases every color id before setting `meshAppearance`:

| Color id | `meshAppearance` set to |
|--------------|------------------------|
| `Metallic_red` | `metallic_red` |
| `Matt_Blue` | `matt_blue` |
| `Chrome` | `chrome` |
| `DarkBlue` | `darkblue` |

An empty value sets `default`. Details and where the appearances come from: [Color Palettes](VC-Color-Palettes.md#material-appearances-on-your-meshes).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Getting-Started.md"><b>VehicleCore: Getting Started</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Mapping-Reference.md"><b>VehicleCore: Mapping Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->
