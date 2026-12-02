# RingPad

<p align="center">
  <img src="port/apple/ios/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="RingPad icon: a gold ring over sky and sea">
</p>

<p align="center">
  <a href="https://github.com/chrissotraidis/ringpad/releases/latest"><img alt="Release 0.1.2" src="https://img.shields.io/badge/release-0.1.2-FFD60A"></a>
  <img alt="iOS and iPadOS 16 or later" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="Vulkan through MoltenVK on Metal" src="https://img.shields.io/badge/renderer-Vulkan%20%E2%86%92%20Metal-5E5CE6">
  <img alt="SH-4 static recompilation" src="https://img.shields.io/badge/SH--4-static%20recompilation-FF9F0A">
  <img alt="No JIT required" src="https://img.shields.io/badge/JIT-not%20required-30D158">
  <img alt="Experimental preview" src="https://img.shields.io/badge/status-experimental%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build RingPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Sonic Adventure on iPhone and iPad, running statically recompiled Dreamcast code natively.**
RingPad brings Dreamcast touch controls, controllers, save states and the
original Dreamcast look to Sonic Adventure, built from your own Dreamcast disc.
It needs no JIT, no BIOS file and no streaming.

RingPad translates Sonic Adventure's SH-4 machine code into C++ on your Mac and
compiles it into a native ARM64 app.
[Flycast](https://github.com/flyinghead/flycast) supplies the Dreamcast's
graphics, sound, disc and controller hardware, rendering through
[MoltenVK](https://github.com/KhronosGroup/MoltenVK) on Metal. RingPad adds the
iPhone and iPad app around it: touch controls, controller support, menus,
saves and disc import.

> [!IMPORTANT]
> **Bring your own disc.** RingPad needs your own **Sonic Adventure PAL v1.003
> (MK-5100050)** as a three-track GDI. No game data, translated code or
> prebuilt app is distributed. Every player builds their own copy.
> RingPad is unofficial and is not affiliated with or endorsed by SEGA.

> [!NOTE]
> **AI disclosure:** RingPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. There is no audited percentage of
> AI-generated code. Build, test and device records describe what was checked.
> This disclosure concerns RingPad's workflow, not the authorship of its
> upstream projects.

## Get RingPad

RingPad is free. On an Apple Silicon Mac, [PadMint](https://github.com/chrissotraidis/padmint)
builds it from your disc in about eight minutes. You then install the IPA on
your iPhone or iPad.

You need an **Apple Silicon Mac** with full **Xcode** and its iOS platform,
**CMake 3.24 or newer** (`brew install cmake`) and about **6 GB** free for the build, an
iPhone or iPad on **iOS / iPadOS 16 or newer**, AltStore Classic, SideStore,
Sideloadly or Xcode to install a personal IPA, and your own
[supported disc](#supported-disc).

<a id="with-padmint"></a>
1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. In the page that opens, choose **RingPad**, pick your `.gdi` file (its three
   tracks must be in the same folder) and click **Make my copy**.
3. Install the IPA from your Downloads folder with your signing tool.
4. Copy the whole GDI folder to Files on the device. Open RingPad, tap
   **Import Game** and choose that folder. RingPad checks every track, then
   starts the game.

<a id="by-hand"></a>
To build without PadMint, `scripts/build-personal.py` in this repository makes the same
unsigned IPA from your disc ([build your app](docs/INSTALL.md#build-your-app)).
The [install guide](docs/INSTALL.md) covers Xcode setup, troubleshooting and
updates. The IPA contains code translated from your disc. Keep it for yourself.

**Updating:** export your save with **••• → Game Files → Export VMU Save…**,
then install the new build over the old app with the same signing setup. Your
disc, saves and settings stay. Deleting RingPad deletes them.

## Current status

**RingPad 0.1.2 is an experimental preview.** It fixes playing on a TV or
monitor connected to an iPad, where the game now comes up the right way up and
fills the screen. That was tested on an iPad Pro connected to a 1280×720 TV
with a controller in November 2026 ([release notes](https://github.com/chrissotraidis/ringpad/releases/latest)).

On a 12.9-inch iPad Pro (M2), recorded runs reach the Chaos 0 fight, Emerald
Coast and Windy Valley at full speed, with 99.9% or more of the game's
instructions running as recompiled code. A full playthrough, audio quality,
save and reload, iPhone hardware, other iPads and Bluetooth controllers still
need a recorded pass. See [known issues](docs/KNOWN-ISSUES.md) and the
[status record](docs/STATUS.md).

## Frequently asked questions

<details>
<summary><strong>Is this an emulator or a decompilation?</strong></summary>

Neither, exactly. RingPad is a static recompilation of the supported disc's
machine code: the game's own CPU instructions become native ARM64. Flycast
emulates the rest of the Dreamcast (graphics, sound, disc, controllers), and
its interpreter runs any code the translator missed. Every Flycast JIT is
compiled out, so everything runs on the device without a JIT or a connection
to your Mac. There is no source decompilation.
</details>

<a id="supported-disc"></a>
<details>
<summary><strong>Which disc do I need?</strong></summary>

| | |
|---|---|
| Game | **Sonic Adventure PAL v1.003 (1999)**, product **MK-5100050** |
| Files | `.gdi` with `track01.bin`, `track02.raw` and `track03.bin` in the same folder, about 1.23 GB |
| Check | Every track is SHA-256 checked against [`config/game-identity.json`](config/game-identity.json) |
| Not supported | Other regions and revisions, Sonic Adventure DX, CDI and CHD images |
</details>

<details>
<summary><strong>Where is the IPA download?</strong></summary>

There isn't one. The app contains code translated from the game, so each
player builds their own from their own disc.
</details>

<details>
<summary><strong>What's in the app?</strong></summary>

| | |
|---|---|
| **Touch controls** | Floating or fixed analog stick, eight-way D-pad, A/B/X/Y with slide chords, independent analog L/R and Start. Move, resize and fade them. |
| **Controllers** | Xbox, PlayStation and MFi controllers, with face-button remapping. Touch controls hide when one connects. |
| **Graphics** | **Dreamcast Original** (480p, original textures) by default, up to 4× resolution and xBRZ texture upscaling, and widescreen on iPhone. |
| **Saves** | In-game VMU saves, three save-state slots with thumbnails, VMU import and export. |
| **Extras** | Max Rings, Infinite Lives and Unlock All Characters. See [cheats](docs/CHEATS.md). |
</details>

<details>
<summary><strong>How do the controls and the ••• menu work?</strong></summary>

| Dreamcast | Touch | Controller |
|---|---|---|
| Analog stick | Floating stick, lower left (fixed mode in settings) | Left thumbstick |
| D-pad | Eight-way cross | D-pad |
| A / B / X / Y | Diamond: A bottom, B right, X left, Y top | Face buttons, remappable |
| L / R | Analog sliders | Analog triggers |
| Start | Start pill | Menu button |
| RingPad menu | **•••** | **•••** on screen |

**••• → Controls** changes opacity, size and stick travel, moves the controls
and opens controller mapping. **•••** never sends Start to the game.

| Menu | What it does |
|---|---|
| **Save State / Load State** | Three slots with thumbnails and dates |
| **Graphics** | Dreamcast Original, resolution (480p to 1920p), xBRZ upscaling, widescreen (iPhone), Show FPS |
| **Sound** | Full, half or off |
| **Cheats** | Max Rings, Infinite Lives, Unlock All Characters |
| **Game Files** | Import a game, export or import VMU saves |
| **Help** | Share Diagnostic Log…, About This Build |

If a stage slows down, try **Dreamcast Original** first. Details are in the
[input contract](docs/INPUT.md) and [DCPad](port/dcpad/README.md).
</details>

<details>
<summary><strong>Can I build on Windows or play on a Mac?</strong></summary>

Not yet. The build needs an Apple Silicon Mac with Xcode. The Mac build in
this repository is a development tool for maintainers.
</details>

<details>
<summary><strong>Sonic's face sometimes shows polygons over his eyes. Is that RingPad?</strong></summary>

It comes from Flycast's transparency sorting
([flycast#1443](https://github.com/flyinghead/flycast/issues/1443)) and the
recompiled code plays no part in it. See [known issues](docs/KNOWN-ISSUES.md#sonics-face-head-polygons-over-the-eyes).
</details>

<a id="help-and-community"></a>
## Report a problem

**••• → Help → Share Diagnostic Log…** exports recent app and runtime events,
and **About This Build** shows the version and commit. Then
[open an issue](https://github.com/chrissotraidis/ringpad/issues) with your
device, OS version, graphics settings and steps to reproduce. Report security
issues as described in [Security](SECURITY.md).

Never attach game files, generated code, IPAs, saves or signing material.

<a id="for-developers"></a>
## Build and contribute

Development uses an Apple Silicon Mac with full Xcode, CMake, Git and Python 3.
Before a pull request, run:

```sh
scripts/run-host-tests.sh
scripts/check-repo-safety.sh
```

[Building](docs/BUILDING.md) · [Repository map](docs/BUILDING.md#repository-map) ·
[Status](docs/STATUS.md) · [Follow-ups](docs/FOLLOW-UPS.md) ·
[PadMint recipe](padmint.json)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for RingPad and its sibling projects, such as KartPad, BlueWake and
SunPad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/ringpad/issues)
with your device, its OS version and the steps that led to it.

<a id="credits-and-legal"></a>
## License

RingPad's source is licensed under the [GNU GPL, version 3](LICENSE). This
grants no rights to SEGA's game data or to code translated from it (see
[rights and distribution boundaries](docs/RIGHTS-STATUS.md)).

Built on [Flycast](https://github.com/flyinghead/flycast) (Dreamcast hardware,
high-level BIOS and SH-4 interpreter) and
[MoltenVK](https://github.com/KhronosGroup/MoltenVK) (Vulkan on Metal). Touch
input and menu mechanisms are adapted from
[SunPad](https://github.com/chrissotraidis/sunpad). Versions are pinned in
[`dependencies.lock.json`](dependencies.lock.json), and attributions are in
[third-party notices](THIRD_PARTY_NOTICES.md).

## Legal

RingPad is an unofficial project and is not affiliated with or endorsed by
SEGA. Sonic Adventure, Sonic the Hedgehog and Dreamcast belong to SEGA. The app
icon is original artwork with no character, logo or game imagery.
