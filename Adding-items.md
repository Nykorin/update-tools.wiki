A new item needs a cfg in its mode's folder. `update-tools make` writes one from a link; [[Cfg reference|Cfg-reference]] describes the format for writing one by hand.

```sh
update-tools make -m app https://github.com/TwilitRealm/dusklight
update-tools -m apw make -p https://github.com/OrcThrowman/7-Days-to-Die-AP
update-tools make -m iso -u https://geo.mirror.pkgbuild.com/iso/latest/archlinux-x86_64.iso archlinux
```

Without a link, on a terminal, it asks for everything step by step ([Guided](#guided), below). With one: `-m` is `app`, `apw` or `iso`, before or after `make` (so are `-r` and `-d`); the link comes next or after `-u` (`-u` is make's own option), then an optional name for the cfg. `update-tools make -h` shows its options. It reads the link, writes the cfg, and checks it with the same lookup the updaters use before saving it. The next `update-tools` run for that kind installs the item.

| Option | Meaning |
|---|---|
| `-m`, `--mode TYPE` | `app`, `apw` or `iso`; required with a link |
| `-u`, `--url LINK` | the link, instead of as the first argument |
| `-l`, `--latest` | the latest stable release (the default; GitHub) |
| `-p`, `--prerelease` | the newest release, pre-releases included (GitHub) |
| `-r`, `--root DIR` | the item folder (default: the mode's) |
| `-d`, `--debug` | explain each decision |

## Guided

`update-tools make` with no link, on a terminal with [fzf](https://github.com/junegunn/fzf), asks for each part instead:

1. **What kind:** AppImage, world or ISO (skipped when `-m` gives it). Kinds whose folder isn't set or isn't there are named above the list.
2. **The link**, typed or pasted (with line editing).
3. **Which releases** (GitHub only): the latest stable release, or the newest one, pre-releases included.
4. **Which file**, when the release has several that could be it (after builds for other systems are left out), instead of stopping with a list.
5. **The cfg's name**, the suggested one ready to edit; a name that's taken is asked again.
6. **ISOs only:** the checksum file, when none of the usual names was found (each answer is tried, empty leaves it for later), and the ISO's **folder**: one already under the ISO folder, or a new one.
7. **The cfg**, shown as it will be written, then `Write it? [Y/n]`.

Esc or an empty answer stops it without writing anything. The lookups and checks are the same as with a link on the command line.

## What it writes

- **GitHub or GitLab projects:** it takes the latest stable release with something installable (`-l`, the default), or with `-p` the newest release, pre-releases included; the cfg then keeps to that choice (`"allow_prereleases": "false"` or `"true"`). It ignores builds for other systems and architectures, and turns the file name into a pattern that matches later versions. If several files are left, it lists them; pass the link of the one you want instead.
- **Any other link:** it becomes a fixed download.
- **ISOs:** it also looks for a checksum file next to the ISO. With a link on the command line, set `"folder"` to the ISO's folder on the drive afterwards; the guided version asks for it.
- **dirlist, dateprobe and jsonfeed** cfgs aren't made from a link: write them by hand, after the examples and the managers' table in [[Cfg reference|Cfg-reference]].
- If no pattern can tell the chosen file apart from another file in the same release (say `tool-1.0-linux.AppImage` and `tool-1.0b-linux.AppImage`), it writes nothing and lists the other matches; write that cfg by hand with a `"repo_regex"`.

It never overwrites an existing cfg, and warns when another cfg already uses the same repo or URL (several worlds may share one repo).
