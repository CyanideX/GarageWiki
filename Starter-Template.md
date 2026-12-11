# Starter Template

A copy-paste ready car file for VehicleCore 2.0. Search for `YOUR_` and replace each one, the rest is boilerplate.

| Placeholder | Replace with |
|-------------|-------------|
| `YOUR_MOD` | Your mod's folder under `r6/scripts` and `r6/tweaks` (e.g. `SDH0_MySuperCar`) |
| `YOUR_MODULE` | Your redscript module (e.g. `sdh0.mysupercar`) |
| `YOUR_CLASS` | Your car's class name (e.g. `MySuperCar`) |
| `YOUR_CAR_ID` | Short lowercase id (e.g. `mysupercar`) |
| `YOUR_CAR_RECORD` | TweakDB record (e.g. `Vehicle.mysupercar_base`) |
| `YOUR_CAR_DISPLAY` | Name shown in the garage (e.g. `My Super Car`) |
| `YOUR_BRAND` | Brand folder (e.g. `myfords`) |
| `YOUR_CAR_FOLDER` | Car subfolder (e.g. `supercar`) |
| `YOUR_CAR_MODEL` | Mesh filename prefix (e.g. `supercar`) |
| `YOUR_CAR_APP` | Base appearance name in the `.app` (e.g. `supercar_base`) |
| `YOUR_CAR_TIER` | `Standard`, `Classic`, `Sport`, `Muscle`, `Premium`, `Exotic` or `Hyper` |

---

## File layout

```
archive/pc/mod/
  YOUR_CAR_ID.archive

r6/scripts/YOUR_MOD/
  YOUR_CAR_ID.reds
  YOUR_CAR_ID_German.reds     (optional, one file per language)
  data/                       (optional, camera data)
    cloud.json
    paths/
      *.json

r6/tweaks/YOUR_MOD/
  YOUR_CAR_ID.yaml
```

