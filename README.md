<p align="center">
  <img src="assets/banner.png" alt="SkylineUI, Android 17, based on PixelOS" width="100%">
</p>

# SkylineUI

SkylineUI is an Android 17 ROM based on [PixelOS](https://github.com/PixelOS-AOSP).
This repository tells `repo` which source code to download.

## Get the source

You need [Git and Repo](https://source.android.com/setup/build/downloading) and [Git LFS](https://git-lfs.com).

```bash
repo init -u https://github.com/SkylineUI-ROM/android_manifest.git -b skylineui-A17 --git-lfs
```

Do not add `--depth=1`. Some device trees read the Git history to know which patches are already applied.

Device, kernel and vendor trees are not part of this manifest. Each phone has a local manifest that
downloads them:

| Phone | Codename | Local manifest |
| :-- | :-- | :-- |
| POCO F8 Ultra (Global) | `myron` | [myron.xml](https://github.com/davidferguss/android_device_xiaomi_myron/blob/skylineui-A17/manifest/myron.xml) |
| Xiaomi 11T Pro | `vili` | [vili.xml](https://github.com/davidferguss/android_device_xiaomi_vili/blob/skylineui-A17/manifest/vili.xml) |

Copy the one for your phone to `.repo/local_manifests` and download everything. For example, for `myron`:

```bash
mkdir -p .repo/local_manifests
curl -fLo .repo/local_manifests/myron.xml https://raw.githubusercontent.com/davidferguss/android_device_xiaomi_myron/skylineui-A17/manifest/myron.xml
repo sync -c --no-tags --no-clone-bundle
```

## Build

Read the README of your device tree first. Then build:

```bash
source build/envsetup.sh
breakfast myron
m pixelos
```

These can be set in the product makefile of your device:

| Flag | Default | What it does |
| :-- | :-- | :-- |
| `SKYLINEUI_BUILD_TYPE` | `UNOFFICIAL` | Build type shown in the ZIP name and in Settings |
| `SKYLINEUI_MAINTAINER` | `Unknown` | Maintainer shown in Settings |

Glimpse is downloaded but not built. To ship it, add `PRODUCT_PACKAGES += GlimpseSkyline`.

## What changes from PixelOS

These projects are ours, on the `skylineui-A17` branch. Everything else comes straight from PixelOS,
LineageOS and AOSP. The list is in [snippets/skylineui.xml](snippets/skylineui.xml).

| Path | Based on | What we add |
| :-- | :-- | :-- |
| `frameworks/base` | PixelOS | Status bar, notifications, SkylineUI Lab, PowerInsight, Reality Display |
| `packages/apps/Settings` | PixelOS | SkylineUI Lab, PowerInsight and About phone pages |
| `packages/apps/Launcher3` | AOSP | Skyline launcher |
| `vendor/custom` | PixelOS | SkylineUI branding, boot animation, Skyline-Themes and widgets |
| `packages/apps/Glimpse` | LineageOS | Optional gallery, opens the Leica editor when present |
| `frameworks/av` | PixelOS | AC-3 and E-AC-3 in MKV, audio effect fixes |
| `packages/modules/Nfc` | PixelOS | Optional feedback for tags no app handles |

## Credits

SkylineUI is built on the work of others. The original author is kept in every commit.

**Name and logo**

- The original [SkylineUI](https://github.com/SkylineUI) and [SkylineUI-Reborn](https://github.com/SkylineUI-Reborn) teams. Logo by [Alee1507](https://t.me/Alee1507) and [Rhelvetican](https://t.me/Rhelvetican)

**Base**

- [Android Open Source Project](https://source.android.com)
- [PixelOS](https://github.com/PixelOS-AOSP)
- [LineageOS](https://github.com/LineageOS), also for Glimpse

**Features and fixes**

| Work | Authors | Taken from |
| :-- | :-- | :-- |
| PowerInsight and battery information | [Ghosuto](https://github.com/Ghosuto), [kenway214](https://github.com/kenway214), [NoCache-69](https://github.com/NoCache-69), [zenzer0s](https://github.com/zenzer0s) | [Lunaris AOSP](https://github.com/Lunaris-AOSP) |
| Reality Display engine | [minaripenguin](https://github.com/minaripenguin), [Pranav Vashi](https://github.com/neobuddy89) | RisingOS |
| Dual apps | Jyotiraditya Panda, [someone5678](https://github.com/someone5678) | [HertzifyOS](https://github.com/HertzifyOS), [Evolution X](https://github.com/Evolution-X) |
| SkylineUI Lab | [aswin7469](https://github.com/aswin7469) (co-author) | |
| About phone pages | [ahmedtohamy1](https://github.com/ahmedtohamy1), Christian Oder, Joey Huab, [TheStrix](https://github.com/TheStrix) | [SkylineUI-Reborn](https://github.com/SkylineUI-Reborn) |
| Audio fixes | Huakk, [Kill3rEz](https://github.com/Kill3rEz) | |
| Charging status | [fuwenshi](https://github.com/fuwenshi) | |

Is your work here without your name? Open an issue and we will fix it.

SkylineUI is an independent project. Please report problems here, not to PixelOS or the other projects.
