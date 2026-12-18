# AE2 & Addons Texture Backport

**English** | [简体中文](README.zh-CN.md)

[![AE2 & Addons Texture Backport release v1.2.8](https://img.shields.io/badge/Release-v1.2.8-c34b14?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/tag/v1.2.8 "AE2 & Addons Texture Backport release v1.2.8")
[![Download AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip](https://img.shields.io/badge/Download-ZIP-08785d?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/download/v1.2.8/AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip "Download AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip")
[![Requirements for Minecraft 1.20.1 Forge](https://img.shields.io/badge/Minecraft-1.20.1_Forge-22699a?style=flat-square)](#requirements "Requirements for Minecraft 1.20.1 Forge")
[![Companion release · AE2 Light UI Compat v1.2.8](https://img.shields.io/badge/UI_Compat-v1.2.8-6953aa?style=flat-square)](https://github.com/yxchen-leo/AE2-Light-UI-Compat/releases/tag/v1.2.8 "Companion release · AE2 Light UI Compat v1.2.8")

## Overview

Backported AE2 and addon textures and interfaces for **Minecraft 1.20.1 / Forge**.

Release **1.2.8**: project cleanup, reproducible packaging and resource integrity checks. See the [release notes](docs/releases/1.2.8.md).

## Requirements

Minecraft 1.20.1 on Forge. Install the relevant AE2 mods for the textures you use. Check the companion version before updating.

## Installation and upgrades

1. Download `AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip` from [v1.2.8](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/tag/v1.2.8), place it in `resourcepacks` and enable it.
2. Download [AE2 Light UI Compat 1.2.8](https://github.com/yxchen-leo/AE2-Light-UI-Compat/releases/tag/v1.2.8) and place its JAR in `mods`.
3. Remove the previous JAR, disable older merged packs and both source packs, and restart the client.

Since v1.2.1, installed mods supply their own GuideME pages. v1.2.2 adds only two targeted ExpandedAE page corrections. The optional mekmm loot fix is in the companion JAR; this ZIP alone does not change server loot. Single-player uses the client installation. Install the JAR on dedicated servers to enable that loot fix there.

## Features and compatibility

This repository contains the editable merged resource pack. Interfaces mainly come from AE-Light-UI; quantum computer world textures and effects incorporate AE2LightMode, with selected newer item textures, models and compatibility fixes. This is not a complete backport of every newer resource. See the version-specific audit reports for differences.

## Build and verification

[![Documentation index](https://img.shields.io/badge/Docs-Index-236886?style=flat-square)](docs/README.md "Documentation index")
[![How the pack is checked](https://img.shields.io/badge/Docs-Integrity-236886?style=flat-square)](docs/project-integrity.md "How the pack is checked")
[![Issues and bug reports](https://img.shields.io/badge/GitHub-Issues-565f72?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/issues "Issues and bug reports")

Run `python package.py --check` to check the file inventory and SHA-256 provenance, resource paths, JSON/metadata (including duplicate keys), and PNG chunk checksums and compressed data without producing an archive. When deliberately editing resources, update `file-provenance.json` and the relevant source records as well.

Use `python package.py --output ../.tmp/pack-check.zip` for a verification build. Output inside `pack/` is rejected. Packaging writes a temporary ZIP and verifies it before replacing its destination; a failed build leaves the previous ZIP intact. Earlier release files remain available on GitHub Releases.

See the [2026-11-19 integrity review](docs/project-integrity.md) for model/include checks and their limits. Installed mods and Forge supply some referenced resources; standalone file validation cannot establish compatibility with every addon version.

See the [1.1.2 support audit](docs/1.1.2-完整核对.md) and [1.2.1 static report](docs/verification/1.2.1/validation.json). Compilation and static checks do not constitute in-game visual acceptance; each release documents its scope.

## Project layout and documentation

- `pack/`: editable resource pack, including credits and licenses.
- [pack/CREDITS.txt](pack/CREDITS.txt): canonical sources and change history; the old companion namespace became `ae2lightuicompat` in 1.0.3.
- `file-provenance.json`: per-file sources and SHA-256 hashes.
- `sources/`: source and change manifests, without complete third-party mod JARs.
- `docs/`: [documentation index](docs/README.md), release notes and reports. Machine-readable historical reports are grouped by version in `docs/verification/`.
- `package.py`: run `python package.py` with Python 3.9+ to create the ZIP in `dist/`; no third-party Python packages are needed.

Only `pack/` is included in the ZIP. `dist/`, logs and editor caches are local outputs and are not tracked. Keep the current release ZIP locally; older builds can be downloaded from GitHub Releases. The root `CREDITS.txt` points to the complete attribution bundled in the pack.

## License and credits

[![Redistribution · Under review](https://img.shields.io/badge/Redistribution-Under_review-966300?style=flat-square)](docs/许可核对.md "Redistribution · Under review")
[![Credits · Sources](https://img.shields.io/badge/Credits-Sources-236886?style=flat-square)](pack/CREDITS.txt "Credits · Sources")

The repository and its releases are public. Review of third-party redistribution permissions is still open, including the assets from AE2LightMode-1.20.1-V1.0.6. Public access alone does not establish permission to redistribute these assets. See the [source-by-source review](docs/许可核对.md).

The original licenses and credits apply to each asset. The companion mod’s MIT license covers its code only. This is an unofficial backport.
