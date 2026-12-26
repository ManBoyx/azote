<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/logo-clair.svg">
  <img src="media/logo-sombre.svg" alt="Azote" width="420">
</picture>

### A browser with character.

[Français](README.md) · **English**

[**Download**](#download) · [**Watch the film**](https://manboyx.github.io/azote/en.html) · [**Report a problem**](https://github.com/ManBoyx/azote/issues/new/choose)

</div>

![Azote's home page: the time, a search field and favourite sites, inside a glass frame](media/accueil.webp)

Azote tries to use as little memory as it can, without looking like everything else. The engine comes from [Helium](https://helium.computer), which is based on Chromium. Everything around it (the window, the bar, the settings) is written in Rust.

> [!NOTE]
> Azote is in **beta**, and its interface is **in French only** for now. Expect some rough edges: keep another browser around, and [tell us what goes wrong](https://github.com/ManBoyx/azote/issues/new/choose).

## The film

[![A clip from the Azote film](media/apercu.webp)](https://manboyx.github.io/azote/en.html)

[**Watch the full film**](https://manboyx.github.io/azote/en.html) (5 min 17 s, with sound, captions in French)

## What it does

**The window takes on the colour of the site.** There is nothing to set up. If you'd rather have your own colour, or none, that's in the settings.

| | |
|---|---|
| ![Azote on a yellow site](media/couleur-1.webp) | ![Azote on a green site](media/couleur-2.webp) |

**The bar goes wherever you want.** Left, right, top or bottom, fully open or folded down to icons.

![The folded bar, in the dark theme](media/colonne.webp)

**Settings open next to the page.** You see each change as you make it.

![Settings open to the right of the page](media/reglages.webp)

**Built in, nothing to install:**

- **uBlock Origin**, to block ads
- **Persienne**, which darkens sites that are too bright
- **Vitrail**, which restyles YouTube, Twitch and Gmail
- **Coffre**, for your passwords
- **An assistant** beside the page, using the AI service you choose
- **Import** of bookmarks, history and passwords from your other browsers

## On your phone

Azote also runs on Android, as a very first version. You pick an interface when you open it: everything at the bottom, a side column, or a single floating pill.

| Your choice | Home | Bottom | Column | Pill |
|---|---|---|---|---|
| ![Choosing an interface](media/android-interface.webp) | ![Home on a phone](media/android-accueil.webp) | ![A page in dark mode](media/android-page.webp) | ![Column interface](media/android-colonne.webp) | ![Pill interface](media/android-pastille.webp) |

## Download

### Desktop: V1 beta 4

| System | File | Install |
|---|---|---|
| **Ubuntu, Mint, Debian** | [azote_1.0.0-beta.4_amd64.deb](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote_1.0.0-beta.4_amd64.deb) | `sudo apt install ./azote_1.0.0-beta.4_amd64.deb` |
| **Fedora** | [azote-1.0.0-beta.4.x86_64.rpm](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote-1.0.0-beta.4.x86_64.rpm) | `sudo dnf install ./azote-1.0.0-beta.4.x86_64.rpm` |
| **openSUSE** | the same `.rpm` | `sudo zypper install --allow-unsigned-rpm ./azote-1.0.0-beta.4.x86_64.rpm` |
| **Arch, CachyOS, Manjaro** | [azote-1.0.0-beta.4-x86_64.pkg.tar.zst](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote-1.0.0-beta.4-x86_64.pkg.tar.zst) | `sudo pacman -U azote-1.0.0-beta.4-x86_64.pkg.tar.zst` |
| **Other Linux** | [Azote-1.0.0-beta.4-x86_64.AppImage](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/Azote-1.0.0-beta.4-x86_64.AppImage) | `chmod +x Azote-*.AppImage`, then open it |
| **Windows 11** | [Azote-1.0.0-beta.4.exe](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/Azote-1.0.0-beta.4.exe) | Open it |

You need a 64-bit PC. On Linux, use a distribution from 2022 or later.

<details>
<summary><b>Already have Helium? The light install updates itself</b></summary>

<br>

Only 8 MB, no administrator rights. It needs Linux with Wayland, Helium and curl.

```sh
curl -L https://github.com/ManBoyx/azote/releases/latest/download/azote-linux-x86_64.tar.gz | tar xz && ./azote/installe.sh
```

When a new version comes out, Azote offers it at startup. It installs only if you click, and only if the release is signed. To remove it: `./azote/installe.sh retire`.

</details>

### Android: V1 alpha 1

| Version | Size | Who it's for |
|---|---|---|
| [**Azote léger**](https://github.com/ManBoyx/azote/releases/download/android-v1.0.0-alpha.1/Azote-leger-1.0.0-alpha.1.apk) (light) | 3 MB | Almost everyone. It uses the engine already on your phone. |
| [**Azote**](https://github.com/ManBoyx/azote/releases/download/android-v1.0.0-alpha.1/Azote-1.0.0-alpha.1-arm64.apk) | 104 MB | People who want the real uBlock Origin. It ships with the Firefox engine and needs more memory. |

You need Android 10 or later. Android will ask you to allow installs from your browser.

## Good to know

- **Azote's own bar needs Linux with Wayland.** On X11 and on Windows, Azote works but shows a standard tab bar.
- **On Ubuntu 24.04 and later,** use the `.deb`. The system blocks page sandboxing inside AppImages.
- **Windows** shows a warning because the file isn't signed yet: choose "More info", then "Run anyway". On first launch, Azote downloads its engine (about 200 MB).
- **Packages and APKs don't update themselves yet.** Come back here for the next version.
- **Your other browsers are left alone.** Azote keeps everything in its own folder.

## Check a file

Checksums are in `SHA256SUMS.txt`, next to each release:

```sh
sha256sum --ignore-missing -c SHA256SUMS.txt
```

## About this repository

It holds the releases, not Azote's source code.

**Software included**
- The [Helium](https://github.com/imputnet/helium) engine, under GPL-3.0, shipped unmodified in the Linux packages: [source code](https://github.com/imputnet/helium-linux). On first launch, Azote prepares a copy under its own name on your computer.
- [uBlock Origin](https://github.com/gorhill/uBlock) and [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home), by Raymond Hill, under GPL-3.0.
- [GeckoView](https://github.com/mozilla-firefox/firefox), by Mozilla, under MPL-2.0, in the "Azote" APK.
- The Inter, Gelasio and Atkinson Hyperlegible fonts, under the OFL 1.1 licence.

**In the film:** piano based on Salamander Grand Piano by Alexander Holm; cello, double bass, guitar and harp based on [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments). All under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), arranged for the film.

**In the screenshots:** the "Azote" and "Néon" pages come from French Wikipedia, under CC BY-SA 4.0.
