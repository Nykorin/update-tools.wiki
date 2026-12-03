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
| `-l`, `--latest` | the latest stable release (the default; GitHub, Forgejo) |
| `-p`, `--prerelease` | the newest release, pre-releases included (GitHub, Forgejo) |
| `-o`, `--overwrite` | replace the cfg of that name, if there is one ([Replacing a cfg](#replacing-a-cfg), below) |
| `-r`, `--root DIR` | the item folder (default: the mode's) |
| `-d`, `--debug` | explain each decision |

## Guided

`update-tools make` with no link, on a terminal with [fzf](https://github.com/junegunn/fzf), asks for each part instead:

1. **What kind:** AppImage, world or ISO (skipped when `-m` gives it). Kinds whose folder isn't set or isn't there are named above the list.
2. **The link**, typed or pasted (with line editing).
3. **Which releases** (GitHub only): the latest stable release, or the newest one, pre-releases included.
4. **Which file**, when the release has several that could be it (after builds for other systems are left out), instead of stopping with a list.
5. **The cfg's name**, the suggested one ready to edit. For a name that's taken it asks `Replace it? [y/N]` (as `-o`); no asks for another name.
6. **ISOs only:** the checksum file, when none of the usual names was found (each answer is tried, empty leaves it for later), and the ISO's **folder**: one already under the ISO folder, or a new one.
7. **The cfg**, shown as it will be written (and the one it replaces), then `Write it? [Y/n]`.

Esc or an empty answer stops it without writing anything. The lookups and checks are the same as with a link on the command line.

## What it writes

- **GitHub, GitLab or Forgejo projects:** it takes the latest stable release with something installable (`-l`, the default), or with `-p` the newest release, pre-releases included; the cfg then keeps to that choice (`"allow_prereleases": "false"` or `"true"`). It ignores builds for other systems and architectures, and turns the file name into a pattern that matches later versions. If several files are left, it lists them; pass the link of the one you want instead.
- **Forgejo and Gitea projects** (Codeberg, or self-hosted like ES-DE's `git.es-de.org`): any link that isn't GitHub's or GitLab's is first tried as one, by asking the host's API about `OWNER/REPO` (the first two parts of the link's path). A release file's link works too (`https://HOST/OWNER/REPO/releases/download/TAG/FILE`), even when the release's files are hosted elsewhere.
- **Any other link:** it becomes a fixed download.
- **ISOs:** it also looks for a checksum file next to the ISO. With a link on the command line, set `"folder"` to the ISO's folder on the drive afterwards; the guided version asks for it.
- **dirlist, dateprobe and jsonfeed** cfgs aren't made from a link: write them by hand, after the examples and the managers' table in [[Cfg reference|Cfg-reference]].
- If no pattern can tell the chosen file apart from another file in the same release (say `tool-1.0-linux.AppImage` and `tool-1.0b-linux.AppImage`), it writes nothing and lists the other matches; write that cfg by hand with a `"repo_regex"`.

It never overwrites an existing cfg unless `-o` says so, and warns when another cfg already uses the same repo or URL (several worlds may share one repo).

## Replacing a cfg

When a project moves (ES-DE left gitlab.com for its own Forgejo), make the cfg again under its old name with `-o`:

```sh
update-tools make -m app -o https://git.es-de.org/application/es-de-frontend/releases/download/v3.5.0/ES-DE_x64.AppImage ES-DE
```

The new cfg comes from the link as usual, and keeps from the old one:

- your own keys that don't belong to a manager: `install_name`, `icon_name`, `apworld_filename`, `checksum_save`, and an ISO's `folder`; an ISO's `checksum` too, while it still lists the new file (otherwise one is looked for again);
- what is installed: `installed_file`, `current_version`, `iso_hash`, `checksum_file`, so the installed release isn't downloaded again when the new source has the same version (a different kind of version, say from a release tag to a static download, means one download).

The old manager's `etag`, `asset_digest`, `content_length` and `last_modified` are dropped, and so is `last_checked`, so the next run checks the new source right away. The old cfg is printed (and kept in the session log) before it's replaced. A `db/NAME.desktop` beside the cfg isn't touched.
