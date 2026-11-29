# Compilation and Version Compatibility Guide

## 1. Requirements

- [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet) — .NET 10 SDK was used successfully during development.
- A local copy of the repository.
- A text editor for modifying the source code and project configuration.

Visual Studio is not required.

To verify that the SDK is installed, run:

`dotnet --list-sdks`

## 2. Compiling the mod

Open a PowerShell or Command Prompt window inside the following repository folder:

`Source\EndlessGrowth\`

This folder contains the `EndlessGrowth.csproj` project configuration file.

Run the following command to perform a full release compilation:

`dotnet build -c Release --no-incremental`

The required NuGet dependencies will be downloaded automatically.

For RimWorld 1.6, the compiled DLL will be generated at:

`1.6\Assemblies\EndlessGrowth.dll`

A successful compilation will overwrite the existing DLL in the corresponding version folder.

## 3. Compilation configuration

The target RimWorld version is determined by four properties inside `Source\EndlessGrowth\EndlessGrowth.csproj`.

| Property | RimWorld 1.6 | RimWorld 1.7 (original upstream configuration) |
|---|---|---|
| OutputPath | `..\..\1.6\Assemblies` | `..\..\1.7\Assemblies` |
| TargetFramework | `net472` | `net10.0` |
| Krafs.Rimworld.Ref version | `1.6.4871` | `1.7.4977-alpha.1` |
| Lib.Harmony version | `2.4.3` | `3.0.0-rc.2` |

The RimWorld 1.6 configuration has been successfully compiled and tested in-game.

The RimWorld 1.7 configuration was inherited from the original EndlessGrowth repository and is provided as a starting point. The fork has not yet been tested with this configuration.

## 4. Adding support for newer RimWorld versions

When a new RimWorld version becomes available:

1. Check the game's required .NET target framework.
2. Find the appropriate reference library version on [Krafs.Rimworld.Ref – NuGet](https://www.nuget.org/packages/Krafs.Rimworld.Ref).
3. Find the compatible Harmony version on [Lib.Harmony – NuGet](https://www.nuget.org/packages/Lib.Harmony).
4. Update the four properties listed in Section 3.
5. Run `dotnet build -c Release --no-incremental`.
6. Resolve any compilation errors caused by changes to the game API.
7. Verify that the newly compiled DLL is present in the corresponding version folder.
8. Test the mod in-game before declaring compatibility.

Once compatibility has been confirmed, edit `About\About.xml` and add the new version to the `supportedVersions` section.

For example, when adding RimWorld 1.7 support:

`<li>1.7</li>`

Do not remove older supported versions or overwrite their DLLs when compiling for newer versions.

If supporting multiple versions, compile each version separately using its corresponding project configuration.

## 5. Testing checklist

Before publishing a new build, verify that:

- The game launches without mod-related errors.
- The mod's settings menu works.
- The configurable XP ceiling is saved and restored correctly.
- The original XP curve is preserved below the configured ceiling.
- Experience requirements remain capped after reaching the configured ceiling.
- Existing saved games remain compatible.

Always disable the original EndlessGrowth mod when testing this fork.

## 6. Publishing an update

Upload the modified source files, project configuration, compiled DLLs and any modified XML files to GitHub.

Update `Changelog.md` to document the changes.

Copy the updated runtime files into the locally installed mod folder and use RimWorld's Steam Workshop upload functionality to publish the update.

Retain the existing `About\PublishedFileId.txt` in the installed mod folder to preserve the existing Workshop listing.

## 7. Generated files and cleanup

The following folders contain temporary compilation files and can safely be deleted after compilation:

- `Source\EndlessGrowth\obj\`
- `Source\EndlessGrowth\bin\` (if present)

These folders should not be uploaded to GitHub or distributed through Steam Workshop.

Retain the source code, project configuration and compiled DLLs for future development.

## References

- [Original EndlessGrowth repository](https://github.com/Slime-Senpai/EndlessGrowth)
- [.NET SDK downloads](https://dotnet.microsoft.com/en-us/download/dotnet)
- [RimWorld reference libraries](https://www.nuget.org/packages/Krafs.Rimworld.Ref)
- [Harmony library](https://www.nuget.org/packages/Lib.Harmony)
