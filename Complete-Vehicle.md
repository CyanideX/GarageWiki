# Complete Vehicle Example

A full working car: SDH0's BMW M4 CS as it ships. Paint, a livery on the body and the wing, splitters with shadows, front and rear wheels, an interior that swaps meshes, a trunk the garage opens on its own, and custom sound. One file, and it passes `car_check.js` as written.

<img alt="Header-Hood" src="images/header-hood.png" />

## File layout

```
archive/pc/mod/
  sdh0_bmwm4cs.archive
  sdh0_bmwm4cs.xl

r6/scripts/SDH0_BMWM4CS/
  sdh0_bmwm4cs.reds
  data/
    cloud.json

r6/tweaks/SDH0_BMWM4CS/
  sdh0_bmwm4cs.yaml
```

---

## sdh0_bmwm4cs.reds

```swift
// BMW M4 CS

module sdh0.bmw_m4_cs

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*

@if(ModuleExists("VehicleCore.Internal"))
public class BMWM4CS extends VehicleCar {
    public func Build() -> Void {
        this.Car(n"bmw_m4_cs", "BMW M4 CS", t"Vehicle.bmw_m4_cs_base", n"bmw_m4_cs_base")
            .Meshes("sdh0\\bmw\\m4_cs", "bmw_m4_cs")
            .Tier(n"Sport")
            .Data("SDH0_BMWM4CS")
            .Box(1.024, 2.526, 0.7808, new Vector3(0.0, -0.059, 0.4212))
            .NoSecondaryColor()
            .Baked();

        this.Sound(n"v_car_villefort_deleon")
            .Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic")
            .Ignition(n"v_car_villefort_deleon_ignition_on", n"v_car_villefort_deleon_ignition_off")
            .Gears(n"v_car_quadra_type_66_gear_up", n"v_car_quadra_type_66_gear_down")
            .Doors(n"v_car_villefort_cortes_door_open", n"v_car_villefort_cortes_door_close")
            .Hood(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close")
            .Trunk(n"v_car_rayfield_caliburn_trunk_open", n"v_car_rayfield_caliburn_trunk_close");

        this.Slot(n"paint_body", "Body", [n"car_paint", n"livery"]);
        this.Slot(n"paint_brake", "Brakes", [n"brake_color"]);
        this.Slot(n"bumper_front", "Front Bumper", [n"splitter_f", n"headlight"]);
        this.Slot(n"bumper_back", "Rear Bumper", [n"splitter_b"]);
        this.Slot(n"exhaust", "Exhaust", [n"exhaust"]);
        this.Slot(n"roof", "Roof", [n"roof"]);
        this.Slot(n"wing", "Wing", [n"wing"]);
        this.Slot(n"splitter_side", "Side Splitter", [n"splitter_s"]);
        this.Slot(n"wheel_front", "Front Wheel", [n"front_wheel", n"wheel_f_color", n"tirelettering"]);
        this.Slot(n"wheel_back", "Rear Wheel", [n"rear_wheel", n"wheel_b_color"]);
        this.Slot(n"wheel_all", "Wheels (All)", [n"wheel_rim_color"]);
        this.Slot(n"interior_dash", "Dashboard", [n"speedometer"]);
        this.Slot(n"interior_trim", "Interior Trim", [n"interior_color"]);
        this.Slot(n"interior_seats", "Seats", [n"seat_color"]);
        this.Slot(n"cargo", "Trunk", [n"trunk_ext"]);
        this.Slot(n"window_side", "Window Tint", [n"window_tint"]);

        this.Camera(n"livery", n"livery");
        this.Camera(n"splitter_f", n"splitter_f");
        this.Camera(n"headlight", n"headlight");

        this.Color(n"car_paint", "Body", n"paint", "Custom paint finish for the entire body", VehiclePalette.Paint()).PaintPrice().Default(n"Metallic_blue");
        this.Color(n"brake_color", "Brake Caliper", n"paint", "Custom color for brake calipers visible through wheels", VehiclePalette.Brake()).Price(400).Default(n"Red");
        this.Color(n"wheel_f_color", "Front Rim", n"paint", "Front wheel rim face color", VehiclePalette.Wheel()).Price(600).Default(n"DarkGray");
        this.Color(n"wheel_b_color", "Rear Rim", n"paint", "Rear wheel rim face color", VehiclePalette.Wheel()).Price(600).Default(n"DarkGray");
        this.Color(n"wheel_rim_color", "Rim Lip", n"paint", "Outer rim lip color for both front and rear wheels", VehiclePalette.Wheel())
            .Price(600)
            .Default(n"Silver");
        this.Part(n"livery", "Livery", n"body", "Apply racing liveries and decals to the body")
            .Choice(n"OptionNone", "None", "Clean painted body without graphics", 0)
            .Choice(n"OptionA", "Livery A", "Custom racing livery design", 2500)
            .Choice(n"OptionB", "Livery B", "Custom racing livery design", 2500)
            .Choice(n"OptionC", "Livery C", "Custom racing livery design", 2500)
            .Consumable()
            .Default(n"OptionNone");
        this.Part(n"splitter_f", "Front Splitter", n"body", "Front splitter and aero element")
            .Choice(n"OptionNone", "None", "Clean factory front bumper", 0)
            .Choice(n"OptionA", "Street Splitter", "Mild extension for street use", 1850)
            .Choice(n"OptionB", "Sport Splitter", "Aggressive sport splitter", 3200)
            .Choice(n"OptionC", "Race Splitter", "Full-width racing splitter with support rods", 5400)
            .Choice(n"OptionD", "Carbon Splitter", "Lightweight carbon fiber construction", 7800)
            .Choice(n"OptionE", "GT Splitter", "GT3-style racing splitter with canards", 8900)
            .Choice(n"OptionF", "DTM Splitter", "DTM championship inspired design", 9500)
            .Default(n"OptionNone");
        this.Part(n"splitter_s", "Side Splitter", n"body", "Side skirt extensions for improved airflow")
            .Choice(n"OptionNone", "None", "Factory side profile", 0)
            .Choice(n"OptionA", "Street Skirts", "Subtle side extensions", 1600)
            .Choice(n"OptionB", "Sport Skirts", "Aggressive side skirts with fins", 2800)
            .Choice(n"OptionC", "Carbon Skirts", "Carbon fiber side skirts", 4200)
            .Default(n"OptionNone");
        this.Part(n"splitter_b", "Rear Splitter", n"body", "Rear diffuser for increased rear downforce")
            .Choice(n"OptionNone", "None", "Factory rear bumper", 0)
            .Choice(n"OptionA", "Street Diffuser", "Mild diffuser for street use", 1800)
            .Choice(n"OptionB", "Sport Diffuser", "Aggressive diffuser with fins", 3200)
            .Choice(n"OptionC", "Race Diffuser", "Full race diffuser with strakes", 5600)
            .Choice(n"OptionD", "Carbon Diffuser", "Lightweight carbon fiber", 7400)
            .Default(n"OptionNone");
        this.Part(n"roof", "Roof", n"body", "Roof panel design and material")
            .Choice(n"OptionA", "Stock", "Factory painted roof panel", 0)
            .Choice(n"OptionB", "Painted Roof", "Painted roof panel", 2000)
            .Default(n"OptionA");
        this.Part(n"wing", "Wing", n"body", "Rear wing for increased downforce and styling")
            .Choice(n"OptionNone", "None", "Clean trunk lid without wing", 0)
            .Choice(n"OptionA", "Lip Spoiler", "Subtle lip spoiler extension", 1200)
            .Choice(n"OptionB", "Street Wing", "Fixed wing for street use", 2200)
            .Choice(n"OptionC", "Sport Wing", "Aggressive sport wing", 3600)
            .Choice(n"OptionD", "GT Wing", "High-mounted GT-style wing", 5400)
            .Choice(n"OptionE", "Adjustable Wing", "Wing with adjustable angle of attack", 6800)
            .Choice(n"OptionF", "Carbon Wing", "Lightweight carbon fiber racing wing", 8200)
            .Default(n"OptionNone");
        this.Part(n"headlight", "Headlight", n"body", "Headlight assembly design and configuration")
            .Choice(n"OptionA", "Stock", "Factory halogen headlights", 0)
            .Choice(n"OptionB", "LED Lights", "LED headlight upgrade", 3200)
            .Default(n"OptionA");
        this.Part(n"exhaust", "Exhaust", n"body", "Exhaust system for sound and performance")
            .Choice(n"OptionA", "Stock", "Factory exhaust system", 0)
            .Choice(n"OptionB", "Sport Exhaust", "Sport exhaust with deeper tone, +8HP", 3800)
            .Default(n"OptionA");
        this.Part(n"speedometer", "Dashboard", n"interior", "Interior dashboard and steering wheel configuration")
            .Choice(n"OptionA", "Stock", "Factory interior layout", 0)
            .Choice(n"OptionB", "Cyberpunk", "Cyberpunk-styled dashboard", 6200)
            .Default(n"OptionA");
        this.Color(n"seat_color", "Interior Color (Secondary)", n"interior", "Second interior color", VehiclePalette.Seat()).Price(1000).Default(n"Black");
        this.Color(n"interior_color", "Interior Color", n"interior", "Main interior color", VehiclePalette.Seat()).Price(800).Default(n"Black");
        this.Part(n"trunk_ext", "Cargo", n"interior", "Trunk storage and cargo accessories")
            .Choice(n"OptionNone", "Stock", "Factory trunk configuration", 0)
            .Choice(n"OptionA", "Storage Box", "Organized cargo box system", 400)
            .Default(n"OptionNone");
        this.Part(n"front_wheel", "Front Wheel", n"wheels", "Front wheel design")
            .Choice(n"OptionA", "Stock", "Factory 19\" front wheels", 0)
            .Choice(n"OptionB", "5-Spoke Sport", "5-spoke sport design", 3200)
            .Choice(n"OptionC", "Multi-Spoke", "Multi-spoke elegant design", 3600)
            .Choice(n"OptionD", "Mesh Wheels", "Classic mesh pattern", 4200)
            .Choice(n"OptionE", "Split-5", "Split 5-spoke racing design", 4600)
            .Choice(n"OptionF", "Forged Light", "Forged lightweight wheels", 6800)
            .Default(n"OptionA");
        this.Part(n"rear_wheel", "Rear Wheel", n"wheels", "Rear wheel design")
            .Choice(n"OptionA", "Stock", "Factory 20\" rear wheels", 0)
            .Choice(n"OptionB", "5-Spoke Sport", "5-spoke sport design", 3600)
            .Choice(n"OptionC", "Multi-Spoke", "Multi-spoke elegant design", 4000)
            .Choice(n"OptionD", "Mesh Wheels", "Classic mesh pattern", 4600)
            .Choice(n"OptionE", "Split-5", "Split 5-spoke racing design", 5000)
            .Choice(n"OptionF", "Forged Light", "Forged lightweight wheels", 7200)
            .Default(n"OptionA");
        this.Part(n"tirelettering", "Tire Lettering", n"wheels", "Sidewall tire lettering and graphics")
            .Choice(n"OptionA", "Stock", "Standard tire branding", 0)
            .Choice(n"OptionB", "White Letters", "Classic white wall lettering", 300)
            .Choice(n"OptionC", "Colored Letters", "Custom colored tire lettering", 400)
            .Default(n"OptionA");
        this.Color(n"window_tint", "Window Tint", n"misc", "Tinted window glass for style and privacy", VehiclePalette.WindowTint()).Price(300).Default(n"Black");

        // Splitters
        this.AddPartWithShadow(n"splitter_front", n"splitter_front_shadow", n"splitter_f", "splitter_front_00", "splitter_front_00_shadow");
        this.AddPartWithShadow(n"splitter_side", n"splitter_side_shadow", n"splitter_s", "splitter_side_00", "splitter_side_00_shadow");
        this.AddPartWithShadow(n"splitter_back", n"splitter_back_shadow", n"splitter_b", "splitter_back_00", "splitter_back_00_shadow");

        // Headlight
        this.AddPartWithShadow(n"headlight_01", n"headlight_shadow", n"headlight", "headlight_00", "headlight_00_shadow");

        // Wing
        this.AddPaintedPart(n"wing_01", n"wing", "wing_00", n"car_paint");
        this.AddPaintedPart(n"wing_st", n"wing", "wing_st_00", n"livery");
        this.AddShadow(n"wing_shadow", n"wing", "wing_00_shadow");

        // Roof
        this.AddPaintedPart(n"roof_01", n"roof", "roof_paint_00", n"car_paint");

        // Trunk
        this.AddPart(n"trunk_drop_01", n"trunk_ext", "trunk_drop_00");

        // Exhaust
        this.AddPartWithShadow(n"exhaust_01", n"exhaust_01_shadow", n"exhaust", "exhaust_00", "exhaust_00_shadow");

        // Tires
        this.AddQuad(n"tire_01_fl_a", n"tire_01_fr_a", n"tire_01_bl_a", n"tire_01_br_a", n"tirelettering", "tire_f_00", "tire_b_00");

        // Front Wheels
        this.AddWheelPair(n"wheel_01_fl_a", n"wheel_01_fr_a", n"wheel_01_fl_b", n"wheel_01_fr_b", n"front_wheel", "wheel_f_00", "wheel_f_01", n"wheel_f_color", n"wheel_rim_color");
        this.AddPart(n"wheel_01_fl_c", n"front_wheel", "wheel_f_02");
        this.AddPart(n"wheel_01_fr_c", n"front_wheel", "wheel_f_02");

        // Rear Wheels
        this.AddWheelPair(n"wheel_01_bl_a", n"wheel_01_br_a", n"wheel_01_bl_b", n"wheel_01_br_b", n"rear_wheel", "wheel_b_00", "wheel_b_01", n"wheel_b_color", n"wheel_rim_color");
        this.AddPart(n"wheel_01_bl_c", n"rear_wheel", "wheel_b_02");
        this.AddPart(n"wheel_01_br_c", n"rear_wheel", "wheel_b_02");

        // Interior
        this.AddPart(n"interior_01", n"speedometer", "interior_00");
        this.AddPart(n"interior_04", n"speedometer", "interior_t_00");
        this.AddShadow(n"interior_01_shadow", n"speedometer", "interior_00_shadow");
        this.AddPart(n"steering_wheel", n"speedometer", "stwheel_00");
        this.AddShadow(n"stwheel_01_shadow", n"speedometer", "stwheel_00_shadow");
        this.AddPaintedPart(n"interior_02", n"speedometer", "interior_first_00", n"seat_color");
        this.AddPaintedPart(n"interior_03", n"speedometer", "interior_second_00", n"interior_color");

        // Body Paint
        this.AddAppearance(n"car_paint", [
            n"body_02", n"bumper_b_02", n"bumper_f_02", n"door_fl_b", n"door_fr_b", n"engine_02", n"hood_b", n"trunk_b"
        ]);

        // Livery
        this.AddAppearance(n"livery", [n"body_st_01", n"bumper_b_st", n"bumper_f_st", n"door_fl_st", n"door_fr_st", n"hood_st", n"trunk_st_01"]);

        // Seat Color
        this.AddAppearance(n"seat_color", [n"door_fl_c", n"door_fr_c"]);

        // Windows
        this.AddAppearance(n"window_tint", [n"window_f", n"window_b", n"window_bl_01", n"window_br_01", n"window_fl_a", n"window_fr_a"]);

        // Brakes
        this.AddAppearance(n"brake_color", [n"wheel_01_fl_center", n"wheel_01_fr_center", n"wheel_01_bl_center", n"wheel_01_br_center"]);
    }
}
```

