# Example - Advanced Vehicle

Based on the Ferrari F40 LBWK. Covers the files a complex vehicle mod needs beyond the basics: overrides, audio, and how `pointCloud`/`idlePaths` plug into the schema.

For the simpler baseline, see [Complete Vehicle](Complete-Vehicle.md).

---

## File layout

```
r6/scripts/YourMod/
  meshconfig.reds
  overrides.reds
  audio.reds

bin/x64/plugins/cyber_engine_tweaks/mods/YourMod/
  init.lua
  data/
    pointCloud.json   (captured with GLC - see Point Cloud mode)
    idlePaths.json    (captured with GLC - see Paths mode)
```

---

## meshconfig.reds

The meshconfig registers all component-to-subcategory mappings. Anything that needs conditional logic gets delegated to the override class.

```swift
module YourMod

import VehicleCore.*

public static func YourCar_CreateConfig() -> ref<VehicleMeshConfig> {
    let config = new VehicleMeshConfig();
    config.vehicleId      = n"your_car";
    config.recordId       = t"Vehicle.your_car_base";
    config.pathPrefix     = "yourmod\\cars\\your_car";
    config.modelPrefix    = "your_car";
    config.baseAppearance = n"your_car_base";
    // Crystal Coat widget - omit to use default
    config.colorPickerPath = "yourmod\\cars\\your_car\\colorpicker\\vehicle_visual_customization.inkwidget";

    // true = hides the secondary color swatch
    // use when there's no car_secpaint
    config.skipSecondaryColor = true;

    config.doorConfig = DoorConfig.Create(0.97, 0.9, 0.97, 0.9, 0.7, 0.6, 0.2);
    config.overrides  = new YourCarOverride();

    // --- Body paint ---
    config.AddAppearance(n"body_paint",    n"car_paint", n"paint");
    config.AddAppearance(n"door_fl_paint", n"car_paint", n"paint");

    // --- Hood (mesh + painted layer) ---
    config.AddPart(n"hood_01",       n"hood", "hood_00");
    config.AddPaintedPart(n"hood_paint", n"hood", "hood_paint_00", n"car_paint", n"paint");

    // mesh swap is in the override - three components, see ApplyRearBumper
    config.AddAppearance(n"bumper_back_paint", n"rear_bumper", n"paint");

    // --- Wing (main component - override handles wing_02 group separately) ---
    config.AddPart(n"wing_01",         n"wing", "wing_01");
    config.AddPaintedPart(n"wing_paint", n"wing", "wing_paint_01", n"car_paint", n"paint");

    // --- Wheels ---
    config.AddWheelPair(
        n"wheel_face_fl", n"wheel_face_fr",
        n"wheel_rim_fl",  n"wheel_rim_fr",
        n"front_wheel",
        "wheel_f_00", "wheel_f_01",
        n"wheel_f_color", n"wheel_rim_color"
    );
    config.AddQuadAppearance(
        n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br",
        n"brake_color", n"brake"
    );

    // --- Window tint (appearance-only; mesh swap handled by override for window_b) ---
    config.AddAppearance(n"window_fl", n"window_tint", n"tint");
    config.AddAppearance(n"window_fr", n"window_tint", n"tint");

    // --- Defaults ---
    config.SetDefault(n"car_paint",      n"Metallic_red");
    config.SetDefault(n"hood",           n"OptionA");
    config.SetDefault(n"rear_bumper",    n"OptionA");
    config.SetDefault(n"wing",           n"OptionA");
    config.SetDefault(n"front_wheel",    n"OptionA");
    config.SetDefault(n"wheel_f_color",  n"Chrome");
    config.SetDefault(n"wheel_rim_color",n"Black");
    config.SetDefault(n"brake_color",    n"Red");
    config.SetDefault(n"window_tint",    n"White");

    return config;
}

public class YourCarRegistrar extends VehicleRegistrar {
    public func CreateConfig() -> ref<VehicleMeshConfig> {
        return YourCar_CreateConfig();
    }
}
```

---

## overrides.reds

The override handles what the meshconfig can't express as a direct mapping. Three common patterns shown here.

