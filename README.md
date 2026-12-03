<h1 align="center">Softube Model 72 - Analog Synth Emulation Plugin on Windows 10/11</h1>

<p align="center"><i>Softube Model 72 is a software recreation of a classic six-voice analog synthesizer, packaged as a VST, VST3, and AAX plugin for Windows. It is built for producers, sound designers, and keyboard players who want the weight and movement of a vintage ladder-filter instrument inside their DAW without maintaining hardware.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-06b6d4?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Softube Model 72 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://dorisaydin1993.github.io/softube-model-72/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Softube Model 72

Softube Model 72 is a virtual analog synthesizer plugin developed by Softube, a Swedish company known for circuit-modelled audio tools. What separates it from general-purpose soft synths is its focus on one specific vintage architecture: a six-voice polyphonic engine paired with a modelled ladder filter, so every note carries the gentle saturation and resonance behavior that hardware enthusiasts associate with the original instrument rather than a clean digital approximation.

The plugin was built for people working inside a digital audio workstation on Windows, where it loads as a standard instrument track and responds to MIDI keyboards and controllers. It sits alongside a user's other virtual instruments and effects, saving patches as presets and recalling them with the project. MIDI CC mapping lets hardware knobs and faders drive the on-screen controls, which matters when a producer wants to tweak the filter while playing rather than reaching for the mouse.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| Display | 1280 x 800 | 1920 x 1080 |
| Storage | 500 MB free for plugin files | 1 GB free on an SSD |
| Host | VST3, VST2, or AAX compatible DAW | 64-bit DAW with MIDI input configured |

## What It Does

* Generates six-voice polyphonic tones from a modelled analog oscillator and filter chain.
* Shapes harmonics through a ladder filter with resonance that responds to playing dynamics.
* Maps MIDI continuous controller messages to panel knobs so external hardware can adjust parameters.
* Stores and recalls full patches as presets inside the plugin window.
* Syncs modulation and envelope timing to the host tempo of the DAW project.
* Renders audio in real time as an instrument plugin on a track, with no separate application window.

## Why It's Useful

Anyone who has tried to buy or maintain a vintage analog polysynth knows the cost and the repair bills. Model 72 puts that sound on a laptop, so a producer can open a project on a tour bus or in a bedroom studio and still get the drifting, slightly imperfect character that makes old records feel warm. The plugin loads in seconds and never needs tuning or a technician.

The ladder filter is where most of the musicality lives. When you play a chord and sweep the cutoff, the resonance and gain compensation behave the way the hardware does, which means sounds sit in a mix without extra EQ surgery. That is hard to fake with a generic subtractive synth, and it is the reason people reach for this specific plugin when a track needs a pad or bass that feels like it came from a record rather than a preset browser.

MIDI CC mapping removes the disconnect between hardware and software. If you own a controller with real knobs, you can assign cutoff, resonance, and envelope amounts to them once and then perform with your hands, recording automation as you go. That turns a plugin into something closer to an instrument, and it makes the writing process faster than drawing automation curves by hand.

## Getting Started

1. Run the Softube installer and choose the VST3 and AAX formats your DAW supports, then finish the installation and restart the DAW so it rescans plugins.
2. Open your DAW, create a new instrument track, and load Softube Model 72 from the plugin list under Softube.
3. Click the preset browser in the plugin header and load an init or factory patch to confirm audio is passing.
4. Play a few notes on your MIDI keyboard or the DAW's on-screen keyboard to check that six-voice polyphony is responding.
5. Right-click the filter cutoff knob, choose MIDI learn, and turn a knob on your controller to bind it.
6. Save the project, reopen it, and confirm the patch and the CC assignment both came back.

## Common Tasks

**Build a warm pad.** Load a factory pad preset, lower the filter cutoff slightly, and increase the attack on the amplitude envelope. Hold a six-note chord and let the filter open slowly with an LFO or your mod wheel.

**Map a hardware controller.** Right-click any knob on the panel, select MIDI learn, then move the corresponding control on your keyboard. Repeat for cutoff, resonance, and envelope sliders, then save the patch so the mapping persists.

**Record filter sweeps as automation.** Arm the instrument track for automation, choose the filter cutoff parameter from the automation list, and move the knob while the transport rolls. The DAW captures the movement and plays it back on every pass.

**Layer with a hardware synth.** Set Model 72 to a single-voice or unison patch with a short attack, then double it with an external synth playing the same MIDI part. Pan the two slightly apart to widen the sound without muddying the low end.

## FAQ

### Does Model 72 need an iLok account to run on Windows?

Yes, Softube plugins use iLok for licensing. You can authorize to a physical iLok dongle or to the iLok Cloud, and the Softube installer will prompt you to sign in during setup.

### Can Model 72 run as a standalone application without a DAW?

The plugin is designed to load inside a host. On Windows you will need a VST3, VST2, or AAX compatible DAW, or a plugin host application, to open it and route MIDI to it.

### How many notes can I play at once?

The engine is six-voice polyphonic, matching the original hardware architecture. Playing a seventh note will steal the oldest voice, which is normal behavior for this type of instrument.

### Does it support MPE or per-note pitch bend?

Model 72 responds to standard MIDI channel messages and MIDI CC. It is not an MPE instrument, so per-note expression should be handled through your DAW's MIDI routing if you need it.

## Notes

Softube and Model 72 are trademarks of Softube AB. Windows is a trademark of Microsoft Corporation. All other product names are the property of their respective owners. This page is an independent informational write-up and is not affiliated with or endorsed by Softube.