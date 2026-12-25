
## Overview

- There are five tracks each with up to two MIDI processors/generators, one source (instrument, device input, another instrument's output, Link Audio or audio file) and up to three audio effects.

- Device input uses the system default input. It runs through the track's FX and is included in recordings and History Machine.

- Three pages: **Rack** hosts the selected track's slots, **Mixer** has the faders, **Pads** plays the destination track (through its MIDI processors or bypassing them). The destination is set in **MIDI input** and defaults to track 1.

- Sends A/B and the master inserts are under **Sends A/B & master** on the **Mixer** page. The send and master slots are shared; the send levels belong to the selected track.

- Each slot hosts a compatible AUv3 or AUv2 plug-in of its type (MIDI processor, instrument, effect).

- **Inter-App Audio (IAA)** instruments, generators and effects (iOS/iPadOS) are listed with **(IAA)** after the name. **Open App** in the slot switches to the app. Limitations of IAA:
  - sounds, presets and parameters are set in the app only; a session reconnects the app, but does not save or restore its sound
  - an app can be used in one slot at a time (tracks, sends and master together)
  - iOS can close the app at any time; the slot then shows **Unavailable**, load the app again
  - removing the app from a track or quitting HostSonic can close it too; save your sound in the app first
  - if an app does not respond (after about 20 s), open it once yourself and load it again; some apps need this after they were closed
  - some apps are silent until a sound is chosen or started in them

- **Parameters as faders**: in an open plug-in, **⋯** → **Show Parameters** lists everything adjustable as faders, switches and menus; **Show Plug-in** switches back. Plug-ins without their own interface always open this list.

- **Assign** below the pages maps any loaded plug-in parameter to one of the four macro sliders.

- Tap the session name (top left) to rename, save, load or delete sessions. A saved session includes all plug-ins, their state and presets, and macro assignments.

- The current session is saved automatically at regular ~30 seconds intervals and restored on relaunch.

- **Saved sessions have open format**: each is a folder in **Documents/Sessions** (next to Audio Files) with a readable `Session.json` and one standard `.aupreset` per plug-in, so your work can stay usable even without the app. The folder name is the session name; rename, copy or back up folders in Files/Finder. Format: [SESSION_FORMAT.md](https://github.com/r618/HostSonicMicro-Docs/blob/master/SESSION_FORMAT.md)

- The small light at the bottom left shows approximate RMS of the final output, before it is played or recorded.

## Transport

**Play / Pause / Resume** starts or pauses playback; Pause keeps the position. **Return to start** beside it stops playback and rewinds - next **Play** restarts MIDI files from their first event. Return to start keeps the audio engine, plug-ins and settings; audio files keep their Start position.

With external MIDI sync, rewind on the sending device (local button is also disabled while under external sync..).

## Audio settings

- The app runs at the current output device rate. Override it in the gear menu → **Settings**.

The host requests a 256-frame I/O buffer. Processing and recording are stereo.

## MIDI input

- **External source** selects one CoreMIDI source, or **All sources**. Sources include network RTP sessions and, on macOS, IAC buses.
- Select one **Destination** track; pads use the same destination. Other apps see the host as **HostSonic MIDI**.
- The track's two MIDI processors run in order. Their output goes to the instrument and to every MIDI-capable Audio FX (`aumf`) with its **MIDI** checkbox on (off by default). All enabled destinations receive the same events.
- Device input and Link Audio tracks can also use MIDI processors and MIDI-enabled FX, without an instrument. Example: select device input as the source, load a MIDI-capable FX, enable its **MIDI** checkbox, then load a MIDI processor.
- **Through MIDI** runs pads through active processors. **Direct** skips processors on all layers.

## MIDI from

- In **Rack → MIDI from**, select one or more tracks.
- With **Own MIDI slots** off, MIDI In and pads still play this track. Slot output goes only to other tracks (**Sends only**). Bypass a slot to stop it everywhere.
- To layer instruments, set **MIDI input → Destination** to track 1. On tracks 2 and 3, select track 1 under **MIDI from**. Live MIDI, pads and track 1’s sequencer now play all three.
- **CH** filters MIDI from the selected tracks. If none are selected, it filters local slot output.
- To chain **1 → 2 → 3**, select track 1 on track 2, then track 2 on track 3. Dimmed tracks would create a feedback loop.

## MIDI files in processor slots

Tap the notes icon on either MIDI processor slot, then **Choose MIDI File…**. The file takes the place of that slot's plug-in. It sends notes and channel messages to the next processor, to the instrument and MIDI-enabled FX. MIDI from an earlier processor or MIDI input passes through.

Playback follows the host transport and tempo; the file's tempo map is ignored. **Loop** is on by default. The file's ellipsis menu turns Loop off (the current pass finishes), bypasses playback, picks another file or removes it. The file and its Loop setting are saved with the session. Files share the **Documents/Audio Files** library with audio files. No sound bank is used here; load an instrument to hear the notes.

See below for MIDI audio playback.

## Step sequencer

Tap the notes icon on either MIDI processor slot and choose **Step Sequencer**. It plays up to 16 steps of 8 notes into the next processor, the instrument and MIDI-enabled FX, like a MIDI file in that slot.

- Tap the slot to open the grid. Tap a step to switch it, or drag across steps. Changes are heard at once.
- Switch to **Velocity** and drag a step up or down to make it louder or softer (1–127, new steps start at 100). The bar in a step shows its velocity.
- **Notes** sets all rows and the channel. Tap a row's name to change its note.
  - For synths, on channel 1: **C Major** and **Bass** (C minor, two octaves lower).
  - For drum machines, on channel 10: **GM Drums**, **Ruismaker**, **Ruismaker FM**, **EGDR909**, **ELECTRIBE Wave** and **Axon 2/3**.
  - Turn GM Keymap off in Ruismaker and Ruismaker FM. FM has six drums and Axon seven, so their last rows are spare. On ELECTRIBE Wave set MIDI In Mode to Advanced.
- **Rate** is the length of a step: 1/8, 1/16 or 1/32. Steps follow the host transport and tempo.
- **Length** is the number of steps before the pattern repeats, 1–16. Steps beyond it are kept and come back when you make it longer.
- **Gate** is how long a note is held: 10% is short, 100% lasts until the next step.
- **Swing** plays every second step late, by up to half a step. 33% is a triplet feel.
- The pattern is saved with the session. **⋯** bypasses or removes the sequencer.

## Pad hold

Turn on **Hold** on the Pads page to keep notes playing: tap a pad to start it, tap it again to stop. Off by default, saved with the session.

- Held notes keep playing on other pages and while a plug-in is open, so you can adjust a sound as you hear it.
- Turning Hold off releases all held notes. So do Pause, Return to start, Panic, changing the MIDI destination or source, and adding, removing or bypassing a plug-in.

## MPE pads

Turn on **MPE** on the Pads page to play an MPE instrument. Off by default, saved with the session. With MPE off, pads behave as normal single notes..

- Each held pad uses its own member channel in the lower MPE zone: manager channel 1, member channels 2–7. One finger per pad; several pads can play at once.
- Slide sideways for pitch bend. **Pitch bend width** (beside the MPE toggle) sets 2, 12, 24 or 48 semitones per pad width (default 12).
- Slide up/down for CC74 (timbre), which starts at 64 on touch-down.
- Touch force sends channel pressure, on force-capable displays or with Apple Pencil only.
- Lifting sends note-off and frees the channel.

The host sends the MPE zone and pitch range configuration. If the instrument needs manual setup, use the lower zone, channels 2–7 and ±48 semitones member pitch bend. MIDI processors on the pad route must preserve member channels and expression; use **Direct** to bypass them. External MIDI uses the same instrument, so avoid channel conflicts while playing pads.

## MIDI sync in/out

- Set **Sync input** and **Sync output** in the Tempo dialog.
- MIDI sync and Ableton Link are mutually exclusive.
- Sync input lists all discovered senders. With **Auto**, the first sender to start wins and keeps priority over later ones.
- Sync output goes to a specific app or device, or is published as **HostSonic Clock** for any app to subscribe.

## Ableton Link sync and audio

- Enable Link in the Tempo dialog, in the audio source picker, or under Mixer → **Sends A/B & master** → **Link Audio Output**.
- Tempo syncs once Link is enabled.
- To receive audio, pick a discovered Link Audio stream in the track's audio source picker.
- To send the final mix, turn on **Share Main Mix** under **Link Audio Output**.

## Plug-in outputs / multi-out support
Some instruments, e.g. drum machines, have several audio outputs. The instrument's own track plays the main one; other tracks can play the rest:
- On an empty track, tap the waveform icon → **Plug-in Output** and pick an output of loaded instrument, e.g. **#1 Drums · Kick**. The track then has its own FX, sends, fader, mute and solo.
- Choose what goes to which output in the instrument itself.
- Muting the instrument's track leaves its other outputs playing; bypassing the instrument silences all of them.
- Mono and stereo outputs are supported. IAA apps have one output only.

## Sidechain

- Load the effect with sidechain support in a track's **Audio FX** slot - if it has a sidechain input, a **Key** button appears beside its name.
- Tap **Key** and choose the track to listen to, or **Device input**. The button then shows the source, e.g. **T1**. Choose **Off** to disconnect it.
- Set the amount, e.g. threshold and ratio, in the effect itself. Some effects also need their sidechain turned on there.
- Choices that would create a loop are not available. The source is saved with the session.
- Sidechain works in track FX slots, not in the send and master slots.

## Audio files

- To use an audio file as a track source: tap the waveform icon → **Audio File** → **Choose Audio, Video or MIDI File…**. Any format the system can decode works (WAV, AIFF, CAF, MP3, AAC/M4A, ALAC, FLAC).
- The file is copied to **Documents/Audio Files** and decoded to memory, up to 256 MB decoded (about 12 min stereo at 44.1 kHz). Other rates are resampled to the session rate; mono plays on both channels; only the first two of more channels are used.
- **Videos** (MOV, MP4, M4V) work too, from Files or with **Choose Video from Photos…**. Only the audio is kept, as M4A or WAV without quality loss, in the same **Audio Files** folder.
- **MIDI files** (Standard MIDI File `.mid`/`.midi`/`.kar`) are picked the same way and play through a General MIDI sound bank: all 16 channels, program and tempo changes, drums on channel 10.
  - The sound bank is GeneralUser GS by S. Christian Collins. It ships with the app, sounds the same on all platforms, and is free to use, private or commercial.
  - The file is rendered to stereo once (44.1 kHz) when chosen or when a session loads it, then behaves like any audio file: waveform, playhead, Start, Loop and transport.
  - The render is normalized to −1 dBFS peak (at most +24 dB); use the track faders to balance MIDI files.
  - The audio runs to the end of the music plus up to 3 s of release tail (cut once silent). With Loop on, the tail is part of the loop.
  - Same ~12 min limit as audio files. File info shows MIDI tracks, sound bank and render rate instead of sample rate and channels.
- Playback follows the host transport (internal, MIDI sync or Link): Play from stop starts at the playhead; Pause/Resume continues from the pause point.
- Tap the loaded file to open its waveform:
  - Drag the waveform to set the playhead, which is also where the next Play from stop begins.
  - The **Start** field takes `SS`, `MM:SS` or `H:MM:SS`, with decimals (`1:23.5`).
  - File info: name, title/artist/album when present, format/container, sample rate, channels, bit depth (PCM) or estimated bit rate, duration and size.
- Playhead/start position and Loop are saved with the session; the session stores only the file name.
- **File location:** iOS: Files → On My iPhone/iPad → HostSonic μ → Audio Files. macOS: `~/Library/Containers/<app>/Data/Documents/Audio Files`. Picking the same file again reuses its copy; a file picked from this folder is used in place; a different file with an existing name gets a numbered name. The app never deletes copies; remove them in Files/Finder. A session whose file was deleted shows it as missing; other tracks keep playing.


## Recording

- **Record** (bottom right) records the final output immediately. Press again to stop and save.

- **History Machine** continuously keeps the last few seconds of the final output; set the length in **Settings**. Pressing it saves that history and keeps recording. Press **History Machine** or **Record** again to stop and save.

- Choose the save location in the standard Files/Finder dialog. The default file name is the session name plus date and time.

- Set the format in **Settings** → **Recording**: AAC (256 kbps .m4a), FLAC (default, lossless 24-bit) or WAV (24-bit). AAC is saved at 44.1 or 48 kHz when the processing rate is higher.

- Nothing is captured while the device is suspended or the audio engine is stopped. Changing the sample rate (for example, by switching outputs) clears the history.

- If the output rate changes during recording (for example, by switching outputs) or an error occurs, the save dialog opens so you can keep the audio up to that point.
