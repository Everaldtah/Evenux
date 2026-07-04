# Evenux

A personal Linux terminal for iOS — like Termux, but for iPhone. Evenux is a
rebranded build of the [iSH](https://github.com/ish-app/ish) engine (usermode
x86 emulation + Linux syscall translation), packaged with a **Debian 12
(i386)** root filesystem so you get a real `apt`-based Linux userland on iOS.

Built entirely by GitHub Actions on free macOS runners — no Mac required.

## How it works

- The [Build Evenux](.github/workflows/build.yml) workflow clones iSH at a
  pinned commit, builds it unsigned for arm64 with your own bundle ID
  (`com.everaldtah.evenux`), renames it to **Evenux**, and packages
  `Evenux.ipa`.
- A second job exports a clean **Debian 12 i386** rootfs
  (`evenux-debian12-i386-rootfs.tar.gz`) from the official Docker image.
- Both are attached to the [`latest` release](../../releases/latest) on every
  push to `main` (also downloadable from the Actions run artifacts).

## Install on your iPhone (SideStore, free Apple ID)

1. **One-time setup from Windows:** install [SideStore](https://sidestore.org/)
   following its setup guide (uses your free Apple ID; apps re-sign themselves
   on-device so the 7-day limit is handled automatically).
2. On the iPhone, open the [`latest` release](../../releases/latest) in Safari
   and download `Evenux.ipa`.
3. Share/open the IPA with SideStore → install. Evenux appears on your home
   screen and boots into the built-in Alpine shell.

> Free Apple ID limits: max 3 sideloaded apps, 7-day signatures (SideStore
> refreshes them for you).

## Switch to Debian 12 (apt/Ubuntu-style userland)

1. Download `evenux-debian12-i386-rootfs.tar.gz` from the
   [`latest` release](../../releases/latest) onto the iPhone (Files app).
2. In Evenux: **Settings (gear icon) → Filesystems → ＋ (Import)** and pick the
   tarball.
3. Tap the imported filesystem and choose to boot it. You now have Debian:
   ```sh
   apt update && apt install -y sudo nano python3 git
   ```

Why Debian and not literal Ubuntu: the emulator runs 32-bit x86 (i386), an
architecture Ubuntu stopped shipping years ago. Debian 12 is the closest
maintained apt-based userland and is what the iSH community uses for this.

## License / credits

Evenux is a personal build of [iSH](https://github.com/ish-app/ish)
(GPL v2/v3) — all credit to the iSH developers for the emulation engine. This
repository (build scripts and docs) is licensed GPL-3.0; see [LICENSE](LICENSE).
No iSH source is modified — only build-time settings (bundle ID) and the
app display name in the packaged Info.plist.
