# VehicleCore - Getting Started

**Prerequisites:** Your vehicle mod loads in-game (custom `.ent`, `.app`, TweakDB record). VehicleCore and GarageCore are installed.

---

## Basic - Paint Only

A single paint color the player can change. No mesh swaps, no extra files.

### 1. WolvenKit: add a body paint component

Make sure the body mesh component in your `.app` appearance is a `MeshComponent`. Name it anything - `body_paint`, `body_01`, etc. The name you pick here is what you reference in code.

The mesh needs a material appearance for each color you plan to support, named in lowercase: `metallic_red`, `black`, `white`, etc. VehicleCore lowercases every color name before calling `LoadAppearance()`.

### 2. Redscript: register the config

Create a `.reds` file in `r6/scripts/YourMod/`:

```swift
module YourMod

import VehicleCore.*

public static func YourCar_CreateConfig() -> ref<VehicleMeshConfig> {
    let config = new VehicleMeshConfig();
    config.vehicleId      = n"your_car";
    config.recordId       = t"Vehicle.your_car_base";
    config.pathPrefix     = "yourmod\\cars\\your_car";
    config.modelPrefix    = "your_car";
    config.baseAppearance = n"your_car_base";  // must match an appearance name in your .app

    // Crystal Coat widget path - leave empty for the default system picker
    config.colorPickerPath = "yourmod\\cars\\your_car\\colorpicker\\vehicle_visual_customization.inkwidget";

    // Set true if this vehicle has no car_secpaint subcategory
    config.skipSecondaryColor = false;

    config.AddAppearance(n"body_paint", n"car_paint", n"paint");
    config.SetDefault(n"car_paint", n"Metallic_red");

    return config;
}

public class YourCarRegistrar extends VehicleRegistrar {
    public func CreateConfig() -> ref<VehicleMeshConfig> {
        return YourCar_CreateConfig();
    }
}
```

**Required config fields:**

| Field | Description |
|-------|-----------|
| `vehicleId` | Unique vehicle ID. Lowercase letters, numbers, underscores only. |
| `recordId` | TweakDB record (e.g. `t"Vehicle.your_car_base"`). Must be valid for entity tracking. |
| `pathPrefix` | Path to your mesh folder in the archive. Use `\\` as separator. |
| `modelPrefix` | Prefix prepended to every mesh filename VehicleCore constructs. |
| `baseAppearance` | Must exactly match an appearance name in your `.app` file. |
| `colorPickerPath` | Path to your color picker inkwidget. Leave empty for the default. |
| `skipSecondaryColor` | Set `true` if your vehicle has no secondary paint subcategory. |

