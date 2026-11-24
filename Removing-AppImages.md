```sh
update-tools remove foo          # remove the AppImage whose cfg is foo.json
update-tools remove foo bar      # several at once
update-tools remove              # pick from the installed AppImages (fzf)
update-tools remove -c foo       # only list what would be removed
```

`update-tools remove NAME…` removes AppImages by their cfg names: for each, it removes the AppImage, its desktop entry, its icon in `.update-tools/icons/` (unless another desktop entry names the same icon), `db/NAME.desktop` if there is one, and the cfg itself, last, so the next run doesn't install it again.

Without a name, `remove` opens a list of the installed AppImages in fzf, with each one's file and size: Tab marks several, Enter takes them, Esc quits; it needs a terminal. On a terminal it lists every chosen app's files and asks once; with `-c` it only lists them. `-r DIR` and `-d` work with it too, before or after `remove`. `update-tools remove -h` shows its help.

Worlds and ISOs have no `remove`: delete the file and its cfg by hand.

## The desktop database

Whenever a run writes or removes a desktop entry, it then refreshes the desktop database (`update-desktop-database ~/.local/share/applications`, from desktop-file-utils), so "Open with" knows the app's file types. Without that command the run warns and goes on.
