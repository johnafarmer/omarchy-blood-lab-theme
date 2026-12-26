# Blood Lab

Near-black, bone and one drop of crimson.

![Blood Lab in use](preview.png)

An Omarchy theme built on dark surfaces, bone text and ten wallpapers where crimson is the only color. Omarchy generates the full desktop palette from `colors.toml` for terminals, Hyprland borders, the bar, menus, notifications, the lock screen, btop, Neovim, VS Code and more. The boot splash and login screen take the same colors: a crimson logo, bone text and brighter red for a wrong password.

## Install

```sh
omarchy theme install https://github.com/johnafarmer/omarchy-blood-lab-theme
```

This clones into `~/.config/omarchy/themes/blood-lab` and applies the theme straight away. Any existing `blood-lab` folder there is deleted and replaced, including local changes. Or use the menu: **Install > Style > Theme**, then paste the address.

To switch back later, run `omarchy theme set "Blood Lab"` or open the theme picker (`Super + Shift + Ctrl + Space`).

To update all git-installed themes, run `omarchy theme update`, then set the theme again to see the changes.

## Wallpapers

| File | Scene |
| --- | --- |
| `01-cathedral` | A cloaked figure climbs stone steps toward a ruined cathedral under a red moon. |
| `02-blood` | The word "Blood" is smeared by hand in blood on dark gray stone. |
| `03-deep-red` | The word "Blood" stands in flat, deep red blackletter with a cathedral window inside the B. |
| `04-blind-judgment` | A winged figure in a red blindfold rests a sword on a lake while a rider looks on. |
| `05-first-breath` | A buried giant in armor breathes red as a pilgrim stands on its hand. |
| `06-drowned-sun` | A black sun with a red corona hangs over a flooded city and its bell tower. |
| `07-blood-falls` | A red river pours through a ringed city into a pit. |
| `08-rose-vigil` | A knight kneels in the red light of a rose window. |
| `09-storm-ark` | A ship with red sails climbs a storm wave. |
| `10-last-arrow` | A lone archer on a tower aims at a dragon breathing red fire. |

To add your own images, place them in `~/.config/omarchy/backgrounds/blood-lab/`. They join the wallpaper picker and the cycle. Switch between them with `Super + Ctrl + Space` (or `Super + Ctrl + W`), from **Appearance > Background**, or with `omarchy theme bg next`.

## Optional screensaver

A theme cannot set the screensaver by itself. Blood Lab includes `screensaver.txt`, a `BLOOD LAB` wordmark in the style of Omarchy's own. With the theme installed, apply it with one command:

```sh
(d=~/.config/omarchy; f=$d/branding/screensaver.txt; s=$d/themes/blood-lab/screensaver.txt; b=$f.before-blood-lab; [ -f "$s" ] && mkdir -p "$d/branding" && { [ ! -f "$f" ] || [ -e "$b" ] || cmp -s "$s" "$f" || cp "$f" "$b"; } && cp "$s" "$f")
```

This backs up the current text to `~/.config/omarchy/branding/screensaver.txt.before-blood-lab` if one exists, then copies the Blood Lab wordmark in. It is safe to run twice: the first backup is kept, and nothing changes if the theme is not installed. See it right away with `omarchy launch screensaver force`.

To undo it, run this once:

```sh
(f=~/.config/omarchy/branding/screensaver.txt; b=$f.before-blood-lab; if [ -f "$b" ]; then cp "$b" "$f" && rm "$b"; else cp /usr/share/omarchy/logo.txt "$f"; fi)
```

This restores the backup and deletes it, or restores the Omarchy default (`/usr/share/omarchy/logo.txt`) if no backup exists. Run it only once: a second run finds no backup and writes the Omarchy default over the restored text. It works before or after removing the theme.

## Remove

Switch to another theme first (for example `Tokyo Night`), because removing the theme does not switch the desktop:

```sh
omarchy theme set "Tokyo Night"
omarchy theme remove "Blood Lab"
```

This deletes `~/.config/omarchy/themes/blood-lab`. Removal does not touch the screensaver text (use the undo command above) or wallpapers added under `~/.config/omarchy/backgrounds/blood-lab/`.

## About the art

The wallpapers are AI-generated.

## License

MIT.