**Registrar class names must be globally unique.** Two mods with the same class name will conflict. `YourCarRegistrar` is fine. `VehicleRegistrar` is not (that's the base class).

### 3. Lua: define the category

Create `init.lua` in `bin/x64/plugins/cyber_engine_tweaks/mods/YourMod/`:

```lua
local vehicleConfig = {
  id            = "your_car",               -- must match vehicleId in Redscript
  displayName   = "My Car",
  vehicleRecord = "Vehicle.your_car_base",  -- must match recordId in Redscript
  tier          = "Sport",                  -- garage tier filter (Sport/Hyper/Exotic/Classic/Premium/Muscle)
  categories    = {},
}

registerForEvent("onInit", function()
  local VehicleCore = GetMod("VehicleCore")
  if not VehicleCore then
    print("[YourMod] VehicleCore not found")
    return
  end

  local C        = VehicleCore.Helpers.C
  local Palettes = VehicleCore.Palettes

  vehicleConfig.categories.car_paint = C(
    "Body Paint",          -- display name in UI
    "paint",               -- section tab
    "Primary body color",  -- description
    Palettes.PAINT_COLORS,
    VehicleCore.Helpers.paintPrice
  )

  VehicleCore.RegisterAndInit(vehicleConfig)
end)
```

**`tier` values:** `"Classic"`, `"Sport"`, `"Muscle"`, `"Premium"`, `"Exotic"`, `"Hyper"`, lowest to highest. The tier scales service fees, and a garage with a tier cap turns away cars ranked above it. Garages with no cap accept all values.

### How IDs connect

```
Lua: categories.car_paint  <-->  Redscript: n"car_paint"
Lua: id = "your_car"       <-->  Redscript: n"your_car"
Lua: vehicleRecord = "..."  <-->  Redscript: t"..."
```

All names are case-sensitive.

---

## Intermediate - Swappable Parts

For physically different variants (different hood shapes, bumpers), use `AddPart`. This swaps the actual mesh file.

### How mesh paths are constructed

Mesh files must follow this naming convention:

```
{vehicleName}_{partName}_{letter}.mesh
```

- `vehicleName` = your `modelPrefix` (e.g. `s30`)
- `partName` = the `meshBase` string you pass to `AddPart` (e.g. `hood_00`)
- `letter` = choice letter (`a`, `b`, `c`, ...)

VehicleCore constructs the full archive path as:

```
{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
```

`OptionA` = `a`, `OptionB` = `b`, `OptionNone` = component hidden. Only the `_a` file needs to be registered in your `.app`. VehicleCore loads the other letters at runtime.

Example with `pathPrefix = "sdh0\\nissan\\s30"` and `modelPrefix = "s30"`:

| Choice | Mesh loaded |
|--------|------------|
| `OptionA` | `sdh0\nissan\s30\mesh\s30_hood_00_a.mesh` |
| `OptionB` | `sdh0\nissan\s30\mesh\s30_hood_00_b.mesh` |
| `OptionNone` | component hidden |

### Redscript

> In some guides, the subcategory ID is called a "group name" - they're the same thing.

```swift
config.AddPart(n"hood_01", n"hood", "hood_00");
//             ^ component   ^ subcat ID   ^ mesh base
```

### Lua

Use `P()` instead of `C()`. Each choice gets an ID, display name, description, and price:

```lua
local P = VehicleCore.Helpers.P

vehicleConfig.categories.hood = P("Hood", "body", "Hood style", {
  {"OptionA", "Stock Hood",  "Factory hood",           0},
  {"OptionB", "Sport Hood",  "Vented performance hood", 3200},
  {"OptionC", "Carbon Hood", "Carbon fiber hood",       5500},
})
```

The choice ID (`OptionA`, `OptionB`, etc.) maps to the mesh letter by stripping `Option` and lowercasing: `OptionA` = `a`.

### OptionNone

`OptionNone` hides the component with `TemporaryHide(true)` instead of loading a mesh. Use it for parts that can be removed entirely.

```lua
vehicleConfig.categories.rear_wing = P("Rear Wing", "body", "Rear wing spoiler", {
  {"OptionNone", "None",       "No wing",             0},
  {"OptionA",    "Sport Wing", "Low-profile spoiler", 2500},
  {"OptionB",    "Race Wing",  "High-downforce wing",  4000},
})
```

```swift
config.AddPart(n"wing_mesh", n"rear_wing", "wing_00");
config.SetDefault(n"rear_wing", n"OptionNone");
```

### SetDefault

Without a default, if the player has never changed a setting, VehicleCore has no value and parts may be hidden. Set a default for every subcategory that should be visible on first load.

```swift
config.SetDefault(n"hood", n"OptionA");
config.SetDefault(n"rear_wing", n"OptionNone");
```

---

## Shadows, Painted Parts, Wheels

### Shadow meshes

Large body parts often need a shadow mesh that matches the variant. Use `AddPartWithShadow`.

Shadow path: `{pathPrefix}\shadow\{modelPrefix}_{shadowMesh}_{letter}.mesh`

```swift
config.AddPartWithShadow(
    n"bumper_front",        // mesh component
    n"bumper_front_shadow", // shadow component
    n"bumper_front",        // shared subcategory
    "bumper_f_00",          // mesh base
    "bumper_f_shadow"       // shadow base
);
```

### Painted parts

A painted part swaps the mesh shape AND applies a paint color from a color subcategory.

```swift
config.AddPaintedPart(
    n"bumper_front_painted", // component
    n"bumper_front",         // shape subcategory (drives mesh letter)
    "bumper_paint_00",       // mesh base
    n"car_paint",            // color subcategory (drives meshAppearance)
    n"paint"                 // appearance type
);
```

For a painted piece + structural piece + shadow in one call:

```swift
config.AddPaintedPartWithShadow(
    n"bumper_paint",    // painted component
    n"bumper_struct",   // structural component
    n"bumper_shadow",   // shadow component
    n"bumper_front",    // subcategory
    "bumper_paint_00",  // painted mesh base
    "bumper_struct_00", // structural mesh base
    "bumper_shadow_00", // shadow base
    n"car_paint",       // color subcategory
    n"paint"            // appearance type
);
```

### Appearance type values

| Value | Use for |
|-------|---------|
| `n"paint"` | Body panels, exterior parts |
| `n"seat"` | Seat upholstery |
| `n"interior"` | Door panels, dashboard, non-seat interior trim |
| `n"wheel"` | Wheel faces and rims |
| `n"brake"` | Brake calipers |
| `n"tint"` | Window glass |
| `n"option"` | Livery/sticker layers, other custom |

### Wheels

```swift
config.AddWheelPair(
    n"wheel_face_fl", n"wheel_face_fr", // face components
    n"wheel_rim_fl",  n"wheel_rim_fr",  // rim components
    n"front_wheel",                      // wheel design subcategory
    "wheel_f_face",                      // face mesh base
    "wheel_f_rim",                       // rim mesh base
    n"wheel_f_color",                    // face color subcategory
    n"wheel_rim_color"                   // rim color subcategory
);
```

For four corners sharing the same mesh (e.g. tires):

```swift
config.AddQuad(
    n"tire_fl", n"tire_fr", n"tire_bl", n"tire_br",
    n"tirelettering",
    "tire_f_00",  // front pair mesh base
    "tire_r_00"   // rear pair mesh base
);
```

For four components that only need an appearance change (e.g. brake calipers):

```swift
config.AddQuadAppearance(
    n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br",
    n"brake_color", n"brake"
);
```

### Appearance-only components

When the mesh never changes, only the material:

```swift
config.AddAppearance(n"door_fl_paint", n"car_paint", n"paint");
config.AddAppearance(n"door_fr_paint", n"car_paint", n"paint");
config.AddAppearance(n"seat_fl",       n"seat_color", n"seat");
config.AddAppearance(n"door_fl_in",    n"interior_color", n"interior");
config.AddAppearance(n"window_fl",     n"window_tint", n"tint");
```

Multiple components can share the same subcategory. All update together.

### Visible-only parts

Show or hide a component with no mesh swap and no appearance change. Mesh is assigned in the `.ent`:

```swift
config.AddVisiblePart(n"antenna_01", n"antenna");
// OptionNone -> hidden, any other choice -> visible
```

### Fixed shadows

A shadow that is always visible regardless of variant (no letter suffix):

```swift
config.AddFixedShadow(n"body_shadow", n"body_shadow_subcat", "body_shadow_full");
// path: {pathPrefix}\shadow\{modelPrefix}_body_shadow_full.mesh
```

### Door animation timing

```swift
config.doorConfig = DoorConfig.Create(
    0.97, 0.9,  // hood open / close (seconds)
    0.97, 0.9,  // trunk open / close
    0.7,  0.6,  // window open / close
    0.2         // window fast close
);
```

Leave `doorConfig` null to keep the game's own timings.

---

## Bonus Features

### Livery

A sticker/decal layer on top of the main body color. Each painted body component gets a parallel `_st` component driven by a `livery` subcategory.

```swift
config.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery", n"option");
```

Livery can be **color-based** (one sticker design, multiple colors via `C()`) or **design-based** (multiple distinct graphics via `P()`). See [Color Palettes](VC-Color-Palettes.md) for both patterns.

### Constraints

Constraints stop parts that can't physically go together. They live in your Lua config, and GarageCore checks them live while the player browses.

```lua
vehicleConfig.constraints = {
  -- wide_fender B or C: rear_bumper can't be A or B, forces it to None
  {
    option = "wide_fender",
    values = {"OptionB", "OptionC"},
    resolves = {
      { option = "rear_bumper", blockedValues = {"OptionA", "OptionB"}, value = "OptionNone" }
    }
  },
  -- rear_bumper A or B: wide_fender can't be B or C, forces it back to A
  {
    option = "rear_bumper",
    values = {"OptionA", "OptionB"},
    resolves = {
      { option = "wide_fender", blockedValues = {"OptionB", "OptionC"}, value = "OptionA" }
    }
  }
}
```

Read each entry as: "when `option` is one of `values`, the `resolves` part can't be any of `blockedValues`. If it is, switch it to `value`."

**Do I need the second rule?** Not always. One rule already covers both ends of the same clash. With only the first rule above, a player who picks rear bumper A while the wide fender is on still gets a valid car: the fender moves out of the way on its own. It lands on its default, or the first choice that isn't blocked if the default is.

Write the second rule when:

- **You care where it lands.** Above, the second rule makes the fender go back to A instead of whatever the default happens to be.
- **It's a different fact.** "Trunk C needs popup headlight F" and "popup headlight F needs trunk C" aren't the same rule. Picking headlight F with only the first rule does nothing to the trunk. The F40 in [Advanced Vehicle](Example-Advanced-Vehicle.md) needs both for that reason.

Constraints work on colors too. Here the LED colors only exist on the Turbofan wheel (`OptionE`):

```lua
local LED_ON = { "blue", "red", "white" }

vehicleConfig.constraints = {
  { option = "front_wheel", values = Opts("A-D"),
    resolves = {{ option = "wheel_f_color", blockedValues = LED_ON, value = "cc_off" }} },
}
```

Picking a stock wheel turns the LEDs off. Picking an LED color on a stock wheel switches the wheel to the Turbofan, because E is the only wheel left that allows it. One rule, both directions.

See [Complete Example](Complete-Vehicle.md) for a 4-way circular constraint pattern.

#### What the player sees

A pick that would force another part to change gets a warning icon, and clicking it previews those parts changing too. Adding it to the cart lists what else changes, and those parts go in the cart with it.

One catch with wheel groups like "Wheels (All)": when a pick clashes, the preview puts the rim you picked on the other wheel too, but the cart only changes that wheel the way your rules say.

The `Opts()` helper makes range notation compact:

```lua
local function Opts(...)
  local result = {}
  for _, arg in ipairs({...}) do
    if arg == "None" then
      table.insert(result, "OptionNone")
    elseif arg:find("-") then
      local s, e = arg:match("^(.)%-(.)$")
      for c = s:byte(), e:byte() do
        table.insert(result, "Option" .. string.char(c))
      end
    else
      table.insert(result, "Option" .. arg)
    end
  end
  return result
end

-- Usage:
values = Opts("B-E")  -- {"OptionB", "OptionC", "OptionD", "OptionE"}
values = Opts("None") -- {"OptionNone"}
```

### Point cloud slots

One camera position per subcategory slot. GarageCore moves the camera there when the player hovers that category.

```lua
vehicleConfig.pointCloudSlots = {
  { id = "paint_body",   displayName = "Paint - Body",   maps = { "car_paint", "car_secpaint", "livery" } },
  { id = "bumper_front", displayName = "Front Bumper",   maps = { "bumper_front", "splitter_front" } },
  { id = "hood",         displayName = "Hood",           maps = { "hood" } },
  { id = "wheel_front",  displayName = "Wheel - Front",  maps = { "front_wheel", "wheel_f_color" } },
}

vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
```

Capture positions with GarageLocationCreator's [Point Cloud mode](GLC-Point-Cloud.md).

### Virtual groups

Virtual groups let one UI entry control multiple subcategories at once (e.g. "Rims (All)" sets both front and rear rim color).

VehicleCore auto-detects groups when color subcategories in the same section share the same choice list. The `paint` and `wheels` sections are skipped. Built-in defaults: `wheel_all_color` (combines `wheel_f_color` + `wheel_b_color`) and `wheel_all` (combines `front_wheel` + `rear_wheel`).

> **Watch out:** the two built-ins switch on whenever your car has both subcategories, whatever they actually are. If `wheel_f_color` / `wheel_b_color` aren't rim colors on your car, or front option B isn't the same design as rear option B ("Wheels (All)" lists the front names), override the group or set it to `false`. If you override it, keep the same ID so the camera still finds the `wheel_all` position.

To add a custom group or suppress a default:

```lua
vehicleConfig.virtualGroups = {
  mirrors_all = {
    displayName  = "Mirrors (Both)",
    section      = "body",
    type         = "part",
    targets      = { "mirror_left", "mirror_right" },
    sourceSubcat = "mirror_left",
  },
  -- suppress the default wheel_all_color group:
  wheel_all_color = false,
}
```

### Language files

```lua
vehicleConfig.langFiles = loadLocalLangDir("lang")
```

Name the files after the game language, lowercase with an underscore: `lang/de_de.json`, `fr_fr.json`, `ko_kr.json`, etc. `de-de.json` won't be found.

Each file only needs the bits you're translating. A German file, `lang/de_de.json`:

```json
{
  "wheel_f_color": {
    "displayName": "Turbofan-LED (vorne)",
    "choices": { "cc_off": { "name": "Aus" } }
  }
}
```

When the garage needs a name, it checks in this order:

1. Your lang file for the game's current language
2. VehicleCore's shared color names
3. The names in `init.lua` (`P()` names, `displayChoices` for colors)
4. The raw ID

There's no fallback to an English file. If a language has no file, the names from `init.lua` show. VehicleCore 1.0.0 never reads a lang file for English, so English text goes in `init.lua`.

CET only lets a mod read its own folder, which is why the reader (`loadLocalLangDir`) lives in your `init.lua` and not in VehicleCore. Both `loadLocalJson` and `loadLocalLangDir` are defined in the [Complete Vehicle example](Complete-Vehicle.md).

### idlePaths

Vehicle-specific cinematic paths for the garage idle view. Record them in GarageLocationCreator's [Paths mode](GLC-Paths.md) with Vehicle scope, then load the exported file:

```lua
vehicleConfig.idlePaths = loadLocalJson("data/idlePaths.json")
```

If not set, the garage plays its own generic paths.

### Overrides

For logic that can't be expressed as mappings - letter clamping, cross-subcategory coupling, multi-component units. See [Overrides](VC-Overrides.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="README.md"><b>Home</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-ENT-Components.md"><b>VehicleCore: Components</b></a></td>
</tr></table>

<!-- page-nav:end -->
