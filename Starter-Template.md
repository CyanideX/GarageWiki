# Starter Template

Copy-paste ready files. Search for `YOUR_` and replace each one. Everything else is boilerplate.

| Placeholder | Replace with |
|-------------|-------------|
| `YOUR_MOD` | Your mod folder name (e.g. `SDH0_MySuperCar`) |
| `YOUR_CAR_ID` | Short lowercase ID used internally (e.g. `mysupercar`) |
| `YOUR_CAR_RECORD` | TweakDB spawn record (e.g. `Vehicle.mysupercar_base`) |
| `YOUR_CAR_DISPLAY` | Display name shown in the UI (e.g. `My Super Car`) |
| `YOUR_BRAND` | Brand folder name (e.g. `myfords`) |
| `YOUR_CAR_FOLDER` | Car subfolder (e.g. `supercar`) |
| `YOUR_CAR_MODEL` | Mesh filename prefix (e.g. `supercar`) |
| `YOUR_CAR_APP` | `.app` base appearance name (e.g. `supercar_base`) |
| `YOUR_CAR_TIER` | Garage tier: `Sport`, `Hyper`, `Exotic`, `Classic`, `Premium`, `Muscle` |
| `YOUR_REGISTRAR_CLASS` | Unique class name (e.g. `MySuperCarRegistrar`) |

---

## meshconfig.reds

```swift
// r6/scripts/YOUR_MOD/meshconfig.reds

module YOUR_MOD

import VehicleCore.*

public static func YOUR_MOD_CreateConfig() -> ref<VehicleMeshConfig> {
    let config = new VehicleMeshConfig();

    // ---- CHANGE: identity ----
    config.vehicleId      = n"YOUR_CAR_ID";
    config.recordId       = t"YOUR_CAR_RECORD";
    config.pathPrefix     = "YOUR_BRAND\\YOUR_CAR_FOLDER";
    config.modelPrefix    = "YOUR_CAR_MODEL";
    config.baseAppearance = n"YOUR_CAR_APP";
    config.colorPickerPath = "YOUR_BRAND\\YOUR_CAR_FOLDER\\colorpicker\\vehicle_visual_customization.inkwidget";
    config.skipSecondaryColor = false;
    config.doorConfig = DoorConfig.Create(0.97, 0.9, 0.97, 0.9, 0.7, 0.6, 0.2);

    // ---- CHANGE: add your components ----
    // Body paint - appearance-only, multiple panels can share one subcategory
    config.AddAppearance(n"body_paint", n"car_paint", n"paint");

    // Hood - mesh swap (path: YOUR_BRAND\YOUR_CAR_FOLDER\mesh\YOUR_CAR_MODEL_hood_00_a.mesh, _b.mesh, ...)
    config.AddPart(n"hood_01", n"hood", "hood_00");
    config.AddPaintedPart(n"hood_paint", n"hood", "hood_paint_00", n"car_paint", n"paint");

    // Wheels
    config.AddWheelPair(
        n"wheel_face_fl", n"wheel_face_fr",
        n"wheel_rim_fl",  n"wheel_rim_fr",
        n"front_wheel",
        "wheel_f_face", "wheel_f_rim",
        n"wheel_f_color", n"wheel_rim_color"
    );
    config.AddQuadAppearance(
        n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br",
        n"brake_color", n"brake"
    );

    // Window tint
    config.AddAppearance(n"window_fl", n"window_tint", n"tint");
    config.AddAppearance(n"window_fr", n"window_tint", n"tint");

    // Interior
    config.AddAppearance(n"seat_fl", n"seat_color", n"seat");
    config.AddAppearance(n"seat_fr", n"seat_color", n"seat");

    // ---- CHANGE: set defaults for every subcategory ----
    config.SetDefault(n"car_paint",      n"Metallic_red");
    config.SetDefault(n"hood",           n"OptionA");
    config.SetDefault(n"front_wheel",    n"OptionA");
    config.SetDefault(n"wheel_f_color",  n"Chrome");
    config.SetDefault(n"wheel_rim_color",n"Black");
    config.SetDefault(n"brake_color",    n"Red");
    config.SetDefault(n"window_tint",    n"White");
    config.SetDefault(n"seat_color",     n"Black");

    return config;
}

// ---- CHANGE: class name must be unique across all installed mods ----
public class YOUR_REGISTRAR_CLASS extends VehicleRegistrar {
    public func CreateConfig() -> ref<VehicleMeshConfig> {
        return YOUR_MOD_CreateConfig();
    }
}
```

---

## init.lua

