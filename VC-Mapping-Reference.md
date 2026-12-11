# VehicleCore: Mapping Reference

Every call you can make in a car's `Build()`, grouped the way a car file usually reads. All of them are methods on `VehicleCar`, so you call them on `this`. The walkthrough is [Getting Started](VC-Getting-Started.md), this is the list.

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class YourCar extends VehicleCar {
    public func Build() -> Void {
        this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
            .Meshes("yourmod\\cars\\your_car", "your_car");
        // categories, mappings, rules, features, sound
    }
}
```

---

## Identity

`Car()` comes first. The rest chain off it and each returns the car again.

| Call | What it does |
|------|-------------|
| `Car(id, name, record, appearance)` | Required, first. `id` is the car's unique id (`CName`), `name` the name players see, `record` its TweakDB record (`t"Vehicle.your_car_base"`), `appearance` the `.app` appearance VehicleCore watches spawns of |
| `.Meshes(pathPrefix, modelPrefix)` | The mesh folder in the archive (`"sdh0\\bmw\\m4_cs"`, with `\\`) and the start of every mesh file name (`"bmw_m4_cs"`). Needed once any mapping swaps a mesh |
| `.Tier(n"Sport")` | Garage's tier: `Standard`, `Classic`, `Sport`, `Muscle`, `Premium`, `Exotic`, `Hyper` |
| `.Data("YourMod")` | The `r6/scripts` folder holding `data/cloud.json` and `data/paths/*.json` for Garage's cameras |
| `.Box(halfWidth, halfDepth, halfHeight, offset)` | Replaces Garage's measured size, unless Garage's own box list already has the car. Half extents in meters, and the box center's offset from the car's origin as a `Vector3` |
| `.Picker(path)` | Your own inkwidget for the game's color picker (the one opened from inside the car). Unset, VehicleCore uses `<pathPrefix>\colorpicker\vehicle_visual_customization.inkwidget` if your archive has it, else the vanilla picker |
| `.NoSecondaryColor()` | That picker skips its secondary color mode. Garage still paints a `car_secpaint` category if you have one |
| `.Doors(hoodOpen, hoodClose, trunkOpen, trunkClose, windowOpen, windowClose, windowFast)` | Animation times in seconds. Unset: 0.97, 0.9, 0.97, 0.9, 0.7, 0.6, 0.2 |
| `.Baked()` | Your `.app` already looks like the defaults, so a fresh spawn skips those mappings. See [The default look](VC-Standalone.md#the-default-look) |

`Doors()` covers your car's hood and trunk opening and closing, and every window. Other doors keep the game's timing.

---

## Categories

Each category is one row in the garage. `Part()` and `Color()` return the category, and everything below chains off it.

| Call | What it does |
|------|-------------|
| `Part(id, name, section, description)` | A category with its own choices |
| `Color(id, name, section, description, colors)` | A color category. `colors` is a list of color ids, each one also the mesh appearance name (lowercased). The palettes are on [Color Palettes](VC-Color-Palettes.md) |
| `.Choice(id, name, description, price)` | One option. Part choices are `n"OptionA"`, `n"OptionB"`... `n"OptionNone"` |
| `.Default(id)` | Required on every category. What the car wears until the player picks something, and what the garage calls stock |
| `.Price(price)` | The same price for every choice so far |
| `.PaintPrice()` | Prices each color by its name, see [Prices](VC-Color-Palettes.md#prices) |
| `.PriceOf(id, price)` | One choice. Put it after `Price()` or `PaintPrice()`, those reprice everything |
| `.Label(id, name, opt swatch)` | Names a color the shared palette doesn't know, with an optional `"#RRGGBB"` swatch |
| `.Hidden()` | No button in the garage. Still saved and applied, groups and constraints still set it |
| `.Consumable()` | A part that's used up when it goes on (a livery, a decal), so Garage charges for it every time |
| `.Reusable()` | A color that's a setting rather than material (LED color, tire lettering), so Garage keeps it once bought |

Colors are consumable unless marked `Reusable()`. Parts are kept unless marked `Consumable()`.

Sections are `n"paint"`, `n"body"`, `n"interior"`, `n"wheels"` and `n"misc"`. Garage names those five in the player's language, and shows any other section id as written.

---

## Garage

| Call | What it does |
|------|-------------|
| `Slot(id, name, maps)` | A camera position for the parts view. `id` is the point's name in your `cloud.json`, `maps` the categories or groups that fly to it |
| `Camera(category, point)` | Sends one category's camera to a point other than its slot's |
| `When(category, choices)` | Starts a constraint. Returns it, so `.Block()` chains on |
| `.Block(category, choices, fallback)` | While the `When` category is on one of its choices, these choices are off and the category falls back to `fallback` |
| `Group(id, name, section, type, targets, source)` | One picker that sets several categories. `type` is `VehicleCategoryType.Part` or `.Color`, `source` is the category whose choices and current value it shows |
| `DropGroup(id)` | Removes a group, built-in, automatic or your own |
| `NoAutoGroups()` | Only the groups you add with `Group()` |

`choices` in `When()`, `Block()`, `Letters()` and `Pose()` is text: a letter (`"A"`), a range (`"A-C"`), `"None"`, a choice id as written (`"Metallic_red"`, `"cc_off"`), or a list of those (`"A-C,E,None"`). The choice letters are capitals. `"a"` or `"a-c"` reads as a choice id with that name, which the registration check then flags. Details on [Constraints](VC-Getting-Started.md#constraints) and [Virtual groups](VC-Getting-Started.md#virtual-groups).

---

## Meshes

Each call maps one or more components to a category. Every one returns the mappings it made, so `.Letters()` can go on the end (see [Overrides](VC-Overrides.md#letters)).

### AddPart

Swaps the mesh by the category's letter. `OptionNone` hides the component.

```swift
this.AddPart(comp: CName, category: CName, meshBase: String)
```

Path: `{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh`

### AddShadow

`AddPart`, but from the `shadow` folder. One shadow file per option.

```swift
this.AddShadow(comp: CName, category: CName, meshBase: String)
```

Path: `{pathPrefix}\shadow\{modelPrefix}_{meshBase}_{letter}.mesh`

### AddFixedShadow

One shadow for every option. No letter in the file name, never hidden.

```swift
this.AddFixedShadow(comp: CName, category: CName, meshBase: String)
```

Path: `{pathPrefix}\shadow\{modelPrefix}_{meshBase}.mesh`

Use this when you have a single shadow file. `AddShadow` with one file logs a missing mesh for every other option.

### AddPartWithShadow

A part and its shadow, swapping together.

```swift
this.AddPartWithShadow(comp: CName, shadowComp: CName, category: CName, meshBase: String, shadowMesh: String)
```

### AddPaintedPart

Swaps the mesh by `category` and sets `meshAppearance` from `colorCategory`'s choice.

```swift
this.AddPaintedPart(comp: CName, category: CName, meshBase: String, colorCategory: CName)
```

`colorCategory` can be any category. A livery `Part()` works here as well as a paint `Color()`.

### AddPaintedPartWithShadow

Painted piece, structural piece and shadow on one category. Only the painted piece takes the color.

```swift
this.AddPaintedPartWithShadow(paintComp: CName, partComp: CName, shadowComp: CName, category: CName,
    paintMesh: String, partMesh: String, shadowMesh: String, colorCategory: CName)
```

### AddAppearance

Color only, no mesh swap. The category's choice, lowercased, becomes each component's `meshAppearance`.

```swift
this.AddAppearance(category: CName, comps: array<CName>)
```

```swift
this.AddAppearance(n"window_tint", [n"window_f", n"window_b", n"window_fl_a", n"window_fr_a"]);
```

It works on a `Part()` as well, the appearance is then `optiona`, `optionb`... That's how SDH0 cars put the livery on sticker pieces that never change shape:

```swift
this.AddAppearance(n"livery", [n"bumper_f_st", n"door_fl_st", n"door_fr_st"]);
```

### AddVisiblePart

Show or hide, nothing else. The mesh is whatever the `.app` has. `OptionNone` hides it, any other choice shows it.

```swift
this.AddVisiblePart(comp: CName, category: CName)
```

### AddWheelPair

Left and right face plus left and right rim, all swapping on one category. Faces take `faceColor`, rims take `rimColor`.

```swift
this.AddWheelPair(faceL: CName, faceR: CName, rimL: CName, rimR: CName, category: CName,
    faceMesh: String, rimMesh: String, faceColor: CName, rimColor: CName)
```

### AddQuad

FL, FR, BL, BR on one category. The front pair uses `frontMesh`, the rear pair `rearMesh`.

```swift
this.AddQuad(fl: CName, fr: CName, bl: CName, br: CName, category: CName, frontMesh: String, rearMesh: String)
```

### Summary

| Call | Mesh swap | Color | Folder |
|--------|-----------|------------|--------|
| `AddPart` | Yes | No | mesh |
| `AddShadow` | Yes | No | shadow |
| `AddFixedShadow` | One fixed file | No | shadow |
| `AddPartWithShadow` | Yes | No | mesh + shadow |
| `AddPaintedPart` | Yes | Yes | mesh |
| `AddPaintedPartWithShadow` | Yes | Painted piece only | mesh + shadow |
| `AddAppearance` | No | Yes | |
| `AddVisiblePart` | No | No | |
| `AddWheelPair` | Yes | Yes (face and rim separately) | mesh |
| `AddQuad` | Yes | No | mesh |

A component can take its mesh from one mapping and its color from another, like an `AddPart` plus an `AddAppearance`. Two mappings that both set its mesh, or both its color, fight. A full apply runs them in the order you wrote them and the last one wins, but a garage preview only reruns the mappings of the category that changed, so the other one can win for a while.

Showing and hiding counts as part of the mesh. Every mapping that loads a mesh also shows the component, so an `AddVisiblePart` on one category and an `AddPart` on another fight too. `AddAppearance` never touches visibility, so a show/hide part can take its color that way. Like a body decal that's on or off with the livery but takes the body color:

```swift
this.AddAppearance(n"car_paint", [n"hood_a", n"bumper_f_01", n"body_decal"]);  // color from the paint
this.AddVisiblePart(n"body_decal", n"livery");                                 // on or off with the livery
```

When a component has to hide on something a mesh mapping can't see, hide it in [Override(ctx)](VC-Overrides.md#overridectx), which runs after the mappings.

### Mesh path formula

```
Part:         {pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
Shadow:       {pathPrefix}\shadow\{modelPrefix}_{meshBase}_{letter}.mesh
Fixed shadow: {pathPrefix}\shadow\{modelPrefix}_{meshBase}.mesh
```

The letter is the choice id with `Option` stripped and the rest lowercased: `OptionA` is `a`, `OptionB` is `b`. `OptionNone` hides the component and builds no path. `Letters()` changes which letter a choice loads.

A file that isn't in the archive gets logged as `mesh not found, <path>` once per car per session, and the component keeps the mesh it had. `car_check.js` checks every path any choice can load against your archive before you ship.

---

## Rules

| Call | What it does |
|------|-------------|
| `.Letters(map)` | On any mesh call: which letter each choice loads, like `"A-E:a; *:b"` |
| `Pose(category, choices, slots, onDuration, offDuration)` | Animation slots that sit open while the category is on one of the choices |
| `Override(ctx)` | Not a call: a method you override for anything the rules can't say |

All three are on [Overrides](VC-Overrides.md).

---

## Features and sound

| Call | What it does |
|------|-------------|
| `AddToggle(binding, slot, onDuration, offDuration)` | An animated slot on a shared key (`n"popup"`, `n"roof"`, `n"air"` or your own). Returns the toggle for `.Fast()`, `.States()`, `.FollowHeadlights()` |
| `SetAirBrake(brakeSlot, leftFlapSlot, rightFlapSlot)` | An air brake. Returns it so you can tune speeds and states |
| `AddFeature(feature)` | Your own `VehicleFeature` |
| `Sound(source, opt trafficSource)` | A copy of a vanilla sound profile. Chain `.Horn()`, `.Ignition()`, `.Gears()`, `.Doors()`, `.Hood()`, `.Trunk()` |

Details on [Features](VC-Features.md) and [Sound](VC-Sound.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-ENT-Components.md"><b>VehicleCore: Components</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Overrides.md"><b>VehicleCore: Overrides</b></a></td>
</tr></table>

<!-- page-nav:end -->
