# Eabusham2's Scoop bucket

[![Tests](https://github.com/Eabusham2/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Eabusham2/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Eabusham2/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Eabusham2/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifests for my Windows apps.

## Install

```pwsh
scoop bucket add eabusham2 https://github.com/Eabusham2/scoop-bucket
scoop install eabusham2/priomode
```

| App | Install | What it does |
| --- | --- | --- |
| [PrioMode](https://github.com/Eabusham2/PrioMode) | `scoop install eabusham2/priomode` | Game mode, Realtime priority for games and saved per-program priorities in one tray app |
| [DriveTempMon](https://github.com/Eabusham2/DriveTempMon) | `scoop install eabusham2/drivetempmon` | HDD and SSD temperature monitor with alerts |
| [TempMountain](https://github.com/Eabusham2/TempMountain) | `scoop install eabusham2/tempmountain` | Live graph of where your CPU's temperature, watts or any other sensor spends its time |
| [MaxPrioGames](https://github.com/Eabusham2/MaxPrioGames) | `scoop install eabusham2/maxpriogames` | Realtime priority and full CPU affinity for recognized games |
| [GameMode](https://github.com/Eabusham2/game-mode) | `scoop install eabusham2/gamemode` | One switch that keeps closing background programs, updaters and telemetry while you play |
| [CMD-spy](https://github.com/Eabusham2/CMD-spy) | `scoop install eabusham2/cmd-spy` | Logs every command prompt and PowerShell window that opens, even for a millisecond, and finds out why |
| [Mangum SI](https://github.com/Eabusham2/Mangum-SI) | `scoop install eabusham2/mangum-si` | A desktop workspace for your own SI that keeps one conversation and learns with you |
| [FileSpy](https://github.com/Eabusham2/New-File-spy) | `scoop install eabusham2/filespy` | Alerts when files are dropped, autoruns or security settings change, or a suspicious program runs |
| [Task Priority Memory](https://github.com/Eabusham2/task-prio-memory) | `scoop install eabusham2/task-prio-memory` | Remembers each program's CPU priority and affinity and re-applies them every time it starts |
| [What's Making My Mouse Spin](https://github.com/Eabusham2/whats-making-my-mouse-spin) | `scoop install eabusham2/whats-making-my-mouse-spin` | Finds out which process is making your mouse cursor spin, and why |
| [Smart AI Studio](https://github.com/Eabusham2/smart-ai-studio) | `scoop install eabusham2/smart-ai-studio` | A local AI reasoning and coding studio with streaming chat, a side-by-side canvas and model downloads on demand |

The apps need Windows 10 1809 or later and are x64 only, except Mangum SI, which also has an ARM64 build. PrioMode, DriveTempMon, TempMountain, MaxPrioGames, GameMode, CMD-spy and FileSpy's window ask for administrator rights when they start. Scoop installs the portable builds and adds a Start menu shortcut; FileSpy also gets the `filespy-cli` command and What's Making My Mouse Spin the `mouse_spin` command. Mangum SI is free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Smart AI Studio is free for personal, non-commercial use; Scoop keeps its downloaded models and chats across updates.

## Updates

The [Excavator](.github/workflows/excavator.yml) workflow checks each app's GitHub releases every 4 hours and updates the manifests here, taking the hashes from each release's `SHA256SUMS.txt`, or hashing the download when a release has none. Run `scoop update *` to pick up new versions.

## License

The manifests and scripts here are released into the public domain ([Unlicense](LICENSE)), as in Scoop's bucket template. Each app has its own license in its repository.
