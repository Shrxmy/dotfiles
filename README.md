# dotfiles

my setup for debian (also works on mac, or "darwin" as it likes to call itself). this repo is the functional part: it works on its own with plain looks. the ricing (bar, wallpaper, colors, the warm **retro clean** palette) lives in [u-da-real-ricing](https://github.com/Shrxmy/u-da-real-ricing).

## what's in here

- **hyprland**: keybinds, touchpad, autostart and window rules, plus a cheat sheet (`super + /`) for when i forget my own keybinds. it loads the ricing repo's `look.lua` if it's there
- **shell**: zsh, autosuggestions, `ls` with icons (eza), micromamba
- **terminal**: alacritty / konsole
- **pi**: my pi agent settings, prompts and themes
- plus git, npm, gtk, htop, gh and pgcli configs

## install

```bash
./install.sh --dry-run   # see what it'll do first
./bootstrap.sh           # dotfiles + zsh plugins
```

anything already there gets backed up to `~/.dotfiles-backups/` instead of overwritten (unless you pass `--force`).

packages i actually use are in `packages/apt-curated.txt`, so run `./scripts/install-packages-apt-curated.sh` for those. the hyprland stuff comes from trixie-backports.

## battery (lenovo loq)

`tlp/50-battery.conf` turns off turbo and caps the cpu at 40% on battery, starts bluetooth off and keeps the battery at ~60% while plugged in (`sudo tlp fullcharge` for a one-off 100%). the udev rules let the realtek ethernet sleep, and unload its driver on battery (it alone kept the cpu out of deep idle: 11 W → 8 W; for ethernet on battery, `sudo modprobe r8169`). it's all system-wide, so it's installed by hand:

```bash
sudo install -m 644 tlp/50-battery.conf /etc/tlp.d/ && sudo tlp start
sudo install -m 644 udev/70-r8169-aspm.rules udev/80-r8169-battery.rules /etc/udev/rules.d/ && sudo udevadm control --reload
sudo systemctl mask --now nvidia-persistenced nvidia-powerd   # they hold the gpu open (see below); udev starts them, so disable isn't enough
sudo install -Dm 644 systemd/logind-lid.conf /etc/systemd/logind.conf.d/lid.conf && sudo systemctl kill -s HUP systemd-logind   # lid locks instead of sleeping while plugged in
sudo install -m 644 modprobe/no-nvidia-display.conf /etc/modprobe.d/   # then reboot
```

the bios is on **hybrid-auto**, which pulls the nvidia gpu when the charger is unplugged. anything holding the gpu then crashes, so `zsh/zprofile` starts hyprland on the intel gpu only (unless an external screen is plugged in at login, since hdmi/dp go through the nvidia gpu) and tlp leaves the gpu alone. hyprland still dies if *any* gpu display device disappears, so `modprobe/no-nvidia-display.conf` stops nvidia's display driver from loading at all. cuda doesn't need it, so ml still gets the gpu when it's plugged in. for an external screen: `sudo modprobe nvidia_drm`, then log out and back in.

unplugging also drops the screen to 60 hz (and the ricing repo turns off blur and animations). `hypr/powerwatch.sh` reloads hyprland when the charger changes.

## adding stuff

drop the file in here, add a `link_file` line to `install.sh`, run it.