```swift
module YourMod

import VehicleCore.*

public class YourCarOverride extends VehicleOverride {
    public func ApplyCustomOverrides(
        vehicle: ref<VehicleObject>,
        vehData: ref<VehicleRuntimeData>,
        config: ref<VehicleMeshConfig>,
        system: ref<VCSystem>
    ) -> Void {
        let watcher = VehicleEntityWatcher.Get();
        if !IsDefined(watcher) { return; }

        let hood    = watcher.GetSettingForMapping(system, config, n"hood");
        let wing    = watcher.GetSettingForMapping(system, config, n"wing");
        let bumper  = watcher.GetSettingForMapping(system, config, n"rear_bumper");
        let paint   = watcher.GetSettingForMapping(system, config, n"car_paint");
        let tint    = watcher.GetSettingForMapping(system, config, n"window_tint");

        this.ApplyWing02(vehData, wing, paint);
        this.ApplyRearBumper(vehData, bumper, paint);
        this.ApplyHoodWindow(vehData, hood, tint);
    }

    // --- Pattern 1: Letter clamping ---
    // Options A-R share one mesh (_a). S+ each get their own.
    // A-R all point at the same mesh - no reason to ship 18 identical files.
    private func GetWing02Letter(choice: CName) -> String {
        if Equals(choice, n"OptionA") || Equals(choice, n"OptionB")
            || Equals(choice, n"OptionC") || Equals(choice, n"OptionD")
            || Equals(choice, n"OptionE") || Equals(choice, n"OptionF")
            || Equals(choice, n"OptionG") || Equals(choice, n"OptionH")
            || Equals(choice, n"OptionI") || Equals(choice, n"OptionJ")
            || Equals(choice, n"OptionK") || Equals(choice, n"OptionL")
            || Equals(choice, n"OptionM") || Equals(choice, n"OptionN")
            || Equals(choice, n"OptionO") || Equals(choice, n"OptionP")
            || Equals(choice, n"OptionQ") || Equals(choice, n"OptionR") {
            return "a";
        }
        return VC_CNameToLetter(choice);
    }

    private func ApplyWing02(vehData: ref<VehicleRuntimeData>, choice: CName, paint: CName) -> Void {
        let letter = this.GetWing02Letter(choice);
        VC_ApplyLetterMesh(vehData, n"wing_02",       "wing_02",       letter, "mesh", n"");
        VC_ApplyLetterMesh(vehData, n"wing_02_paint", "wing_02_paint", letter, "mesh", paint);
        VC_ApplyLetterMesh(vehData, n"wing_02_shadow","wing_02_shadow",letter, "shadow", n"");
    }

    // --- Pattern 2: Multi-component unit ---
    // One rear_bumper subcategory drives 3 painted components + shadow.
    // Threshold at OptionE: A-D use mesh _a, E+ use letter-matched mesh.
    private func ApplyRearBumper(vehData: ref<VehicleRuntimeData>, choice: CName, paint: CName) -> Void {
        let isHigh = !Equals(choice, n"OptionA") && !Equals(choice, n"OptionB")
                  && !Equals(choice, n"OptionC") && !Equals(choice, n"OptionD");
        let meshLetter   = isHigh ? VC_CNameToLetter(choice) : "a";
        let shadowLetter = isHigh ? VC_CNameToLetter(choice) : "a";

        VC_ApplyLetterMesh(vehData, n"bumper_back_01",    "bumper_back_01",    meshLetter,   "mesh",   paint);
        VC_ApplyLetterMesh(vehData, n"bumper_back_02",    "bumper_back_02",    meshLetter,   "mesh",   n"");
        VC_ApplyLetterMesh(vehData, n"bumper_back_shadow","bumper_back_shadow",shadowLetter, "shadow", n"");
    }

    // --- Pattern 3: Cross-subcategory coupling ---
    // Hood B/C change the rear window geometry - window_b must re-mesh with the hood.
    private func ApplyHoodWindow(vehData: ref<VehicleRuntimeData>, hood: CName, tint: CName) -> Void {
        let mesh = vehData.GetMesh(n"window_b");
        if !IsDefined(mesh) { return; }
        mesh.TemporaryHide(false);

        let letter: String;
        if Equals(hood, n"OptionA") || Equals(hood, n"OptionD")
            || Equals(hood, n"OptionE") || Equals(hood, n"OptionF") {
            letter = "a";
        } else {
            letter = VC_CNameToLetter(hood);
        }

        // meshAppearance must be set before mesh swap and before LoadAppearance
        mesh.meshAppearance = VC_CNameToAppearance(tint);
        let path = ResRef.FromString(s"\(vehData.pathPrefix)\\mesh\\\(vehData.modelPrefix)_window_b_01_\(letter).mesh");
        if VC_ValidateMeshCached(vehData, path, VC_PairKey(VC_CNameKey(n"window_b"), VC_CNameKey(StringToName(letter)))) {
            vehData.StoreToken(n"window_b", path);
            mesh.mesh *= path;
        }
        mesh.LoadAppearance();
    }
}
```

