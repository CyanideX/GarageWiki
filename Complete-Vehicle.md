# Complete Vehicle Example

A full working example covering paint, body parts, livery layers, binary toggles, wheels, interior, and constraints.

<img alt="Header-Hood" src="images/header-hood.png" />

## File layout

```
r6/scripts/YourMod/
  meshconfig.reds

bin/x64/plugins/cyber_engine_tweaks/mods/YourMod/
  init.lua
  lang/
    de_de.json
  data/
    pointCloud.json
    idlePaths.json
```

---

## meshconfig.reds

```swift
module YourMod

import VehicleCore.*

public static func YourCar_CreateConfig() -> ref<VehicleMeshConfig> {
    let config = new VehicleMeshConfig();

    // --- Identity ---
    config.vehicleId      = n"your_car";
    config.recordId       = t"Vehicle.your_car_base";
    config.pathPrefix     = "yourmod\\cars\\your_car";
    config.modelPrefix    = "your_car";
    config.baseAppearance = n"your_car_base";
    config.colorPickerPath = "yourmod\\cars\\your_car\\colorpicker\\vehicle_visual_customization.inkwidget";
    config.skipSecondaryColor = false;

    // --- Door animations ---
    config.doorConfig = DoorConfig.Create(
        0.97, 0.9,   // hood open / close
        0.97, 0.9,   // trunk open / close
        0.7,  0.6,   // window open / close
        0.2          // window fast close
    );

    // --- Body paint ---
    config.AddAppearance(n"body_paint",    n"car_paint", n"paint");
    config.AddAppearance(n"door_fl_paint", n"car_paint", n"paint");
    config.AddAppearance(n"door_fr_paint", n"car_paint", n"paint");
    config.AddAppearance(n"trunk_paint",   n"car_paint", n"paint");

    // --- Secondary paint ---
    config.AddAppearance(n"body_secpaint", n"car_secpaint", n"paint");

    // --- Hood (mesh swap + paint panel + livery/sticker layer) ---
    // yourmod\cars\your_car\mesh\your_car_hood_00_a.mesh, _b.mesh, etc.
    config.AddPart(n"hood_01",         n"hood", "hood_00");
    config.AddPaintedPart(n"hood_paint", n"hood", "hood_paint_00", n"car_paint", n"paint");
    config.AddPaintedPart(n"hood_st",    n"hood", "hood_st_00",    n"livery",    n"option");
    //                        ^ sticker layer: mesh swaps with hood, livery drives the color

    // --- Front bumper (mesh + shadow + paint panel + sticker) ---
    config.AddPartWithShadow(
        n"bumper_f_01",
        n"bumper_f_shadow",
        n"bumper_front",
        "bumper_f_00",
        "bumper_f_shadow_00"
    );
    config.AddPaintedPart(n"bumper_f_paint", n"bumper_front", "bumper_f_paint_00", n"car_paint", n"paint");
    config.AddPaintedPart(n"bumper_f_st",    n"bumper_front", "bumper_f_st_00",    n"livery",    n"option");

    // --- Rear wing (removable - OptionNone hides all three components) ---
    config.AddPart(n"wing_01",         n"wing", "wing_00");
    config.AddShadow(n"wing_shadow",   n"wing", "wing_shadow_00");
    config.AddPaintedPart(n"wing_paint", n"wing", "wing_paint_00", n"car_paint", n"paint");

    // --- Front wheels (face + rim, two sides) ---
    config.AddWheelPair(
        n"wheel_face_fl", n"wheel_face_fr",
        n"wheel_rim_fl",  n"wheel_rim_fr",
        n"front_wheel",
        "wheel_f_face",
        "wheel_f_rim",
        n"wheel_f_color",
        n"wheel_rim_color"
    );

    // --- Rear wheels ---
    config.AddWheelPair(
        n"wheel_face_bl", n"wheel_face_br",
        n"wheel_rim_bl",  n"wheel_rim_br",
        n"rear_wheel",
        "wheel_b_face",
        "wheel_b_rim",
        n"wheel_b_color",
        n"wheel_rim_color"
    );

    // --- Brake calipers (appearance-only, all four corners) ---
    config.AddQuadAppearance(
        n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br",
        n"brake_color", n"brake"
    );

    // --- Window tint ---
    config.AddAppearance(n"window_fl", n"window_tint", n"tint");
    config.AddAppearance(n"window_fr", n"window_tint", n"tint");
    config.AddAppearance(n"window_bl", n"window_tint", n"tint");
    config.AddAppearance(n"window_br", n"window_tint", n"tint");

    // --- Interior ---
    config.AddAppearance(n"seat_fl",     n"seat_color",      n"seat");
    config.AddAppearance(n"seat_fr",     n"seat_color",      n"seat");
    config.AddAppearance(n"door_fl_in",  n"interior_color",  n"interior");
    config.AddAppearance(n"door_fr_in",  n"interior_color",  n"interior");
    config.AddAppearance(n"interior_01", n"interior_color",  n"interior");

    // --- Roof panel (binary toggle: OptionNone = hidden, OptionA = visible) ---
    config.AddVisiblePart(n"roof_panel_01", n"roof_panel");

    // --- Accessory (same pattern as roof panel) ---
    config.AddVisiblePart(n"antenna_01", n"antenna");

    // --- Defaults ---
    config.SetDefault(n"car_paint",       n"Metallic_red");
    config.SetDefault(n"car_secpaint",    n"Black");
    config.SetDefault(n"livery",          n"None");
    config.SetDefault(n"hood",            n"OptionA");
    config.SetDefault(n"bumper_front",    n"OptionA");
    config.SetDefault(n"wing",            n"OptionNone");
    config.SetDefault(n"front_wheel",     n"OptionA");
    config.SetDefault(n"rear_wheel",      n"OptionA");
    config.SetDefault(n"wheel_f_color",   n"Chrome");
    config.SetDefault(n"wheel_b_color",   n"Chrome");
    config.SetDefault(n"wheel_rim_color", n"Black");
    config.SetDefault(n"brake_color",     n"Red");
    config.SetDefault(n"window_tint",     n"White");
    config.SetDefault(n"seat_color",      n"Black");
    config.SetDefault(n"interior_color",  n"Black");
    config.SetDefault(n"roof_panel",      n"OptionNone");
    config.SetDefault(n"antenna",         n"OptionA");

    return config;
}

public class YourCarRegistrar extends VehicleRegistrar {
    public func CreateConfig() -> ref<VehicleMeshConfig> {
        return YourCar_CreateConfig();
    }
}
```

