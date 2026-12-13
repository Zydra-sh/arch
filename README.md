# Zydra pacman repository

The signed pacman repository for `zydra-bin`, the Zydra client as a static binary for Arch Linux (x86_64) and Arch Linux ARM (aarch64). Multiplexer locally. Desktop at `ssh zydra.sh`.

GitHub Pages serves this repository's `main` branch at https://zydra-sh.github.io/arch. The release workflow of [Zydra-sh/zydra-client](https://github.com/Zydra-sh/zydra-client) builds each release's package, signs it and the database, and pushes them here. Nobody edits it by hand. Issues and questions go to [zydra-client](https://github.com/Zydra-sh/zydra-client/issues).

## Install

Fetch the signing key and check it. `gpg --show-keys zydra.asc` has to print `6F2FCAAB171793E3F737256E97A285472A9D4822` (ed25519, `Zydra Arch signing <hello@zydra.sh>`, expires 2031-12-12).

```sh
curl -fsSLo zydra.asc https://zydra-sh.github.io/arch/zydra.asc
gpg --show-keys zydra.asc
```

Then add it to pacman's keyring and trust it locally:

```sh
sudo pacman-key --add zydra.asc
sudo pacman-key --lsign-key 6F2FCAAB171793E3F737256E97A285472A9D4822
```

Add the repository at the end of `/etc/pacman.conf` and install:

```sh
printf '\n[zydra]\nServer = https://zydra-sh.github.io/arch/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu zydra-bin
```

The section takes pacman's default `SigLevel`, so the database and every package need a good signature from a key you trust. An unsigned or changed file is refused.

`sudo pacman -Syu` picks up new releases from then on.

## Removal

```sh
sudo pacman -Rns zydra-bin
```

Then delete the `[zydra]` section from `/etc/pacman.conf`, and the key with `sudo pacman-key --delete 6F2FCAAB171793E3F737256E97A285472A9D4822`.

## Without the repository

Each [release](https://github.com/Zydra-sh/zydra-client/releases) has `zydra.PKGBUILD` (built from source) and `zydra-bin.PKGBUILD` (the static binary) filled in for that release:

```sh
mkdir zydra && cd zydra
curl -Lo PKGBUILD https://github.com/zydra-sh/zydra-client/releases/latest/download/zydra.PKGBUILD
makepkg -si
```
