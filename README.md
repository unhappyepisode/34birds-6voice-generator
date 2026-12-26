# Raw Six

**English** · [Русский](README_RU.md)

Six independent voices on a wire. Raw Six is a JSFX signal generator for REAPER. Tune each bird to a different frequency, pick a waveform and blend the voices into drones, whistles or swells of filtered noise.

[![Raw Six in REAPER with six birds singing](media/Raw_Six.png)](media/Murmuration.mp4)

**[Watch Murmuration · 22 seconds](media/Murmuration.mp4)** · [Open the REAPER project](Demo/Murmuration.RPP) · [Download ZIP](https://github.com/patch-34/raw-six/archive/refs/heads/main.zip)

## Try the choir

Start with your monitoring level low. A new instance loads a mix with **Output** muted. Click **MUTED** to hear it. Raw Six generates sound even when the transport is stopped.

- Click a bird to set its **Vol** to zero. Click again to restore its previous level. This gesture writes to the voice volume parameter when recording automation.
- An open beak means the voice, **Master** and **Output** are enabled. The red line shows the waveform. The birds follow the plugin controls, so muting the track in REAPER does not close their beaks.
- Choose **Sine**, **Triangle**, **Square**, **Saw** or **Noise** below each bird. For noise, the frequency controls the low-pass cutoff.
- Drag the knob vertically to tune from 20 to 7000 Hz on a logarithmic scale. Hold Shift as you start dragging for finer adjustment. The mouse wheel moves in 1 Hz steps.
- Click a value, type an integer and press Enter. Escape cancels. With **Quantize** set to **Semitone**, the display shows the resulting pitch in 12-tone equal temperament.
- **Vol** and **Master** range from 0 to 127. Click **ON** to mute the whole choir.

Raw Six smooths frequency and volume changes, divides the sum by the number of active voices and fades in when you unmute. The left and right outputs carry the same signal.

## Install version 1.1.0

1. [Download the repository](https://github.com/patch-34/raw-six/archive/refs/heads/main.zip) and unzip it. In REAPER, open **Options → Show REAPER resource path in explorer/finder**.
2. Copy **both** `Patch34_Raw_Six.jsfx` and `Patch34_Raw_Six_Choir.png` into the root of `Effects`. Keep them together. The image contains the seven beak positions for each bird.
3. Optionally copy `Patch34_Raw_Six.RTrackTemplate` to `TrackTemplates`. Refresh the FX browser and search for **JS: Raw Six**.

The manual build keeps the filename, parameter order and ranges of version 1.0.0. Existing projects keep their saved settings. The starting mix applies to new instances.

The [Patch34 ReaPack catalog](https://raw.githubusercontent.com/patch-34/patch34-reapack/main/index.xml) is distributed separately. Version 1.0.0 there uses the standard controls. For the animated panel, use the manual build above. Avoid installing two copies with the same name.

## Murmuration

Install the manual build first, then open [Demo/Murmuration.RPP](Demo/Murmuration.RPP) and play from the start. The project uses one Raw Six instance, 20 parameter envelopes and no samples or additional effects.

| Time | What to listen for |
| --- | --- |
| 0:00 | Two short calls, then a reply from the low voice |
| 0:04 | The voices enter one by one and form a chord |
| 0:10 | Six pitches close in around 220 Hz and begin to beat |
| 0:12 | The pitches fan out and voice 05 switches to filtered noise |
| 0:18 | One last answer from the smallest bird |

The video animates the project's automation data. Its soundtrack is the REAPER render with 7.5 dB of gain.

## Record your own sounds

Use the included track template or arm a track, right-click its record button and choose **Record: output → Record: output (stereo)** or the mono option. Start recording and play the controls.

[MIT License](LICENSE) · [Aleksei Vorobev / Patch34](https://github.com/patch-34)
