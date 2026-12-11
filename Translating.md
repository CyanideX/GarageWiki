# Translating

Garage, VehicleCore, Garage Manager and XUtils all get their text through Codeware, so a translation is one redscript file. You don't edit anything of ours, and the file can ship as its own mod.

What ships already: Garage in English, German, Korean and Simplified Chinese, VehicleCore and Garage Manager in English, German and Korean, XUtils in English.

## Garage, VehicleCore and Garage Manager

1. Copy the English file of the mod you're translating:

   | Mod | Copy | Your class extends |
   |-----|------|--------------------|
   | Garage | `r6/scripts/Garage/Localization/GarageEnglish.reds` | `GarageTranslation` |
   | VehicleCore | `r6/scripts/VehicleCore/Localization/VehicleCoreEnglish.reds` | `VehicleCoreTranslation` |
   | Garage Manager | `r6/scripts/GarageManager/Localization/GarageManagerEnglish.reds` | `GarageManagerTranslation` |

2. Put the copy in your own folder under `r6/scripts`, so updating our mod never overwrites it. The file name doesn't matter.
3. Give it your own `module` line, import ours, rename the class to something nobody else will pick, and set `Language()` to the game's code for your language (the table's below).
4. Translate the second string on each line. Leave the keys alone.

A Spanish Garage, cut down to one line:

```swift
module GarageSpanish
import Codeware.Localization.*
import Garage.Localization.*

public class GarageSpanish extends GarageTranslation {
  public func Language() -> CName { return n"es-es"; }

  protected func DefineTexts() -> Void {
    this.Text("Garage-Prompt-Enter", "Entrar al garaje");
  }
}
```

That's all. Our mod finds every class built on its translation class by itself, so there's no list to add yours to. Any line you leave out shows in English.

Garage Manager runs without Codeware, so its English file has an `@if(ModuleExists("Codeware.Localization"))` line above every import and class. Keep them in your copy, and put one above your `import GarageManager.Localization.*` too, or a player without Codeware loses every script mod.

XUtils' own text (its Mod Settings page, the HUD arranger, screenshots) works the same way. Copy `red4ext/plugins/XUtils/scripts/Localization/XUtilsEnglish.reds` and extend `XUtilsTranslation`. Its classes have no module, so the only import you need is Codeware's. It ships in English only.

Bits of text that get filled in: `{0}`, `{1}` in Garage, Garage Manager and XUtils, `%s` in VehicleCore. Keep them, and move them wherever your grammar wants. `Garage-Format-Thousands` is the thousands separator in prices, and `€$` in front of an amount is the game's eddies symbol, so leave it be.

Garage's Mod Settings page reads its names and descriptions from the same file (the `Garage-Settings-` keys), so translating those translates the settings too. VehicleCore's three key settings are plain English in its code, so they stay English.

**Why not a provider of your own?** Codeware's guide shows translation mods with their own `ModLocalizationProvider`. Don't do that for any of these. Every provider puts its English in before its translation, and Codeware doesn't promise which provider goes first, so your Spanish can end up buried under our English. Extending our class means our provider loads yours, always after the English.

## Cars

A car's English lives in its car file, not in a Codeware package, so there's nothing for a translation to fight with. Translating a car is Codeware's normal setup: one file per language, each with its own provider. Spanish for someone else's car:

```swift
module YourCarSpanish

@if(ModuleExists("VehicleCore.Internal"))
import Codeware.Localization.*

@if(ModuleExists("VehicleCore.Internal"))
public class YourCarSpanishProvider extends ModLocalizationProvider {
    public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
        return Equals(language, n"es-es") ? new YourCarSpanish() : null;
    }

    public func GetFallback() -> CName {
        return n"en-us";
    }
}

@if(ModuleExists("VehicleCore.Internal"))
public class YourCarSpanish extends ModLocalizationPackage {
    protected func DefineTexts() -> Void {
        this.Text("VehicleCore-your_car-hood-OptionB-Name", "Capó deportivo");
    }
}
```

Put it in a folder of your own under `r6/scripts`. The `@if` lines switch it off when VehicleCore isn't installed, same as in a car file. In the keys, `your_car` is the id from the car's `Car()` line and the rest are ids exactly as the car file writes them. The full list is in [Language files](VC-Getting-Started.md#language-files).

If it's your own car, the same file goes in the car mod next to the car file, one per language (`yourcar_German.reds`, `yourcar_Korean.reds`). [Translations](Example-Advanced-Vehicle.md#translations) has a real one.

Common part names ("Front Bumper", "Brake Caliper", "None") don't need any of that. VehicleCore's language files have a shared list, keyed on the English text, that every car uses when it has no translation of its own. Translating VehicleCore translates those for every car at once.

## Language codes

These are the game's codes, and they aren't all ISO. Korean is `kr-kr`, not `ko-kr`. Japanese is `jp-jp`.

| Language | Code | Language | Code |
|----------|------|----------|------|
| English | `en-us` | Japanese | `jp-jp` |
| German | `de-de` | Korean | `kr-kr` |
| French | `fr-fr` | Chinese (Simplified) | `zh-cn` |
| Italian | `it-it` | Chinese (Traditional) | `zh-tw` |
| Spanish | `es-es` | Arabic | `ar-ar` |
| Spanish (Latin America) | `es-mx` | Thai | `th-th` |
| Portuguese (Brazil) | `pt-br` | Turkish | `tr-tr` |
| Polish | `pl-pl` | Czech | `cz-cz` |
| Russian | `ru-ru` | Hungarian | `hu-hu` |
| Ukrainian | `ua-ua` | | |

## Saving the file

Save it as UTF-8 **without** a BOM. In VS Code that's "UTF-8" in the bottom bar, not "UTF-8 with BOM". In Notepad++ it's Encoding > UTF-8. With a BOM, redscript stops at line 1 of your file and every script mod is off for that launch. PowerShell 5's `Set-Content -Encoding utf8` adds one, so don't write the file with that.

## The compile warning

redscript's log has a warning like this for each of our mods:

```
this cast cannot succeed, because 'Garage.Localization.GarageTranslation' is not related to 'ISerializable'
```

Ignore it. It's on the line that finds translation files: the compiler can't tell what kind of object Codeware hands back, so it guesses wrong. VehicleCore gets the same warning where it finds cars, key bindings and feature providers, and Garage where it finds its addons.

## Checking it in game

Pick your language under the game's language settings. If some text stays in the old language, restart the game.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Example-Advanced-Vehicle.md"><b>Examples: Advanced Vehicle</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="FAQ.md"><b>Help: FAQ</b></a></td>
</tr></table>

<!-- page-nav:end -->
