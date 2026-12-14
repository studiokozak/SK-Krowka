<div align="center">

<img src="Captures/Studio_Kozak.png" width="500">

<h1>SK Krowka</h1>

<p><em>A little more space where mixes usually get crowded.</em></p>

<p><strong><a href="https://github.com/studiokozak/SK-Krowka/releases/latest">Download Latest Release</a></strong></p>

<img src="Captures/SK_Krowka_01.png" width="380">

</div>

## Overview

SK Krowka is a Mid/Side phase processor designed to help reduce the perception of congestion in the low-mid range.

In many mixes, the area between approximately 150 Hz and 500 Hz accumulates energy from vocals, guitars, keyboards, reverbs and supporting instruments. This buildup can make a mix feel crowded, less open and harder to listen to.

Rather than relying on conventional equalization, SK Krowka uses a musically tuned phase process. Its goal is not to remove frequencies, but to help them coexist more comfortably.

The result can be a mix that breathes more naturally, feels more spacious and is simply more enjoyable to listen to.

SK Krowka is available in VST3 format (Windows, macOS and Linux), Audio Unit (AU) format (macOS) and LV2 format (Linux).

---

## What's new in version 2.1

* The **SAVE** button is replaced by a **☰** menu with **Overwrite**, **Save As...** and **Preset Manager**, so you can no longer overwrite a preset by accident
* The tooltips are gone

---

## What's new in version 2.0

* **A brand-new interface**, styled like a 500-series hardware module, with a resizable window
* **AUTO**, a one-click level match that sets OUTPUT so you can compare with and without Krowka at the same loudness
* **CLIP and CEILING**, a clean true peak clipper at the very end of the chain, handy on a master
* **A wider AMOUNT range**, from −40 to 0 dB (it was −20 to 0 dB), for finer settings on a mix bus or a master
* **A display** that shows the name and value of each control you touch
* **Input and output meters**, with clip lights
* **A preset manager** with folders and A/B comparison
* **A Linux version** (VST3 and LV2)
* **POWER** is now linked to your DAW's own bypass button
* The clicks you could hear when moving AMOUNT or OUTPUT, or when switching the plugin on and off, are gone, and mono tracks are now supported

Your songs made with version 1.0 open with all their settings. Only AMOUNT automation drawn with version 1.0 plays back shifted, because of the new range, so redraw it if you used any.

---

## Why "Krowka"?

*Krowka* is a traditional Polish caramel candy enjoyed by generations of people.

The plugin was named after it because it follows a similar philosophy: not to transform a mix dramatically, but to make it a little more enjoyable.

If a mix feels clearer, more open and simply puts a slight smile on your face, Krowka has probably done its job.

---

## How It Works

SK Krowka is based on the notes of the chromatic scale.

The selected note determines the reference frequency used by the algorithm. The processing then operates around that note and its harmonics within the low-mid region.

This allows the processor to be adapted to the musical key rather than an arbitrary frequency setting.

The signal goes through the plugin in this order. Krowka's processing first, then **OUTPUT**, then the **CLIP** stage when it is switched on.

---

## Controls

All knobs work the same way.

* **Drag up or down** to turn a knob, and **hold Shift** for fine adjustment
* Use the **mouse wheel** over a knob to change it step by step
* **Double-click** a knob to type a value (Enter to confirm, Esc to cancel)
* **Cmd-click** (Mac) or **Ctrl-click** (Windows, Linux) a knob to reset it

When you touch a control, its name and value appear for a moment in the display at the top of the panel.

**IN / OUT** are the input and output level meters, left and right. The top light turns red if the signal clips and stays on. Click the meter to reset it.

---

### TONE

Selects the musical note used as the processing reference.

C3 C#3 D3 D#3 E3 F3 F#3 G3 G#3 A3 A#3 B3

The default is A3. Click one of the marks around the knob to jump straight to a note, or click the knob itself to go to the next note. Dragging and the mouse wheel also work. The display shows the selected note.

Recommended Method

If you know the key of the song, start by selecting that note.

Examples:

