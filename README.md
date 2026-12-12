<h1 align="center">Slate Digital Fresh Air - Harmonic Exciter Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat" alt="Version 2026"></p>

<p align="center"><i>Slate Digital Fresh Air - harmonic exciter, high-frequency detail, midrange clarity, parallel mix</i></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Digital Fresh Air on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🪟 Install Guide for Windows 10/11</h2>
​
<p align="center">
  <a href="https://joanfreitas81.github.io/slate-digital-fresh-air/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Slate Digital Fresh Air

Slate Digital Fresh Air is a harmonic exciter plugin from Slate Digital that adds high-frequency detail and midrange clarity to tracks and full mixes. It runs as a VST, VST3, and AAX plugin inside Windows DAWs and includes a parallel mix control for blending the processed signal.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Integrated graphics | DirectX 11 capable GPU |
| Storage | 200 MB free space | 500 MB free space |
| Host | VST3 or VST2 64-bit DAW | AAX-capable DAW (Pro Tools) |

## Recipes
​
### Recipe 1: Insert Fresh Air on a Vocal Bus

Lift presence on a stacked vocal without harshness.

1. Add Fresh Air to the vocal bus insert slot in your DAW and confirm the plugin loads in stereo.
2. Set the high-frequency dial to around 25 percent and the midrange dial near 15 percent.
3. Pull the Mix control back to about 40 percent so the dry vocal stays forward.
4. A/B against bypass and nudge the high-frequency dial in 5 percent steps.
​
**Gotcha:** Processing the bus rather than individual takes compounds the exciter across the stack, so keep the Mix control lower than you would on a single vocal.

### Recipe 2: Add Air to a Drum Overhead Pair

Open up cymbals and snare sizzle while keeping the kick out of the effect.

1. Insert Fresh Air on the overhead bus, not the full drum bus.
2. Raise the high-frequency dial to taste and leave the midrange dial near zero.
3. Set Mix to 30 percent and check that hi-hats do not turn brittle.
4. If the kick bleeds through, automate the Mix control down on kick-heavy sections.

**Gotcha:** Overheads carry a lot of transient energy, so a high-frequency setting that sounds good soloed can sound fizzy once the rest of the kit returns.

### Recipe 3: Rescue a Dull DI Bass

Restore attack and string definition on a flat direct bass track.

1. Insert Fresh Air on the bass channel and set the high-frequency dial low, around 10 percent.
2. Nudge the midrange dial to 30 percent to bring out pick and finger detail.
3. Keep Mix at 50 percent so the low fundamental stays untouched.
4. Compare against the raw DI and adjust midrange down if the tone gets nasal.

**Gotcha:** The exciter works on upper harmonics, so adding more high-frequency control will not fix a weak fundamental. Reach for EQ first below 100 Hz.

### Recipe 4: Parallel Brighten a Full Mix

Add top-end shimmer on the master bus without raising overall level.

1. Insert Fresh Air as the last plugin on the master bus and set both dials low, near 10 percent.
2. Set Mix to 20 percent and monitor at a consistent loudness against bypass.
3. Check the mix on headphones and on a small speaker to catch excess sibilance.
4. Automate Mix up by 5 percent on choruses if the master needs more lift.

**Gotcha:** Exciter output can raise peak levels, so revisit your limiter ceiling after dialing in the mix control.

### Recipe 5: Save a Custom Preset for a Track Type

Store your go-to Fresh Air settings so sessions start consistently.

1. Load Fresh Air and dial in your vocal or drum settings.
2. Click the preset menu in the plugin header and choose Save As.
3. Name the preset by source type, such as Vox Lead or Drum OH, and save to the user preset folder.
4. Recall the preset from the same menu in future sessions and adjust only the Mix control.

**Gotcha:** User presets are stored per plugin version, so back up the preset folder before a major plugin update.

### Recipe 6: Set Up a Send-Based Exciter Return

Blend Fresh Air across several tracks from one shared instance.

1. Create a stereo auxiliary track and insert Fresh Air on it.
2. Set the plugin Mix control to 100 percent since the return level now controls blend.
3. Route sends from vocals, guitars, and keys to the auxiliary and set each send level individually.
4. Ride the return fader to taste and mute the aux to A/B the overall effect.

**Gotcha:** Shared returns apply the same exciter curve to every source, so a setting tuned for vocals may over-brighten acoustic guitars.

## FAQ

### Can Fresh Air run as an AAX plugin in Pro Tools on Windows?

Yes, the Windows installer includes an AAX build alongside VST2 and VST3, so Pro Tools users can load it on inserts and aux tracks without a wrapper.

### Does the Mix control affect CPU load?

No. The plugin processes the full signal regardless of the Mix setting, so lowering the blend reduces effect amount but not processor usage.

### Why does Fresh Air sound different after I reinstall my DAW?

Your DAW may rescan plugins into a new folder path. Confirm the VST3 file sits in the standard Common Files VST3 directory so the host finds the current version.

### Can I use Fresh Air on a mono track?

Yes. Load the mono instance on mono channels and the stereo instance on stereo channels. Using a stereo instance on a mono track can cause phase or level differences.

## Notes

Slate Digital Fresh Air is a trademark of Slate Digital. Windows is a trademark of Microsoft Corporation. Plugin formats, preset locations, and installer behavior are set by the vendor and may change between releases.

<!-- m:554b506ad8 -->
