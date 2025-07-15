You can follow the normal [Steam Setup] instructions in desktop mode from the readme up until setting the launch options (4.iv).

The Steam Deck currently requires a workaround to run properly (see [#141] for details). Normally, you'd just follow the Steam setup instructions, however, `konsole` (the default terminal emulator on a Steam Deck) currently has problems expanding the necessary `%command%` parameter.

The two workarounds are:
1. Use a different terminal emulator that is known to work (e.g. alacritty)  
    The problem with this approach is that you have to repeat the installation each time there's a SteamOS update since only Flatpak installs are preserved. While not difficult to do, it's inconvenient.
2. Don't use a terminal emulator at all and run MinEdLauncher directly  
    The problem with this approach is that you get no feedback that MinEdLauncher is running (have to check the [logs] in desktop mode to know what it did). It will usually take around 15-30 seconds to launch the game. It may take longer if a non-Steam update needs to be downloaded (very rare).  

    You also have to run it in a mode that doesn't expect user input. This means `/autorun /autoquit` is required and you can't use the restart feature. It also means you can't login to a `/frontier` profile unless you copy the [.cred file] from another source or manually logging in (though not launching the game) by running `STEAM_COMPAT_DATA_PATH=/home/deck/.local/share/Steam/steamapps/compatdata/ ./MinEdLauncher /frontier profile-name`.

# 1. Use Alacritty
Open a terminal in desktop mode and run the following:
```sh
sudo steamos-readonly disable
sudo pacman -Syu alacritty
sudo steamos-readonly enable
```
Use the alacritty example from the [Steam Setup] section for you launch options

# 2. No Terminal Emulator
Set your launch options to `./MinEdLauncher %command% /autorun /autoquit /edo`. Replace `/edo` with `/edh4` to launch Horizons.

[Steam Setup]: https://github.com/rfvgyhn/min-ed-launcher?#steam
[#141]: https://github.com/rfvgyhn/min-ed-launcher/issues/141
[logs]: https://github.com/rfvgyhn/min-ed-launcher?#troubleshooting
[.cred file]: https://github.com/rfvgyhn/min-ed-launcher?#multi-account