---

## init.lua

```lua
local function loadLocalJson(path)
  local h = io.open(path, "r"); if not h then return nil end
  local s = h:read("*a"); h:close()
  if not s or s == "" then return nil end
  local ok, result = pcall(json.decode, s)
  return ok and result or nil
end

local function loadLocalLangDir(path)
  local ok, files = pcall(dir, path)
  if not ok or not files then return nil end
  return function(name)
    local h = io.open(path .. "/" .. name, "r"); if not h then return nil end
    local s = h:read("*a"); h:close(); return s
  end
end

-- COPY-PASTE: keep this function as-is if you use constraints.
-- It turns "A", "B-D", "None" into {"OptionA"}, {"OptionB","OptionC","OptionD"}, {"OptionNone"}.
-- If you don't need constraints, ignore it.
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

local P, C, Palettes, paintPrice

-- CHANGE: id, displayName, vehicleRecord, tier
local vehicleConfig = {
  id            = "your_car",              -- matches vehicleId in meshconfig.reds
  displayName   = "Your Car",
  vehicleRecord = "Vehicle.your_car_base", -- matches recordId in meshconfig.reds
  tier          = "Sport",

  -- One slot per part area.
  -- Full reference: GLC Point Cloud mode
  -- CHANGE: ids, displayNames, maps
  pointCloudSlots = {
    { id = "paint_body",   displayName = "Paint - Body",  maps = { "car_paint", "car_secpaint" } },
    { id = "bumper_front", displayName = "Front Bumper",  maps = { "bumper_front" } },
    { id = "hood",         displayName = "Hood",          maps = { "hood" } },
    { id = "wheel_front",  displayName = "Wheel - Front", maps = { "front_wheel", "wheel_f_color" } },
    -- add one slot per part/area
  },

  categories = {},

  -- Parts that can't mix.
  -- Full reference: VC Getting Started - Constraints
  -- CHANGE: rules
  -- Without constraints, delete this block entirely.
  constraints = {
    -- wide_fender B or C: rear_bumper can't be A or B, forces it to None
    { option = "wide_fender", values = {"OptionB", "OptionC"},
      resolves = {
        { option = "rear_bumper", blockedValues = {"OptionA", "OptionB"}, value = "OptionNone" }
      }},
    -- rear_bumper A or B: wide_fender can't be B or C, forces it back to A
    { option = "rear_bumper", values = {"OptionA", "OptionB"},
      resolves = {
        { option = "wide_fender", blockedValues = {"OptionB", "OptionC"}, value = "OptionA" }
      }},
  }
}

-- CHANGE: subcategory IDs, options, prices
local function buildCategories()
  vehicleConfig.categories = {
    -- Paint
    car_paint    = C("Body Paint",       "paint", "Primary color",   Palettes.PAINT_COLORS, paintPrice),
    car_secpaint = C("Body (Secondary)", "paint", "Accent color",    Palettes.PAINT_COLORS, paintPrice),
    brake_color  = C("Brake Caliper",    "paint", "Caliper color",   Palettes.BRAKE_COLORS, function() return 400 end),
    wheel_f_color= C("Rims (Front)",     "paint", "Front rim color", Palettes.WHEEL_COLORS, function() return 600 end),
    wheel_rim_color = C("Rims (Outer)",    "paint", "Rim lip color",   Palettes.WHEEL_COLORS, function() return 600 end),

    -- Body
    hood = P("Hood", "body", "Hood style", {
      {"OptionA", "Stock Hood",  "Factory hood",           0},
      {"OptionB", "Sport Hood",  "Vented performance hood", 3200},
      {"OptionC", "Carbon Hood", "Carbon fiber hood",       5500},
    }),

    wing = P("Rear Wing", "body", "Rear wing spoiler", {
      {"OptionNone", "None",       "No wing",             0},
      {"OptionA",    "Sport Wing", "Low-profile spoiler", 2500},
      {"OptionB",    "Race Wing",  "High-downforce wing",  4000},
    }),

    -- Wheels
    front_wheel = P("Wheel (Front)", "wheels", "Front wheel design", {
      {"OptionA", "Stock",   "Factory wheels",   0},
      {"OptionB", "5-Spoke", "Forged 5-spoke", 3000},
      {"OptionC", "Mesh",    "Mesh forged",     4500},
    }),

    -- Interior
    seat_color     = C("Seats",         "interior", "Seat upholstery",    Palettes.SEAT_COLORS, function() return 1000 end),
    interior_color = C("Interior Trim", "interior", "Door panels and dash",Palettes.SEAT_COLORS, function() return 600 end),

    -- Misc
    window_tint = C("Window Tint", "misc", "Window glass tint", Palettes.WINDOW_TINTS, function() return 300 end),
  }
end

-- COPY-PASTE: everything below is fixed. No changes needed.
registerForEvent("onInit", function()
  local VehicleCore = GetMod("VehicleCore")
  if not VehicleCore then
    print("[YourMod] VehicleCore not found - garage features unavailable")
    return
  end

  P          = VehicleCore.Helpers.P
  C          = VehicleCore.Helpers.C
  Palettes   = VehicleCore.Palettes
  paintPrice = VehicleCore.Helpers.paintPrice

  buildCategories()

  vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
  vehicleConfig.idlePaths  = loadLocalJson("data/idlePaths.json")
  vehicleConfig.langFiles  = loadLocalLangDir("lang")

  VehicleCore.RegisterAndInit(vehicleConfig)
end)

return vehicleConfig
```

