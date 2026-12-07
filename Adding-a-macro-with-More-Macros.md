**HelloMacro adds one action to the game's macro editor.** Choose **Inventory → Hello World**, bind a slot and press its key. A HUD card appears with the heading **HelloMacro** and the message **Hello World**.

This guide shows how to build that action in Blueprint, then turn it into an action of your own. More Macros handles discovery, key bindings and HUD timing. Your extension provides three assets and two small graphs. It ships separately and needs no DML entry actor or native runtime module of its own.

[Build the example](#1-start-with-a-working-example) · [Create the assets](#2-create-the-three-assets) · [Register](#3-register-the-component-in-eventgraph) · [Implement](#4-implement-the-handler) · [Adapt](#5-turn-the-example-into-your-own-mod) · [Package](#6-package-the-catalogue-and-the-assets) · [Test](#7-install-and-test) · [Troubleshooting](#troubleshooting)

## How the two halves fit together

Think of the editor and the key press as two separate tests. A visible entry proves the game knows about your definition. A working key press also requires a registered Blueprint handler.

```mermaid
flowchart TD
    D["Macro definition"] --> E["Game editor • Inventory → Hello World"]
    E --> S["Player binds a macro slot"]
    B["BP_HelloWorld"] --> R["BeginPlay: register icon, receiver and function"]
    S --> K["Player presses the slot key"]
    K --> L["More Macros looks up the slot icon"]
    R --> L
    L --> H["Call HelloWorld on BP_HelloWorld"]
    H --> U["Show the result on the HUD"]
```

**The icon connects the two halves.** More Macros uses the texture asset itself as the lookup key. Two definitions pointing to the same texture compete for the same handler, even if they have different names. Give every action its own texture asset.

## 1. Start with a working example

For gameplay, install DML, a version of More Macros that supports external actions, and the HelloMacro example. HelloMacro is optional for players and for anyone using your finished mod.

1. Start the game and load a world. Allow a few seconds for startup.
2. In the macro editor, select **Type → Inventory**, **Action → Hello World**, **Bind → Macro input** and a free **Slot**.
3. Close the editor and press the assigned key on foot. Look for the **Hello World** card.
4. Move the action to another slot. The new key should work without restarting the game or changing the Blueprint.

For development, use Unreal Engine 5.8 and a source checkout containing `mods/HelloMacro`, `mods/MoreMacros` and `tools`. The repository commands below use Windows, Python 3, the C++ toolchain for Unreal and the repository's UE 5.8-compatible `.tools/bin/retoc.exe` (see `tools/Publish-RetocBinary.ps1`). Run commands from the repository root.

> **Source availability:** Check for `mods/HelloMacro/Build-HelloMacro.ps1` and `mods/MoreMacros/Project` before starting. If your checkout lacks those paths, the commands require a newer source snapshot. The gameplay ZIP alone does not contain the editable Blueprints or editor declarations. If you already have a prepared project, skip to [the three assets](#2-create-the-three-assets).

### Build the unmodified example

```powershell
python -B tools/run_powershell.py mods/HelloMacro/Build-HelloMacro.ps1 `
  -EngineRoot 'D:/Unreal/UE_5.8' `
  -GameRoot 'D:/SteamLibrary/steamapps/common/Voyage' `
  -OutputRoot 'Tmp/HelloMacro/first-build' -AllowDirtySource
```

Substitute your installation paths and choose a fresh output directory for each build. The game root is the directory **containing** the inner `Voyage` folder. The producer verifies the game build, cooks the assets, checks the registry and creates a ZIP and `release-manifest.json`. Use `-AllowDirtySource` for local development with uncommitted changes.

### Open an editable copy

The example's build script prepares a disposable project and removes it after packaging. For interactive work, make a separate copy. The following helper mirrors the dependency setup in `Build-HelloMacro.ps1`. Save it as `Tmp/HelloMacro/Prepare-Example.ps1` and run it from the repository root with the command below.

```powershell
param([Parameter(Mandatory)][string]$EngineRoot)
$ErrorActionPreference = 'Stop'
Import-Module ./tools/VoyageModPipeline.psm1
$work = 'Tmp/HelloMacro/edit/Project'
$project = New-VoyageModProjectCopy -ModRoot 'mods/HelloMacro' -Destination $work
$sdk = 'mods/MoreMacros/Project'
$inputs = @(
    'EditorSupport',
    'EditorSupport.json',
    'Content/Game/Input/Character',
    'Content/Mods/MoreMacros/BP_MacroCore.uasset'
)
foreach ($item in $inputs) {
    $dest = Join-Path $work $item
    [IO.Directory]::CreateDirectory((Split-Path $dest)) | Out-Null
    Copy-Item -LiteralPath (Join-Path $sdk $item) -Destination $dest -Recurse
}
& ./tools/Prepare-UnrealEditorSupport.ps1 -ProjectFile $project -EngineRoot $EngineRoot
```

```powershell
python -B tools/run_powershell.py Tmp/HelloMacro/Prepare-Example.ps1 -EngineRoot 'D:/Unreal/UE_5.8'
```

Launch the editor with the project's Unreal queue. Keep the working directory while editing.

```powershell
$project = (Resolve-Path 'Tmp/HelloMacro/edit/Project/Voyage.uproject').Path
python -B tools/unreal_coordination.py --operation 'Edit HelloMacro' -- `
  'D:/Unreal/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe' $project
```

Close Unreal before starting a build. The helper requires an unused destination. The borrowed files let the editor resolve game types, input assets and the host class. Exclude them from your distribution.

> **Where edits go:** The producer builds from `mods/HelloMacro/Project`. It cannot see edits left only under `Tmp`. Save and close the editor, then bring the assets you own back to the corresponding paths under your mod's source project. Keep generated folders and borrowed dependencies in the working copy.

## 2. Create the three assets

In the Content Browser, `/Game/` corresponds to the project's `Content/` directory. These are Unreal package paths, so omit the `.uasset` extension.

| Asset | Package path in HelloMacro |
| --- | --- |
| Icon, a Texture2D | `/Game/Mods/HelloMacro/T_HelloWorld` |
| Definition, a VoyageItemMacro data asset | `/Game/Data/Assets/Macros/DA_Macro_HelloWorld` |
| Handler, an ActorComponent Blueprint | `/Game/Mods/MoreMacros/Actions/HelloMacro/BP_HelloWorld` |

Import the icon first. Then create a **Data Asset** of class **VoyageItemMacro** or duplicate the example definition in the Content Browser. Set these fields in Details.

| Field | Example value | Why it matters |
| --- | --- | --- |
| Name | `Hello World` | The label players see in the Action row. |
| Archetype | `Inventory` | The Type under which the editor lists the action. |
| Action Class | `VoyageMacroAction` | The base class leaves the work to your handler. A concrete class such as Loot would bring its own controls and gameplay. |
| Icon | `T_HelloWorld` | The texture used to identify the bound action. |

The asset name gives this definition its primary ID, `Macro:DA_Macro_HelloWorld`. Choose a globally unique name for your own definition. The display label can contain spaces and can differ from both the asset name and the handler name.

Create an **Actor Component** Blueprint under `/Game/Mods/MoreMacros/Actions/<YourMod>/`. Keep unrelated components outside this folder. More Macros searches the entire tree recursively and adds discovered action components to its own actor. You do not place this Blueprint in a level.

## 3. Register the component in EventGraph

Open `BP_HelloWorld`. Create a function named **HelloWorld** with no input parameters, output parameters or return value. Leave **Pure** off. Compile so the function exists, then open **EventGraph**.

```text
Event BeginPlay ──▶ Cast To BP_MacroCore ──▶ Register Action
                         ▲ Object                 ▲ Target
Get Owner ───────────────┘                        │
                    As BP Macro Core ─────────────┘
```

1. Add **Event BeginPlay** and **Get Owner**. The owner is the More Macros actor that created this component.
2. Connect **Get Owner → Return Value** to **Cast To BP_MacroCore → Object**. Connect BeginPlay's execution pin to the cast.
3. Drag from **As BP Macro Core** and choose **Register Action**. Connect the successful cast execution pin to this call.
4. Set the three arguments below, then compile and save.

| Register Action pin | Connect or enter |
| --- | --- |
| Definition | Select `DA_Macro_HelloWorld` from the asset picker. |
| Receiver | Connect a **Self** reference to the component. |
| Handler Name | Enter the string `HelloWorld` without spaces, parentheses or quotes. |

The **Target** and **Receiver** pins refer to different objects. The host receives the registration. The component receives the later function call. Passing the host to both pins makes the host look for `HelloWorld` on itself.

## 4. Implement the handler

Open the **HelloWorld** function. Add **Get Owner** and **Cast To BP_MacroCore** again. Connect the function entry to **Show Macro Result** and use the typed owner as its target. The example uses a pure cast here. To reproduce it, right-click the cast node and select **Convert to Pure Cast**. If you keep an execution cast, put the call on its success pin.

```text
HelloWorld ──────────────────────────▶ Show Macro Result
                                       Target  = owner as BP_MacroCore
                                       Heading = HelloMacro
                                       Message = Hello World
```

Compile and save. That is the entire example. To test your first edit, change only **Message** to `My first macro ran`, rebuild and press the same key. Keeping the definition and icon unchanged lets you test the handler without creating a second binding.

For a real action, do the work inside this function or call other functions from it. Get the player separately if you need the character. **Get Owner** still returns the macro host. Report the outcome through **Show Macro Result**, including useful failure messages such as an empty selection.

### What happens on a key press

More Macros reads the slot's current assignment and looks up its icon. It schedules the registered function by name on the receiver. You need no input event, hardcoded F-key or polling loop in the component. Renaming the function requires updating the string in **Register Action**.

The stock base class can report “Macro is not available”. **Show Macro Result** waits an engine frame and updates the same HUD card so your result is visible. Writing a separate notification immediately can leave the stock error on screen. Keep the message short. Multiple calls in the same frame can share the latest result.

## 5. Turn the example into your own mod

Suppose your mod is **HarborTools** and its first action is **Check Cargo**. Start with the same greeting as a smoke test, then implement the cargo check. Keep the following names together as you work.

| Identity | Working example | Your extension |
| --- | --- | --- |
| Project directory | `mods/HelloMacro` | `mods/HarborTools` |
| Content plugin | `HelloMacroCatalogue` | `HarborToolsCatalogue` |
| Definition under `/Game/Data/Assets/Macros/` | `DA_Macro_HelloWorld` | `DA_Macro_HarborTools_CheckCargo` |
| Icon under `/Game/Mods/` | `HelloMacro/T_HelloWorld` | `HarborTools/T_CheckCargo` |
| Component under `/Game/Mods/MoreMacros/Actions/` | `HelloMacro/BP_HelloWorld` | `HarborTools/BP_CheckCargo` |
| Player-facing name | `Hello World` | `Check Cargo` |
| Function and registration string | `HelloWorld` | `CheckCargo` |

If you already have a mod, add the assets to its project and extend its package list. For a new project, create the skeleton first.

```powershell
python -B tools/run_powershell.py tools/New-ModSkeleton.ps1 `
  -Name HarborTools -Summary 'Add a Check Cargo action to the Inventory macro editor.'
```

The skeleton creates documentation and version files. Set up the same `Project/Voyage.uproject` and `Project/Content` layout as HelloMacro. Keep the project name `Voyage`. Use the example's game build declaration only when the underlying game contracts match your target build.

- Duplicate or move assets **in Unreal's Content Browser** so references follow the new package paths. Point the new definition at the new icon. Point **Register Action** at the new definition. Check that the new component has no dependency on HelloMacro.
- Adapt the working-copy paths in the helper to your project. Keep the SDK source pointing at More Macros. Save only your own assets into your maintained project.
- Use `mods/HelloMacro/Build-HelloMacro.ps1` as the packaging reference. Update the mod and container names, `$action`, `$definition`, `$packages`, the registry checks, the plugin directory, descriptor filename, archive and release manifest. Keep the shared `/Game/Mods/MoreMacros/Actions/` prefix.
- To ship another action in the same extension, add another definition, icon and component. Include all their packages and verify each ID and generated class in the same plugin registry. You can leave the host unchanged.

## 6. Package the catalogue and the assets

The extension needs a content-only plugin descriptor and its own cooked registry. A direct load by path can succeed while the game still omits the action from the editor. In the HelloMacro test, disabling only the descriptor left the primary ID missing both before and after loading the definition.

Here is the example's `Build/HelloMacroCatalogue.uplugin`.

```json
{
  "FileVersion": 3,
  "Version": 1,
  "VersionName": "1",
  "FriendlyName": "HelloMacro (More Macros Example)",
  "Description": "Example extension for More Macros. Adds the Hello World action to the Inventory macro editor.",
  "Category": "Content",
  "CanContainContent": true,
  "EnabledByDefault": true,
  "ExplicitlyLoaded": false,
  "Modules": []
}
```

Cook the definition, texture and Blueprint as tagged packages, as the example does with `-TaggedPackages $packages`. After cooking, check the following in `catalogue-readback/` under the build output.

- The definition has primary type `Macro` and primary name `DA_Macro_HelloWorld`.
- The Blueprint record has a `GeneratedClass` tag pointing to `/Game/Mods/MoreMacros/Actions/HelloMacro/BP_HelloWorld.BP_HelloWorld_C`.
- The example owns exactly the three packages in step 2. Do not redistribute `BP_MacroCore`, the input placeholders, editor support binaries or the game's registry.

Package the cooked `AssetRegistry.bin` **inside the PAK** at the virtual file path `../../../Voyage/Mods/HelloMacroCatalogue/AssetRegistry.bin`. The plugin directory and descriptor stem must match. The descriptor stays loose. The ZIP contains these four files.

```text
Voyage/
├── Content/Paks/
│   ├── HelloMacro.pak
│   ├── HelloMacro.ucas
│   └── HelloMacro.utoc
└── Mods/HelloMacroCatalogue/
    └── HelloMacroCatalogue.uplugin
```

The extension goes in the ordinary Paks directory. More Macros itself uses DML's `LogicMods` directory. The package path under `/Game/Mods/MoreMacros/Actions/` lets the host discover your component even though you ship the two mods separately.

## 7. Install and test

Close the game first. If you built the example with the output directory from step 1, use the matching manifest and game root.

```powershell
python -B tools/run_powershell.py tools/Install-VoyageRelease.ps1 `
  -ReleaseManifest 'Tmp/HelloMacro/first-build/release-manifest.json' `
  -ExpectedMod HelloMacro -GameRoot 'D:/SteamLibrary/steamapps/common/Voyage' `
  -AllowDirtySource
```

For your own extension, change the manifest path and `-ExpectedMod` to match its build. Use a fresh output folder when rebuilding after an edit.

Restart the game after installing. The host waits two seconds after BeginPlay, waits again if the registry is still loading, then scans once.

1. Bind your new action and **Fill Tasks** to different slots. Check that each one runs only its own handler.
2. Rebind your action. Verify the key and HUD hint follow the new assignment.
3. Clear the Hello World binding, close the game and remove the example. Leave More Macros installed. Restart and check that your action still works independently.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| The action is missing from Inventory | Confirm the archetype, the loose `.uplugin`, its matching registry path inside the PAK and the `Macro` primary ID. |
| The action appears but the key does nothing | Check **Bind → Macro input**, the component path, the `GeneratedClass` tag and the successful BeginPlay cast. Verify that **Receiver** is Self and the named function takes no arguments. |
| The wrong action runs | Look for two definitions using the same texture asset. Check that the duplicated Blueprint registers its own definition. |
| Only “Macro is not available” appears | Verify the handler first with a constant greeting and **Show Macro Result**. Check any early returns before adding custom HUD code. |
| Unreal cannot resolve BP_MacroCore or VoyageItemMacro | Prepare the working copy with the host class and editor declarations before opening it. |
| An edit has no effect | Check the saved source under your mod's `Project/Content`, the new build's manifest and the installed destination. Restart after replacing files. |

**Scope:** This example covers the eight macro input slots. Radial activation, action-bar activation and nested sequences are outside the tested path. The stock editor owns the action-specific controls and help text. The base action provides no custom description paragraph.
