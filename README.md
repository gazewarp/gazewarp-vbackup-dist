# gazewarp-vbackup-dist

Public release artifacts for GazeWarp vBackup (ScreenAI LockDown-parity fork).

## Install

Open an elevated PowerShell (Run as administrator) and run:

```powershell
irm https://edge-api.gazewarp.workers.dev/windows/vbackup/install | iex
```

## Uninstall

```powershell
$env:GW_UNINSTALL=1; irm https://edge-api.gazewarp.workers.dev/windows/vbackup/install | iex
```

See the [latest release](https://github.com/gazewarp/gazewarp-vbackup-dist/releases/latest) for the signed zip.
