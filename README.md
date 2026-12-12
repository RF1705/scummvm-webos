# ScummVM for LG webOS TV

[![Release](https://img.shields.io/github/v/release/RF1705/scummvm-webos?label=webOS%20release)](https://github.com/RF1705/scummvm-webos/releases/latest)
[![Build](https://img.shields.io/github/actions/workflow/status/RF1705/scummvm-webos/build.yml?branch=main&label=build)](https://github.com/RF1705/scummvm-webos/actions/workflows/build.yml)
[![Downloads](https://img.shields.io/github/downloads/RF1705/scummvm-webos/total?label=downloads)](https://github.com/RF1705/scummvm-webos/releases)
[![License](https://img.shields.io/github/license/RF1705/scummvm-webos)](LICENSE)
![Platform](https://img.shields.io/badge/platform-LG%20webOS-8B1C23)

![ScummVM running on LG webOS](docs/screenshots/scummvm-main.png)

![The Curse of Monkey Island running on LG webOS](docs/screenshots/monkey-island.png)

![Thimbleweed Park running on LG webOS](docs/screenshots/thimbleweed-park.png)

![ScummVM settings on LG webOS](docs/screenshots/scummvm-settings.png)

Reproducible, storage-conscious ScummVM packages for LG webOS TVs in Developer
Mode. Root access is not required for ScummVM itself.
The repository does not contain ScummVM itself or any game data. CI checks out
an official ScummVM release, cross-compiles it with the webOSbrew NDK, and
produces an installable ARM `.ipk`.

## What's new in webOS 1.5.0

[Download webOS 1.5.0](https://github.com/RF1705/scummvm-webos/releases/tag/scummvm_2026.4.0_webos_1.5.0) · [Magic Remote controls](#magic-remote-controls)

Press **Red** during gameplay to open ScummVM’s Global Main Menu. This gives
you a way to save, load or return to the launcher even when a game uses Back
for its own controls. Available actions depend on the game. You can remap
the colour and channel buttons in the ScummVM keymapper.

- **More games:** The webOS build now includes Adventure Game Studio (AGS),
  SCI32 for later Sierra adventures, and support for *Sanitarium*, *Sołtys*,
  *I Have No Mouth, and I Must Scream* and *Little Big Adventure*.
- **Bundled support files:** The IPK includes files such as `sky.cpt`,
  `kyra.dat` and `queen.tbl` for the enabled engines. You still need your
  own game files.
- **Build improvements:** Added GIF decoding, optional incremental local
  builds and an IPK size comparison in GitHub Actions.

Thanks to [WhyNott](https://github.com/WhyNott/scummvm-webos) for the remote,
engine and build changes and [mjroro](https://github.com/mjroro/scummvm-webos)
for SCI32 support and package checks.

## What's new in webOS 1.4.1

Added Humongous Entertainment (HE71+) support for games including *Pajama Sam*,
*Putt-Putt*, *Freddi Fish* and *Spy Fox*. Thanks to
[SloppyPuppy](https://github.com/RF1705/scummvm-webos/pull/14).

## What's new in webOS 1.4.0

- Updated to [ScummVM 2026.4.0](https://github.com/scummvm/scummvm/releases/tag/v2026.4.0).
- Upstream audio mixing and sample-rate conversion optimizations, including the switch to Nuked-OPL3-fast.
- Updated MADS engine configuration, retaining support for the consolidated engine.
- Noticeably faster Thimbleweed Park startup observed during real-TV testing (not benchmarked).
- Existing webOS startup, Magic Remote, Back button, subtitle options and suspend/resume improvements retained.

## Current target

- LG webOS TV 1.x and 6.x (webOS 1 startup fixes merged in PR #11)
- 32-bit ARMv7 (`arm`)
- native SDL2 application
- package ID: `org.scummvm.scummvm`
- webOS package version: `1.5.0` (independent of upstream ScummVM)
- ScummVM core: `v2026.4.0`
- published packages: [GitHub Releases](https://github.com/RF1705/scummvm-webos/releases/latest)
- OpenGL ES 2 renderer enabled

The application can be installed and used through LG Developer Mode. Root is
only needed for separate system-level tools such as bind-mounting network
storage into an application jail; it is not a requirement of this package.

The small patches in `patches/` handle the webOS ARM target, ignore native
webOS launch metadata, and translate SDL application lifecycle events into a
clean ScummVM suspend/resume sequence. They do not add a custom ScummVM
backend.

### Included engines

The ARMv7 package includes the following engines and subengines.

- **SCUMM** includes v7/v8 and HE71+ games.
- **SCI** includes SCI32, **SAGA** includes IHNM and **Mohawk** includes Myst and Riven.
- **Other engines** include `agi`, `agos`, `ags`, `asylum`, `bladerunner`, `cge`,
  `cine`, `cruise`, `director`, `drascula`, `dreamweb`, `gob`, `groovie`, `hugo`,
  `kyra`, `lure`, `made`, `mads`, `parallaction`, `queen`, `sky`, `sword1`,
  `sword2`, `teenagent`, `tinsel`, `tony`, `toon`, `touche`, `tucker`, `twine`,
  `twp` and `zvision`.

The codec profile builds and statically links the following libraries for the
webOS ARM soft-float ABI:

- Ogg and Vorbis for OGG-compressed audio;
- libmad for MP3-compressed audio;
- FLAC for lossless compressed audio;
- libmpeg2 for MPEG-1 and MPEG-2 video;
- libtheoradec for Theora video
- giflib for GIF decoding

Static linking keeps the package self-contained and avoids depending on codec
libraries installed by a particular TV firmware. VP8/VP9 through libvpx and
AAC through libfaad remain disabled for now.

## Graphics

The webOS build now includes OpenGL ES 2 support. This enables hardware-
accelerated rendering for engines that require OpenGL, including
Thimbleweed Park.

## Validation status

The [1.5.0 release workflow](https://github.com/RF1705/scummvm-webos/actions/runs/48997458697) passed the ARMv7 build and package checks. The hardware results below refer to earlier versions.

ScummVM 2026.4.0 / webOS 1.4.0 passed the ARMv7 CI build and real-TV smoke tests
for The Curse of Monkey Island, Thimbleweed Park, Magic Remote, subtitle options,
Back and suspend/resume. Earlier builds were also tested on an LG OLED65B19LA
running webOS 6.5.3. The table distinguishes current and earlier validation:

| Function | Validation |
| --- | --- |
| Native application startup | Tested with 1.4.0 |
| The Curse of Monkey Island (SCUMM v8) | Tested with 1.4.0 |
| Magic Remote | Tested with 1.4.0 |
| Back button | Tested with 1.4.0 |
| Magic Remote colour and channel keys | Tested with earlier builds |
| Thimbleweed Park | Tested with 1.4.0; noticeably faster startup |
| Thimbleweed Park subtitle options | Tested with 1.4.0 |
| Thimbleweed Park audio options | Tested with earlier builds |
| OpenGL ES 2 renderer | Thimbleweed Park tested with 1.4.0 |
| OGG/Vorbis CD audio | Tested with Monkey Island on earlier builds |
| FLAC decoding | Tested with earlier builds |
| MT-32 emulator | Tested with Sam & Max and MT-32 ROM files on earlier builds |
| MP3/libmad | Real sample decoded by the ARM target library in CI/QEMU |
| MPEG-2/libmpeg2 | Real video frame decoded by the ARM target library in CI/QEMU |
| Theora/libtheoradec | Real video frame decoded by the ARM target library in CI/QEMU |
| Suspend/resume | Tested with 1.4.0 |
| webOS 1 startup | Compatibility fixes retained; 1.4.0 hardware retest pending |
| Gamepads | Not yet validated |

The CI checks `USE_MT32EMU`, all enabled codec defines, and the presence of the
static target libraries. It additionally creates fresh MP3, MPEG-2 and Theora
samples, cross-compiles a decoder smoke test against those exact ARM
libraries, and runs it under QEMU. This verifies actual decoding rather than
only checking configure output. Full playback through individual ScummVM game
engines should still be tested on hardware as suitable games become available.

## Suspend and resume

When webOS moves the application to the background, the SDL lifecycle patch:

- flushes the ScummVM configuration to disk;
- pauses SDL audio;
- emits a focus-lost event and allows the screen saver.

When the application returns, it resumes audio, refreshes the video surface,
and emits a focus-gained event. A webOS termination event also flushes the
configuration before requesting a clean exit.

The webOS build also restores the SDL mouse state when required. This ensures
that games such as Thimbleweed Park immediately use the LG Magic Remote after
startup without requiring additional user interaction.

## Build in GitHub Actions

1. Open **Actions → Build webOS IPK → Run workflow**.
2. Keep the default ScummVM ref or enter another official tag.
3. Download the resulting `scummvm-webos-…` artifact.

Every push to `main` also starts a validation build. Pushing a release tag that
matches `scummvm_*_webos_*` builds the IPK from scratch, verifies its runtime
data and shared libraries, generates the Homebrew Channel manifest, and
publishes all three files as GitHub Release assets.

The workflow uses:

- the official [ScummVM repository](https://github.com/scummvm/scummvm);
- the [webOSbrew native toolchain](https://github.com/webosbrew/native-toolchain);
- the webOSbrew SDL2 compatibility build;
- pinned upstream codec source releases;
- FFmpeg-generated smoke-test media and QEMU target execution;
- `ares-package` from the webOSbrew Rust CLI.

No SDK, compiler binary, codec binary, test media, or game data is committed to
this repository.

## Install

Download the latest published `.ipk` from the
[GitHub releases page](https://github.com/RF1705/scummvm-webos/releases/latest)
and install it using webOS Dev Manager, `ares-install`, or the Homebrew Channel's
manual package installation. LG Developer Mode is sufficient.

For webOS 1.5.0, select `org.scummvm.scummvm_1.5.0_arm.ipk`.

The package is a native homebrew application and is not intended for the LG
Content Store.

## Game launcher generator

Create individual webOS launcher apps for configured ScummVM games with the
[ScummVM webOS game launcher generator](https://rf1705.github.io/scummvm-webos/).
The generated launcher starts the central `org.scummvm.scummvm` installation
with the selected ScummVM target. The target must already exist in the shared
ScummVM configuration.

## Game data

The package contains no games. Store legally obtained game data on a location
that is already visible to the application, for example supported USB storage
or a small local test directory.

Savegames and configuration are small and can remain in the application's
internal home directory.

A separate rooted network-storage helper may expose SMB or NFS mounts to the
application jail. That helper's root requirement does not apply to ScummVM or
to local and USB game data.

Thimbleweed Park is fully supported by the Adventure Plus profile. The game can
be started directly from its original data files without any modification.

## Local build

CI is the supported build environment. For local builds, install the
webOSbrew NDK, the autotools build dependencies, FFmpeg, QEMU user-mode
emulation, `patchelf` and `ares-package`. Source the NDK's `environment-setup`,
then run:

```sh
export CODEC_PREFIX=/tmp/scummvm-webos-codecs

CODEC_SOURCE_DIR=/tmp/scummvm-webos-codec-sources \
  bash scripts/build-codecs.sh

CODEC_PREFIX="$CODEC_PREFIX" \
  bash tests/test-codecs.sh

export SCUMMVM_SOURCE_DIR=/path/to/scummvm
export WEBOS_PACKAGE_VERSION=1.5.0
bash scripts/build-webos.sh

bash scripts/package-webos.sh
```

Use `INCREMENTAL=1 bash scripts/build-webos.sh` for repeated local builds.
The script reuses the configuration only when its saved inputs match. Changing
the engine list, configure options or codec archives triggers a clean build.
Run without `INCREMENTAL` after replacing the SDK or switching source trees.
Local builds default to `build/scummvm-webos`. Keep `CODEC_PREFIX` outside
`BUILD_DIR` and use the same `BUILD_DIR` for compilation and packaging.

The codec build directory can be reused until the toolchain or
`scripts/build-codecs.sh` changes.

## Homebrew Channel publication

The webOS package version is independent of the ScummVM core version. The 1.5.0 IPK, `appinfo.json` and Homebrew manifest use `1.5.0` with ScummVM `v2026.4.0`.

Older published packages used `2026.3.0` as the app version; existing installations may require uninstall/reinstall instead of an in-place upgrade because the independent port version is numerically lower. Keep the same app ID and back up settings/savegames before reinstalling.

The official store listing is staged in [homebrew/org.scummvm.scummvm.yml](homebrew/org.scummvm.scummvm.yml).
The ScummVM 2026.4.0 update was merged in [PR #10](https://github.com/RF1705/scummvm-webos/pull/10) after CI and real-TV smoke tests. The release tag `scummvm_2026.4.0_webos_1.5.0` triggers the automated IPK, checksum and manifest publication.

1. Verify the published version, package integrity, and artifact links after the release workflow completes.
2. Submit `homebrew/org.scummvm.scummvm.yml` as `packages/org.scummvm.scummvm.yml` in [webosbrew/apps-repo](https://github.com/webosbrew/apps-repo). Disclose AI-assisted contributions as required by its rules, and include a real-device screenshot when available.
3. The listing points to `releases/latest/download/org.scummvm.scummvm.manifest.json`, so future releases can be discovered without changing the catalog YAML.

The app is not bundled with game files. The upstream engine is GPL-3.0-or-later; the packaging code is MIT-licensed.

## Project status

Earlier versions have been validated on real LG webOS hardware.

The current build supports OpenGL ES 2 rendering, the LG Magic Remote,
suspend/resume handling, OGG/Vorbis, FLAC, MP3, MPEG-2, Theora and MT-32
emulation. Thimbleweed Park has been successfully tested on a real TV,
including subtitle/audio settings, Magic Remote support and native gameplay.

### Magic Remote controls

| Button | ScummVM key | Default action |
| --- | --- | --- |
| Red | F13 | Global Main Menu (Ctrl+F5) |
| Green, Yellow, Blue | F14, F15, F16 | Remappable |
| Channel Up, Channel Down | F17, F18 | Remappable |
| Back | Escape | Game-specific or launcher exit confirmation |

Existing custom mappings may override the defaults. Menu actions such as saving
and loading depend on the running game.

Further validation across additional TV models and games is still encouraged.

## Additional webOS-specific improvements

- OpenGL ES 2 renderer support
- native application lifecycle integration
- Magic Remote compatibility improvements
- assignable coloured remote buttons
- assignable Channel Up/Down keys
- Thimbleweed Park subtitle/audio options exposed through the standard ScummVM GUI

## Legal

The build and packaging code in this repository is MIT-licensed. The fetched
ScummVM source and the resulting ScummVM binary remain GPL-3.0-or-later.
Third-party codec libraries retain their respective upstream licenses. Game
data and MT-32 ROM images are not included. Use legally obtained files.