* A minor song -> A
* D major song -> D
* G minor song -> G

This usually provides the most natural and musically coherent results.

You may then experiment with neighboring notes to fine-tune the effect.

If the key is unknown:

Simply audition the different positions and choose the one that provides the greatest sense of openness, clarity and listening comfort.

---

### AMOUNT

Controls the processing intensity, from −40 to 0 dB. The default is −18 dB, at the middle of the knob.

* Low (around −30 to −24 dB): subtle and transparent
* Medium (around −18 dB): noticeable enhancement
* High (−10 dB and above): stronger and more creative effect

For mix bus applications, moderate settings are usually recommended. The left half of the knob is there for fine dosing on a bus or a master, the right half for more obvious results.

---

### AUTO

Sets **OUTPUT** for you, so that the sound with Krowka plays at the same loudness as without it. This way you judge the effect itself, not a level difference.

1. Choose **TONE** and **AMOUNT** first.
2. Play your song, ideally a passage where all the instruments are playing, not the intro.
3. Click **AUTO**.

Krowka listens for about 6 seconds of music. The light above the button blinks and the line under KROWKA in the display fills up from left to right. It waits during silences and carries on when the music comes back. Then it turns **OUTPUT** once, and the display shows the correction it applied, for example AUTO GAIN +1.8 DB.

Nothing moves after that, even if the song gets louder or quieter. AUTO only acts when you click it.

Click **AUTO** again while it listens to cancel. The measurement also stops if you move **TONE** or **AMOUNT** in the meantime, and the display tells you why.

* **NO SIGNAL** means the plugin received only silence for 3 seconds
* **NO PLAY** means playback was stopped
* **POWER OFF** means the plugin was switched off
* **INTERRUPTED** means TONE or AMOUNT changed during the measurement

A short intro is often quieter or thinner than the rest of the song, and the result can then be a little off. Run AUTO on a representative part of the song.

---

### OUTPUT

Adjusts the output level, from −20 to +20 dB.

Use this control to maintain equal loudness when performing A/B comparisons. **AUTO** can set it for you.

---

### CLIP and CEILING

**CLIP** switches on a clipper at the very end of the chain. It keeps the peaks of the signal under the level set with **CEILING**, from −10 to 0 dB (default 0 dB), including the peaks that appear between samples (true peak). The light above CLIP glows amber when the clipper is on, and turns red for a moment each time it actually clips.

On a master, a simple method works well.

1. Set the final ceiling with **CEILING**. Around −1 dB is the usual target for streaming, because the encoders used by streaming services can add small peaks of their own.
2. Run **AUTO** first if you want a level-matched starting point.
3. Then raise **OUTPUT** to gain loudness, while listening for distortion.

Clicking **AUTO** again resets **OUTPUT** to a level-matched value and cancels the push you added. Run AUTO first, push OUTPUT after.

---

### POWER

Engages or bypasses the processing. When it is off, everything is bypassed, the clipper included, and your original signal comes through untouched.

Regular comparisons remain the best way to evaluate the effect objectively.

---

## Presets

<div align="center">

<img src="Captures/SK_Krowka_Presets.png" width="380">

</div>

The **preset bar** at the top of the window gives quick access to your presets.

* **◀** and **▶** load the previous or next preset
* Click the **preset name** to open or close the preset manager. An asterisk (**\***) means you changed the settings since loading it.
* The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset and names it, so you always know what you replace (it is greyed out for a factory preset). **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.
* **A** and **B** hold two sets of settings to compare two ideas, and **A>B** (or **B>A**) copies the current settings to the other side

The **preset manager** opens over the panel.

* **Factory** holds **Init** (read-only), the default settings, **Unsorted** the presets you saved outside of any folder, then come your own folders (**New**, **Rename**, **Delete**)
* **Double-click** a preset to load it (or select it and press Enter), and **drag** it onto a folder to move it
* **Save**, **Save As...**, **Rename** and **Delete** manage the selected preset (click Delete twice to confirm)
* **Show in Finder** (Show in Explorer on Windows, Show Folder on Linux) opens your preset folder
* **Esc** or **✕** closes the manager

