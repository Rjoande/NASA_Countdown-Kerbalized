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

Folder names match the ones used by NCD, so each pack replaces the corresponding NCD sequence.

| Program | Pack folders |
|---|---|
| Mercury | `Mercury3`, `MercuryAtlas6`, `MercuryAtlas7`, `MercuryAtlas9` |
| Gemini | `Gemini3`, `Gemini8` |
| Apollo | `Apollo08`, `Apollo10`, `Apollo11`, `Apollo12`, `Apollo13`, `Apollo16` |
| Skylab | `Skylab` |
| Space Shuttle | `STS-001`, `STS-002`, `STS-135` |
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

The packs are derived from recordings of public launch broadcasts, which are not covered by that license:

* NASA recordings are in the public domain; their use does not imply endorsement by NASA
* All other recordings remain the property of their respective rights holders; no ownership is claimed

If you hold the rights to a source recording and object to its use, please open an issue and the pack will be removed.
