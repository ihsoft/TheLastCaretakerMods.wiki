A More Macros action is implemented by a Blueprint component derived from `BP_MacroAction`. In HelloMacro, `BP_HelloWorld` inherits from this base class and overrides `ExecuteMacro` to display the **Hello World** message. Edit that override to change the example's behavior.

## Add an action in Unreal Editor

- **Definition** — Create a `VoyageItemMacro` under `/Game/Data/Assets/Macros/` with a unique asset name. Use `DA_Macro_HelloWorld` as the example. Set **Name** to the picker label, **Archetype** to the desired category (such as `Inventory`), and **Action Class** to `VoyageMacroAction`.
- **Icon** — Assign a distinct texture asset to **Icon**. Give each action its own texture reference, even if two icons use the same artwork.
- **Handler** — Create a child of `/Game/Mods/MoreMacros/BP_MacroAction` and save the child under `/Game/Mods/MoreMacros/Actions/` or one of its subfolders. In **Class Defaults → Definition**, select your definition. Put your Blueprint logic in the **ExecuteMacro** override. To display a HUD message, call **Show Result** on Self.

## Package the extension

### Cook the assets

Save the project. From the folder containing `Voyage.uproject`, run Unreal Editor's **Cook** commandlet. This PowerShell example uses the UE 5.8 command-line editor. Adjust its installation path and add any other packages your action owns to the list.

```powershell
$editor = 'C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe'
$project = (Resolve-Path .\Voyage.uproject).Path
$packages = @(
    '/Game/Data/Assets/Macros/DA_Macro_HelloWorld'
    '/Game/Mods/HelloMacro/T_HelloWorld'
    '/Game/Mods/MoreMacros/Actions/HelloMacro/BP_HelloWorld'
)
& $editor $project -run=Cook -targetplatform=Windows -SkipZenStore -CookSinglePackageNoRefs ("-Package=" + ($packages -join '+')) -unattended -nop4
if ($LASTEXITCODE -ne 0) { throw 'Cook failed. Check Saved/Logs in the project folder.' }
```

The cooked packages are under `Saved/Cooked/Windows/Voyage/Content/`. The catalogue for the next step is `Saved/Cooked/Windows/Voyage/AssetRegistry.bin`.

### Build the containers

Stage the cooked packages under `Voyage/Content/`, preserving their paths. Use UE 5.8-compatible retoc to extract `scriptobjects.bin` from the installed game's `global.utoc` (`to-legacy --version UE5_8 --no-assets --no-shaders`). Place it at the staging root and run `retoc to-zen --version UE5_8 <stage> HelloMacro.utoc`.

### Pack the catalogue with UnrealPak

`UnrealPak.exe` is a command-line tool installed alongside `UnrealEditor-Cmd.exe`. In the same PowerShell session as the cook, create a response file with one line: the cooked registry's source path and its destination inside the PAK.

```powershell
$unrealPak = Join-Path (Split-Path $editor) 'UnrealPak.exe'
$registry = (Resolve-Path '.\Saved\Cooked\Windows\Voyage\AssetRegistry.bin').Path
$mount = '../../../Voyage/Mods/HelloMacroCatalogue/AssetRegistry.bin'
$out = New-Item -ItemType Directory -Force '.\Saved\CataloguePak'
$list = Join-Path $out.FullName 'Registry.txt'
$pak = Join-Path $out.FullName 'HelloMacro.pak'
[IO.File]::WriteAllText($list, ('"{0}" "{1}"' -f $registry, $mount))
& $unrealPak $pak "-Create=$list" '-Dest=../../../'
if ($LASTEXITCODE -ne 0) { throw 'UnrealPak failed' }
& $unrealPak -List $pak
```

The listing should show one file, `AssetRegistry.bin`, under the mount point `../../../Voyage/Mods/HelloMacroCatalogue/`. Use `Saved/CataloguePak/HelloMacro.pak` alongside the `.ucas` and `.utoc` from retoc. Ship the matching content plugin descriptor loose. The example's ZIP has this layout:

```text
Voyage/Content/Paks/HelloMacro.pak
Voyage/Content/Paks/HelloMacro.ucas
Voyage/Content/Paks/HelloMacro.utoc
Voyage/Mods/HelloMacroCatalogue/HelloMacroCatalogue.uplugin
```

For a repository checkout, the [HelloMacro Python build guide](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/mods/HelloMacro/BUILD.md) covers the same packaging steps with one command.

To test, install the extension alongside DML and More Macros, load a world, select the action in the macro editor and bind it to a free slot. Press the bound key to run your `ExecuteMacro` override.
