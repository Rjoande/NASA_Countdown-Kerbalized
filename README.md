![NASA Countdown Kerbalized](https://rjoande.github.io/headers/nasa-countdown.jpg)

[![Version](https://img.shields.io/github/v/release/Rjoande/NASA_Countdown-Kerbalized?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/NASA_Countdown-Kerbalized/releases)

# Kerbalized Launch Audio Packs for NASA CountDown

This project provides a collection of **kerbalized launch audio packs** for *Kerbal Space Program*, designed for use with the **[NASA CountDown (NCD)](https://github.com/linuxgurugamer/LaunchCountdownEx)** mod.

All audio sequences are derived from **real launch recordings**, reworked to fit the Kerbal universe while preserving the structure, pacing, and atmosphere of actual mission countdowns.

What changed in each release is in the [changelog](CHANGELOG.md); what is planned next is in the [roadmap](ROADMAP.md).

## Features

* 28 packs covering launch providers and programs from 1961 to today (see [Included packs](#included-packs))

* Each pack includes a complete set of audio events:

  * `LiftOff`
  * `Hold`
  * `Aborted`
  * `TowerCleared` *(currently unused by NCD, included for completeness)*

* Standardized timing:

  * All countdowns begin at **T-60 seconds**
  * Enables easier **manual synchronization** with autopilot tools such as *MechJeb*

* Consistent structure across all packs for easy swapping and customization

## Included packs

Packs whose folder name matches an NCD one replace it; the others are added alongside.

| Program | Pack folders |
|---|---|
| Mercury | `Mercury3`, `MercuryAtlas6`, `MercuryAtlas7`, `MercuryAtlas9` |
| Gemini | `Gemini3`, `Gemini8` |
| Apollo | `Apollo08`, `Apollo10`, `Apollo11`, `Apollo12`, `Apollo13`, `Apollo16` |
| Skylab | `Skylab` |
| Space Shuttle | `STS-001`, `STS-003`, `STS-135` |
| Artemis | `Artemis1` |
| Soyuz, Proton | `Soyuz`, `Proton` |
| Ariane | `Ariane5`, `Ariane6` |
| Delta, Atlas | `Delta-II`, `Delta-IV`, `AtlasV` |
| JAXA | `H2`, `H3` |
| SpaceX | `Falcon9`, `Starship` *(includes ambient crowd reactions, e.g. Starbase celebrations)* |

## Requirements

* *Kerbal Space Program* 1.12.x (made on 1.12.5)
* **[NASA CountDown (NCD)](https://github.com/linuxgurugamer/LaunchCountdownEx)** (tested with 1.3.13.1)

## Installation

1. Navigate to:

   ```
   GameData/NASA_CountDown/Sounds
   ```

2. Delete any existing folders that share the same name as the ones you want to install.

3. Copy the desired audio pack folders into the directory above.

4. Launch the game.

### Restore Default Sounds

To revert to the original audio:

* Perform a **clean reinstall** of the NASA CountDown mod.

## Compatibility & Dependency Notes

* Fully compatible with:

  * **[NASA CountDown (NCD)](https://github.com/linuxgurugamer/LaunchCountdownEx)**, which is therefore a dependency

* Partial / experimental compatibility:

  * Athlonic's **[Launch CountDown (LCD)](https://spacedock.info/mod/791/LCD%20-%20Launch%20CountDown)**

    * This mod appears to use **hard-coded sequence selections**
    * Some folder names differ from NCD
    * Manual adjustments or renaming may be required

A dedicated compatibility version for LCD may be released in the future.

## Design Notes

These packs aim to balance:

* **Authenticity** (real launch cadence and phrasing)
* **Consistency** (uniform timing and structure)
* **Immersion** within the Kerbal universe

The result is a set of audio sequences that feel grounded in real aerospace operations while remaining fully compatible with gameplay constraints.

## Known Limitations

* `TowerCleared` is included but seems not currently triggered by NCD
* Synchronization with launches is **manual** (no direct integration with flight state or autopilot timing)
* Audio playback follows in-game time; under low performance (physics slowdown), it may become choppy or discontinuous
  * Clips are edited to center key phrases where possible, but this cannot always be guaranteed
  * This is a limitation of NCD/LCD design and overall game performance, not of the audio packs themselves
  * [FPS Throttle](https://github.com/Rjoande/FPS-Throttle) can help: it lightens the game's load while the frame rate is low, which reduces the slowdown with heavy craft on the pad

## Feedback

If you notice timing inconsistencies, missing cues, or have suggestions for additional launch systems, feel free to share feedback.

## License & Source Recordings

The author's own work (editing, processing and arrangement of the audio, pack structure, documentation) is licensed under **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**. See [LICENSE](LICENSE).

The packs are derived from recordings of public launch broadcasts, which are **not** covered by that license:

* NASA recordings are generally not subject to copyright in the United States; their use does not imply endorsement by NASA
* All other recordings remain the property of their respective rights holders; no ownership is claimed

| Pack | Source video (YouTube channel) | Rights holder of the recording |
|---|---|---|
| `Mercury3` | [lunarmodule5](https://www.youtube.com/watch?v=x7FIrUWDZto) | NASA |
| `MercuryAtlas6` | [Retro Space HD](https://www.youtube.com/watch?v=FQV9ittE5QA) | NASA |
| `MercuryAtlas7` | [Retro Space HD](https://www.youtube.com/watch?v=jnU12tFtM9Q) | NASA |
| `MercuryAtlas9` | [Manned Space](https://www.youtube.com/watch?v=Fg_lNclsBDg) | NASA |
| `Gemini3` | [Retro Space HD](https://www.youtube.com/watch?v=K4XIdz0WXxI) | NASA |
| `Gemini8` | [Retro Space HD](https://www.youtube.com/watch?v=Qqw-_-tfthg) | NASA |
| `Apollo08` | [lunarmodule5](https://www.youtube.com/watch?v=fWJDVLHslds) | NASA |
| `Apollo10` | [lunarmodule5](https://www.youtube.com/watch?v=a4CASyHrEHc) | NASA |
| `Apollo11` | [lunarmodule5](https://www.youtube.com/watch?v=TmHABUfjYPI) | NASA |
| `Apollo12` | [lunarmodule5](https://www.youtube.com/watch?v=sjSuzpFsAMk) | NASA |
| `Apollo13` | [lunarmodule5](https://www.youtube.com/watch?v=7C3NAj4jCb0) | NASA |
| `Apollo16` | [lunarmodule5](https://www.youtube.com/watch?v=_PEGi3k6yNQ) | NASA |
| `Skylab` | [RogerRollDiscovery NASA](https://www.youtube.com/watch?v=NsW86kNLu1k) | NASA (to be confirmed) |
| `STS-001` | [lunarmodule5](https://www.youtube.com/watch?v=yf0Z3A2puN8) | NASA |
| `STS-003` | [lunarmodule5](https://www.youtube.com/watch?v=5aOUJudV3QY) | NASA |
| `STS-135` | [lunarmodule5](https://www.youtube.com/watch?v=5iY1iXR-aII) | NASA |
| `Artemis1` | [NASA](https://www.youtube.com/watch?v=CMLD0Lp0JBg) | NASA |
| `Soyuz` | [APT](https://www.youtube.com/watch?v=2ou_zYxfvts) | Roscosmos / NASA (to be confirmed) |
| `Proton` | [SciNews](https://www.youtube.com/watch?v=cjHh4kMMtyM) | International Launch Services / Roscosmos \* |
| `Ariane5` | [European Space Agency, ESA](https://www.youtube.com/watch?v=UaYZieeCX68) | ESA \* |
| `Ariane6` | [European Space Agency, ESA](https://www.youtube.com/watch?v=uCf-mN7ABWk) | ESA \* |
| `Delta-II` | [Retro Space HD](https://www.youtube.com/watch?v=5RXX0-oFIbA) | NASA (to be confirmed) |
| `Delta-IV` | [VideoFromSpace](https://www.youtube.com/watch?v=OgSdkzAYkFs) | United Launch Alliance \* |
| `AtlasV` | [VideoFromSpace](https://www.youtube.com/watch?v=I4GH5SSVMww) | United Launch Alliance \* |
| `H2` | [JAXA](https://www.youtube.com/watch?v=Po-BSAoDrJs) | MHI / JAXA \* |
| `H3` | [ANNnewsCH](https://www.youtube.com/watch?v=iKxYAKfbjYM) | TV Asahi (ANN) \* |
| `Falcon9` | [SpaceX](https://www.youtube.com/watch?v=xY96v0OIcK4) | SpaceX \* |
| `Starship` | [SpaceX](https://www.youtube.com/watch?v=-1wcilQ58hI) | SpaceX \* |

\* Permission requested in December 2026. If it is refused, the pack will be removed or rebuilt from another source.

If you hold the rights to a source recording and object to its use, please open an issue and the pack will be removed.

Kerbal Space Program, the Kerbals and all related characters, names, marks and settings belong to their respective owners. They appear here as fan content and are not covered by this license. This project is not affiliated with or endorsed by the owners of Kerbal Space Program.