```lua
-- bin/x64/plugins/cyber_engine_tweaks/mods/YOUR_MOD/init.lua

-- COPY-PASTE: keep as-is
local function loadLocalJson(path)
  local h = io.open(path, "r"); if not h then return nil end
  local s = h:read("*a"); h:close()
  if not s or s == "" then return nil end
  local ok, result = pcall(json.decode, s)
  return ok and result or nil
end

-- COPY-PASTE: keep as-is
local function loadLocalLangDir(path)
  local ok, files = pcall(dir, path)
  if not ok or not files then return nil end
  return function(name)
    local h = io.open(path .. "/" .. name, "r"); if not h then return nil end
    local s = h:read("*a"); h:close(); return s
  end
end

-- keep if using constraints, delete otherwise
-- Opts("A") -> {"OptionA"}, Opts("B-D") -> {"OptionB","OptionC","OptionD"}, Opts("None") -> {"OptionNone"}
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
  id            = "YOUR_CAR_ID",
  displayName   = "YOUR_CAR_DISPLAY",
  vehicleRecord = "YOUR_CAR_RECORD",
  tier          = "YOUR_CAR_TIER",

  -- CHANGE: one slot per part area. See GLC Point Cloud mode for capture.
  -- delete if no point cloud
  pointCloudSlots = {
    { id = "paint_body",  displayName = "Paint - Body",   maps = { "car_paint" } },
    { id = "hood",        displayName = "Hood",           maps = { "hood" } },
    { id = "wheel_front", displayName = "Wheel - Front",  maps = { "front_wheel", "wheel_f_color" } },
  },

  categories = {},

  -- CHANGE: rules. Delete if no constraints.
  constraints = {
    -- wide_fender B: rear_bumper can't be A, forces it to None
    { option = "wide_fender", values = {"OptionB"},
      resolves = {
        { option = "rear_bumper", blockedValues = {"OptionA"}, value = "OptionNone" }
      }},
    -- rear_bumper A: wide_fender can't be B, forces it back to A
    { option = "rear_bumper", values = {"OptionA"},
      resolves = {
        { option = "wide_fender", blockedValues = {"OptionB"}, value = "OptionA" }
      }},
  },
}

-- CHANGE: IDs must match meshconfig.reds
-- CHANGE: options, names, descriptions, prices
local function buildCategories()
  vehicleConfig.categories = {
    -- Paint
    car_paint   = C("Body Paint",    "paint",    "Primary color",   Palettes.PAINT_COLORS, paintPrice),
    brake_color = C("Brake Caliper", "paint",    "Caliper color",   Palettes.BRAKE_COLORS, function() return 400 end),
    wheel_f_color=C("Rims (Front)",  "paint",    "Front rim color", Palettes.WHEEL_COLORS, function() return 600 end),
    wheel_rim_color=C("Rims (Outer)","paint",    "Rim lip color",   Palettes.WHEEL_COLORS, function() return 600 end),

    -- Body
    hood = P("Hood", "body", "Hood style", {
      {"OptionA", "Stock Hood",  "Factory hood",  0},
      {"OptionB", "Sport Hood",  "Sport hood", 3000},
    }),

    -- Wheels
    front_wheel = P("Wheel (Front)", "wheels", "Front wheel design", {
      {"OptionA", "Stock",   "Factory wheels",   0},
      {"OptionB", "5-Spoke", "Forged 5-spoke", 3000},
    }),

    -- Interior
    seat_color = C("Seats", "interior", "Seat upholstery", Palettes.SEAT_COLORS, function() return 800 end),

    -- Misc
    window_tint = C("Window Tint", "misc", "Window glass tint", Palettes.WINDOW_TINTS, function() return 300 end),
  }
end

-- everything below is boilerplate
registerForEvent("onInit", function()
  local VehicleCore = GetMod("VehicleCore")
  if not VehicleCore then
    print("[YOUR_MOD] VehicleCore not found - garage features unavailable")
    return
  end

  P          = VehicleCore.Helpers.P
  C          = VehicleCore.Helpers.C
  Palettes   = VehicleCore.Palettes
  paintPrice = VehicleCore.Helpers.paintPrice

  buildCategories()

  -- delete if no point cloud
  vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
  -- delete if no idle paths
  vehicleConfig.idlePaths  = loadLocalJson("data/idlePaths.json")
  -- delete if no lang files
  vehicleConfig.langFiles  = loadLocalLangDir("lang")

  VehicleCore.RegisterAndInit(vehicleConfig)
end)

return vehicleConfig
```

---

## What to change vs what to copy

| Section | Action |
|---------|--------|
| `YOUR_*` placeholders | Change every one |
| `loadLocalJson` function | Copy-paste, no changes |
| `loadLocalLangDir` function | Copy-paste, no changes |
| `Opts()` function | Copy-paste if using constraints; delete if not |
| `vehicleConfig` identity fields | Change (`id`, `displayName`, `vehicleRecord`, `tier`) |
| `pointCloudSlots` | Change IDs/maps to match your subcategories; delete if no point cloud |
| `constraints` | Change or delete |
| `buildCategories()` body | Change subcategory IDs, options, names, prices |
| `registerForEvent` block | Copy-paste, no changes |
| `loadLocalJson` calls at bottom | Delete any you don't use (`pointCloud`, `idlePaths`, `langFiles`) |
| `VehicleCore.RegisterAndInit` | Copy-paste, no changes |

For the full feature-complete example with all options, see [Complete Vehicle](Complete-Vehicle.md).  
For overrides, audio, and bboxOverride, see [Advanced Vehicle Example](Example-Advanced-Vehicle.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-JSON-Reference.md"><b>Location Creator: JSON Reference</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Complete-Vehicle.md"><b>Examples: Complete Vehicle</b></a></td>
</tr></table>

<!-- page-nav:end -->
