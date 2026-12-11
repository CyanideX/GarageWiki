# VehicleCore: Overrides

Most cars that look like they need custom code don't. Several choices sharing one mesh, a part that follows another category, popups that pose with a headlight option: each of those is one line in `Build()`. Write those first. `Override(ctx)` is there for the few things they can't say. None of SDH0's 32 cars needs it. [Below](#overridectx) is one that does.

Popups, roofs and other parts on a key aren't overrides. They're [Features](VC-Features.md).

---

## Letters

`.Letters(map)` goes on the end of any mesh call and says which letter each choice loads.

```swift
this.AddPaintedPart(n"engine_paint", n"hood", "engine_paint_00", n"car_secpaint").Letters("A-D:a");
this.AddPart(n"engine_t_part_01", n"hood", "engine_t_part_00").Letters("A-D:a");
```

That's the Camaro's engine bay. Hoods A to D all show the same engine, so they load `engine_paint_00_a`. E to H keep their own letter and load `_e` to `_h`. No point shipping four identical files.

The map is a list of `choices:letter` entries split by `;`. The choices side takes the same text as constraints: `"A"`, `"A-C"`, `"None"`, `"A-C,E"`.

| Map | What it does |
|-----|-------------|
| `"A-R:a"` | A to R load `a`, every other choice keeps its own letter |
| `"*:a"` | Every choice but `None` loads `a` (one shadow for a part that comes in many shapes) |
| `"B-C:a; *:b"` | B and C load `a`, every other choice loads `b` |
| `"A-E,G:a; H:f"` | A to E and G load `a`, H loads `f`, the rest keep their own |
| `"A:hide"` | A hides the component |
| `"None:a"` | `OptionNone` loads `a` instead of hiding |

Unlisted choices keep their own letter. `*` covers every choice the map doesn't list, except `OptionNone`: that one still hides unless the map names `None`.

Real ones from the F40:

```swift
// Only the a and f headlight shadows ship. G sits where A does, H matches the f shadow
this.AddShadow(n"headlight_shadow", n"headlight", "headlight_01_shadow").Letters("A-E,G:a; H:f");
// One shadow for every popup
this.AddShadow(n"popup_l_shadow", n"popup", "popup_l_01_shadow").Letters("*:a");
// Two livery shapes for the popups
this.AddPaintedPart(n"popup_l_st", n"popup", "popup_l_st_01", n"livery").Letters("B-C:a; *:b");
```

Two more:

```swift
// Roof A is solid, so there's no pane. B loads sunroof_pane_b
this.AddPart(n"sunroof", n"roof", "sunroof_pane").Letters("A:hide");
// Three calipers cover twelve wheels
this.AddPart(n"brake_fl", n"front_wheel", "caliper_fl").Letters("A-C:a; D-J,L:b; K:c");
```

On a call that makes several mappings (`AddPartWithShadow`, `AddWheelPair`...), the map goes on all of them. It does nothing on `AddAppearance`, `AddVisiblePart` or `AddFixedShadow`, since none of those picks a file by letter.

Every choice a map names gets checked at registration and by `car_check.js`. A choice the category doesn't offer would never match, so a typo there just means that letter never happens.

### A whole assembly

A part built from many pieces is one mapping per piece, each with its own map. The Countach's wing is thirteen components on the one `wing` category, in groups that share meshes differently:

```swift
// From I on, the wing_00 pieces all load h
this.AddPart(n"wing_00", n"wing", "wing_00").Letters("I-S:h");
this.AddPaintedPart(n"wing_00_secpaint", n"wing", "wing_paint_00", n"car_secpaint").Letters("I-S:h");
this.AddShadow(n"wing_00_shadow", n"wing", "wing_00_shadow").Letters("I-S:h");
// The wing_01 pieces load a from C on
this.AddPart(n"wing_01", n"wing", "wing_01").Letters("C-S:a");
// wing_03 isn't there on A
this.AddPart(n"wing_03", n"wing", "wing_03").Letters("A:hide; B-H,M:a");
```

No wing (`OptionNone`) hides every piece, since none of the maps name `None`.

---

## One category driving another

A mapping can follow any category and take its look from any other. That covers a lot of what used to need code:

```swift
// The F40's rear window sits on the hood: its shape follows the hood, its tint follows the tint
this.AddPaintedPart(n"window_b", n"hood", "window_b_01", n"window_tint").Letters("A,D-H:a");
```

The window's mesh letter comes from `hood`, its appearance from `window_tint`, and the hoods that fit the stock window all load `a`.

The same trick moves a part onto a different category than its name suggests. The Countach's trunk follows the rear bumper, because that's the layout its archive ships:

```swift
this.AddPaintedPart(n"trunk_00_paint", n"bumper_back", "trunk_paint_00", n"car_paint");
```

Some cars ship their doors as one mesh per interior color. Then the doors follow `interior` and take their paint from the body:

```swift
this.AddPaintedPart(n"door_fl_a", n"interior", "door_fl", n"car_paint");
```

---

## Pose

`Pose(category, choices, slots, onDuration, offDuration)` plays animation slots open while the category is on one of the choices, and closed otherwise. The open state is 1, the closed state 3.