---

## audio.reds

Custom audio swaps horn, gear shift, and door sounds using a resource callback on the game's audio metadata file.

```swift
module YourMod

import VehicleCore.*

public class YourCarAudio extends ScriptableService {
    private cb func OnLoad() {
        GameInstance.GetCallbackSystem()
            .RegisterCallback(n"Resource/Ready", this, n"OnAudioReady")
            .AddTarget(ResourceTarget.Path(r"base\\sound\\metadata\\cooked_metadata.audio_metadata"));
    }

    private cb func OnAudioReady(event: ref<ResourceEvent>) {
        let metadata = event.GetResource() as audioCookedMetadataResource;
        if !IsDefined(metadata) { return; }

        for entry in metadata.entries {
            let vehicleAudio = entry as audioVehicleMetadata;
            if IsDefined(vehicleAudio) {
                if Equals(vehicleAudio.name, n"v_car_herrera_riptide") {
                    ArrayPush(metadata.entries, this.CreateAudio(vehicleAudio, n"sdh0_your_car", false));
                }
                if Equals(vehicleAudio.name, n"v_car_herrera_riptide_traffic") {
                    ArrayPush(metadata.entries, this.CreateAudio(vehicleAudio, n"sdh0_your_car_traffic", true));
                }
            }
        }
    }

    private func CreateAudio(source: ref<audioVehicleMetadata>, name: CName, isTraffic: Bool) -> ref<audioVehicleMetadata> {
        let audio = VC_DeepCopyAudioMetadata(source, name);

        if isTraffic {
            audio.generalData.hornOnEvent = n"v_car_quadra_type_66_horn_traffic";
        } else {
            audio.generalData.hornOnEvent  = n"v_car_quadra_type_66_horn";
            audio.generalData.hornOffEvent = n"v_car_quadra_type_66_horn_stop";

            audio.mechanicalData.gearDownBeginEvent = n"v_car_porsche_911_turbo_gear_down";
            audio.mechanicalData.gearUpBeginEvent   = n"v_car_porsche_911_turbo_gear_up";
        }

        audio.generalData.vehicleDoorsSettings.door.openEvent   = n"v_car_villefort_cortes_door_open";
        audio.generalData.vehicleDoorsSettings.door.closeEvent  = n"v_car_villefort_cortes_door_close";
        audio.generalData.vehicleDoorsSettings.hood.openEvent   = n"v_car_rayfield_caliburn_trunk_open";
        audio.generalData.vehicleDoorsSettings.hood.closeEvent  = n"v_car_rayfield_caliburn_trunk_close";
        audio.generalData.vehicleDoorsSettings.trunk.openEvent  = n"v_car_rayfield_caliburn_trunk_open";
        audio.generalData.vehicleDoorsSettings.trunk.closeEvent = n"v_car_rayfield_caliburn_trunk_close";

        return audio;
    }
}
```

The two CNames (`sdh0_your_car`, `sdh0_your_car_traffic`) must match `player_audio_resource` and `traffic_audio_resource` in your TweakDB YAML:

```yaml
Vehicle.your_car_base:
  player_audio_resource: sdh0_your_car
  traffic_audio_resource: sdh0_your_car_traffic
```

`v_car_herrera_riptide` is the base vehicle whose audio config gets cloned - replace it with whatever fits your car's sound profile. Audio uses `ScriptableService` - one-shot resource callback, no persistent state needed.

---

## init.lua

Key additions over the basic example: `pointCloud`, `idlePaths`, and `bboxOverride`.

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

-- Opts("A")   -> {"OptionA"}
-- Opts("B-D") -> {"OptionB","OptionC","OptionD"}
-- Opts("None")-> {"OptionNone"}
local function Opts(...)
  local result = {}
  for _, arg in ipairs({...}) do
    if arg == "None" then table.insert(result, "OptionNone")
    elseif arg:find("-") then
      local s, e = arg:match("^(.)%-(.)$")
      for c = s:byte(), e:byte() do table.insert(result, "Option" .. string.char(c)) end
    else table.insert(result, "Option" .. arg) end
  end
  return result
end

local P, C, Palettes, paintPrice

