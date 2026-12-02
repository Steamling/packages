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

## What this is

**Just using Steamling? You never need to come here.** Your handheld gets everything in this repo
by itself when you update it. This page is for the curious, and for people building Steamling.

Steamling is made of two kinds of packages (a package is one piece of software, packed up so the
handheld can install it). Around 900 come from Arch Linux ARM, frozen in
[Steamling/base](https://github.com/Steamling/base). The rest Steamling builds itself from the
[main repo](https://github.com/Steamling/steamling): its own kernel, Mesa and gamescope tuned for
each chip, the Steam session, Governor, the emulators and the small tools that tie it together.
Those live here, and a handheld picks up new versions with a normal system update.

There's nothing to download here by hand. The handheld's update tool (pacman, Arch Linux's
package manager) reads these releases directly, and you install what's new the same way as any
other update: **Governor → System → Install Updates** in game
mode, the **Steamling Updater** in desktop mode, or `sudo pacman -Syu`.
[Updating Steamling](https://github.com/Steamling/steamling/blob/main/docs/updating.md) covers
it from the handheld's side.

## How it's laid out

The repo has no code, only releases, one per pacman repo:

| Release | pacman repo | What's in it |
| --- | --- | --- |
| `sm8550` | `[steamling]` | packages built for the Snapdragon 8 Gen 2 handhelds (the Retroid Pocket 6 and others) |
| `sm8250`, `sm8650`, `sm8750` | `[steamling]` | the same for the Snapdragon 865, 8 Gen 3 and 8 Elite handhelds |
| `shared` | `[steamling-shared]` | packages that are the same on every handheld |
| `sources` | (none) | copies of the old Arch Linux packages a few of ours are built from, which otherwise only the Arch Linux Archive keeps. The build reads these, not handhelds |

Each family gets its own release because the kernel, Mesa, gamescope and a few others are built
differently for each chip under the same package name. Every package comes with a signature, and
each release also holds its database and the public key the packages are signed with
(`steamling-repo.gpg`).

## Using it

A Steamling image already has this set up. A handheld set up before the repo existed needs
[switching over once](https://github.com/Steamling/steamling/blob/main/docs/building/updating-from-your-pc.md#switching-an-older-handheld-to-the-package-repo).
For reference, the sections in `/etc/pacman.conf` look
like this on a Retroid Pocket 6:

```ini
[steamling]
SigLevel = Required DatabaseOptional
Server = https://github.com/Steamling/packages/releases/download/sm8550

[steamling-shared]
SigLevel = Required DatabaseOptional
Server = https://github.com/Steamling/packages/releases/download/shared
```

They sit above the base on purpose: pacman takes a package from the first repo that has it, so
Steamling's Mesa wins over Arch's. On another chip family only the release name in the first
`Server` line changes (`sm8250`, `sm8650` or `sm8750`).

## Can I trust these files?

Every package is signed with Steamling's packaging key, and the handheld checks each one before
installing it (`SigLevel = Required`). The key is set up on the handheld when Steamling is
installed, or with the first update that adds this repo, so a package that wasn't signed with it is
refused.

Some file names have a `_` where you'd expect a `:` (`mesa-2_26.3.1-3-aarch64.pkg.tar.zst`,
for example). The `2:` part is a version prefix (an "epoch"), and GitHub doesn't allow `:` in file
names. Only the name
is different; the signature covers the contents.

## How packages get here

New versions are built on the build machine and published from the main repo, usually in one
go:

```bash
./build.sh --update --publish
```

That publishes every package the build has newer than what's here. Behind it, staging starts from
what's live, swaps in only the changed packages and checks that the result can be installed on
every handheld before anything goes up.
[docs/building/publishing.md](https://github.com/Steamling/steamling/blob/main/docs/building/publishing.md)
has the whole routine.

## Licenses

Each package keeps its own license, which you'll find inside it under `/usr/share/licenses`.
Steamling's own code is
[GPL-2.0-or-later](https://github.com/Steamling/steamling/blob/main/LICENSE.md).