No CET folder. The whole car is one redscript file. Translations are on [Advanced Vehicle](Example-Advanced-Vehicle.md#translations).

---

## YOUR_CAR_ID.reds

```swift
// r6/scripts/YOUR_MOD/YOUR_CAR_ID.reds

module YOUR_MODULE

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*

@if(ModuleExists("VehicleCore.Internal"))
public class YOUR_CLASS extends VehicleCar {
    public func Build() -> Void {
        // CHANGE: identity. Data() is your r6/scripts folder name, leave it out if you ship no camera data
        this.Car(n"YOUR_CAR_ID", "YOUR_CAR_DISPLAY", t"YOUR_CAR_RECORD", n"YOUR_CAR_APP")
            .Meshes("YOUR_BRAND\\YOUR_CAR_FOLDER", "YOUR_CAR_MODEL")
            .Tier(n"YOUR_CAR_TIER")
            .Data("YOUR_MOD")
            .NoSecondaryColor();

        // OPTIONAL: a copy of a vanilla sound with your own horn and doors. Delete to keep the vanilla sound
        this.Sound(n"v_car_rayfield_caliburn")
            .Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic")
            .Doors(n"v_car_villefort_cortes_door_open", n"v_car_villefort_cortes_door_close");

        // CHANGE: camera slots, named like the points in data/cloud.json. Delete if you ship no camera data
        this.Slot(n"paint_body", "Body", [n"car_paint"]);
        this.Slot(n"hood", "Hood", [n"hood"]);
        this.Slot(n"wheel_front", "Front Wheel", [n"front_wheel", n"wheel_f_color"]);

        // CHANGE: categories. Every one needs a Default() that's one of its choices
        this.Color(n"car_paint", "Body", n"paint", "Custom paint finish for the entire body", VehiclePalette.Paint()).PaintPrice().Default(n"Metallic_red");
        this.Color(n"brake_color", "Brake Caliper", n"paint", "Custom color for brake calipers visible through wheels", VehiclePalette.Brake()).Price(400).Default(n"Red");
        this.Color(n"wheel_f_color", "Front Rim", n"paint", "Front wheel rim face color", VehiclePalette.Wheel()).Price(600).Default(n"Chrome");
        this.Color(n"wheel_rim_color", "Rim Lip", n"paint", "Outer rim lip color", VehiclePalette.Wheel()).Price(600).Default(n"Black");
        this.Part(n"hood", "Hood", n"body", "Hood design and venting configuration")
            .Choice(n"OptionA", "Stock", "Factory hood", 0)
            .Choice(n"OptionB", "Sport Hood", "Vented sport hood", 3000)
            .Default(n"OptionA");
        this.Part(n"front_wheel", "Front Wheel", n"wheels", "Front wheel design")
            .Choice(n"OptionA", "Stock", "Factory wheels", 0)
            .Choice(n"OptionB", "5-Spoke", "Forged 5-spoke", 3000)
            .Default(n"OptionA");
        this.Color(n"seat_color", "Interior Color", n"interior", "Main interior color", VehiclePalette.Seat()).Price(800).Default(n"Black");
        this.Color(n"window_tint", "Window Tint", n"misc", "Tinted window glass for style and privacy", VehiclePalette.WindowTint()).Price(300).Default(n"White");

        // CHANGE: your components, by the names in your .app
        // Body paint: color only, any number of panels can share one category
        this.AddAppearance(n"car_paint", [n"body_paint", n"door_fl_paint", n"door_fr_paint"]);

        // Hood: YOUR_BRAND\YOUR_CAR_FOLDER\mesh\YOUR_CAR_MODEL_hood_00_a.mesh, _b.mesh...
        this.AddPart(n"hood_01", n"hood", "hood_00");
        this.AddPaintedPart(n"hood_paint", n"hood", "hood_paint_00", n"car_paint");

        // Wheels
        this.AddWheelPair(n"wheel_face_fl", n"wheel_face_fr", n"wheel_rim_fl", n"wheel_rim_fr",
            n"front_wheel", "wheel_f_face", "wheel_f_rim", n"wheel_f_color", n"wheel_rim_color");
        this.AddAppearance(n"brake_color", [n"caliper_fl", n"caliper_fr", n"caliper_bl", n"caliper_br"]);

        // Window tint and interior
        this.AddAppearance(n"window_tint", [n"window_fl", n"window_fr"]);
        this.AddAppearance(n"seat_color", [n"seat_fl", n"seat_fr"]);

        // OPTIONAL: popups on the shared popup key. Delete if your car has none
        // this.AddToggle(n"popup", n"seat_back_left_window", 1.0, 0.5);
        // this.AddToggle(n"popup", n"seat_back_right_window", 1.0, 0.5);
    }
}
```

The quick reference:

| Call | What it does |
|------|-------------|
| `this.Car(id, name, record, appearance)` | The car. `appearance` is the `.app` appearance VehicleCore watches spawns of |
| `.Meshes(pathPrefix, modelPrefix)` | Where your meshes are and how their names start |
| `.Tier(n"...")` | The car's tier in Garage. Labor, repairs and sale prices scale with it, and a garage can turn away tiers above its limit. Without it Garage uses the record's `garageTier`, then the car's price |
| `.Data("YOUR_MOD")` | Where Garage looks for `data/cloud.json` and `data/paths/*.json` |
| `.NoSecondaryColor()` | The game's own color picker (the one opened from inside the car) skips its secondary color. Garage still paints a `car_secpaint` if you have one |
| `this.Part(id, name, section, description)` | A category with its own choices, then one `.Choice(id, name, description, price)` each |
| `this.Color(id, name, section, description, colors)` | A color category. Every color costs 0 until you add a price |
| `.Price(n)` | Same price for every choice |
| `.PaintPrice()` | VehicleCore's paint pricing: 2000 plain, 3500 metallic and pearl, 4500 matt, 5000 bronze and copper, 7500 gold, 8000 chrome |
| `.Default(id)` | What the car wears until the player picks something. Required on every category |
| `this.Slot(id, name, [categories])` | The camera position those categories fly to |
| `this.Sound(source)` | A copy of that vanilla sound profile, see [Sound](VC-Sound.md) |

Sections are `paint`, `body`, `wheels`, `interior` and `misc`. Any other name gets a button of its own, labeled with the raw id and never translated. The color lists are `VehiclePalette.Paint()`, `Seat()`, `Wheel()`, `Brake()` and `WindowTint()`. Their ids are the appearance names your meshes need, lowercased (`Metallic_red` looks for `metallic_red`).

Name your categories the way other cars do ("Front Wheel", "Rim Lip", "Stock") and VehicleCore's translations cover them for free. [Language files](VC-Getting-Started.md#language-files) has the naming rules.

Every call is on [Mapping Reference](VC-Mapping-Reference.md).

---

## YOUR_CAR_ID.yaml

Only the bits VehicleCore and Garage care about. The rest of your record stays as it is.

```yaml
YOUR_CAR_RECORD:
  appearanceName: YOUR_CAR_APP
  # The vanilla profiles Sound() copies, so the car still has sound without VehicleCore
  player_audio_resource: v_car_rayfield_caliburn
  traffic_audio_resource: v_car_rayfield_caliburn_traffic

# OPTIONAL: uncomment with the popup lines, so Garage's exploded view moves those slots like popups, not back windows
# YOUR_CAR_RECORD.garageBackSlots: "popup"
```

[Sound](VC-Sound.md#the-yaml-names-the-vanilla-profile) explains why the yaml names the vanilla profile. A roof on the back window slots takes `"roof"` instead, see [Features](VC-Features.md#toggles-and-garages-exploded-view). Garage reads a few more flats off the record if you want them (`dealerPrice`, `garageTier`, `garageSwappable` and friends), see [Your car's record](GC-Overview.md#your-cars-record).

---

## What to change and what to copy

| Section | Action |
|---------|--------|
| `YOUR_*` placeholders | Change every one |
| Gate and import lines | Copy as-is, in every `.reds` file, translations too. They keep your car from breaking other mods when VehicleCore is missing or old |
| `Car()` chain | Change. The appearance has to match your `.app` exactly |
| `Slot` lines | Change ids and categories, or delete them if you have no camera data |
| `Part` / `Color` lines | Change ids, names, prices and defaults |
| `Add*` lines | Change. Component names match your `.app`, character for character |
| `data/` folder | Optional. See [Advanced Vehicle](Example-Advanced-Vehicle.md#camera-data) |

A typo in an id still compiles, then does nothing in game. Run `node tools/car_check.js <your mod folder>` from the VehicleCore repository before you test. It lists every mismatch and checks your archive has every mesh the file can ask for. With WolvenKit's CLI installed it also checks every component name against your `.app` and `.ent`.

---

## Coming from 1.x

The VehicleCore repository has converters that write this file from your old meshconfig and `init.lua`: `tools/lua2schema.js` for a Lua schema, `tools/convert_car.js` for a `.reds` one. Overrides get ported by hand. [Upgrading to 2.0](VC-Upgrading.md) walks through it.

Old `pointCloud.json` and `idlePaths.json` need converting too. `lua2schema.js` does that on the way, otherwise see [Advanced Vehicle](Example-Advanced-Vehicle.md#old-camera-files).

Before you release, run `tools/car_check.js` over your mod and bake your defaults into the `.app`. Both are on [Without VehicleCore](VC-Standalone.md).

For a full car with livery, shadows and a trunk that opens in the garage, see [Complete Vehicle](Complete-Vehicle.md).
For constraints, translations, camera data and letter rules, see [Advanced Vehicle](Example-Advanced-Vehicle.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-JSON-Reference.md"><b>Location Creator: JSON Reference</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Complete-Vehicle.md"><b>Examples: Complete Vehicle</b></a></td>
</tr></table>

<!-- page-nav:end -->
