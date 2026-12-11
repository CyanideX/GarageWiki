# Example: Advanced Vehicle

Based on SDH0's Chevrolet Camaro SS 2010. It covers what a complex car adds on top of the basics: constraints, a custom box, its own camera data, translations, letter rules for an engine bay that follows the hood, custom sound and popups. A few bits come from the F40 and the GT500 where the Camaro doesn't have one.

For the simpler baseline, see [Complete Vehicle](Complete-Vehicle.md).

---

## File layout

```
r6/scripts/SDH0_ChevroletCamaroSS2010/
  sdh0_chevroletcamaross2010.reds
  sdh0_chevroletcamaross2010_German.reds
  sdh0_chevroletcamaross2010_Korean.reds
  data/
    cloud.json
    paths/
      path_01.json
      path_02.json
      path_03.json

r6/tweaks/SDH0_ChevroletCamaroSS2010/
  sdh0_chevroletcamaross2010.yaml
```

Every `.reds` file gates every declaration in it on `VehicleCore.Internal`, translations included. No exceptions, or a player without VehicleCore loses all their script mods.

---

## sdh0_chevroletcamaross2010.reds

Cut down to the parts this page talks about. The full file has 35 categories.

```swift
module sdh0.camaro_ss_2010

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*

@if(ModuleExists("VehicleCore.Internal"))
public class ChevroletCamaroSS extends VehicleCar {
    public func Build() -> Void {
        this.Car(n"camaro_ss_2010", "Chevrolet Camaro SS", t"Vehicle.camaro_ss_2010_base", n"camaro_ss_2010_base")
            .Meshes("sdh0\\chevrolet\\camaro_ss_2010", "camaro_ss_2010")
            .Tier(n"Muscle")
            .Data("SDH0_ChevroletCamaroSS2010")
            .Box(1.173, 2.598, 0.797, new Vector3(0.0, -0.0502, 0.4364))
            .Baked();

        this.Sound(n"v_car_quadra_type_66")
            .Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic")
            .Doors(n"v_car_villefort_cortes_door_open", n"v_car_villefort_cortes_door_close")
            .Hood(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close")
            .Trunk(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close");

        this.Slot(n"paint_body", "Body", [n"car_paint", n"car_secpaint"]);
        this.Slot(n"bumper_back", "Rear Bumper", [n"bumper_back", n"splitter_back"]);
        this.Slot(n"exhaust", "Exhaust", [n"exhaust"]);
        this.Slot(n"hood", "Hood", [n"hood"]);
        // ...

        this.Color(n"car_secpaint", "Body (Secondary)", n"paint", "Secondary paint color for accent panels", VehiclePalette.Paint()).PaintPrice().Default(n"Black");
        this.Part(n"exhaust", "Exhaust", n"body", "Exhaust system for sound and performance")
            .Choice(n"OptionA", "Stock", "Factory exhaust system", 0)
            .Choice(n"OptionB", "Wide End", "Upgraded dual tip exhaust", 3200)
            .Choice(n"OptionC", "Tri Tips", "Tri tip exhaust", 5800)
            .Choice(n"OptionD", "Dual-Tip", "Dual tip split exhaust", 6200)
            .Choice(n"OptionE", "Rectangular", "Full race exhaust with retangular tip", 7400)
            .Choice(n"OptionF", "Hexline", "Unrestricted straight pipe dual split tip", 9600)
            .Default(n"OptionA");
        this.Part(n"bumper_back", "Rear Bumper", n"body", "Rear bumper design and styling")
            .Choice(n"OptionA", "Stock", "Factory rear bumper with diffuser", 0)
            .Choice(n"OptionB", "Sport Bumper", "Sport bumper for wide exhaust tipes", 4200)
            .Default(n"OptionA");
        // ...

        this.When(n"bumper_back", "A").Block(n"exhaust", "D-F", n"OptionA");
        this.When(n"bumper_back", "B").Block(n"exhaust", "A-C", n"OptionD");
        this.When(n"exhaust", "A-C").Block(n"bumper_back", "B", n"OptionA");
        this.When(n"exhaust", "D-F").Block(n"bumper_back", "A", n"OptionB");

        // ...
        // Engine bay. Hoods A-D show the same engine
        this.AddPaintedPart(n"engine_paint", n"hood", "engine_paint_00", n"car_secpaint").Letters("A-D:a");
        this.AddPart(n"engine_t_part_01", n"hood", "engine_t_part_00").Letters("A-D:a");
        this.AddPart(n"engine_t_part_02", n"hood", "engine_t_part_01").Letters("A-D:a");
        // ...
    }
}
```

