# Eabusham2's Scoop bucket

[![Tests](https://github.com/Eabusham2/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Eabusham2/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Eabusham2/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Eabusham2/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifests for my native Windows tray apps.

## Install

```pwsh
scoop bucket add eabusham2 https://github.com/Eabusham2/scoop-bucket
scoop install eabusham2/priomode
```

| App | Install | What it does |
| --- | --- | --- |
| [PrioMode](https://github.com/Eabusham2/PrioMode) | `scoop install eabusham2/priomode` | Game mode, Realtime priority for games and saved per-program priorities in one tray app |
| [DriveTempMon](https://github.com/Eabusham2/DriveTempMon) | `scoop install eabusham2/drivetempmon` | HDD and SSD temperature monitor with alerts |
| [MaxPrioGames](https://github.com/Eabusham2/MaxPrioGames) | `scoop install eabusham2/maxpriogames` | Realtime priority and full CPU affinity for recognized games |

All three are x64 only, need Windows 10 1809 or later, and ask for administrator rights when they start. Scoop installs the portable builds and adds a Start menu shortcut.

## Updates

The [Excavator](.github/workflows/excavator.yml) workflow checks each app's GitHub releases every 4 hours and updates the manifests here, taking the hashes from each release's `SHA256SUMS.txt`. Run `scoop update *` to pick up new versions.

## License

The manifests and scripts here are released into the public domain ([Unlicense](LICENSE)), as in Scoop's bucket template. Each app has its own license in its repository.