---

## .app components

Component names below are examples - pick names that make sense for your vehicle and use those exact names in your Redscript config. These must match character-for-character.

| Component name | Type | Driven by |
|----------------|------|----------|
| `body_paint` | MeshComponent | car_paint appearance |
| `door_fl_paint` | MeshComponent | car_paint appearance |
| `door_fr_paint` | MeshComponent | car_paint appearance |
| `trunk_paint` | MeshComponent | car_paint appearance |
| `body_secpaint` | MeshComponent | car_secpaint appearance |
| `hood_01` | MeshComponent | hood mesh swap |
| `hood_paint` | MeshComponent | hood mesh + car_paint appearance |
| `hood_st` | MeshComponent | hood mesh + livery appearance |
| `bumper_f_01` | MeshComponent | bumper_front mesh swap |
| `bumper_f_shadow` | MeshComponent | bumper_front shadow |
| `bumper_f_paint` | MeshComponent | bumper_front mesh + car_paint appearance |
| `bumper_f_st` | MeshComponent | bumper_front mesh + livery appearance |
| `wing_01` | MeshComponent | wing mesh swap |
| `wing_shadow` | MeshComponent | wing shadow |
| `wing_paint` | MeshComponent | wing mesh + car_paint appearance |
| `wheel_face_fl/fr` | MeshComponent | front_wheel mesh + wheel_f_color appearance |
| `wheel_rim_fl/fr` | MeshComponent | front_wheel mesh + wheel_rim_color appearance |
| `wheel_face_bl/br` | MeshComponent | rear_wheel mesh + wheel_b_color appearance |
| `wheel_rim_bl/br` | MeshComponent | rear_wheel mesh + wheel_rim_color appearance |
| `caliper_fl/fr/bl/br` | MeshComponent | brake_color appearance |
| `window_fl/fr/bl/br` | MeshComponent | window_tint appearance |
| `seat_fl/fr` | MeshComponent | seat_color appearance |
| `door_fl_in/fr_in` | MeshComponent | interior_color appearance |
| `interior_01` | MeshComponent | interior_color appearance |
| `roof_panel_01` | MeshComponent | roof_panel show/hide (pre-assigned mesh) |
| `antenna_01` | MeshComponent | antenna show/hide (pre-assigned mesh) |
| `wheel_ui` | worlduiWidgetComponent | refreshed after every customization |
| `interior_ui` | worlduiWidgetComponent | refreshed after every customization |

