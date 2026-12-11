# VehicleCore - Color Palettes

Five palette arrays ship with VehicleCore and are exposed via `VehicleCore.Palettes`. They're backed by **SDH0's Vehicle Resources mod** - a shared material archive (`color_pack.ent`) that holds all 71 color appearances in a single `.mesh` file.

Each painted component on an SDH0 vehicle (body panel, door, hood, etc.) is a **shell mesh**: it contains only the geometry for the painted area and has no appearances or materials. Via `.archive.xl`, that shell mesh inherits all 71 appearances from the shared Vehicle Resources mesh at runtime.

When VehicleCore sets `mesh.meshAppearance = n"metallic_red"` on a paint component, the game resolves `metallic_red` from whichever mesh the shell inherited its materials from - Vehicle Resources.

If you open an SDH0 paint component mesh in WolvenKit it will look empty. That's expected. The 71 appearances aren't there - they're in `colorpack.archive`.

```lua
local Palettes = VehicleCore.Palettes

vehicleConfig.categories.car_paint = C(
  "Body Paint", "paint", "Primary body color",
  Palettes.PAINT_COLORS,
  VehicleCore.Helpers.paintPrice
)
```

Two ways to use them:

**Option A - Depend on Vehicle Resources.**

For each painted part, split out only the submesh that needs the color into its own `.mesh` file. Leave it empty - no appearances, no materials. Point it at Vehicle Resources via your `.xl` file; the shared mesh supplies all 71 appearances at runtime.

- Extract the painted submesh into a standalone `.mesh`
- Match its UV to the Vehicle Resources `.mlmask`
- Reference Vehicle Resources in your mod's `.xl` file

The component mesh will have no appearance entries in WolvenKit. That's correct - they come from the shared mesh at runtime.

Zero duplication, but your mod requires Vehicle Resources to be installed.

**Option B - Implement the names yourself.** Define your own mesh appearances using the same lowercase names (`metallic_red`, `chrome`, `matt_blue`, etc.) in your own archive. More work, but self-contained.