A preset holds **TONE**, **AMOUNT**, **CLIP** and **CEILING**. **OUTPUT** and **POWER** are not saved in presets, so your levels stay the same while you browse.

Each preset is a small file and each folder a real folder on your computer, easy to back up or share.

* **macOS**: `~/Library/Audio/Presets/Studio Kozak/KROWKA`
* **Windows**: `%APPDATA%\Studio Kozak\KROWKA\Presets`
* **Linux**: `~/.config/Studio Kozak/KROWKA/Presets`

In Reaper, your keys may go to Reaper instead of Krowka when you type a value or a preset name. To fix this, click the **+** button at the top of the plugin window and choose **Send all keyboard input to plug-in**.

---

## Window Size

Drag the bottom-right corner of the window to resize it, from 75 % to 200 %. A new instance opens at 125 %, and Krowka remembers the size in your project.

---

## Typical Applications

SK Krowka may work particularly well on:

* Mix bus
* Guitar buses
* Keyboard buses
* Synthesizers
* Pads
* Reverb returns
* Dense arrangements suffering from low-mid congestion

It can also be used creatively on individual tracks, and with **CLIP** switched on, as the last step on a master.

---

## System Requirements

**Windows**

* Windows 10 or later (64-bit)
* VST3 compatible host
* VST3 format

**macOS**

* macOS 11 Big Sur or later
* Intel or Apple Silicon
* VST3 and Audio Unit (AU) formats
* Compatible VST3 or Audio Unit host

**Linux**

* 64-bit Linux (built on Ubuntu 22.04, should work on 22.04 or later)
* VST3 and LV2 formats
* Compatible VST3 or LV2 host

---

## Installation

1. Download the archive for your system.
   * **macOS**: `SK Krowka-2.1.0-macOS.zip` (`SK Krowka.vst3`, and `SK Krowka.component` for AU)
   * **Windows**: `SK Krowka-2.1.0-Windows.zip` (`SK Krowka.vst3`)
   * **Linux**: `SK Krowka-2.1.0-Linux.zip` (`SK Krowka.vst3` and `SK Krowka.lv2`)
2. Unzip the downloaded archive.
3. Copy the files into your system's plugin folder.

   | OS | Format | Folder |
   |---|---|---|
   | macOS | VST3 | `/Library/Audio/Plug-Ins/VST3/` |
   | macOS | AU | `/Library/Audio/Plug-Ins/Components/` |
   | Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
   | Linux | VST3 | `~/.vst3/` |
   | Linux | LV2 | `~/.lv2/` |

4. Restart your DAW and rescan plugins if needed.

If you are updating from an earlier version, replace the old files with the new ones in the same folder, so that your DAW does not find two copies.

---

### macOS Security

SK Krowka is built as a Universal Binary and supports both Intel and Apple Silicon Macs.

It is not signed with an Apple developer certificate, so depending on your macOS security settings, you may need to authorize the plugin manually the first time it is loaded, in **System Settings → Privacy & Security → Allow Anyway**.

If macOS blocks the plugin or your DAW doesn't see it, it is likely stuck in quarantine (macOS flags anything downloaded from the internet this way). To clear it, open Terminal and run the line for the format you installed.

```bash
xattr -cr "/Library/Audio/Plug-Ins/VST3/SK Krowka.vst3"
xattr -cr "/Library/Audio/Plug-Ins/Components/SK Krowka.component"
```

Then restart your DAW.

---

## Notes

SK Krowka primarily affects spatial perception and phase relationships within the low-mid region.

The audible result depends on the material being processed. On some mixes the effect may be subtle, while on others it can be immediately noticeable.

SK Krowka is not intended to replace an equalizer. It is a complementary tool that approaches low-mid congestion from a different angle.

---

## License

SK Krowka is **free** for personal and commercial use. Please don't sell it, include it in another product or share the download elsewhere without asking first. The full terms are in `LICENSE.txt`, inside the download.

VST is a registered trademark of Steinberg Media Technologies GmbH.

---

*Stéphan (Studio Kozak)*
