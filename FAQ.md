# FAQ

Something broken right now? [Troubleshooting](Troubleshooting.md) has step-by-step checks, including every "the garage won't let me in" message.

---

## Registration

**Do I need to call anything from Lua to make the Redscript registrar work?**
No. `VehicleRegistrar` extends `ScriptableSystem` - the game instantiates it automatically when scripts load. Only the Lua `VehicleCore.RegisterAndInit(vehicleConfig)` call in `onInit` needs to be explicit.

**Does the class name of my registrar matter?**
Yes. Registrar class names are globally unique across all installed mods. If two mods define `MyCarRegistrar`, they conflict and one will not load. Use something unique like `S30Registrar` or `MyCoolCarRegistrar`.

**What happens if VehicleCore isn't installed?**
`GetMod("VehicleCore")` returns nil. Guard against it in `onInit` and log a warning. The vehicle still works normally in game - just without customization.

---

## Customization not working

Quick answers below. For the full checklist, see [My car isn't customizing](Troubleshooting.md#my-car-isnt-customizing-mod-authors).

**Why isn't VehicleCore applying changes to my vehicle?**
Almost always a `baseAppearance` mismatch. VehicleCore filters entity attach events by that name. If it doesn't exactly match an appearance name in your `.app` file, your vehicle entities never trigger customization. Check case and spelling. `baseAppearance` is the `.app` entity appearance (e.g. `n"your_car_base"`), not a paint color - paint colors like `metallic_blue` are `.mesh` entries. See [ENT Components](VC-ENT-Components.md).

**My color change does nothing - the mesh stays on the default appearance.**
The mesh's material library needs an appearance entry for every color in the palette, named in lowercase. `Metallic_red` maps to appearance name `metallic_red`. Missing entries fall back silently to `default`.

**Parts are invisible briefly after spawning - is that normal?**
Yes. VehicleCore applies customization 0.1s after spawn to avoid race conditions. Assign the default mesh directly in the `.app` appearance so the component renders immediately on spawn until the apply fires.

**VehicleCore isn't finding my component.**
Component names are case-sensitive and must match exactly between your `.app` appearance and your Redscript config. Check that the component exists in the `.app` and that the `CName` passed to `AddPart` / `AddAppearance` / etc. matches character for character.

---

## Mesh and appearance

**What's the difference between AddPart, AddAppearance, and AddVisiblePart?**

| Method | Mesh swap | Appearance change |
|--------|-----------|------------------|
| `AddPart` | Yes (by option letter) | No |
| `AddAppearance` | No | Yes |
| `AddVisiblePart` | No | No - show/hide only |

Use `AddAppearance` when the mesh never changes and only the material color varies. Use `AddVisiblePart` when a part just needs to appear or disappear (mesh assigned in `.ent`), with no variants.

**What is the mesh path formula?**
```
{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
```
`letter` comes from the choice name: `OptionA` = `a`, `OptionB` = `b`, `OptionNone` = hidden (no path constructed). Shadows use the same formula with `shadow` instead of `mesh`.

**Can multiple components share the same subcategory?**
Yes. Declare the subcategory once in Lua, reference it in as many mappings as you need. All linked components update together when the setting changes.

**Can I use the same color subcategory for both the body and the bumpers?**
Yes. `AddAppearance(n"bumper_paint", n"car_paint", n"paint")` alongside `AddAppearance(n"body_paint", n"car_paint", n"paint")` - both update when `car_paint` changes.

---

## Defaults

**What happens if I don't call SetDefault for a subcategory?**
VehicleCore has no initial value for it. For `AddPart` mappings the component may be hidden. For `AddAppearance` mappings it falls back to the mesh's `default` appearance. Always set a default for every subcategory that should be visible on first load.

**Does SetDefault affect returning players who already have saved settings?**
No. `SetDefault` only applies when no saved value exists (first load, or after save data is cleared). Existing player choices are preserved.

---

## Config fields

**What does `colorPickerPath` do?**
It points to the inkwidget used for the in-garage color picker popup for your vehicle. Set it to your vehicle's custom widget:
```swift
config.colorPickerPath = "yourmod\\cars\\your_car\\colorpicker\\vehicle_visual_customization.inkwidget";
```
Leave it empty to use the default system color picker.

**What does `skipSecondaryColor` do?**
When `true`, GarageCore hides the secondary color toggle in the paint screen for this vehicle. Set it for vehicles that don't have a secondary paint subcategory (`car_secpaint`).

**What tier should I use?**
It's a free string matched against per-garage tier filters. Common values used in SDH0: `"Sport"`, `"Hyper"`, `"Exotic"`, `"Classic"`, `"Premium"`, `"Muscle"`. Garages with no tier restriction accept all values.

---

## Advanced features

**When do I need a VehicleOverride?**
When the standard mappings can't express what you need:
- A component's mesh letter is clamped (options A-R all share mesh `a`)
- One subcategory affects a component also controlled by another subcategory
- A mesh depends on a combination of two subcategory values
- Multiple components must show/hide atomically

See [Overrides](VC-Overrides.md) for examples.

**How do constraints work?**
Constraints prevent incompatible part combinations. Each constraint entry watches one subcategory and, when it's set to certain values, forces other subcategories to resolve to compatible values. GarageCore checks them live while the player browses (preview, warning icons, popup and cart), not when VehicleCore applies parts. See [Constraints](VC-Getting-Started.md#constraints).

**Do I have to write every constraint twice?**
No. One rule covers both ends of the same clash: pick the blocked part and the other one moves out of the way, to its default or the first choice that's allowed. Write the rule from the other side too when you want to choose where it lands, or when the other direction is a different requirement ("headlight F needs trunk C" isn't the same fact as "trunk C needs headlight F").

**Can a constraint gate a color on a part?**
Yes, they work the same on color subcategories. Block the LED colors on wheels A-D and force `cc_off`, and picking an LED color on a stock wheel switches the wheel for you. Example in [Constraints](VC-Getting-Started.md#constraints).

**Does GarageLocationCreator work with any vehicle or only registered ones?**
Location mode works with any vehicle. Point Cloud mode requires a VehicleCore-registered vehicle with a schema so GLC can read the subcategory list.

**How do I support multiple game languages?**
Add a `lang/` folder next to your `init.lua` with JSON files named by game language, lowercase with an underscore (`de_de.json`, `fr_fr.json`, `ko_kr.json`). Load them with `loadLocalLangDir("lang")` and pass the result as `vehicleConfig.langFiles`. VehicleCore picks the file matching the active game language. There's no English fallback file: with no file for a language, the names in `init.lua` show. See [Language files](VC-Getting-Started.md#language-files).

**My custom colors show up as raw IDs like `color_dark_blue`.**
The garage only has names for the shared palette. Give the category a `displayChoices` table that maps each of your color IDs to a name. See [Giving your colors proper names](VC-Color-Palettes.md#giving-your-colors-proper-names).

**Wheels (All) shows up on my car and it's wrong.**
The built-in `wheel_all` and `wheel_all_color` groups switch on whenever both subcategories exist. If your front and rear don't actually match, set the group to `false` in `vehicleConfig.virtualGroups`. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Example-Advanced-Vehicle.md"><b>Examples: Advanced Vehicle</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Troubleshooting.md"><b>Help: Troubleshooting</b></a></td>
</tr></table>

<!-- page-nav:end -->
