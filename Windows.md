A PowerShell port of the worlds and ISO modes lives on the [`windows`](https://github.com/Nykorin/update-tools/tree/windows) branch, in its `windows/` folder; its [README](https://github.com/Nykorin/update-tools/blob/windows/windows/README.md) covers setup and usage. AppImages are Linux-only, so that mode isn't there.

It uses the same cfg files and keys as the Linux version, so a cfg works in either, and it follows the same rules and writes the same messages:

```powershell
.\update-tools.ps1                 # the menu (needs fzf: winget install fzf)
.\update-tools.ps1 -m apw          # update the worlds
.\update-tools.ps1 -m iso -c       # only check the ISOs, download nothing
.\update-tools.ps1 make -m apw https://github.com/OrcThrowman/7-Days-to-Die-AP
```

The differences:

- Settings and the GitHub token are in `%APPDATA%\update-tools\`, session logs in `%LOCALAPPDATA%\update-tools\`.
- Without fzf, `-m` is needed.
- `make` leaves out builds for Linux, Mac and ARM, not Windows ones.
- No colours.

Not ported yet: the `forgejo` manager, `make -o` (replacing a cfg) and the guided `make` (without a link). Known bug: Esc in the menu prints an error before it exits ([issue #2](https://github.com/Nykorin/update-tools/issues/2)).

> [!WARNING]
> The port was tested with PowerShell 7 on Linux, against the same cases as the bash version, but **not yet on Windows itself** or in Windows PowerShell 5.1. If you try it there, [issue #1](https://github.com/Nykorin/update-tools/issues/1) has the steps, and a report is welcome.
