# Troubleshooting

Something's not working. Start at the top and work down, most problems are in the first two sections. For "how does X work" questions, see the [FAQ](FAQ.md).

---

## Check the basics first

**Required:**
- [Cyber Engine Tweaks](https://www.nexusmods.com/cyberpunk2077/mods/107)
- [Codeware](https://www.nexusmods.com/cyberpunk2077/mods/7087) 1.1.4 or newer
- XUtils 1.0.3 or newer
- VehicleCore. GarageCore's scripts won't load without it, even if none of your cars use it
- [ModSettings](https://www.nexusmods.com/cyberpunk2077/mods/4885) - in-game settings menu. GarageCore's scripts won't load without this either

**Optional:**
- Audioware - garage music and sounds. Without it everything works, just quietly.

---

## The garage won't let me in

GarageCore checks a few things every time you try to enter, and tells you which one failed. Find the message you got:

| Message | What's wrong | Fix |
|---------|--------------|-----|
| *Stand up if you want to do business here.* | You're crouched | Stand up |
| *Holster your weapon if you want to do business.* | Weapon out | Holster it |
| *Heat level too high. You're on your own!* | Police heat 3 or higher | Lose the cops first |
| *Approach the vehicle to begin customization* | You're more than 5 m from the service deck | Walk closer |
| *Exit your vehicle to begin customization.* | You're still in the car | Get out, leave the car on the deck |
| *No vehicles nearby...* | No car near the deck | Park closer |
| *Park your vehicle on the service deck. (X m)* | Car's near but not on the deck | Move it closer, the number is how far off it is |
| *We don't work on those kinds of vehicles.* | This garage doesn't take cars of this tier | Try a different garage |
| *Vehicle is too damaged for customization. Repair it first.* | Modded car too beaten up for Crystal Coat (vanilla cars never get this) | Repair it, or turn off **Block Customization When Damaged** in the Garage settings |
| *No amount of customization is going to fix that...* | The car is wrecked | Nothing to do here |
| *Vehicle exceeds garage size limit (...)* | Car's bigger than this garage allows | Try a different garage |
| *Lockdown / Cooldown / Sale Pending. Come back in ...* | Garage is locked for a while | Wait it out |
| *You've been permanently banned from this garage.* | You burned this one | Find another garage |
| Nothing at all | Codeware missing or older than 1.1.4, or the garage popup is somehow already open | Update Codeware, reload the save |

---

## My car's in the garage but PARTS doesn't work

- **PARTS says unavailable:** the car isn't registered with VehicleCore. Only cars from mods built for VehicleCore get the parts menu. SWAP, Repair, Sell and the rest still work on anything.
- **SWAP says unavailable:** the car only has one appearance, so there's nothing to swap to.

---

## My car isn't customizing (mod authors)

Work through these in order. Each one is a common mistake that fails silently.

1. **`baseAppearance` doesn't match.** It has to be exactly the appearance name in your `.app` (e.g. `n"your_car_base"`), case and all. Get it wrong and VehicleCore never notices your car spawned. This is the big one. See [ENT Components](VC-ENT-Components.md).
2. **Component names don't match.** The `CName` in `AddPart` / `AddAppearance` / etc. has to match the component in your `.app` character for character.
3. **No defaults.** Every subcategory that should be visible on first load needs a `SetDefault`. Without one, parts can spawn hidden.
4. **Colors don't change.** Your mesh needs an appearance for every color ID, in lowercase. `Metallic_red` needs a `metallic_red` appearance. Missing ones quietly fall back to `default`. See [Color Palettes](VC-Color-Palettes.md#material-appearances-on-your-meshes).
5. **Parts flash invisible right after spawn.** That's normal. VehicleCore applies 0.1 s after spawn. Assign the default mesh in the `.app` to cover the gap.
6. **Registrar class clash.** Registrar class names are global across every installed mod. If someone else also has a `MyCarRegistrar`, one of you doesn't load. Pick something unique.

---

## Names and translations look wrong (mod authors)

- **Colors show as raw IDs like `color_dark_blue`.** The garage only knows names for the shared palette. Give the category a `displayChoices` table. See [Giving your colors proper names](VC-Color-Palettes.md#giving-your-colors-proper-names).
- **Your name for a shared color (`blue`, `Metallic_red`) doesn't show.** The shared palette name always wins. Only name your own IDs.
- **Translations don't load.** Check the file name: `de_de.json`, lowercase with an underscore. `de-de.json` or `de_DE.json` won't be found. Then check you're passing `vehicleConfig.langFiles = loadLocalLangDir("lang")` before `RegisterAndInit`. See [Language files](VC-Getting-Started.md#language-files).
- **English shows in another language instead of falling back to `en_us.json`.** There's no English fallback file. With no file for the player's language, the names from `init.lua` show, so keep good English names there.
- **"Wheels (All)" shows up and doesn't make sense for your car.** The built-in wheel groups switch on whenever your car has both subcategories. Set it to `false` in `vehicleConfig.virtualGroups`. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

---

## The cart did something weird

Most of these are on purpose. The garage always checks a pick against what's installed plus what's in the cart, so the preview, the popup and the bill all agree.

- **I removed one part and others went with it.** Parts that a rule forced into the cart live and die with the pick that forced them. Taking out just the forced rear rim would leave tires that don't fit the front, so the whole group goes.
- **I picked a front rim and the rear changed too.** A rule says they have to match in size. The rear gets the same rim if it has it, otherwise the rule's fallback.
- **I changed my mind and the extra parts went back.** Right. When a different pick doesn't need them any more, they go back to what's installed.
- **No warning icon on a part that has a rule.** The icon only shows when picking that part would change something else. If everything it needs is already in the cart, there's nothing to warn about.

If a constraint just isn't firing, check it's written as a separate rule. "Trunk C needs headlight F" and "headlight F needs trunk C" are two rules, not one. See [Constraints](VC-Getting-Started.md#constraints).

---

## No garage music

1. Is Audioware installed? Music needs it.
2. Are **Enable Garage Music** and **Garage Music Volume** set right? Both are under **Music** in the Garage mod settings.
3. Check the game's SFX volume slider. The garage music plays as sound effects, not music.

---

## Getting logs

When you're still stuck, or reporting a bug:

1. Turn on **Debug Logging** in the Garage mod settings (Debug section) and restart the game.
2. Reproduce the problem.
3. Grab `bin/x64/plugins/cyber_engine_tweaks/mods/XUtils/user/logs/GarageCore.log`, plus anything red in the CET console.

Say what you were doing, which car, and which garage.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="FAQ.md"><b>Help: FAQ</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Reference.md"><b>Help: Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->
