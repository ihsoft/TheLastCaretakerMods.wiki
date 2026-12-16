This guide is for **More Macros V2**. You’ll add **Hello World** to the Inventory category, bind it to a slot and display a HUD message when you press the key. The [HelloMacro example](https://github.com/ihsoft/TheLastCaretakerMods/tree/master/mods/HelloMacro/Project/Content) ships separately from More Macros. Neither requires DML.

## How V2 finds your action

Choose one unique action name, such as `HelloWorld`. Use it in both asset names.

| In Unreal Editor | HelloMacro example | Purpose |
| --- | --- | --- |
| Definition | `DA_Macro_HelloWorld` | Adds the action to the picker with primary ID `Macro:DA_Macro_HelloWorld`. |
| Blueprint component | `BP_HelloWorld` | Unreal generates the class `BP_HelloWorld_C` that V2 looks up on a key press. |
| Icon | `T_HelloWorld` | Shows the action in the UI. You can reuse a texture. |

On each press, V2 reads the slot’s current assignment and derives the class name from the primary ID. For example, if you rename the definition to `DA_Macro_MyMod_Sort`, name the Blueprint **`BP_MyMod_Sort`**. Unreal adds `_C` automatically. The display label can be “Sort items”.

**Upgrading a V1 extension?** Check the names even if the action already appears in the picker. V2 matches by name instead of icon. Names must be unique across installed extensions, ignoring case. Different subfolders do not prevent a collision. Keep an existing definition’s ID stable by renaming the Blueprint to match it.

## Add an action in Unreal Editor

Start with a working UE 5.8 Voyage project that has the `VoyageItemMacro` editor declarations and a copy of the parent Blueprint. The example includes an editor stand-in at `/Game/Mods/MoreMacros/BP_MacroAction`. Keep it there while editing. More Macros supplies the runtime parent.

1. **Create the definition.** Save a `VoyageItemMacro` at `/Game/Data/Assets/Macros/DA_Macro_HelloWorld`. Set **Name** to `Hello World`, **Archetype** to `Inventory`, **Action Class** to `VoyageMacroAction` and **Icon** to your texture. The example uses `/Game/Mods/HelloMacro/T_HelloWorld`.
2. **Create the component.** Make a child Blueprint of `BP_MacroAction`. Save it at `/Game/Mods/MoreMacros/Actions/HelloMacro/BP_HelloWorld`. For your own mod, use a subfolder of `/Game/Mods/MoreMacros/Actions/` and your own paired name.
3. **Set Class Defaults → Definition** to `DA_Macro_HelloWorld`. Keep `VoyageMacroAction` in the definition’s **Action Class** field. That field belongs to the game’s macro editor.
4. **Override ExecuteMacro** in the child. Connect its execution pin to **Show Result** on **Self**. Set **Heading** to `HelloMacro` and **Message** to `Hello World`. Compile and save.

V2 creates one component on the player controller for each invocation and calls `ExecuteMacro` immediately. Put your logic in that override. You don’t need a startup actor, a BeginPlay registration graph or your own input bindings.

Finish each execution path once. **Show Result** updates the HUD on the next frame and destroys the component. If a path intentionally produces no message, call **Destroy Component** on Self instead. Don’t destroy the component immediately after **Show Result**, or the pending HUD update can be lost.

## Package the extension

For the unchanged example in a [configured repository checkout](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/tools/release-build.md#python-builds), run this from the repository root.

```powershell
python -B mods/HelloMacro/build_hello_macro.py
```

The builder uses the saved project under `mods/HelloMacro/Project`. It won’t pick up edits made only in a temporary copy. If you already have the resulting ZIP, skip to [Install and test](#install-and-test).

For a manual build, use the steps below. Package only assets your extension owns. Leave out the parent stand-in, the host’s trigger and the game’s input actions.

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

`UnrealPak.exe` is a command-line tool installed alongside `UnrealEditor-Cmd.exe`. In the same PowerShell session as the cook, create a response file with one line containing the cooked registry’s source path and its destination inside the PAK.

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

The listing should show one file, `AssetRegistry.bin`, under the mount point `../../../Voyage/Mods/HelloMacroCatalogue/`. Use `Saved/CataloguePak/HelloMacro.pak` alongside the `.ucas` and `.utoc` from retoc. Ship the matching content plugin descriptor loose. The example’s ZIP contains these four files.

```text
Voyage/Content/Paks/HelloMacro.pak
Voyage/Content/Paks/HelloMacro.ucas
Voyage/Content/Paks/HelloMacro.utoc
Voyage/Mods/HelloMacroCatalogue/HelloMacroCatalogue.uplugin
```

For your own extension, give the plugin a unique name. Use that same name for the registry mount folder, the folder under `Voyage/Mods/` and the `.uplugin` filename. Use [HelloMacroCatalogue.uplugin](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/mods/HelloMacro/Build/HelloMacroCatalogue.uplugin) as a template.

## Install and test

1. Close the game. Install **More Macros V2** and your extension. If upgrading manually from V1, remove only `MoreMacros.pak`, `MoreMacros.ucas` and `MoreMacros.utoc` from `Voyage/Content/Paks/LogicMods/`. V2’s `MoreMacros_P` files go directly in `Voyage/Content/Paks/`. Other mods may still need DML.
2. Load a world. Open the macro editor, choose **Inventory → Hello World**, set **Bind** to **Macro input** and select a free slot.
3. On foot, press the assigned key. Look for **HelloMacro** with the message **Hello World**. Release the key and press it again. Both presses should work.
4. Assign a stock macro to the same slot, then switch back to Hello World. Check that the key follows the current assignment without restarting the game.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Hello World is missing from the picker | Check the Inventory category, the `Macro:DA_Macro_HelloWorld` entry in the cooked registry, the registry mount and the matching plugin descriptor. |
| The action appears but never runs | Check the slot binding and the exact `DA_Macro_HelloWorld` / `BP_HelloWorld` pair. Confirm the child inherits `BP_MacroAction` and its generated class is registered under `/Game/Mods/MoreMacros/Actions/`. |
| The HUD says “Action has no implementation” | Override the inherited `ExecuteMacro` function. A separate custom event with a similar name won’t run. |
| The result card briefly flickers | The game can show “Macro is not available” before **Show Result** replaces it on the next frame. Check the final text and the action’s effect. |
| The error stays on screen | For Hello World, check that execution reaches **Show Result** and the component survives until the update. If Fill Tasks also fails, check the host installation and other mods that replace the same `IA_Macro` actions. |
