**update-tools** keeps three kinds of downloaded software up to date on Linux:

- **AppImages**, each with a desktop entry and icon extracted from the AppImage itself
- **Archipelago custom worlds** (`.apworld` files), including worlds shipped inside a mod's release zip
- **ISOs on a Ventoy drive**, every download checksum-verified before it replaces anything

Each item is described by a small JSON config file (a *cfg*) that says where its new versions come from: a GitHub, GitLab or Forgejo release, a fixed download URL, a JSON feed, a web server's folder listing, or a dated file name. One command, `update-tools`, checks the items and installs what changed: on a terminal it opens a menu to pick what to check and which updates to download, and `-m` runs one kind (or all three) without it.

> [!IMPORTANT]
> **This project was written with AI.** Almost all of the code and documentation was written by AI assistants (Claude by Anthropic, and Grok by xAI), following the author's design, requests and review. The author tested it on their own Linux system, with their own AppImages, Archipelago worlds and Ventoy drive, but it has not been reviewed or tested by anyone else. Read the scripts before running them, try `-c` (check only) first, and keep backups of anything you point it at. It comes with no warranty.

## Pages

- [[Installation]]: what it needs, how to install it, the settings file and a GitHub token
- [[Usage]]: the menu, `-m`, the options, the output and the session log
- [[Adding items|Adding-items]]: writing a new item's cfg from a link with `update-tools make`
- [[Cfg reference|Cfg-reference]]: the cfg format, the managers and every key, for cfgs written by hand
- [[Removing AppImages|Removing-AppImages]]: `update-tools remove`, and the desktop database
- [[Safety]]: how downloads are checked and installed, and what an interrupted run leaves
- [[Windows]]: the PowerShell port of the worlds and ISO modes
- [[Development]]: the source layout, the tests, the changelog and how to contribute

`update-tools -h` shows a short help, and `update-tools -h TOPIC` one part of it (`modes`, `menu`, `settings`, `remove`, `make` or `all`).
