# VehicleCore: Getting Started

VehicleCore turns a custom car into a customizable one: swappable parts, paint, wheels, interior colors, plus the shared popup, roof and air keys, air brakes and custom sound. You describe the whole car in one redscript file. Garage reads the same file to build its parts menu, so you never register anything with Garage.

**Before you start:** your car already loads in game (`.ent`, `.app`, TweakDB record).

**What players need:** VehicleCore 2.0.0+, which needs redscript, RED4ext, Codeware and TweakXL. No CET. Garage is optional for your car. Without VehicleCore your car still loads as a plain car, [Without VehicleCore](VC-Standalone.md) covers that.

---

## The files

| File | What it's for |
|------|---------|
| `r6/scripts/<YourMod>/yourcar.reds` | The car file: identity, garage categories, mesh mappings, rules, keys and sound |
| `r6/scripts/<YourMod>/yourcar_German.reds` | Optional. One file per language, see [Language files](#language-files) |
| `r6/scripts/<YourMod>/data/cloud.json`, `data/paths/*.json` | Optional. Garage camera positions and idle paths, see [Garage camera](#garage-camera) |
| `.app` | An appearance named exactly like the one you pass to `Car()` |
| `.mesh` files | Named to match the path rule below |
| `r6/tweaks/<YourMod>/yourcar.yaml` | The vehicle record |

The car file is one class: subclass `VehicleCar` and fill in `Build()`. VehicleCore finds every subclass by itself when the game starts and runs its `Build()` once. No registration call, no `ScriptableSystem`, no CET folder.

Inside that file, categories, mappings and rules only meet by id. A category called `exhaust` and a mapping on `n"exhaust"` belong together because they're spelled the same, case included. A typo doesn't fail to compile, so VehicleCore checks every id when it registers the car, and `car_check.js` checks them before you even launch. See [When something's off](#when-somethings-off).

---

## Basic: paint only

One paint color the player can change. No mesh swaps.

### 1. WolvenKit: the body component

Your `.app` appearance needs a `MeshComponent` for the painted body. Name it whatever you like (`body_paint`, `body_01`), that name goes in your car file.

The mesh needs one material appearance per color, named in lowercase: `metallic_red`, `black`, `white`. VehicleCore lowercases the color id before it sets `meshAppearance`, so `Metallic_red` looks for `metallic_red` on the mesh. [Color Palettes](VC-Color-Palettes.md) says where those appearances usually come from.

### 2. The car file

Create `r6/scripts/YourMod/yourcar.reds`:

```swift
module yourmod.yourcar

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*

@if(ModuleExists("VehicleCore.Internal"))
public class YourCar extends VehicleCar {
    public func Build() -> Void {
        this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
            .Meshes("yourmod\\cars\\your_car", "your_car")
            .Tier(n"Sport")
            .Data("YourMod");

        this.Color(n"car_paint", "Body Paint", n"paint", "Primary body color", VehiclePalette.Paint()).PaintPrice().Default(n"Metallic_red");
        this.AddAppearance(n"car_paint", [n"body_paint"]);
    }
}
```

Use your own `module` line and a class name nobody else will pick.

### The gate

Every declaration in the file sits behind `@if(ModuleExists("VehicleCore.Internal"))`, the imports too. That isn't optional. Redscript compiles every installed mod together, so one file that names a VehicleCore class while VehicleCore is missing breaks the compile for every script mod the player has. With the gate, your file just compiles out and the car loads plain.

It has to be `VehicleCore.Internal`. That module came with the `VehicleCar` format. `VehicleCore.Features` was already in 1.1.0 and `VehicleCore.Schema` was in the 2.0 test builds, so a car gated on either can compile against an older VehicleCore and fail the whole compile instead of switching itself off. [Without VehicleCore](VC-Standalone.md#the-gate-rule-redscript) has the full rule.

Anything else that only makes sense with VehicleCore can sit behind the same gate. Say your VehicleCore build uses an entity with two sets of doors on it, which only looks right when VehicleCore hides the set you didn't pick. A gated `ScriptableTweak` can point the record at that entity, and without VehicleCore it compiles out and the car keeps its plain one. [An entity only for VehicleCore](VC-Standalone.md#an-entity-only-for-vehiclecore) has the code.

### Car() and the identity calls

`Car()` comes first, then the identity calls chain off it:

| Call | What it is |
|------|-----------|
| `Car(id, name, record, appearance)` | The car's id, the name players see, its TweakDB record and the `.app` appearance it spawns with |
| `.Meshes(pathPrefix, modelPrefix)` | The mesh folder in the archive and the start of every mesh file name. Needed once anything swaps meshes |
| `.Tier(n"Sport")` | Garage's price and size class, see below |
| `.Data("YourMod")` | Your `r6/scripts` folder name. Garage looks in its `data` folder for your cameras. Leave it out if you ship none |

The rest (`Box`, `Picker`, `NoSecondaryColor`, `Doors`, `Baked`) are on [Mapping Reference](VC-Mapping-Reference.md#identity).

**The appearance** has to match an appearance name in your `.app` exactly. VehicleCore watches for spawns of that appearance, so a typo means the car spawns fine and never gets its parts. It's the most common setup mistake there is.

Two cars can share one `.ent` (a coupe and a roadster, say), each with its own `VehicleCar` class, record and base appearance. Both classes can sit in the same file. A car that gets switched to the other one's base appearance gets the other one's parts and categories. If both use the same base appearance, VehicleCore can't tell them apart by look and goes by record.

**The id** is what players' saves store their choices under, along with your category and choice ids. Don't rename any of them after release unless you enjoy bug reports about lost paint jobs. It has to be unique across every installed mod, and so does the record.

**`Tier()`** is for Garage. From lowest to highest: `Standard`, `Classic`, `Sport` and `Muscle` (same rank), `Premium`, `Exotic`, `Hyper`. It sets the labor fees and what repairs, sales and claims come to, and a garage with a tier cap turns away cars ranked above it. A misspelled tier counts as no rank at all: never turned away, Standard fees, and a warning in Garage's log. Leave `Tier()` out and Garage uses the record's `garageTier` flat if it has one, else works one out from the car's price.

### Categories

`Color()` takes the category id, its menu name, the section, a description and the color list. `PaintPrice()` prices each color by its name, see [Color Palettes](VC-Color-Palettes.md#prices) for that and the other price calls.

Sections are `n"paint"`, `n"body"`, `n"interior"`, `n"wheels"` and `n"misc"`. Garage shows those five in the player's language, always in the order body, interior, paint, wheels, misc. A section id of your own gets a button after them, labeled with the id as you wrote it, and there's room for eight sections in all. A section with nothing visible in it gets no button. Inside a section the entries are sorted by name, so the order you declare them in doesn't matter.

**Every category needs a `.Default()`**, and it has to be one of the category's choices. It's what the car wears until the player picks something, and what the garage calls stock. A category without one is a registration problem, see [When something's off](#when-somethings-off).

**A few ids mean something to Garage.** `car_paint` is the body paint Quick Service repaints, and it and `car_secpaint` get Garage's Standard, Metallic and Matte picker, see [Color Palettes](VC-Color-Palettes.md#paint-ids-garage-knows). `hood_ext`, `engine`, `trunk_ext`, `trunk_cargo` and `doors` open the car while the player browses them, and `headlight`, `taillight` and `popup` switch the high beams on, see [Complete Vehicle](Complete-Vehicle.md#parts-that-open-the-car).

### Keep Build() plain

Write `Build()` as plain `this.` calls with literal arguments, and chain the identity calls off `Car()` like above. It compiles either way, but `car_check.js` and the bake tools read your file as text without compiling it. They follow builder calls, not variables, loops or helper functions, and a separate `this.Meshes(...)` line reads as an unknown call.

---

## Intermediate: swappable parts

For parts with different shapes (hoods, bumpers), use `AddPart`. It swaps the mesh file.

### Mesh path convention

```
{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
```

The letter comes from the choice id: VehicleCore strips `Option` and lowercases the rest. `OptionA` is `a`, `OptionB` is `b`, and `OptionNone` hides the component instead of loading anything. That's why part choices are named `OptionA`, `OptionB`... `OptionNone`. A choice called `stock` maps to `stock` as its letter, which you don't have.

With `.Meshes("sdh0\\nissan\\s30", "s30")` and `meshBase = "hood_00"`:

| Choice | Mesh loaded |
|--------|------------|
| `OptionA` | `sdh0\nissan\s30\mesh\s30_hood_00_a.mesh` |
| `OptionB` | `sdh0\nissan\s30\mesh\s30_hood_00_b.mesh` |
| `OptionNone` | component hidden |

Only one variant has to be in your `.app` (normally the default). VehicleCore loads the other letters from the archive at runtime. When several choices should share one file, `Letters()` says so, see [Overrides](VC-Overrides.md#letters).

### The category and the mapping

Parts use `Part()`, then one `Choice()` per option: id, name, description, price. Then `AddPart(component, category, meshBase)`:

```swift
this.Part(n"hood", "Hood", n"body", "Hood design and venting configuration")
    .Choice(n"OptionA", "Stock", "Factory hood", 0)
    .Choice(n"OptionB", "Sport Hood", "Vented performance hood", 3200)
    .Choice(n"OptionC", "Carbon Hood", "Carbon fiber hood", 5500)
    .Default(n"OptionA");

this.AddPart(n"hood_01", n"hood", "hood_00");
//           component  category meshBase
```

### OptionNone

`OptionNone` hides the component. Use it for anything that can come off:

```swift
this.Part(n"rear_wing", "Rear Wing", n"body", "Rear wing spoiler")
    .Choice(n"OptionNone", "None", "No wing", 0)
    .Choice(n"OptionA", "Sport Wing", "Low-profile spoiler", 2500)
    .Choice(n"OptionB", "Race Wing", "High-downforce wing", 4000)
    .Default(n"OptionNone");

this.AddPart(n"wing_mesh", n"rear_wing", "wing_00");
```

Don't pass `"none"` as a meshBase. That makes VehicleCore look for `your_car_none_a.mesh`, which you don't have.

---

## Shadows, painted parts, wheels

Every call below is on [Mapping Reference](VC-Mapping-Reference.md) with its full argument list.

### Shadow meshes

Big body parts usually need a shadow mesh that matches the variant. `AddPartWithShadow` swaps both together. Shadows live in a `shadow` folder:

```
{pathPrefix}\shadow\{modelPrefix}_{shadowMesh}_{letter}.mesh
```

```swift
this.AddPartWithShadow(n"bumper_front", n"bumper_front_shadow", n"bumper_front", "bumper_f_00", "bumper_f_shadow");
//                     mesh component   shadow component        category         mesh base     shadow base
```

If one shadow file covers every option, use `AddFixedShadow` instead. `AddShadow` with a single file logs a missing mesh for every other letter.

### Painted parts

A painted part swaps the mesh by one category and takes its color from another:

```swift
this.AddPaintedPart(n"bumper_front_painted", n"bumper_front", "bumper_paint_00", n"car_paint");
//                  component                 shape category   mesh base          color category
```

Painted piece, unpainted piece and shadow in one call:

```swift
this.AddPaintedPartWithShadow(n"bumper_paint", n"bumper_struct", n"bumper_shadow", n"bumper_front",
    "bumper_paint_00", "bumper_struct_00", "bumper_shadow_00", n"car_paint");
```

The color category can be any category, not just paint. That's how a livery layer works, and how one category can drive another's look.

### Wheels

```swift
this.AddWheelPair(n"wheel_face_fl", n"wheel_face_fr", n"wheel_rim_fl", n"wheel_rim_fr",
    n"front_wheel", "wheel_f_face", "wheel_f_rim", n"wheel_f_color", n"wheel_rim_color");
```

Faces and rims both swap on `front_wheel`, faces take `wheel_f_color` and rims take `wheel_rim_color`.

Four corners, front and rear meshes (tires, say):

```swift
this.AddQuad(n"tire_fl", n"tire_fr", n"tire_bl", n"tire_br", n"tirelettering", "tire_f_00", "tire_r_00");
```

### Color-only components

When the mesh never changes, only the material, list every component on the category:

```swift
this.AddAppearance(n"car_paint", [n"door_fl_paint", n"door_fr_paint", n"hood_paint"]);
this.AddAppearance(n"seat_color", [n"seat_fl", n"seat_fr"]);
this.AddAppearance(n"brake_color", [n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br"]);
```

Any number of components can share a category. They all update together.

### Show/hide parts

No mesh swap, no color, just on or off. The mesh is whatever the `.app` already has:

```swift
this.AddVisiblePart(n"antenna_01", n"antenna");
// OptionNone hides it, any other choice shows it
```

It can take its color from another category with `AddAppearance`. Don't give it a mesh swap on another category though: every mesh a mapping loads shows the component again. [Mapping Reference](VC-Mapping-Reference.md#summary) has the details.

### Door animation timing

```swift
this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
    .Doors(0.97, 0.9, 1.5, 1.5, 0.7, 0.6, 0.2);
//         hood open/close, trunk open/close, window open/close, window fast (seconds)
```

VehicleCore times the hood, trunk and window animations on every VehicleCore car, everywhere, not just in a garage. Leave `Doors()` out and they run at 0.97, 0.9, 0.97, 0.9, 0.7, 0.6 and 0.2. Other doors keep the game's own timing.

---

## Bonus features

### Livery

A sticker or decal layer over the paint. Each painted body part that takes a livery gets a parallel `_st` component, painted by a `livery` category:

```swift
this.Part(n"livery", "Livery", n"body", "Apply racing liveries and decals to the body")
    .Choice(n"OptionNone", "None", "Clean painted body", 0)
    .Choice(n"OptionA", "Livery A", "Racing livery", 2500)
    .Consumable()
    .Default(n"OptionNone");

this.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery");
```

Livery can be color-based (one design in several colors, `Color()`), design-based (several graphics, `Part()`) or decals that just show and hide. [Color Palettes](VC-Color-Palettes.md#livery) has all three.

### What players keep: Consumable and Reusable

When a player buys something, Garage either keeps it as an owned part (switching back to it later only costs the labor) or treats it as used up (they pay for it again next time).

- **Colors are used up by default.** Paint is bought every time. Mark a color `.Reusable()` when it's a setting rather than material, like an LED color or tire lettering.
- **Parts are kept by default.** Mark a part `.Consumable()` when it goes on like paint does, like a livery, a decal or a wrap.

```swift
this.Color(n"wheel_f_color", "Turbofan LED (Front)", n"wheels", "LED ring color", [n"led_off", n"white", n"red"])
    .Price(100)
    .Label(n"led_off", "Off", "#2A2A2A")
    .Reusable()
    .Default(n"led_off");
```

That's cut down from the Quadra Turbo-Z's wheel LEDs. `car_check.js` warns when a livery or decal isn't `Consumable()`, or a light color isn't `Reusable()`.

### Constraints

Constraints stop parts that can't physically go together. Garage checks them live while the player browses, so the preview, the warning icons, the *CART UPDATE REQUIRED* popup and the cart all agree.

```swift
// wide_fender B or C: rear_bumper can't be A or B, forces it to None
this.When(n"wide_fender", "B-C").Block(n"rear_bumper", "A-B", n"OptionNone");
// rear_bumper A or B: wide_fender can't be B or C, forces it back to A
this.When(n"rear_bumper", "A-B").Block(n"wide_fender", "B-C", n"OptionA");
```

Read each line as: "when this category is on one of these choices, the `Block` category can't be any of those. If it is, switch it to the last one."

Choices are written as letters: `"A"`, a range like `"A-C"`, `"None"`, or a list like `"A-C,E,None"`. `"B-D"` means `OptionB`, `OptionC`, `OptionD`. Chain more than one `Block()` when a pick pushes several parts around:

```swift
this.When(n"bumper_front", "A")
    .Block(n"headlight_left", "D-H", n"OptionA")
    .Block(n"headlight_right", "D-H", n"OptionA");
```

Anything that isn't a letter, a range or `None` is taken as a choice id as written, so colors work the same way. Say your wheels have their own LED colors that only fit wheels E and up:

```swift
// Wheels A-D can't take the LED colors, they fall back to cc_off
this.When(n"front_wheel", "A-D").Block(n"wheel_f_color", "LED_Blue,LED_Red", n"cc_off");
```

Pick an LED color while a stock wheel's on and the wheel moves out of the way instead, same as with parts.

Every category and choice a rule names gets checked at registration. A choice the category doesn't offer would never match, so the rule would silently never fire.

**Do I need the second rule?** Not always. One rule already covers both ends of a clash. With only the first rule, a player who picks rear bumper A while the wide fender is on still ends up with a valid car: the fender moves out of the way on its own. It lands on its default, or on the first choice that isn't blocked if the default is.

Write the second rule when:

- **You care where it lands.** Above, the second rule sends the fender back to A instead of wherever the default happens to be.
- **It's a different fact.** "Trunk D needs headlight F" and "headlight F needs trunk D" aren't the same rule. Picking headlight F with only the first rule does nothing to the trunk. The F40 has both for that reason.

A forced change can set off other rules in turn. Garage follows that chain ten steps deep, and if it's still going it stops there and logs `constraints on <car id> may be circular` in Garage's log. Rules that keep pushing the same parts around can hit that.

[Complete Vehicle](Complete-Vehicle.md) and [Advanced Vehicle](Example-Advanced-Vehicle.md) have real ones.

#### What the player sees

The garage checks each pick against the car they'd drive away with: what's installed, plus what's in the cart. Say rim size is tied to tire lettering:

1. Pick small front rim B. The rear rim and the tires have to go small too, so the preview shows them changing and they go in the cart along with the front.
2. Change your mind and pick big rim H. The rear and the tires don't need to be small any more, so they go back to what's installed.
3. Back out instead, and the car goes back to what's in the cart (front B, rear B, small tires).

A few things fall out of this:

- The warning icon only shows on picks that would change something besides themselves. A rim that's already in the cart with everything it needs doesn't warn.
- Taking a forced part out of the cart takes out the pick that forced it, and everything else that pick forced. Taking out just the forced rear rim would leave the front on tires that don't fit.
- When a rule forces a part that shares a [group](#virtual-groups) with your pick (the other wheel under "Wheels (All)", say), it gets the same choice you picked if it has it and that doesn't break another rule. Otherwise it falls back to the rule's own choice. If no rule touches the other wheel it stays put, so different front and rear rims of the same size still work.

### Garage camera

Slots tell Garage where to put the camera when the player opens a category. Each slot is a named position in your car's point cloud, and lists the categories (or groups) that use it:

```swift
this.Slot(n"paint_body", "Body", [n"car_paint", n"car_secpaint", n"livery"]);
this.Slot(n"bumper_front", "Front Bumper", [n"bumper_front", n"splitter_front"]);
this.Slot(n"hood", "Hood", [n"hood"]);
this.Slot(n"wheel_front", "Front Wheel", [n"front_wheel", n"wheel_f_color"]);
```

To send one category somewhere other than its slot, name the point directly:

```swift
this.Camera(n"wheelcover_f", n"front_wheel");
```

Garage tries a `Camera()` line first, then the slot that lists the category. A category no slot lists goes to the point named like the category, if your cloud has one. If your cloud has no point by the slot's name, it tries a few related ones (a missing `headlight_l` falls back to `headlight`, then `bumper_front`) and ends on `default`. Those fallbacks only know the usual slot ids, the ones SDH0 cars use, so stick to those where they fit.

The positions themselves live in your mod, in the folder you named with `Data()`:

```
r6/scripts/YourMod/data/cloud.json        the point cloud, one point per slot id
r6/scripts/YourMod/data/paths/*.json      idle camera paths, one file per path
```

Both use XUtils' v3 file format. Point names in `cloud.json` are your slot ids. Car paths are placed around the car's cloud, so ship `cloud.json` with them. Without your own paths the garage plays its own. A player who captures their own camera for your car gets theirs, not yours.

Capture them with GarageLocationCreator: [Point Cloud mode](GLC-Point-Cloud.md) for the positions, [Paths mode](GLC-Paths.md) with Vehicle scope for the paths, then **Pack for Release** to get the `data` folder for your mod, see [For car authors](GLC-Guide.md#for-car-authors). [Advanced Vehicle](Example-Advanced-Vehicle.md#camera-data) has the rest.

### Car size

Garage measures your car for framing and for garages with size limits. If the measurement is off (a wing that sticks out, a body kit that doesn't count), set it yourself:

```swift
this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
    .Tier(n"Sport")
    .Data("YourMod")
    .Box(1.011, 2.57, 0.745, new Vector3(0.0, 0.0, 0.3944));
```

Half width, half length, half height, then the box center's offset from the car's origin, in meters.

### Virtual groups

A virtual group is one menu entry that sets several categories at once ("Rims (All)" sets front and rear rim color).

You get some for free:

- `wheel_all` ("Wheels (All)") targets `front_wheel` and `rear_wheel`.
- `wheel_all_color` ("Rims (All)") targets `wheel_f_color` and `wheel_b_color`.
- Color categories in the same section with identical color lists get grouped automatically, e.g. seat and trim colors both using `VehiclePalette.Seat()` in `interior` become "Interior (All)". The `paint` and `wheels` sections are left out of this.

> **Watch out:** the two wheel groups switch on whenever your car has both categories, whatever they actually are. If `wheel_f_color` / `wheel_b_color` aren't rim colors on your car, or front option B isn't the same design as rear option B ("Wheels (All)" lists the front names), replace the group or drop it. If you replace it, keep the same id so the camera still finds the `wheel_all` position.

Add your own with `Group()`: id, menu name, section, `VehicleCategoryType.Part` or `.Color`, the categories it sets, and the one whose choices the picker shows.

```swift
this.Group(n"mirrors_all", "Mirrors (Both)", n"body", VehicleCategoryType.Part, [n"mirror_left", n"mirror_right"], n"mirror_left");
```

A group with the same id as a built-in one replaces it. A group whose categories aren't all on the car is skipped. A group's price is its categories' prices added up, and a pick only counts as owned when every one of them already has it.

A group can set a category to its source's choices, so those count as the category's own when VehicleCore checks defaults and rules. The Quadra's LED categories default to `cc_off`, which only its hidden rim paint list offers, through its own "Rims Paint" group.

Switch one off, or drop every built-in and automatic group and keep only yours:

```swift
this.DropGroup(n"wheel_all_color");  // no "Rims (All)" on this car
this.NoAutoGroups();
```

### Hidden categories

`.Hidden()` keeps a category out of the garage menu. VehicleCore still saves and applies it, and groups and constraints still set it. Handy for a color you only want offered through a group, or a part only your rules should touch:

```swift
this.Color(n"wheel_f_color", "Front Rim", n"paint", "Front wheel rim face color", VehiclePalette.Wheel()).Hidden().Default(n"Silver");
this.Color(n"wheel_b_color", "Rear Rim", n"paint", "Rear wheel rim face color", VehiclePalette.Wheel()).Hidden().Default(n"Silver");
```

Now the player only sees "Rims (All)". It goes anywhere in the chain, before or after the choices and prices. A hidden category still needs its `Default()`.

### Language files

The text in your car file is English, and it's also the fallback. Each language is one Codeware file next to the car file, named after the language (`yourcar_German.reds`, `yourcar_Korean.reds`) and gated the same way:

```swift
module yourmod.yourcar

@if(ModuleExists("VehicleCore.Internal"))
import Codeware.Localization.*

@if(ModuleExists("VehicleCore.Internal"))
public class YourCarGermanProvider extends ModLocalizationProvider {
    public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
        return Equals(language, n"de-de") ? new YourCarGerman() : null;
    }

    public func GetFallback() -> CName {
        return n"en-us";
    }
}

@if(ModuleExists("VehicleCore.Internal"))
public class YourCarGerman extends ModLocalizationPackage {
    protected func DefineTexts() -> Void {
        this.Text("VehicleCore-your_car-wheel_f_color-Name", "Turbofan-LED (vorne)");
        this.Text("VehicleCore-your_car-wheel_f_color-Desc", "LED-Ringfarbe");
        this.Text("VehicleCore-your_car-wheel_f_color-led_off-Name", "Aus");
    }
}
```

A new language is a copy with the class names, the code and the text changed, so someone else's translation can ship as a loose file in its own folder the same way. Don't write an English package: the car file already is your English, and with no English package around, a translation can't get buried under one. Each package only needs the bits you're translating. Languages use the game's names: `de-de`, `fr-fr`, `pl-pl`. Korean is `kr-kr`, not `ko-kr`. [Translating](Translating.md#language-codes) has the full list, and how someone else can translate your car in a mod of their own.

The keys:

| Key | Translates |
|-----|-----------|
| `VehicleCore-<car>-Name` | The car's name |
| `VehicleCore-<car>-<category>-Name` / `-Desc` | A category's name and description |
| `VehicleCore-<car>-<category>-<choice>-Name` / `-Desc` | One choice |
| `VehicleCore-<car>-Slot-<slot>` | A camera slot's name |
| `VehicleCore-<car>-Group-<group>` | One of your groups |

`<car>` is the id from `Car()`, `<category>` and `<choice>` are ids exactly as written in the car file.

When the garage needs a choice's name, it checks in this order:

1. Your translation for the game's current language
2. VehicleCore's shared translation of your English, when it has one
3. The name in your car file (the `Choice()` name, or a color's `Label()`)
4. VehicleCore's shared color names
5. The raw id

Step 2 matches your English exactly. Call a category "Front Bumper" and it's German and Korean without a language file, "Bumper Front" isn't. Categories, choices, descriptions, groups and camera slots all go through it. `node tools/text_check.js --list <your mod folder>` in the VehicleCore repository lists what the shared text doesn't cover yet.

So name things the way the shared list does: position first ("Front Bumper", "Left Mirror", "Front Rim"), singular, Title Case, parentheses only for a second one of the same thing ("Body (Secondary)"). An empty slot is "None", the factory part is "Stock" and an on/off part is "Installed". The category name already says what the part is.

A choice with no description of its own shows its category's description.

### Rules and overrides

Several choices sharing one mesh, a part that follows another category, popups that pose with a headlight option: those are one-line rules, `Letters()` and `Pose()`. For the rare thing they can't say, a car can override `Override(ctx)`. See [Overrides](VC-Overrides.md).

### Controls and sound

- Popups, roofs, air and air brakes are one line each in `Build()`. Anything else is a small feature class in the same file. See [Features](VC-Features.md).
- Custom horn, door and gear sounds: one `Sound()` line, see [Sound](VC-Sound.md).

---

## When something's off

When the game starts, VehicleCore builds every car and checks it. Anything wrong goes in the log and in the car's status:

- no `Car()`, an empty id, or an id or record another car already uses (the first one wins, the other is ignored)
- no appearance in `Car()`, or mesh mappings with no `Meshes()`
- a category declared twice, with no `Default()`, or defaulting to a choice it doesn't offer
- a mapping, `Letters()`, `Pose()`, `When()` or `Block()` naming a category the car doesn't have, or a choice that category doesn't offer
- a `Sound()` source that isn't a vanilla profile

Most of these come down to one id spelled two ways. At the first player spawn VehicleCore also checks the record is in TweakDB. A car with any of these gets one on-screen line per session, about 10 seconds after the player spawns: *VehicleCore: Your Car won't work right. VehicleCore's Dump or the CET log says why.* A 1.x car still installed gets named in the same line, asking for a 2.0 update.

Missing mesh files and components show up once a car actually spawns. Those are logged once per car per session and kept in its status, but they don't get the on-screen line.

To see it all, run this in the CET console:

```lua
Game["VehicleCore.VehicleCoreBridge::Dump;"]()
```

It writes every car, its problems, missing meshes and components, and the cars it's tracking in the world to the log, and returns the same text. VehicleCore logs through CET, so its lines land in CET's `gamelog.log` (in the `cyber_engine_tweaks` folder), never in `r6/logs`. No CET, no log, which is why broken cars also get the on-screen line.

Better still, catch it before you launch. From the VehicleCore repository:

```
node tools/car_check.js <your mod folder>
```

It runs the same checks offline, plus the gate, the yaml, the sound fields, slots that list a category or group you don't have, and whether every mesh and component your file can ask for is actually in your archive. [Checking your car](VC-Standalone.md#checking-your-car) lists every rule, and [Troubleshooting](Troubleshooting.md#reading-vehiclecores-messages-mod-authors) explains each message.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="README.md"><b>Home</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-ENT-Components.md"><b>VehicleCore: Components</b></a></td>
</tr></table>

<!-- page-nav:end -->
