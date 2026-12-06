<h1 align="center">ARK inis</h1>

<p align="center">
  <a href="https://github.com/Smiiiles/ark-inis/releases/latest"><img src="https://img.shields.io/github/v/release/Smiiiles/ark-inis" alt="Latest release"></a>
  <a href="https://github.com/Smiiiles/ark-inis/stargazers"><img src="https://img.shields.io/github/stars/Smiiiles/ark-inis" alt="GitHub stars"></a>
  <a href="https://github.com/Smiiiles/ark-inis/commits/main"><img src="https://img.shields.io/github/last-commit/Smiiiles/ark-inis" alt="Last commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Smiiiles/ark-inis" alt="License"></a>
  <a href="https://ko-fi.com/smiiles"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

Archive of my BaseDeviceProfiles.ini files for ARK: Survival Evolved PvP. Low graphics, high fps, better visibility. Originally shared and maintained at [Pastebin](https://pastebin.com/u/xSmiles) from 2020 to 2024.

## Installing it

Back up `ARK\Engine\Config\BaseDeviceProfiles.ini`, then replace it with the `BaseDeviceProfiles.ini` from one of the folders in `BaseDeviceProfiles/`. Every option is explained inside the files.

Works with the Windows version of ARK: Survival Evolved on Steam or Epic, including on Linux through Proton. Not for the native Linux or Mac versions, or the Microsoft Store/Game Pass version (use the [Vixous INI](https://github.com/RoadRunnerOP/vixous---ini) for that).

`ConsoleVariables.ini` got patched out in January 2023. The old versions are in `ConsoleVariables-outdated/`.

| Folder | Use | Updated |
| --- | --- | --- |
| `soft/default` | Normal bushes/leaves view distance | 2024-09-03 |
| `soft/tek-heatvision` | Soft, working stalker/tek/snow owl vision | 2024-09-03 |
| `soft/shadows` | Soft with shadows | 2024-09-05 |
| `hard/default` | No bushes/leaves | 2024-09-03 |
| `hard/no-watertops` | Hard, invisible water surface | 2024-09-03 |
| `hard/no-trees-rocks` | Hard, invisible trees and rocks | 2024-09-05 |
| `hard/no-watertops-trees-rocks` | Both | 2024-09-05 |
| `hard/tek-heatvision` | Hard, working stalker/tek/snow owl vision | 2024-09-05 |
| `hard/shadows` | Hard with shadows | 2024-09-05 |
| `cinematics/default` | For recording | 2024-09-07 |
| `cinematics/more-fps` | Recording, lower quality | 2024-09-07 |

## Launch options

Steam -> ARK -> Properties -> Launch Options:

```
-lowmemory -high -USEALLAVAILABLECORES -sm4 -novsync -malloc=system +r_waterforcereflectentities 0 +gfx_nvnUseLowLatency 1 -NOSPLASH -usecache -nomansky -PREFERREDPROCESSOR 16
```

Change 16 to your CPU's thread count. Remove `-sm4` for the shadows and cinematics inis.

## Disable mouse smoothing

In `ARK\Engine\Config\BaseInput.ini` set `bEnableMouseSmoothing=false`

## Clear water surfaces

In `ARK\ShooterGame\Content\PrimalEarth\Effects\Textures\Generic` delete:

- `SoftEdgeGradient.uasset` (Island/Rag water)
- `SoftEdgeGradient_Linear.uasset` (Center water)

Scales with texture quality, High is best.

## Bugged textures

Deleting these gives dinos and the ground weird high-contrast textures, making enemies easier to spot. Close ARK first.

Dinos and ground, delete all three. Ground only, delete just the first one:

- `Engine\Content\EngineMaterials\WeightMapPlaceholderTexture.uasset`
- `Engine\Content\EngineResources\DefaultTexture.uasset`
- `Engine\Content\EngineResources\DefaultTextureCube.uasset`

Weapons: in `ShooterGame\Content\PrimalEarth`, open the weapon's folder (or its `Textures` subfolder) and delete the `_Colorize_d` and `_Colorize_m` files. Keep the scope texture if you want the scope pixelated.

Tek shield: in `PrimalEarth\TekTier`, delete `T_TekShield_Colorize_d.uasset` and `T_TekShield_Colorize_m.uasset`.

Tek suit: delete everything in `PrimalEarth\Human\Female\Outfits\Tek`, and everything in `Textures` and `Colorization` under `PrimalEarth\Human\Male\Outfits\Tek`.

Doing it for other items like flak (male and female), fabricated snipers, compound bows, pump shotguns, tek rifles, tek grenade launchers and so on is pretty easy. It works the same way, just with different file names.

## Other

- `experimental/` - untested cvars from the TEA OP ini (2025), all disabled

## Notes

- Built for my own setup and fixed when I have time. Issues and pull requests are welcome. If something breaks, say which ini you used, your GPU and what went wrong in game. That helps a lot when trying to reproduce it.

## Changelog

Every release is listed in [CHANGELOG.md](CHANGELOG.md), which follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to get started. Everyone taking part in the project is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Support

If it's useful to you, starring the repo or buying me a coffee on [Ko-fi](https://ko-fi.com/smiiles) helps keep it going.

Questions, bugs or feature requests: open an [issue](https://github.com/Smiiiles/ark-inis/issues), or email [smiles.foil072@passinbox.com](mailto:smiles.foil072@passinbox.com).

## License

[CC0 1.0](LICENSE), do whatever you want with them.

README written with Claude Opus 5.5 (Medium).
