# VehicleCore: Color Palettes

VehicleCore ships five color lists in `VehiclePalette`. A color id is also the mesh appearance name: pick `Metallic_red` and VehicleCore sets `meshAppearance = metallic_red` on every component mapped to that category. So whatever list you use, your meshes need appearances with those names.

```swift
this.Color(n"car_paint", "Body Paint", n"paint", "Primary body color", VehiclePalette.Paint()).PaintPrice().Default(n"Metallic_red");
```

Colors are used up when they go on, so Garage charges for paint every time instead of keeping it as an owned part. A color that's a setting rather than material (an LED color, tire lettering) gets `.Reusable()`, see [Reusable colors](#reusable-colors).

## Where the appearances come from

**Option A: use Vehicle Resources.** SDH0's Vehicle Resources mod (`colorpack.archive`) has a shared paint mesh, `sdh0\mesh\paint_pack.mesh`, with appearances for the palette names. SDH0 cars split each painted area into its own "shell" mesh with no appearances of its own, then patch the pack's appearances onto those shells with ArchiveXL in the car's `.xl`:

```yaml
resource:
  patch:
    sdh0\mesh\paint_pack.mesh:
      - sdh0\bmw\m4_cs\mesh\bmw_m4_cs_body_paint_00.mesh
      - sdh0\bmw\m4_cs\mesh\bmw_m4_cs_hood_paint_00.mesh
```

Open one of those shell meshes in WolvenKit and it looks empty. That's expected: the appearances arrive at runtime. No duplicated materials in every car, but your car needs Vehicle Resources installed.

**Option B: ship your own.** Give your meshes their own appearances with the same lowercase names (`metallic_red`, `chrome`, `matt_blue`). More work, no dependency.