local vehicleConfig = {
  id            = "your_car",
  displayName   = "Your Car",
  vehicleRecord = "Vehicle.your_car_base",
  tier          = "Exotic",

  pointCloudSlots = {
    { id = "paint_body",  displayName = "Paint - Body", maps = { "car_paint" } },
    { id = "hood",        displayName = "Hood",         maps = { "hood" } },
    { id = "rear_bumper", displayName = "Rear Bumper",  maps = { "rear_bumper" } },
    { id = "wing",        displayName = "Wing",         maps = { "wing" } },
    { id = "wheel_front", displayName = "Wheel - Front",maps = { "front_wheel", "wheel_f_color" } },
  },

  -- Low-riding cars need this - Z shifts the bounding box center up from the ground plane.
  bboxOverride = {
    halfWidth  = 1.155,
    halfDepth  = 2.324,
    halfHeight = 0.639,
    centerOffset = { x = 0, y = 0, z = 0.313 },
  },

  categories = {},

  constraints = {
    -- trunk C or D uses popup headlights - headlight must be F
    { option = "trunk", values = Opts("C", "D"),
      resolves = {
        { option = "headlight", blockedValues = Opts("A-E"), value = "OptionF" }
      }},
    -- headlight F (popup) requires trunk C or D to fit around it
    { option = "headlight", values = Opts("F"),
      resolves = {
        { option = "trunk", blockedValues = Opts("A", "B"), value = "OptionC" }
      }},
  }
}

local function buildCategories()
  vehicleConfig.categories = {
    car_paint    = C("Body Paint",    "paint",    "Primary color",      Palettes.PAINT_COLORS, paintPrice),
    brake_color  = C("Brake Caliper", "paint",    "Caliper color",      Palettes.BRAKE_COLORS, function() return 400 end),
    wheel_f_color= C("Rims (Front)",  "paint",    "Front rim color",    Palettes.WHEEL_COLORS, function() return 600 end),
    wheel_rim_color=C("Rims (Outer)", "paint",    "Rim lip color",      Palettes.WHEEL_COLORS, function() return 600 end),

    hood = P("Hood", "body", "Hood style", {
      {"OptionA", "Stock Hood",  "Factory hood",        0},
      {"OptionB", "Vented Hood", "Performance hood", 3500},
    }),

    rear_bumper = P("Rear Bumper", "body", "Rear bumper style", {
      {"OptionA", "Stock",        "Factory bumper",        0},
      {"OptionB", "Sport",        "Sport-tuned bumper", 2500},
      {"OptionC", "Wide",         "Wide-body bumper",   4000},
    }),

    wing = P("Wing", "body", "Rear wing", {
      {"OptionNone", "None",      "No wing",                0},
      {"OptionA",    "Low Wing",  "Low-profile spoiler", 2500},
      {"OptionB",    "Mid Wing",  "Mid-height wing",     4000},
    }),

    headlight = P("Headlight", "body", "Headlight style", {
      {"OptionA", "Stock",   "Fixed headlights",    0},
      {"OptionF", "Popup",   "Pop-up headlights", 6000},
    }),

    trunk = P("Trunk", "body", "Trunk style", {
      {"OptionA", "Stock",  "Factory trunk",             0},
      {"OptionB", "Vented", "Vented trunk",           2000},
      {"OptionC", "Popup A","Trunk with popup lights", 4000},
      {"OptionD", "Popup B","Vented trunk + popup",    5500},
    }),

    front_wheel = P("Wheel (Front)", "wheels", "Front wheel design", {
      {"OptionA", "Stock",   "Factory wheels",   0},
      {"OptionB", "5-Spoke", "Forged 5-spoke", 3000},
    }),

    seat_color     = C("Seats",         "interior", "Seat upholstery",     Palettes.SEAT_COLORS, function() return 1000 end),
    interior_color = C("Interior Trim", "interior", "Door panels and dash", Palettes.SEAT_COLORS, function() return 600 end),
    window_tint    = C("Window Tint",   "misc",     "Window glass tint",   Palettes.WINDOW_TINTS, function() return 300 end),
  }
end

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

  -- pointCloud.json: camera positions per slot - captured with GLC Point Cloud mode
  -- idlePaths.json: garage cinematic paths - captured with GLC Paths mode (Vehicle scope)
  vehicleConfig.pointCloud = loadLocalJson("data/pointCloud.json")
  vehicleConfig.idlePaths  = loadLocalJson("data/idlePaths.json")
  vehicleConfig.langFiles  = loadLocalLangDir("lang")

  VehicleCore.RegisterAndInit(vehicleConfig)
