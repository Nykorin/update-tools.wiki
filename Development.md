## Layout

```
update-tools        the command: updates (-m, or the menu), make and remove
lib/load.sh         loads the shared libraries
lib/main.sh         the command itself (update_tools)
lib/modes.sh        each mode's settings and folder, and the mode loop (run_mode, run_modes)
lib/items.sh        one item's steps (process_item) with the hooks' defaults, and the summary
lib/menu.sh         the fzf menu
lib/make.sh         update-tools make: a new item's cfg from a link
lib/make-tui.sh     the guided update-tools make
lib/managers/       one file per manager (github.sh, gitlab.sh, forgejo.sh, static.sh,
                    dirlist.sh, dateprobe.sh, jsonfeed.sh) and common-manager.sh,
                    which hands each item to its manager and holds the curl timeouts
lib/modules/        each mode's hooks: appimages.sh (with appimages-desktop.sh for
                    desktop entries and icons, appimages-remove.sh for remove),
                    apworlds.sh (zip checks, bundles), isos.sh (checksums, free
                    space, "folder")
lib/…               flags (cli.sh), help (help.sh), session log and debug (log.sh),
                    config files (cfg.sh), progress display, files, EXIT trap (run.sh)
```

Every mode runs the same steps in `process_item` (`lib/items.sh`): load the cfg, look up the newest version, compare, download, validate, install, save the cfg. Where the modes really differ, each mode's module overrides a hook (`item_setup`, `item_prepare_check`, `item_preflight`, `item_stage`, `item_validate`, `item_extras`).

The lookup goes through `resolve_latest_asset` (`lib/managers/common-manager.sh`), which calls the cfg's manager: `NAME_resolve` in `lib/managers/NAME.sh`, plus `NAME_up_to_date` where a manager compares more than the version (github's asset digest, static's size, date and ETag). A new manager is a new file there and its line in `lib/load.sh`.

## Tests

```sh
tests/run-tests                 # every test, 4 at a time (about 20 s)
tests/run-tests 'test_make_*'   # only some, by name
tests/run-tests -h              # the options
```

Each test runs in a sandbox of its own (a temporary `HOME`, settings file and item folders), so your real AppImages, worlds, ISOs and settings are never touched, and nothing goes to the internet: GitHub and GitLab answers come from a stand-in `curl` (`tests/bin/curl`) that serves fixtures, the other managers use `file://` URLs and a local web server (`python3 -m http.server`). It needs bash, jq, curl and python3; tests that need fzf or shellcheck are skipped without them. A new test is a `test_NAME` function in one of `tests/test-*.sh`, using the helpers in `tests/lib.sh`.

## Branches

- `main`: the Linux version.
- `windows`: the PowerShell port in `windows/` (see [[Windows]]), next to the Linux code it follows.

## Changelog

[`CHANGELOG.md`](https://github.com/Nykorin/update-tools/blob/main/CHANGELOG.md) lists every change, one short line each, credited to the user, Claude or Grok; the git history follows the same format back to the first version. The longer entries written up to 2026-12-03, with every detail, are kept in [`CHANGELOG-old.md`](https://github.com/Nykorin/update-tools/blob/main/CHANGELOG-old.md).

## Contributing

[`CONTRIBUTING.md`](https://github.com/Nykorin/update-tools/blob/main/CONTRIBUTING.md) has the rules a change keeps to: the tests, the code style, how output is printed, the safety rules, the changelog format, and the Windows port.

## Issues

Bug reports and feature requests go through the [issue forms](https://github.com/Nykorin/update-tools/issues/new/choose). For a bug, the session log (`~/.cache/update-tools/`) or a run with `-d` helps most; remove tokens and private paths first.

## Credits

Design and direction by Nykorin. The scripts were written with Claude (Anthropic), with modularization and later refactoring by Grok (xAI).
