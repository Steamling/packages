<p align="center">
  <img src="assets/packages-banner.png" alt="The steamling, Steamling's little red dragon, sending signed parcels down a conveyor to a handheld" width="100%">
</p>

<h3 align="center">Steamling packages</h3>

<p align="center">The package repos Steamling handhelds update from: the kernel, Mesa, gamescope, Governor and everything else Steamling builds itself.</p>

<p align="center">
  <a href="https://github.com/Steamling/steamling"><b>Steamling</b></a> ·
  <a href="https://github.com/Steamling/steamling/blob/main/docs/building/publishing.md"><b>How releases are published</b></a> ·
  <a href="https://github.com/Steamling/packages/releases"><b>Releases</b></a>
</p>

> [!NOTE]
> **Just using Steamling? There's nothing to do here.** Your handheld installs these packages by
> itself when you update: **Governor → System → Install Updates**, the **Steamling Updater** in
> desktop mode, or `sudo pacman -Syu`. See
> [Updating Steamling](https://github.com/Steamling/steamling/blob/main/docs/updating.md).

## Overview

Steamling is built from two sets of packages:

| Set | Where | What |
|---|---|---|
| **Base** | [Steamling/base](https://github.com/Steamling/base) | About 900 Arch Linux ARM packages, frozen |
| **Steamling** | This repo | What Steamling builds itself from the [main repo](https://github.com/Steamling/steamling): the kernel, Mesa and gamescope tuned for the chip, the Steam session, Governor, the emulators and the tools that tie it together |

## Releases

This repo holds no code, only releases. Each release is one pacman repo:

| Release | pacman repo | Contents |
|---|---|---|
| `sm8550` | `[steamling]` | Packages built for the Snapdragon 8 Gen 2 (Retroid Pocket 6 and Nova) |
| `shared` | `[steamling-shared]` | Everything not built for a specific chip |
| `sources` | none | Old Arch Linux packages a few of ours are built from, which otherwise only the Arch Linux Archive keeps. Read by the build, not by handhelds. |

Each release holds the packages, a signature for each, the repo database and the public signing
key (`steamling-repo.gpg`).

## Setup

Steamling images come set up. A handheld installed before this repo existed needs
[switching over once](https://github.com/Steamling/steamling/blob/main/docs/building/updating-from-your-pc.md#switching-an-older-handheld-to-the-package-repo).

For reference, `/etc/pacman.conf` on a Retroid Pocket 6:

```ini
[steamling]
SigLevel = Required DatabaseOptional
Server = https://github.com/Steamling/packages/releases/download/sm8550

[steamling-shared]
SigLevel = Required DatabaseOptional
Server = https://github.com/Steamling/packages/releases/download/shared
```

These sit above the base on purpose. pacman takes a package from the first repo that has it, so
Steamling's Mesa wins over Arch's.

## Verification

Every package is signed with Steamling's packaging key, and the handheld checks each one before
installing it (`SigLevel = Required`). The key is installed with Steamling, or with the first
update that adds this repo. An unsigned or altered package is refused.

Some file names have `_` where you'd expect `:`, as in `mesa-2_26.3.1-3-aarch64.pkg.tar.zst`.
The `2:` is a version prefix (an epoch), and GitHub doesn't allow `:` in file names. Only the name
differs; the signature covers the contents.

## Publishing

New versions are built and published from the main repo, usually in one step:

```sh
./build.sh --update --publish
```

This publishes every package newer than what's here. Staging starts from what's live, swaps in
only the changed packages, and checks the result installs on every handheld before anything is
uploaded. [docs/building/publishing.md](https://github.com/Steamling/steamling/blob/main/docs/building/publishing.md)
has the full routine.

## License

Each package keeps its own license, found inside it under `/usr/share/licenses`. Steamling's own
code is [GPL-2.0-or-later](https://github.com/Steamling/steamling/blob/main/LICENSE.md).