---

## Constraints

Exhausts D to F have wide tips that only fit the sport bumper. A to C only fit the stock one.

```swift
this.When(n"bumper_back", "A").Block(n"exhaust", "D-F", n"OptionA");
```

Read it as: while the rear bumper is on A, exhausts D to F are off, and if the car has one of them it drops to A. `Block` chains, so one `When` can push several categories:

```swift
this.When(n"tirelettering", "A-C")
    .Block(n"front_wheel", "G-M", n"OptionA")
    .Block(n"rear_wheel", "G-M", n"OptionA");
```

That one's from the Ford GT500. The choice strings take a single letter (`"A"`), a range (`"D-F"`), `"None"` for `OptionNone`, a choice id like a color, or a list of those (`"A-C,E,None"`).

### Write both directions

A rule already works backwards. With only the first line, picking exhaust E on the stock bumper still moves the bumper. But a part that only gets pushed out of the way lands on its default, or the first choice that isn't blocked, not on the one you'd pair with the pick. Pick a wide exhaust and you want the bumper made for it, so write the rule that says so:

```swift
this.When(n"exhaust", "D-F").Block(n"bumper_back", "A", n"OptionB");
```

That's why the Camaro has four lines for one fact. Each side says where the other one goes.

### Packages

Same idea with three parts that only work in sets. Each member gets one rule per set, and each rule places the other two:

```swift
// Low: bumper A, exhaust A-B, wing None or A. High: bumper B-C, exhaust C-D, wing B-C
this.When(n"bumper_front", "A").Block(n"exhaust", "C-D", n"OptionA").Block(n"wing", "B-C", n"OptionNone");
this.When(n"bumper_front", "B-C").Block(n"exhaust", "A-B", n"OptionC").Block(n"wing", "None,A", n"OptionB");
this.When(n"exhaust", "A-B").Block(n"bumper_front", "B-C", n"OptionA").Block(n"wing", "B-C", n"OptionNone");
this.When(n"exhaust", "C-D").Block(n"bumper_front", "A", n"OptionB").Block(n"wing", "None,A", n"OptionB");
this.When(n"wing", "None,A").Block(n"bumper_front", "B-C", n"OptionA").Block(n"exhaust", "C-D", n"OptionA");
this.When(n"wing", "B-C").Block(n"bumper_front", "A", n"OptionB").Block(n"exhaust", "A-B", n"OptionC");
```

Six lines for two sets of three. Leave a member's lines out and picking it still clears the clash, but the other two land on their defaults or their first free choice, which isn't always the matching set.

Forced parts can force others in turn, and the garage follows the chain. If two rules keep pushing each other back and forth, Garage gives up after 10 rounds and logs that the car's constraints may be circular.

Every category and choice a `When` or `Block` names gets checked when VehicleCore registers the car, and by `car_check.js` before that. A choice the category doesn't offer would never match, so the rule would silently do nothing.

---

## Letters: an engine that follows the hood

The Camaro's engine parts follow the hood, but not letter for letter. Hoods A to D share one engine, E to H each have their own. A letter map on each mapping says so, no override needed:

```swift
this.AddPaintedPart(n"engine_paint", n"hood", "engine_paint_00", n"car_secpaint").Letters("A-D:a");
this.AddPart(n"engine_t_part_01", n"hood", "engine_t_part_00").Letters("A-D:a");
this.AddPart(n"engine_t_part_02", n"hood", "engine_t_part_01").Letters("A-D:a");
```

Hoods A to D load `_a`, E to H load their own letter. `engine_paint` takes its color from the secondary paint, so changing either the hood or `car_secpaint` updates it.

The F40 has a few more shapes of the same idea:

```swift
// Only the a and f headlight shadows ship. G sits where A does, H matches the f shadow
this.AddShadow(n"headlight_shadow", n"headlight", "headlight_01_shadow").Letters("A-E,G:a; H:f");
// The back window sits on the hood: shape from the hood, tint from the tint
this.AddPaintedPart(n"window_b", n"hood", "window_b_01", n"window_tint").Letters("A,D-H:a");
```

All of it on [Overrides](VC-Overrides.md), along with `Pose()` for slots that follow a part choice and `Override(ctx)` for the rare thing these can't say.

---

## Box

```swift
.Box(1.173, 2.598, 0.797, new Vector3(0.0, -0.0502, 0.4364))
```

