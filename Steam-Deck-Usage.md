You can follow the normal [Steam Setup] instructions in desktop mode from the readme up until setting the launch options (4.iv).

The Steam Deck currently requires a workaround to run properly (see [#141] and [#171] for details). Normally, you'd just follow the Steam setup instructions, however, `konsole` (the default terminal emulator on a Steam Deck) currently has problems expanding the necessary `%command%` parameter.

The two workarounds are:
1. Don't use a terminal emulator at all and run MinEdLauncher directly  
    The problem with this approach is that you get no feedback that MinEdLauncher is running (have to check the [logs] in desktop mode to know what it did). It will usually take around 20-40 seconds to launch the game. It may take longer if a non-Steam update needs to be downloaded (very rare).  

    You also have to run it in a mode that doesn't expect user input. This means `/autorun /autoquit` is required and you can't use the restart feature. It also means you can't login to a `/frontier` profile unless you copy the [.cred file] from another source or manually log in (though not launching the game) by running `STEAM_COMPAT_DATA_PATH=/home/deck/.local/share/Steam/steamapps/compatdata/ ./MinEdLauncher /frontier profile-name` in desktop mode.

2. Use a different terminal emulator that is known to work (e.g. alacritty)  
    The problem with this approach is that you have to repeat the installation each time there's a SteamOS update since only Flatpak installs are preserved. While not difficult to do, it's inconvenient.  
    
    The game also needs to be launched from desktop mode. Gaming mode, with either workaround, won't show a new window.

# 1. No Terminal Emulator
Set your launch options to `./MinEdLauncher %command% /autorun /autoquit /edo`. Replace `/edo` with `/edh4` to launch Horizons.

# 2. Use Alacritty
Open a terminal in desktop mode and run the following:
```sh
sudo steamos-readonly disable
sudo pacman -Syu alacritty
sudo steamos-readonly enable
```
See [Steam FAQ] for more info on installing non-flatpaks/readonly mode.

If this is the first time installing packages via pacman, you'll also need to run the following after disabling readonly mode:
```sh
sudo pacman-key --init
sudo pacman-key --populate holo
```
See the [arch wiki] for more details on ensuring package authenticity. `holo` is for Steam Deck optimized packages.

Use the alacritty example from the [Steam Setup] section for you launch options

[Steam Setup]: https://github.com/rfvgyhn/min-ed-launcher?#steam
[#141]: https://github.com/rfvgyhn/min-ed-launcher/issues/141
[#171]: https://github.com/rfvgyhn/min-ed-launcher/issues/171
[logs]: https://github.com/rfvgyhn/min-ed-launcher?#troubleshooting
[.cred file]: https://github.com/rfvgyhn/min-ed-launcher?#multi-account
[arch wiki]: https://wiki.archlinux.org/title/Pacman/Package_signing
[Steam FAQ]: https://help.steampowered.com/en/faqs/view/671A-4453-E8D2-323C