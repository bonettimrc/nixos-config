# Marco Bonetti's NixOS Configuration

This is my personal configuration, it uses [Flakes](https://wiki.nixos.org/wiki/Flakes), and it's made to handle both my Desktop PC and my Laptop, it's impermanent (via [Preservation](https://github.com/nix-community/preservation)), it uses [Hyprland](https://hypr.land/) as the window manager (configured to use the [Caelestia Shell](https://github.com/caelestia-dots/shell) for theming) and handles the userspace through [Home Manager](https://wiki.nixos.org/wiki/Home_Manager).

## Hosts

Hosts specific configuration are located inside the `hosts/` directory:

| Hostname | Hardware |
| :--- | :--- |
| **`leto-ii`** | Desktop PC |
| **`ghanima`** | Laptop PC |

## Keybinds

Werever possible, vim-style keybinds are used.

![Keybindings](./keybinding-layout.svg)

## Wallpapers

They are downloaded from my [Wallhaven](https://wallhaven.cc) profile through the `download-wallpapers.sh` script.

## Installation

> [!WARNING]  
> I have not tried these instructions, but in theory they should work.

Burn a [NixOS installation image](https://nixos.org/download/#nixos) on a USB stick, boot into it, then:

```bash
git clone https://github.com/bonettimrc/nixos-config.git /tmp/nixos-config
cd /tmp/nixos-config
```

The configuration installs by default on `/dev/sda`, if your disk has a different name, edit `hosts/<hostname>/disko.nix` accordingly.

```bash
sudo nix --experimental-features "nix-command flakes" run github:nix-community/disko -- --mode disko ./hosts/<hostname>/disko.nix
sudo nixos-install --flake .#<hostname>
```

When the installation finishes, it should ask you to set a `root` password, after that you can reboot (the default password for `marco` is `reca`).
Lastly, when you boot into the newly installed system, you have to clone the repository again to be able to make edits (and to make files that are syslinked from there available):

```bash
cd ~/nixos-config
git clone https://github.com/bonettimrc/nixos-config.git .
```

## Usage

To start Hyprland:

```bash
uwsm start hyprland-uwsm.desktop
```

To update when you make changes to the config:

```bash
sudo nixos-rebuild switch --flake ~/nixos-config#leto-ii
```

### Other NixOS useful commands

To update `flake.lock`:

```bash
nix flake update
```

To open a shell with a program available:

```bash
nix-shell -p program
```

If there is a `shell.nix` file in the current directory:

```bash
nix-shell
```

To run a program a single time:

```bash
nix run nixpkgs#program
```