---

## Mesh files

For each `AddPart` / `AddPaintedPart` / `AddShadow`, mesh files must exist at the constructed path. Example for the hood with `pathPrefix = "yourmod\\cars\\your_car"` and `modelPrefix = "your_car"`:

| Component | Choice | Path in archive |
|-----------|--------|----------------|
| `hood_01` | OptionA | `yourmod\cars\your_car\mesh\your_car_hood_00_a.mesh` |
| `hood_01` | OptionB | `yourmod\cars\your_car\mesh\your_car_hood_00_b.mesh` |
| `hood_paint` | OptionA | `yourmod\cars\your_car\mesh\your_car_hood_paint_00_a.mesh` |
| `hood_st` | OptionA | `yourmod\cars\your_car\mesh\your_car_hood_st_00_a.mesh` |
| `bumper_f_shadow` | OptionA | `yourmod\cars\your_car\shadow\your_car_bumper_f_shadow_00_a.mesh` |

Appearance-only components (`body_paint`, `window_fl`, `caliper_fl`, etc.) keep their mesh fixed - no variant files needed. Only the material appearances need to be set up correctly.

`AddVisiblePart` components (`roof_panel_01`, `antenna_01`) have exactly one mesh assigned in the `.ent`. No mesh variants, no archive files needed beyond the single base mesh.

---

## Patterns reference

### Livery / sticker layer

For each painted body part that supports livery, add a parallel `_st` component that shares the shape subcategory but is driven by the `livery` color subcategory:

```swift
config.AddPaintedPart(n"hood_paint", n"hood", "hood_paint_00", n"car_paint", n"paint");
config.AddPaintedPart(n"hood_st",    n"hood", "hood_st_00",    n"livery",    n"option");
```

The `_st` mesh swaps with the same option letters as the shape part. There are two ways to define the livery subcategory in Lua:

**Color-based** (one design, multiple colors - use `C()`):
```lua
livery = C("Livery", "paint", "Sticker color",
  { "None", "White", "Black", "Red", "Gold" },
  function() return 1500 end)
```
Mesh appearances must be named: `none`, `white`, `black`, `red`, `gold`.

**Design-based** (multiple distinct graphics - use `P()`):
```lua
livery = P("Livery", "body", "Racing livery design", {
  {"OptionNone", "None",     "Clean body",         0},
  {"OptionA",    "Livery A", "Stripe racing livery", 3000},
  {"OptionB",    "Livery B", "Number graphic",       3000},
})
```
Mesh appearances must be named: `optionnone`, `optiona`, `optionb`.

See [Color Palettes](VC-Color-Palettes.md#livery---two-patterns) for more detail.

### Binary toggle (no mesh variants)

For accessories that are just shown or hidden with no variant meshes:

```swift
config.AddVisiblePart(n"roof_panel_01", n"roof_panel");
```

In Lua, define the category with only `OptionNone` and `OptionA`:

```lua
roof_panel = P("Roof Panel", "body", "Removable roof panel", {
  {"OptionNone", "Removed",   "Roof panel removed",  0},
  {"OptionA",    "Installed", "Roof panel installed", 0},
})
```

The mesh assigned to `roof_panel_01` in the `.ent` is the only mesh needed. VehicleCore either shows or hides it.

### Multi-way circular constraints

When multiple subcategories form a compatibility group (e.g. two rear aero packages - LOW and HIGH), every member of the group must write constraints that resolve all other members. Each subcategory's constraint entries target the same group and enforce the same package boundaries:

```
LOW:  bumper A,   exhaust A-C,  wing A-B
HIGH: bumper B-C, exhaust D-F,  wing C-E

bumper_front  constraint entry -> resolves exhaust + wing
exhaust       constraint entry -> resolves bumper + wing
wing          constraint entry -> resolves bumper + exhaust
```

Each entry uses `blockedValues` to specify which current value would be invalid given the triggering option's new value, and `value` as the forced resolution. See the constraints block in `init.lua` above for the full implementation.

Why write all three when one rule already covers both ends of a clash? Because without the other two, a part that gets pushed out of the way lands on its default (or the first allowed choice), not on the matching package. Picking a HIGH wing with only the bumper rule written could leave you with a HIGH wing and whatever bumper is first in the list. Writing every member is how you make the whole package switch together.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Starter-Template.md"><b>Examples: Starter Template</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Example-Advanced-Vehicle.md"><b>Examples: Advanced Vehicle</b></a></td>
</tr></table>

<!-- page-nav:end -->
