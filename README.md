# DS1R Cinematic Mod

A Dark Souls Remastered mod for custom cinematic playback.

## Download

Download `dinput8.dll` from the [Releases](../../releases) page.

## Installation

1. Download `dinput8.dll`
2. Place it in your Dark Souls Remastered game folder (same folder as `DarkSoulsRemastered.exe`)
3. Create a `cinematics/` folder in the game directory
4. Add your BIK files following the naming pattern

## BIK File Naming

```
{map}_{type}{id}_{name}.bik
```

Example: `Depths_f2_Gaping.bik` - Plays when Gaping Dragon dies

| Component | Description |
|-----------|-------------|
| map | `AnorLondo`, `Depths`, `global`, etc. |
| type | `f`=Flag, `e`=Event |
| id | Event flag ID |
| name | Description |

## Boss Death Flags

| Flag | Boss |
|------|------|
| 1 | Asylum Demon |
| 2 | Gaping Dragon |
| 3 | Bell Gargoyles |
| 12 | Ornstein & Smough |
| 15 | Gwyn |

## Requirements

- Dark Souls Remastered (Steam)
- Windows 10/11

## License

MIT
