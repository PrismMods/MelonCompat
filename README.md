<div align="center">
<p>
    <img src="https://capsule-render.vercel.app/api?type=waving&color=C8BEB2&height=300&section=header&text=MelonCompat&fontSize=90&animation=fadeIn&fontAlignY=38&desc=MelonLoader%20mods%20for%20A%20Dance%20of%20Fire%20and%20Ice.&descAlignY=55&descAlign=62%22"/>
</p>

[![Latest Release](https://img.shields.io/github/v/release/PrismMods/MelonCompat?include_prereleases&sort=date&label=release&logo=github)](https://github.com/PrismMods/MelonCompat/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PrismMods/MelonCompat/total?logo=github&label=downloads)](https://github.com/PrismMods/MelonCompat/releases)
[![Stars](https://img.shields.io/github/stars/PrismMods/MelonCompat?logo=github)](https://github.com/PrismMods/MelonCompat/stargazers)
[![Discord](https://img.shields.io/discord/1499236885409566891?logo=discord&logoColor=white&label=Discord&color=5865F2)](https://discord.gg/mAzAghu5Xq)
</div>

MelonCompat runs **MelonLoader mods** in *A Dance of Fire and Ice* (ADOFAI) without MelonLoader. It is a UnityModManager (UMM) mod that includes a replacement `MelonLoader.dll`, so Melon mods load alongside your UMM mods.

> [!NOTE]
> Mods that use an IL manipulator are not supported.

## Install

1. Download **MelonCompat** from the [releases page](https://github.com/PrismMods/MelonCompat/releases/latest) and install it like any other UnityModManager mod.
2. Start ADOFAI once. MelonCompat creates a `MelonMods` folder in your ADOFAI folder.

## Install Melon Mods

Most Melon mods for ADOFAI come in a zip with this structure:

```
MLMods/
├── Mods/
├── UserData/
└── UserLibs/
```

1. Rename `Mods` to `MelonMods`.
2. Drag the folders into your ADOFAI folder, which then looks like this:

```
A Dance of Fire and Ice/
├── Mods/          UnityModManager mods, including MelonCompat
├── MelonMods/     MelonLoader mods
├── UserData/      mod settings and saves
└── UserLibs/      shared dependencies
```

> [!TIP]
> Folder names vary between zips. The folder to rename to `MelonMods` is the one that contains the mod's `.dll` files.

MelonCompat searches for dependencies beside the mod, in the mod's own subfolder and in `UserLibs`.

## Compatibility

| Feature | Support |
|---|---|
| `MelonMod` lifecycle: `OnInitializeMelon`, `OnUpdate`, `OnFixedUpdate`, `OnLateUpdate`, `OnGUI`, `OnApplicationQuit` | Supported |
| Scene events, `MelonCoroutines`, `MelonLogger`, `MelonEvents` | Supported |
| `MelonPreferences`, with TOML files in `UserData` | Supported |
| HarmonyX patches, which run on UnityModManager's Harmony | Supported |
| Mods that use an IL manipulator | Not supported |
| Mods built only for IL2CPP (ADOFAI uses Mono) | Not supported |

If the game is running under MelonLoader itself, MelonCompat detects it and stops, so that no mod loads twice.

## Notes

- **Unofficial.** MelonCompat is not made by or affiliated with 7th Beat Games.
- **Stability.** Mods and mod loaders can crash the game or make it unstable. After the game updates, uninstall your mod loader, then install it again once your mods support the new version.
- **Major AI use.** AI tools wrote much of this project's code and documentation. People direct, review and test the work.

## Build from Source

The build requires the .NET SDK (see [`global.json`](global.json)). Before you build, set `<GamePath>` in [`Directory.Build.props`](Directory.Build.props) to your ADOFAI folder.

| Command | Purpose |
|---|---|
| `./scripts/pack.sh` | Builds `dist/MelonCompat/` and `dist/MelonCompat.zip`. |
| `./scripts/install.sh` | Packs the mod, then copies it into the game's `Mods` folder. |
| `./scripts/run-tests.sh` | Builds the shim and the sample mod, then runs the Mono test harness. |
| `./scripts/check-mod.sh path/to/Mod.dll` | Lists everything a Melon mod needs that MelonCompat does not provide. Run it before you try the mod in the game. |

## Project Layout

```
MelonCompat.Bootstrap/   UMM entry point and assembly redirector
MelonCompat.Melon/       the shim, built as MelonLoader.dll
  ├── Api/               MelonMod, MelonLogger, MelonEvents and others
  ├── Prefs/             MelonPreferences and the TOML reader
  └── Support/           Harmony bridge, Unity host and probe paths
samples/SampleMelonMod/  minimal Melon mod that the tests use
tools/RefScan/           compatibility scanner that check-mod.sh runs
```

## License

[MIT](LICENSE)

<a href="https://www.star-history.com/?repos=PrismMods%2FMelonCompat&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=PrismMods/MelonCompat&type=date&theme=dark&legend=top-left&sealed_token=0z2fKEOscuETx77g_pahKCXk2pq9kb2k02w_yGKj6QWpw_3xyRYOOw37sPiXFqOMAaEWe-yYfIkDcad_ZX5PgYsArOlVTU429gHT7ZghnS0Tc3iL6zsiHQ" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=PrismMods/MelonCompat&type=date&legend=top-left&sealed_token=0z2fKEOscuETx77g_pahKCXk2pq9kb2k02w_yGKj6QWpw_3xyRYOOw37sPiXFqOMAaEWe-yYfIkDcad_ZX5PgYsArOlVTU429gHT7ZghnS0Tc3iL6zsiHQ" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=PrismMods/MelonCompat&type=date&legend=top-left&sealed_token=0z2fKEOscuETx77g_pahKCXk2pq9kb2k02w_yGKj6QWpw_3xyRYOOw37sPiXFqOMAaEWe-yYfIkDcad_ZX5PgYsArOlVTU429gHT7ZghnS0Tc3iL6zsiHQ" />
 </picture>
</a>