```swift
// Headlight F is the popup set, so the popups sit up whenever it's fitted
this.Pose(n"headlight", "F", [n"seat_back_left_window", n"seat_back_right_window"], 0.5, 0.5);
```

It plays on every spawn and whenever the category changes, garage preview included. A pose is a look the car keeps. For something the player opens and closes on a key, use `AddToggle` on [Features](VC-Features.md). Don't put both on the same slots: the next full refresh puts the pose back over whatever the key did.

---

## Override(ctx)

For what the rules really can't say, override `Override(ctx)` in your car class. It runs after the mappings and poses every time VehicleCore applies anything to the car: on spawn, on every refresh, and on the garage's partial refreshes while the player browses.

Here's a car with two door styles on one rig, a cabin mesh for every roof and interior pair, and a wing kit:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class YourCar extends VehicleCar {
    public func Build() -> Void {
        // ...
    }

    public func Override(ctx: ref<VehicleOverrideContext>) -> Void {
        // Both door sets ride one rig, the doors part only picks which one shows
        let sliding = Equals(ctx.Choice(n"doors"), n"OptionB");
        ctx.Show(n"door_fl_a", sliding);
        ctx.Show(n"door_fl_s", !sliding);
        // ...the right door and both windows the same way

        // One cabin mesh per roof and interior pair: interior_aa, interior_ab...
        ctx.Mesh(n"interior_01", "interior", ctx.Letter(n"roof") + ctx.Letter(n"interior"), n"car_paint");

        // The wing and the rear kit only show and hide
        let wing = ctx.Choice(n"wing");
        ctx.Show(n"wing_01", Equals(wing, n"OptionA"));
        ctx.Show(n"kit_rear", Equals(wing, n"OptionB"));

        // Their decals need the livery on as well
        let livery = NotEquals(ctx.Choice(n"livery"), n"OptionNone");
        ctx.Show(n"spoiler_decal", livery && Equals(wing, n"OptionA"));
        ctx.Show(n"kit_rear_decal", livery && Equals(wing, n"OptionB"));
    }
}
```

Each bit is there because a mapping can't say it:

- **The doors** already get their mesh from `interior`, and that mapping shows them every time it loads one. Hiding the other set has to happen after it, which is where `Override()` runs.
- **The cabin** depends on two categories at once. A mapping follows one.
- **The wing and the rear kit** are separate components, one per choice. `AddVisiblePart` can't tell A from B, it shows on anything but `None`.
- **The decals** depend on two categories again.

The context reads choices and sets meshes. That's all it does, on purpose.

| Call | What it does |
|------|-------------|
| `ctx.Choice(category)` | The current choice: the garage preview, else the saved one, else the default |
| `ctx.Letter(category)` | That choice's own letter (`OptionB` is `"b"`, `OptionNone` is `""`). Ignores `Letters()` maps |
| `ctx.Mesh(component, meshBase, letter, opt appearanceFrom)` | Loads `{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh`. Letter `""` hides the component. `appearanceFrom` is a category whose choice becomes the appearance |
| `ctx.Shadow(component, meshBase, letter, opt appearanceFrom)` | The same from the `shadow` folder |
| `ctx.FixedMesh(component, file, opt folder, opt appearanceFrom)` | One file whatever the choice, `{pathPrefix}\{folder}\{modelPrefix}_{file}.mesh`. `folder` is `"mesh"` unless you say `"shadow"` |
| `ctx.Show(component, visible)` | Shows or hides |
| `ctx.Appearance(component, appearanceFrom)` | Sets the appearance from a category's choice, no mesh swap |

Missing meshes and components get logged and go in the car's status, same as for mappings.

### Things to know

- **Set everything you own, every time.** `Override()` runs on partial refreshes too, so don't only touch what changed. Reading a choice is cheap.
- **Give each component to one side.** If a mapping and your override both set a component, the mapping runs first and your override writes over it. Mapping a component for its color (`AddAppearance`) and letting the override swap its mesh is fine, as long as the override passes `appearanceFrom` when it swaps. So is a mesh mapping plus a `Show()` from the override, like the doors above.
- **Mind the collision.** The example shows and hides its wing and rear kit rather than swapping meshes, because a mesh with collision swapped onto a moving car can launch it. See [Collision](VC-ENT-Components.md#collision).
- **The bake tools can't read code.** They warn when a car has an `Override()`, and you set those components' defaults in the `.app` by hand. See [The default look](VC-Standalone.md#the-default-look).
- **It isn't in the build-time paint.** VehicleCore paints your mapped parts while the game builds the car, but `Override()` only runs with the first apply a moment later. Until then its components show what the `.app` has, so bake them there.
- **`car_check.js` can't see it either.** Its mesh and component checks cover your mappings, not paths your override builds.
- **Keep it in the car class.** VehicleCore only calls `Override()` on cars that declare one, and the context is the only way in. Don't wrap game methods from a car file, `car_check.js` fails that.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Mapping-Reference.md"><b>VehicleCore: Mapping Reference</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Color-Palettes.md"><b>VehicleCore: Color Palettes</b></a></td>
</tr></table>

<!-- page-nav:end -->