Half width, half length, half height, then where the box's center sits relative to the car's origin, all in meters. Garage measures the car to frame its cameras and to check it against a garage's size limits. Low cars and odd shapes can come out wrong, and then the cameras orbit the wrong spot. `Box` replaces the measurement.

Garage's own box list wins over yours if it already has the car, or the car's model. A record built on a vanilla car keeps that car's model unless the yaml changes it, so a car built on a Type 66 gets the Type 66's box whatever its `Box()` says. See [defaults/bbox.json](GC-Data.md#defaultsbboxjson).

---

## Camera data

`.Data("SDH0_ChevroletCamaroSS2010")` tells Garage where your camera files are: `r6/scripts/SDH0_ChevroletCamaroSS2010/data/`.

| File | What it is |
|------|-----------|
| `data/cloud.json` | Named camera positions around the car |
| `data/paths/*.json` | Idle camera paths, one per file. The file name is the path's name |

Both are optional. Without a `cloud.json` the car gets the garage's camera positions, or Garage's default set, scaled to its size. Without paths it gets the garage's generic ones, or Garage's defaults. Your paths replace those, and any fixed paths the garage has of its own still play.

### Positions and slots

Each `Slot` id names a position in `cloud.json`. When the player opens Exhaust, the camera flies to the point called `exhaust`, because that's the slot `exhaust` is in.

If the cloud has no point by that name, Garage tries a stand-in for some common slot names (`wheel_back` falls back to `wheel_front`, `taillight` to `bumper_back`), then goes to `default`. So always keep a `default` point. A category with no slot at all goes to a point with the category's own name, if there is one.

To send one category somewhere other than its slot's point:

```swift
this.Camera(n"wheelcover_b", n"wheel_back");
```

The point still has to exist in `cloud.json`, or it's `default` again.

Garage looks for a few more by name: `checkout` for the checkout screen, and `explode` for the exploded view, which falls back to `checkout`.

### Paths

Inside each path file, `app.garage.title` marks the opening shot:

```json
"app": {
    "garage": {
        "title": true,
        ...
    }
}
```

The title plays first, once per visit. The rest loop after it, shuffled if the player has Shuffle Idle Paths on in Mod Settings (it's on by default). With no title flagged, whatever comes first opens instead: the garage's own fixed paths if it has any, else your first file by name. A garage with a title of its own plays that one first, and yours joins the loop. The Camaro flags `path_01.json`.

### Capturing

Camera data is captured in game with GarageLocationCreator, not written by hand: positions in Parts Capture ([Point Cloud mode](GLC-Point-Cloud.md)), paths in Path Capture ([Paths mode](GLC-Paths.md)) with Vehicle scope. It takes your slot list from the car file, so each position already carries a slot id.

GarageLocationCreator saves through Garage, straight into the player's own copy: `red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/cloud.json` and `.../paths/`. When it looks right, copy those into your mod's `data` folder.

Garage reads that user copy before your shipped files. Handy for testing, but remember it's there. A user cloud hides your shipped cloud, and user paths hide your shipped paths.

### Old camera files

Garage only reads the version 3 format. A car still shipping `pointCloud.json` gets the generic camera, and Garage's log names the mod.

`lua2schema.js` converts them when it converts the car. For anything else, `tools/car_cameras.js` in the VehicleCore repository does the same job on its own, see [Camera data](VC-Upgrading.md#4-camera-data-and-the-cet-folder) on the upgrade page.

Or let Garage do it: drop the old files into Garage's import folder with your car installed and load a save. The new `cloud.json` and `paths/` land in `red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/`. Copy them into your mod's `data/` and delete the user copy. [Converting old files](GC-Data.md#converting-old-files) has the details.

---

## Translations

Every name and description in the car file is the English text. Each language is one Codeware file next to the car file, gated like it. `sdh0_chevroletcamaross2010_German.reds`:

```swift
module sdh0.camaro_ss_2010

@if(ModuleExists("VehicleCore.Internal"))
import Codeware.Localization.*

@if(ModuleExists("VehicleCore.Internal"))
public class ChevroletCamaroSSGermanProvider extends ModLocalizationProvider {
    public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
        return Equals(language, n"de-de") ? new ChevroletCamaroSSGerman() : null;
    }

    public func GetFallback() -> CName {
        return n"en-us";
    }
}

@if(ModuleExists("VehicleCore.Internal"))
public class ChevroletCamaroSSGerman extends ModLocalizationPackage {
    protected func DefineTexts() -> Void {
        this.Text("VehicleCore-camaro_ss_2010-exhaust-OptionA-Desc", "Serienauspuffanlage ab Werk");
        this.Text("VehicleCore-camaro_ss_2010-exhaust-OptionB-Name", "Breitendrohr");
        this.Text("VehicleCore-camaro_ss_2010-exhaust-OptionB-Desc", "Aufgeruesteter Doppelendrohrauspuff");
        // ...
    }
}
```

The Korean file is a copy with `Korean` in both class names, `kr-kr` for the code and the Korean text. Any new language is the same copy, so anyone can add one as a loose file without touching yours, see [Translating](Translating.md#cars).

English needs no package. Anything a language doesn't define falls back to the car file's text, after VehicleCore's shared text has had a go at it. That's why there's no line for "Exhaust", "Rear Bumper" or "Stock" above: those come translated already. `node tools/text_check.js --list <your mod folder>` lists what the shared text doesn't cover.

| Key | Translates |
|-----|-----------|
| `VehicleCore-<vehicleId>-Name` | The car's name |
| `VehicleCore-<vehicleId>-<category>-Name` / `-Desc` | A category |
| `VehicleCore-<vehicleId>-<category>-<choice>-Name` / `-Desc` | One choice |
| `VehicleCore-<vehicleId>-Slot-<slot>` | A camera slot's name |
| `VehicleCore-<vehicleId>-Group-<group>` | One of your own `Group()` pickers |

Palette color names come translated with VehicleCore, so leave them out. Rename one with `.Label()` and it loses that translation, so only label colors the palettes don't have. A choice key still works on it if you want one.

Coming from a `lang` folder? `tools/lua2schema.js` in the VehicleCore repository writes the translations for you when it converts the `init.lua`, see [Upgrading to 2.0](VC-Upgrading.md#a-1x-car-with-a-lua-schema-lua2schemajs). It puts every language in one `<prefix>_loc.reds` behind one provider, which is how the Camaro ships. That works the same in game, split it per language if you like.

---

## Sound and yaml

```swift
this.Sound(n"v_car_quadra_type_66")
    .Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic")
    .Doors(n"v_car_villefort_cortes_door_open", n"v_car_villefort_cortes_door_close")
    .Hood(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close")
    .Trunk(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close");
```

The Type 66's engine with Cortes doors and Caliburn hood and trunk. And in the yaml, the **vanilla** profile:

```yaml
Vehicle.camaro_ss_2010_base:
  player_audio_resource: v_car_quadra_type_66
  traffic_audio_resource: v_car_quadra_type_66_traffic
```

VehicleCore points the record at `vc_camaro_ss_2010` when the game starts. Without VehicleCore the car keeps the Type 66's sound instead of going silent. [Sound](VC-Sound.md) explains the whole thing.

Popup headlights, a roof or air brakes go in `Build()` too. The F40's popups are two lines on the shared popup key:

```swift
this.AddToggle(n"popup", n"seat_back_left_window", 1.0, 0.5);
this.AddToggle(n"popup", n"seat_back_right_window", 1.0, 0.5);
```

Players rebind the key in Mod Settings (V by default), and it only listens while they sit in a car that has popups. Those two slots are the back windows on most cars, so the yaml tells Garage's exploded view what they really are:

```yaml
# The back window slots are the pop-up headlights, for Garage's exploded view
Vehicle.ferrari_f40_base.garageBackSlots: "popup"
```

[Features](VC-Features.md) has the rest: `.Fast()`, `.States()` and `.FollowHeadlights()` on a toggle, roofs, air, `SetAirBrake`, and writing your own.

---

## Before you ship

- Run `tools/car_check.js` from the VehicleCore repository over the mod. It catches a missing gate, ids that don't line up, meshes or components your archive doesn't have, a broken bake, duplicate yaml keys and audio yaml pointing at the custom profile.
- Bake the defaults into the `.app` and mark the car `Baked()`, so it looks right without VehicleCore. If you have an `Override()`, set its parts by hand.
- Clear your own copy out of `red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/` and check the shipped camera data loads.
- Load a game and run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console. Your car should say `registered` with no problems under it.

Both tools are on [Without VehicleCore](VC-Standalone.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Complete-Vehicle.md"><b>Examples: Complete Vehicle</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Translating.md"><b>Help: Translating</b></a></td>
</tr></table>

<!-- page-nav:end -->