end)

return vehicleConfig
```

---

## pointCloud.json structure

Captured with [GLC Point Cloud mode](GLC-Point-Cloud.md). One position per slot ID. The four fixed entries (`default`, `checkout`, `showcase`, `stock`) are always required.

```json
{
  "vehicleId": "your_car_base",
  "orbitCenter": { "x": 0.0, "y": 0.0, "z": 0.5 },
  "boundingBox": { "halfWidth": 1.1, "halfDepth": 2.3, "halfHeight": 0.6, "yaw": 90.0 },
  "slots": [
    { "id": "paint_body",  "displayName": "Paint - Body", "maps": ["car_paint"] },
    { "id": "hood",        "displayName": "Hood",         "maps": ["hood"] }
  ],
  "positions": [
    { "name": "default",    "x": 0.0, "y": -5.0, "z": 1.5, "yaw": 0.0, "pitch": -10.0, "roll": 0.0, "fov": 60.0 },
    { "name": "checkout",   "x": 0.0, "y": -5.0, "z": 1.5, "yaw": 0.0, "pitch": -10.0, "roll": 0.0, "fov": 60.0 },
    { "name": "showcase",   "x": 0.0, "y": -5.0, "z": 1.5, "yaw": 0.0, "pitch": -10.0, "roll": 0.0, "fov": 60.0 },
    { "name": "stock",      "x": 0.0, "y": -5.0, "z": 1.5, "yaw": 0.0, "pitch": -10.0, "roll": 0.0, "fov": 60.0 },
    { "name": "paint_body", "x": 2.0, "y": -4.0, "z": 1.2, "yaw": 30.0, "pitch": -8.0, "roll": 0.0, "fov": 55.0,
      "lookAt": { "x": 0.0, "y": 0.0, "z": 0.5 } },
    { "name": "hood",       "x": 0.5, "y": -3.5, "z": 1.8, "yaw": 10.0, "pitch": -20.0, "roll": 0.0, "fov": 50.0 }
  ]
}
```

The `name` of each position matches the `id` of a slot entry. Every slot needs a matching position or the camera has no target for that subcategory. Don't hand-author this file - use GLC to capture positions.

---

## idlePaths.json structure

Captured with [GLC Paths mode](GLC-Paths.md) using Vehicle scope. Exported from GLC and copied to `data/idlePaths.json` in your mod folder.

```json
[
  {
    "name": "path_01",
    "interpolation": "Linear",
    "easing": false,
    "title": true,
    "playbackDuration": 6,
    "lookAt": { "x": 0.0, "y": 0.0, "z": 0.5 },
    "positions": [
      { "x": -5.0, "y": -2.0, "z": 1.5, "yaw": 45.0, "pitch": -12.0, "roll": 0.0, "fov": 60.0 },
      { "x":  5.0, "y": -2.0, "z": 1.5, "yaw": -45.0,"pitch": -12.0, "roll": 0.0, "fov": 60.0 }
    ]
  },
  {
    "name": "path_02",
    "interpolation": "Cubic",
    "easing": true,
    "title": false,
    "playbackDuration": 8,
    "positions": [ ... ]
  }
]
```

`title: true` marks the path GarageCore plays first when the garage opens (one per vehicle). Paths cycle after the title path. Don't hand-author this file - capture keyframes with GLC.

---

## bboxOverride

When a vehicle rides low or has unusual geometry, the auto-measured bounding box may be off. Override it in the Lua schema:

```lua
vehicleConfig.bboxOverride = {
    halfWidth  = 1.155,
    halfDepth  = 2.324,
    halfHeight = 0.639,
    centerOffset = { x = 0, y = 0, z = 0.313 },
}
```

`centerOffset.z` shifts the geometric center up from the ground plane. This matters for the color picker camera orbit calculations.

---

## Override patterns summary

| Pattern | When to use | F40 LBWK example |
|---------|------------|-----------------|
| Letter clamping | Many options share a mesh shape | Wing A-R all use `_a` mesh |
| Multi-component unit | One subcategory drives 3+ components with different appearance bindings per component | Rear bumper: 3 painted pieces + shadow |
| Cross-subcategory coupling | Part A's shape requires Part B's mesh to change | Hood B/C changes rear window geometry |

For more override patterns, see [Overrides](VC-Overrides.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Complete-Vehicle.md"><b>Examples: Complete Vehicle</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="FAQ.md"><b>Help: FAQ</b></a></td>
</tr></table>

<!-- page-nav:end -->