The calls in `Build()` find each other by id, so their order mostly doesn't matter. The identity calls do have to chain off `Car()`: `car_check.js` and the bake tools read the file as text and only look for them there, see [Keep Build() plain](VC-Getting-Started.md#keep-build-plain). `.Box()` and the `Slot` lines are for Garage's cameras, both are on [Advanced Vehicle](Example-Advanced-Vehicle.md#box). The livery is `Consumable()`, so Garage charges for it every time like paint. `.Baked()` is there because `bake_defaults.js` wrote the defaults into the BMW's `.app`, see [The default look](VC-Standalone.md#the-default-look).

---

## What you get for free

VehicleCore adds a few "(All)" pickers on top of your categories, so the player can set several at once:

| Group | When | Sets |
|-------|------|------|
| Rims (All) | The car has `wheel_f_color` and `wheel_b_color` | Both rim colors |
| Wheels (All) | The car has `front_wheel` and `rear_wheel` | Both wheel designs |
| Interior (All) | Two or more color categories in `interior` with the exact same color list | All of them |

The BMW gets all three. `seat_color` and `interior_color` both use `VehiclePalette.Seat()`, so they make Interior (All). The same match in `body` or `misc` gives "Body Colors (All)" or "Misc Colors (All)". `paint` and `wheels` never get a matched one, only the two rows above.

Don't want one? `this.DropGroup(n"interior_all")` removes it, and `this.NoAutoGroups()` turns them all off. `this.Group(id, name, section, type, [targets], source)` adds your own, where `source` is the category whose choices and current value the picker shows.

---

## Parts that open the car

When the player opens one of these categories in the garage, the car opens a panel so the part's actually in view. It closes again when they back out.

| Category id | Opens |
|-------------|-------|
| `hood_ext` | The hood |
| `engine` | The hood |
| `trunk_ext` | The trunk |
| `trunk_cargo` | The trunk |
| `doors` | Both front doors |

Those exact names, nothing else. `roof_ext` or `cargo_ext` won't open anything. Neither do `hood` and `trunk` themselves, you want the lid shut to see the lid.

`doors` is for door styles that animate differently, like swing against sliding. Pick another style and the doors shut first, the new set goes on, then they open again, so each style shows its own animation. Its camera is the `checkout` point unless your car's point cloud has a `doors` one.

"Hood" and "trunk" here are the car's `hood` and `trunk` door slots, not where the panel sits. So it's whatever your `.ent` animates on that slot, front trunk or not.

A few more go by name too:

| Category id | What happens |
|-------------|-------------|
| `headlight`, `taillight` | High beams on |
| `popup` | High beams on and the popups go up |

The popups are the `seat_back_left_window` and `seat_back_right_window` slots, the same two the [Starter Template](Starter-Template.md)'s `AddToggle` lines use.

The BMW's `trunk_ext` is the cargo box. Opening Cargo pops the trunk, so the player sees the box go in.

---

## .app components

The names are SDH0's. Pick your own and use the same ones in the car file, character for character.

| Component | Call | Driven by |
|-----------|---------|-----------|
| `body_02`, `door_fl_b`, `hood_b`, `trunk_b`... | `AddAppearance` | `car_paint` color |
| `body_st_01`, `door_fl_st`, `hood_st`... | `AddAppearance` | `livery` choice |
| `splitter_front` + `splitter_front_shadow` | `AddPartWithShadow` | `splitter_f` mesh and shadow |
| `wing_01` | `AddPaintedPart` | `wing` mesh + `car_paint` color |
| `wing_st` | `AddPaintedPart` | `wing` mesh + `livery` choice |
| `wing_shadow` | `AddShadow` | `wing` shadow |
| `trunk_drop_01` | `AddPart` | `trunk_ext` mesh |
| `tire_01_fl_a` to `tire_01_br_a` | `AddQuad` | `tirelettering` mesh, front pair and rear pair |
| `wheel_01_fl_a/fr_a` | `AddWheelPair` | `front_wheel` mesh + `wheel_f_color` |
| `wheel_01_fl_b/fr_b` | `AddWheelPair` | `front_wheel` mesh + `wheel_rim_color` |
| `wheel_01_fl_c/fr_c` | `AddPart` | `front_wheel` mesh, no color |
| `interior_02`, `interior_03` | `AddPaintedPart` | `speedometer` mesh + `seat_color` / `interior_color` |
| `wheel_01_fl_center`... | `AddAppearance` | `brake_color` |
| `window_f`, `window_b`... | `AddAppearance` | `window_tint` |
| `interior_ui`, `interior_t_ui` | none | Switched off and on after every change, or the screens don't redraw after a mesh swap |

That last row needs no line in the car file. VehicleCore does it for any widget component with one of four names, see [ENT Components](VC-ENT-Components.md#widget-components-worlduiwidgetcomponent).

---

## Mesh files

Every part and shadow needs a file per choice letter at `<pathPrefix>\<mesh or shadow>\<modelPrefix>_<meshBase>_<letter>.mesh`. `OptionNone` hides the component, so it needs no file. For the BMW:

| Component | Choice | Path in the archive |
|-----------|--------|----------------|
| `splitter_front` | OptionA | `sdh0\bmw\m4_cs\mesh\bmw_m4_cs_splitter_front_00_a.mesh` |
| `splitter_front` | OptionB | `sdh0\bmw\m4_cs\mesh\bmw_m4_cs_splitter_front_00_b.mesh` |
| `splitter_front_shadow` | OptionA | `sdh0\bmw\m4_cs\shadow\bmw_m4_cs_splitter_front_00_shadow_a.mesh` |
| `wing_st` | OptionC | `sdh0\bmw\m4_cs\mesh\bmw_m4_cs_wing_st_00_c.mesh` |
| `trunk_drop_01` | OptionA | `sdh0\bmw\m4_cs\mesh\bmw_m4_cs_trunk_drop_00_a.mesh` |

Color-only components (`body_02`, `window_f`, `wheel_01_fl_center`...) keep one mesh, only their appearances matter. The appearance is the choice id in lowercase: `Metallic_blue` loads `metallic_blue`.

That goes for the livery too. It's a `Part` on `AddAppearance`, so the sticker meshes need appearances called `optionnone`, `optiona`, `optionb` and `optionc`, with `optionnone` blank.

`car_check.js` walks every one of these paths for every choice and fails the car if one isn't in the archive.

---

## Livery

Two ways to put a livery on a part, and the BMW uses both:

```swift
// Panels that never change shape: color only
this.AddAppearance(n"livery", [n"body_st_01", n"hood_st"]);

// A part with its own shapes: the wing's letter picks the mesh, the livery picks its look
this.AddPaintedPart(n"wing_st", n"wing", "wing_st_00", n"livery");
```

Pick Wing C with Livery B and `wing_st` loads `bmw_m4_cs_wing_st_00_c.mesh` with its `optionb` appearance.

---

## Show/hide parts

The BMW doesn't have one, but plenty of cars do: an antenna, a roof rack, a decal with no variants. No mesh file per letter, the component keeps whatever mesh it has in the `.app`. `OptionNone` hides it, any other choice shows it:

```swift
this.Part(n"antenna", "Antenna", n"misc", "Roof antenna")
    .Choice(n"OptionNone", "None", "No antenna", 0)
    .Choice(n"OptionA", "Installed", "Stock antenna", 0)
    .Default(n"OptionA");
this.AddVisiblePart(n"antenna_01", n"antenna");
```

It's also the safe way to do a wing or a kit with collision. Swapping a mesh that has collision onto a moving car can launch it, so show and hide the wing kit instead, and strip its collision. See [Collision](VC-ENT-Components.md#collision).

The bake leaves these alone, VehicleCore needs the mesh there to hide it. So without VehicleCore the part looks however your `.app` has it, whatever its default.

---

## sdh0_bmwm4cs.yaml

The record is a normal TweakXL record. The lines that matter here:

```yaml
UIIcon.bmw_m4_cs_icon:
  $type: UIIcon_Record
  atlasPartName: nokota
  atlasResourcePath: sdh0\bmw\m4_cs\icons\bmw_m4_cs_manufacturers.inkatlas

Vehicle.bmw_m4_cs_manufacturer:
  $type: VehicleManufacturer_Record
  enumName: bmw_m4_cs_icon

Vehicle.bmw_m4_cs_base:
  appearanceName: bmw_m4_cs_base
  manufacturer: Vehicle.bmw_m4_cs_manufacturer
  player_audio_resource: v_car_villefort_deleon
  traffic_audio_resource: v_car_villefort_deleon_traffic
  # ...

Vehicle.bmw_m4_cs_base.dealerPrice: 30000
```

- **Its own manufacturer record.** Cars that share one manufacturer record with different icons fight over it, and the last one loaded wins the logo for all of them. One per car fixes that.
- **The vanilla sound profiles.** They're the `Sound()` source, so the car still has an engine without VehicleCore. See [Sound](VC-Sound.md#the-yaml-names-the-vanilla-profile).
- **`dealerPrice`.** What Garage thinks the car's worth when it's sold or claimed. A car with no `Tier()` or `garageTier` gets its tier from it too, so `car_check.js` warns when the two disagree. The BMW's 30000 lands on Standard while its file says Sport, so it gets that warning. `Tier()` wins in game and either one can be right, it's your call. The rest of Garage's flats are on [Your car's record](GC-Overview.md#your-cars-record).

`car_check.js` also fails a yaml with the same key twice in one block. TweakXL just keeps one of them and doesn't tell you which.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Starter-Template.md"><b>Examples: Starter Template</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Example-Advanced-Vehicle.md"><b>Examples: Advanced Vehicle</b></a></td>
</tr></table>

<!-- page-nav:end -->