Or skip the shared lists and use your own colors, see [Custom palettes](#custom-palettes).

---

## VehiclePalette.Paint() (70)

**Solid:**
`Beige`, `Black`, `Blue`, `Brown`, `Charcoal`, `Darkblue`, `Darkbrown`, `Darkgray`, `Darkgreen`, `Darkwasabi`, `Gray`, `Green`, `Lime`, `Orange`, `Pearlwhite`, `Pink`, `Red`, `Skyblue`, `Slategray`, `White`, `Workblue`, `Yellow`

**Special:**
`Bronze`, `Chrome`, `Copper`, `Gold`

**Metallic (`Metallic_`):**
`Metallic_beige`, `Metallic_blue`, `Metallic_bronze`, `Metallic_brown`, `Metallic_charcoal`, `Metallic_darkblue`, `Metallic_darkbrown`, `Metallic_darkgray`, `Metallic_darkgreen`, `Metallic_darkred`, `Metallic_darkwasabi`, `Metallic_gold`, `Metallic_green`, `Metallic_mintsky`, `Metallic_orange`, `Metallic_pearlwhite`, `Metallic_pink`, `Metallic_purple`, `Metallic_red`, `Metallic_silver`, `Metallic_skyblue`, `Metallic_workblue`

**Matte (`Matt_`):**
`Matt_Beige`, `Matt_Black`, `Matt_Blue`, `Matt_Brown`, `Matt_Charcoal`, `Matt_Darkblue`, `Matt_Darkbrown`, `Matt_Darkgray`, `Matt_Darkgreen`, `Matt_Darkwasabi`, `Matt_Gray`, `Matt_Green`, `Matt_Lime`, `Matt_Orange`, `Matt_Pearlwhite`, `Matt_Pink`, `Matt_Red`, `Matt_Skyblue`, `Matt_Slategray`, `Matt_White`, `Matt_Workblue`, `Matt_Yellow`

---

## VehiclePalette.Seat() (18)

For upholstery and interior trim:

```swift
this.Color(n"seat_color", "Interior Color", n"interior", "Main interior color", VehiclePalette.Seat()).Price(1000).Default(n"Black");
this.AddAppearance(n"seat_color", [n"seat_fl", n"seat_fr"]);
```

`Beige`, `Black`, `Blue`, `Brown`, `Darkblue`, `Darkbrown`, `Darkgreen`, `Darkred`, `Gray`, `Green`, `Lime`, `Orange`, `Pink`, `Purple`, `Red`, `Skyblue`, `White`, `Yellow`

Two interior categories on the same list in the same section get an automatic "Interior (All)" group. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

---

## VehiclePalette.Wheel() (23)

`Beige`, `Black`, `Blue`, `Bronze`, `Brown`, `Chrome`, `DarkBlue`, `DarkGray`, `DarkGreen`, `DarkRed`, `Gold`, `Green`, `Lemon`, `Lime`, `MattBronze`, `Orange`, `Pink`, `Purple`, `Red`, `Silver`, `Skyblue`, `White`, `Yellow`

---

## VehiclePalette.Brake() (15)

`Black`, `Blue`, `Bronze`, `Brown`, `Chrome`, `Green`, `Lime`, `Orange`, `Pink`, `Purple`, `Red`, `Silver`, `Skyblue`, `White`, `Yellow`

---

## VehiclePalette.WindowTint() (7)

`White`, `Blue`, `Green`, `Pink`, `Red`, `Yellow`, `Black`

---

## Prices

`Color()` starts every color at 0. Chain one of these after it, before `.Default()` or after, it doesn't matter:

| Call | Price |
|------|-------|
| `.PaintPrice()` | By the color's name, see below |
| `.Price(400)` | The same for every color |
| `.PriceOf(n"Chrome", 8000)` | Just that color. Put it last, the other two reprice every color |

```swift
this.Color(n"brake_color", "Brake Caliper", n"paint", "Custom color for brake calipers visible through wheels", VehiclePalette.Brake())
    .Price(400)
    .PriceOf(n"Chrome", 1200)
    .Default(n"Red");
```

Leave them all out and every color is free.

### PaintPrice

`PaintPrice()` prices a color by its name. No lookup table, just patterns, checked in this order (first match wins):

| Name | Price |
|---------|-------|
| starts with `Metallic_` | 3500 |
| starts with `Matt_` | 4500 |
| exactly `Chrome` | 8000 |
| contains `Gold` | 7500 |
| contains `Bronze` or `Copper` | 5000 |
| contains `Pearl` | 3500 |
| anything else | 2000 |

So `Metallic_gold` is 3500, not 7500, and `Matt_Pearlwhite` is 4500. Call your custom color `Metallic_Seafoam` and it's 3500, call it `SpecialEditionBlue` and it's 2000. The patterns are case-sensitive, so `metallic_seafoam` is 2000 too.

The same rule is `VehiclePalette.PaintPrice(n"Metallic_red")` if you need it somewhere else.

---

## Paint ids Garage knows

Call the body paint `car_paint` and a second paint `car_secpaint`. Garage looks for those two ids:

- **The paint type picker.** Opening `car_paint` or `car_secpaint` asks for Standard, Metallic or Matte first (only the ones the list has), then shows just that finish. Colors starting `Metallic_` are Metallic, `Matt_` are Matte, everything else is Standard. Case doesn't matter here, unlike `PaintPrice()`, so `metallic_seafoam` lists under Metallic while `PaintPrice()` charges 2000 for it. A list with only one finish skips the picker.
- **Quick Service.** On a VehicleCore car it repaints from `car_paint`, picking a color the car isn't on. A car without a `car_paint` category can't get one, the garage just says *Nothing else in the catalog for this one.*

Any other color category shows all its colors in one list.

---

## Custom palettes

`Color()` takes any list of names. Each one is both the choice id and the mesh appearance name (lowercased):

```swift
this.Color(n"car_paint", "Body Paint", n"paint", "Custom color",
    [n"CandyRed", n"SeafoamGreen", n"Midnight_Blue", n"Pearl_White"]).PaintPrice().Default(n"CandyRed");
```

VehicleCore sets `meshAppearance` to `candyred`, `seafoamgreen`, `midnight_blue`, `pearl_white`. Your mesh needs appearances with exactly those names. No Vehicle Resources needed: your archive, your materials.

Colors that come as separate meshes instead (retextured copies, not appearances) are a `Part()` with a mesh swap. Say a car's interior comes as Dark, Beige and Red copies of the door cards and steering wheel: those are the `_a`, `_b` and `_c` meshes.

```swift
this.Part(n"interior", "Interior", n"interior", "Leather and fabric color")
    .Choice(n"OptionA", "Dark", "Black leather", 0)
    .Choice(n"OptionB", "Beige", "Beige and brown leather", 4000)
    .Choice(n"OptionC", "Red", "Red leather with black stitching", 4000)
    .Default(n"OptionA");
this.AddPaintedPart(n"steering_wheel", n"interior", "stwheel", n"car_paint");
```

That makes it a part the player keeps, not a color they pay for each time. Add `.Consumable()` if you'd rather it worked like paint.

## Giving your colors proper names

The garage only knows names for the shared palette colors. Anything else shows up as the raw id, so `color_dark_blue` reads as `color_dark_blue`. Name them with `Label()`:

```swift
this.Color(n"car_paint", "Body Paint", n"paint", "Custom color", [n"color_dark_blue", n"color_sand", n"cc_off"])
    .PaintPrice()
    .Label(n"color_dark_blue", "Dark Blue", "#102A66")
    .Label(n"color_sand", "Desert Sand", "#C2A878")
    .Label(n"cc_off", "Off")
    .Default(n"color_dark_blue");
```

- The last argument is optional. It's a `#RRGGBB` color for the little square next to the name. Leave it out and Garage looks the id up in its own color table, then guesses from a color word in it (`candy_red` gets red), and shows gray if nothing matches. A swatch Garage can't read gets a warning in its log and the same guess.
- `Label()` only touches colors already in the list, so call it after `Color()`.
- **Don't label colors the shared palette already knows** (`Blue`, `Darkblue`, `Metallic_red`...). Your label wins, which means it stops using VehicleCore's translated color names. Only label your own ids.

To translate your labels, use the choice keys in a language file. See [Language files](VC-Getting-Started.md#language-files).

## Reusable colors

Paint gets used up, so by default Garage charges for a color every time the player picks it and never keeps it as an owned part. Some color categories aren't paint though. An LED ring color or a tire lettering style is a setting: once the player has bought it, switching back should be free. Mark those `.Reusable()`:

```swift
this.Color(n"tire_f_color", "Tires lettering (Front)", n"wheels", "Tires lettering", [n"clean", n"letter"])
    .Price(10)
    .Label(n"clean", "Clean", "#1C1C1C")
    .Label(n"letter", "Lettered", "#E6E6E6")
    .Reusable()
    .Default(n"clean");
```

That's the Quadra Turbo-Z, where tire lettering is a color category. `car_check.js` warns about a color category that looks like a light (`LED`, `neon`, `glow`, `light` in its id, name or description) and isn't `Reusable()`.

---

## Material appearances on your meshes

VehicleCore lowercases every color id before setting `meshAppearance`:

| Color id | `meshAppearance` set to |
|----------|------------------------|
| `Metallic_red` | `metallic_red` |
| `Matt_Blue` | `matt_blue` |
| `Chrome` | `chrome` |
| `DarkBlue` | `darkblue` |
| `CandyRed` | `candyred` |

An empty value sets `default`. If the mesh has no appearance by that name, the part won't show the color you picked, so check spelling and case on the mesh side first.

---

## Livery

Livery can be a color category or a part category, depending on what you're building. A sticker piece that changes shape with its part is an `AddPaintedPart` with `n"livery"` as its color source. One that never changes shape (a door, a mirror) is an `AddAppearance` on `livery`. Or skip the materials and just show and hide decals, see [Show/hide decals](#showhide-decals).

### Color-based livery

One sticker design in several colors. Each color is a material on the same sticker mesh.

```swift
this.Color(n"livery", "Livery", n"paint", "Apply racing liveries and decals to the body", [n"None", n"White", n"Black", n"Red", n"Gold"]).Price(1500).Default(n"None");
this.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery");
```

The sticker mesh needs appearances named `none`, `white`, `black`, `red`, `gold`.

### Design-based livery

Several distinct graphics, each a different mesh appearance.

```swift
this.Part(n"livery", "Livery", n"body", "Apply racing liveries and decals to the body")
    .Choice(n"OptionNone", "None", "Clean body", 0)
    .Choice(n"OptionA", "Livery A", "Stripe racing design", 3000)
    .Choice(n"OptionB", "Livery B", "Number graphic", 3000)
    .Choice(n"OptionC", "Livery C", "Full wrap", 4500)
    .Consumable()
    .Default(n"OptionNone");
this.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery");
```

The sticker mesh needs appearances named `optionnone`, `optiona`, `optionb`, `optionc`. `OptionNone` doesn't hide anything here: livery is only the color source, and the mesh follows `hood`. Make `optionnone` a blank appearance.

Use `Part()` when each livery is its own design, `Color()` when it's one design in several colors.

### Show/hide decals

When the decals are meshes of their own sitting over the paint, you don't need livery appearances at all. One `Part()` with `OptionNone` and the design, and an `AddVisiblePart` per decal. The decals can still follow the body color with an `AddAppearance` on `car_paint`:

```swift
this.Part(n"livery", "Livery", n"body", "The stock stripes")
    .Choice(n"OptionNone", "None", "Clean body", 0)
    .Choice(n"OptionA", "Stock Livery", "Red and white stripes on the body, bumper and wing", 2500)
    .Consumable()
    .Default(n"OptionA");
this.AddVisiblePart(n"body_decal", n"livery");
this.AddVisiblePart(n"bumper_f_decal", n"livery");
```

Decals on a wing that has its own choice depend on which wing is on too, and two categories at once is a job for [Override(ctx)](VC-Overrides.md#overridectx).

A livery goes on like paint, so a part-based one gets `.Consumable()` and the player pays for it every time. Without it, Garage keeps it as an owned part like a wing or a bumper. A color-based livery is a color, so it's used up already. `car_check.js` warns about a part category that looks like a livery, decal, sticker, wrap, vinyl or tint and isn't `Consumable()`.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Overrides.md"><b>VehicleCore: Overrides</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Features.md"><b>VehicleCore: Features</b></a></td>
</tr></table>

<!-- page-nav:end -->
