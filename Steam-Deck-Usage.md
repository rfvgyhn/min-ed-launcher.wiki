# Installation
You can follow the normal [Steam Setup] instructions in desktop mode from the readme using the `konsole` example.

# Additional Processes
Launching additional processes via the `processes` and `shutdownProcesses` settings likely [won't work with flatpaks](https://github.com/ValveSoftware/steam-runtime/issues/551). Since flatpaks are how most 3rd-party software is installed, you'll have to jump through some hoops to install standard Arch packages.

Any package installs or updates will require you to disable and then re-enable readonly mode. See [Steam FAQ] for more info on installing non-flatpaks/readonly mode. You may also have to repeat these steps each time SteamOS updates.
```sh
sudo steamos-readonly disable
# ...run your commands
sudo steamos-readonly enable
```

If this is the first time installing packages via pacman, you'll need to run the following one time after disabling readonly mode:
```sh
sudo pacman-key --init
sudo pacman-key --populate holo
```
See the [arch wiki](https://wiki.archlinux.org/title/Pacman/Package_signing) for more details on ensuring package authenticity. `holo` is for Steam Deck optimized packages.

At this point, you should be able to install packages with `pacman`.
```sh
sudo pacman -Syu your-package-name
```

If you want to install packages from the <u>A</u>rch <u>U</u>ser <u>R</u>epository (e.g. [EDMC]), you can read about manual installation on the [wiki](https://wiki.archlinux.org/title/Arch_User_Repository) or you can install an [AUR helper] ([paru] and [yay] are popular choices).

[Steam Setup]: https://github.com/rfvgyhn/min-ed-launcher?#steam
[Steam FAQ]: https://help.steampowered.com/en/faqs/view/671A-4453-E8D2-323C
[AUR]: https://aur.archlinux.org/
[AUR helper]: https://wiki.archlinux.org/title/AUR_helpers
[paru]: https://github.com/Morganamilo/paru
[yay]: https://github.com/Jguer/yay
[EDMC]: https://aur.archlinux.org/packages/edmarketconnector