You can also skip the shared palettes entirely and define your own color list - see [Custom palettes](#custom-palettes).

---

## PAINT_COLORS (70 entries)

**Solid:**
`Beige`, `Black`, `Blue`, `Brown`, `Charcoal`, `Darkblue`, `Darkbrown`, `Darkgray`, `Darkgreen`, `Darkwasabi`, `Gray`, `Green`, `Lime`, `Orange`, `Pearlwhite`, `Pink`, `Red`, `Skyblue`, `Slategray`, `White`, `Workblue`, `Yellow`

**Special solids:**
`Bronze`, `Chrome`, `Copper`, `Gold`

**Metallic (`Metallic_`):**
`Metallic_beige`, `Metallic_blue`, `Metallic_bronze`, `Metallic_brown`, `Metallic_charcoal`, `Metallic_darkblue`, `Metallic_darkbrown`, `Metallic_darkgray`, `Metallic_darkgreen`, `Metallic_darkred`, `Metallic_darkwasabi`, `Metallic_gold`, `Metallic_green`, `Metallic_mintsky`, `Metallic_orange`, `Metallic_pearlwhite`, `Metallic_pink`, `Metallic_purple`, `Metallic_red`, `Metallic_silver`, `Metallic_skyblue`, `Metallic_workblue`

**Matte (`Matt_`):**
`Matt_Beige`, `Matt_Black`, `Matt_Blue`, `Matt_Brown`, `Matt_Charcoal`, `Matt_Darkblue`, `Matt_Darkbrown`, `Matt_Darkgray`, `Matt_Darkgreen`, `Matt_Darkwasabi`, `Matt_Gray`, `Matt_Green`, `Matt_Lime`, `Matt_Orange`, `Matt_Pearlwhite`, `Matt_Pink`, `Matt_Red`, `Matt_Skyblue`, `Matt_Slategray`, `Matt_White`, `Matt_Workblue`, `Matt_Yellow`

---

## SEAT_COLORS (18 entries)

Used for seat upholstery and interior trim. Same palette, different appearance type:

| Component | Appearance type |
|-----------|----------------|
| Seats | `n"seat"` |
| Door panels, dashboard, trim | `n"interior"` |

```swift
config.AddAppearance(n"seat_fl",    n"seat_color",     n"seat");
config.AddAppearance(n"door_fl_in", n"interior_color", n"interior");
```

`Beige`, `Black`, `Blue`, `Brown`, `Darkblue`, `Darkbrown`, `Darkgreen`, `Darkred`, `Gray`, `Green`, `Lime`, `Orange`, `Pink`, `Purple`, `Red`, `Skyblue`, `White`, `Yellow`

---

## WHEEL_COLORS (23 entries)

`Beige`, `Black`, `Blue`, `Bronze`, `Brown`, `Chrome`, `DarkBlue`, `DarkGray`, `DarkGreen`, `DarkRed`, `Gold`, `Green`, `Lemon`, `Lime`, `MattBronze`, `Orange`, `Pink`, `Purple`, `Red`, `Silver`, `Skyblue`, `White`, `Yellow`

---

## BRAKE_COLORS (15 entries)

`Black`, `Blue`, `Bronze`, `Brown`, `Chrome`, `Green`, `Lime`, `Orange`, `Pink`, `Purple`, `Red`, `Silver`, `Skyblue`, `White`, `Yellow`

---

## WINDOW_TINTS (7 entries)

`White`, `Blue`, `Green`, `Pink`, `Red`, `Yellow`, `Black`

---

## paintPrice helper

`VehicleCore.Helpers.paintPrice` is pure string pattern matching - no registry, no table lookup:

| Pattern | Price |
|---------|-------|
| starts with `Metallic_` | 3500 |
| starts with `Matt_` | 4500 |
| exactly `Chrome` | 8000 |
| contains `Gold` | 7500 |
| contains `Bronze` or `Copper` | 5000 |
| contains `Pearl` | 3500 |
| anything else | 2000 |

Name your custom color `Metallic_Seafoam` and it prices at 3500. Name it `SpecialEditionBlue` and it gets 2000. For a flat price, pass a function:

```lua
vehicleConfig.categories.brake_color = C(
  "Brake Caliper", "paint", "Caliper color",
  Palettes.BRAKE_COLORS,
  function() return 400 end
)
```

---

## Custom palettes

`C()` accepts any string array. The strings become both the choice IDs and the mesh appearance names (lowercased):

```lua
vehicleConfig.categories.car_paint = C(
  "Body Paint", "paint", "Custom color",
  { "CandyRed", "SeafoamGreen", "Midnight_Blue", "Pearl_White" },
  VehicleCore.Helpers.paintPrice
)
```

VehicleCore sets `meshAppearance` to `candyred`, `seafoamgreen`, `midnight_blue`, `pearl_white`. Your mesh needs appearances with exactly those names. No dependency on Vehicle Resources required - your mod owns the archive and material definitions.

### Giving your colors proper names

The garage only knows names for the shared palette colors. Anything else shows up as the raw ID, so `color_dark_blue` reads as `color_dark_blue`. `C()` in VehicleCore 1.0.0 takes no names, so give the category a `displayChoices` table after you build it:

```lua
vehicleConfig.categories.car_paint = C(
  "Body Paint", "paint", "Custom color",
  { "color_dark_blue", "color_sand", "cc_off" },
  VehicleCore.Helpers.paintPrice
)
vehicleConfig.categories.car_paint.displayChoices = {
  color_dark_blue = "Dark Blue",
  color_sand      = "Desert Sand",
  cc_off          = "Off",
}
```

- The little square next to the name is guessed from the ID (`color_dark_blue` gets a blue one). You can't set it yourself.
- Only name your own IDs. Colors the shared palette already knows (`blue`, `darkblue`, `Metallic_red`...) always show the shared name, and that's the one that gets translated.

To translate your names, put them in a lang file. See [Language files](VC-Getting-Started.md#language-files).

---

## Material appearances on your meshes

VehicleCore lowercases every color ID before setting `meshAppearance`:

| Color ID | `meshAppearance` set to |
|----------|------------------------|
| `Metallic_red` | `metallic_red` |
| `Matt_Blue` | `matt_blue` |
| `Chrome` | `chrome` |
| `DarkBlue` | `darkblue` |
| `CandyRed` | `candyred` |

If the appearance doesn't exist on the mesh, `LoadAppearance()` falls back to `default`. No crash, just wrong color.

---

## Livery - two patterns

Livery can be a color subcategory or a discrete part subcategory depending on what you're building.

### Color-based livery (C)

One sticker design available in multiple colors. Each color variant is a material swap on the same sticker mesh shape.

```lua
vehicleConfig.categories.livery = C(
  "Livery", "paint", "Sticker color",
  { "None", "White", "Black", "Red", "Gold" },
  function() return 1500 end
)
```

```swift
config.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery", n"option");
```

The sticker mesh needs appearances named `none`, `white`, `black`, `red`, `gold`.

### Design-based livery (P)

Multiple distinct livery graphics, each as a different mesh appearance. Each option is a different design, not a color change.

```lua
vehicleConfig.categories.livery = P(
  "Livery", "body", "Racing livery design",
  {
    {"OptionNone", "None",     "Clean body",           0},
    {"OptionA",    "Livery A", "Stripe racing design", 3000},
    {"OptionB",    "Livery B", "Number graphic",       3000},
    {"OptionC",    "Livery C", "Full wrap",            4500},
  }
)
```

```swift
config.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery", n"option");
```

The sticker mesh needs appearances named `optionnone`, `optiona`, `optionb`, `optionc`.

Use `P()` when each livery is a distinct design. Use `C()` when it's one design in multiple colors.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Overrides.md"><b>VehicleCore: Overrides</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GC-Overview.md"><b>GarageCore: Overview</b></a></td>
</tr></table>

<!-- page-nav:end -->
