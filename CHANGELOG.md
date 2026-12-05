# Changes

Each release's notes, newest first. When a release is published, the release
job puts its section on the GitHub release (see "Release notes" in
`CLAUDE.md`). Versions 0.4.3 and earlier were published from a different
repository; their notes are kept below as they were written.

## v0.10.0

ENCORE. Basement Studio now uses ENCORE. VST v0.9.0 and ENCORE. Audio
Processing v5.0.0. Mastering sounds different: ENCORE. Master's styles are
refitted. Your songs open as before, but listen again to anything you master.

### What's changed
- **Mastering:** Balanced, Heavy, Bright and Warm are refitted, with less glue
  and new tone values. This is the same in the ENCORE. Master plugin on a
  track and in **Master it** when you export.
- **Mastering:** after ENCORE. Master listens to your song, it moves each band
  toward the style's tone by that band's own share of the difference (none in
  the lows, the most in the air band), by 9 dB at most.
- The other ENCORE. plugins (Vox, Verb, Equalize, Strum) sound exactly as
  before.

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.10.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  v0.9.0 for your other DAWs). Or `ENCORE-Basement-Studio-0.10.0-windows-x64.zip`
  to run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.10.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed by Apple yet: the
  first time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**. For the ENCORE. plugins in your other
  music apps, open `ENCORE-VST-0.9.0-macos.pkg` from the same disk image (the
  same steps the first time).
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.10.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.10.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.10.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.10.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it. For the ENCORE. plugins in your other
  music apps, get ENCORE. VST v0.9.0's Linux download from the encore-vst
  releases.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.9.0 (which brings ENCORE. Audio Processing v5.0.0 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9).

Questions or problems: support@encoremusic.studio

## v0.9.0

ENCORE. Basement Studio now uses ENCORE. VST v0.8.1 and ENCORE. Audio
Processing v4.0.0, the same versions as the rest of ENCORE. Your songs open as
before; two small things are different, listed below.

### What's changed
- **Drum kits:** the 808 kit is now called **Deep**. It's the same kit with the
  same sounds. A song you saved with the 808 kit opens with Deep in the Kit
  box, and its drums sound exactly as before.
- **Synth:** the triangle wave now starts each note without a small offset, so
  a triangle sound (or a triangle LFO) is slightly different at the start of a
  note.

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.9.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  v0.8.1 for your other DAWs). Or `ENCORE-Basement-Studio-0.9.0-windows-x64.zip`
  to run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.9.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed by Apple yet: the
  first time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**. For the ENCORE. plugins in your other
  music apps, open `ENCORE-VST-0.8.1-macos.pkg` from the same disk image (the
  same steps the first time).
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.9.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.9.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.9.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.9.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it. For the ENCORE. plugins in your other
  music apps, get ENCORE. VST v0.8.1's Linux download from the encore-vst
  releases.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.8.1 (which brings ENCORE. Audio Processing v4.0.0 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9).

Questions or problems: support@encoremusic.studio

## v0.8.0

ENCORE. Basement Studio now takes the last of its own sound handling from
ENCORE. Audio Processing v3.0.0 (through ENCORE. VST v0.8.0), so it sounds
the same as the rest of ENCORE. Your songs open as before; a few sounds are
slightly different, listed below.

### What's new
- **Metronome:** the click sounds come from ENCORE.'s drum engine. Each sound
  keeps its character and its level, but sounds slightly different.
- **ENCORE. Verb, Vox's reverb and Master's Wide and Arena styles:** the
  reverb's slow movement is worked out more precisely, so its tails are a
  touch different.
- **Vox's harmony voices** drift a little differently; their level is about
  0.16 dB lower.
- **MP3 export** of a song at a sample rate other than 44.1 or 48 kHz (96 kHz,
  say) is converted to 44.1 or 48 kHz by ENCORE.'s own sample rate converter,
  the one the rest of ENCORE. uses, instead of the MP3 encoder's.

### No longer included
- Tracktion Engine's tempo and beat detection, its modifiers (LFO,
  breakpoint, step, random and MIDI tracker) and its latency test plugin.
  Nothing in ENCORE. Basement Studio used them, and a song can't add one.

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.8.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  v0.8.0 for your other DAWs). Or `ENCORE-Basement-Studio-0.8.0-windows-x64.zip`
  to run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.8.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed by Apple yet: the
  first time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**. For the ENCORE. plugins in your other
  music apps, open `ENCORE-VST-0.8.0-macos.pkg` from the same disk image (the
  same steps the first time).
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.8.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.8.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.8.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.8.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it. For the ENCORE. plugins in your other
  music apps, get ENCORE. VST v0.8.0's Linux download from the encore-vst
  releases.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.8.0 (which brings ENCORE. Audio Processing v3.0.0 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9).

Questions or problems: support@encoremusic.studio

## v0.7.0

ENCORE. Basement Studio now runs entirely on ENCORE. Audio Processing, the
same audio processing as ENCORE. VST, with ENCORE.'s own effects and
instruments, masters that land on their loudness target, and fixes for songs
that change time signature. Some songs saved with v0.6.0 open differently,
listed below.

### What's new
- **ENCORE.'s effects and instruments, built in:** Compressor, Limiter, Delay,
  Chorus, Phaser, Pitch Shifter and Filter, and ENCORE. Synth and ENCORE.
  Sampler. The Delay FX track plays ENCORE. Delay.
- **Masters land on their loudness target**, and 16 and 24-bit masters are
  dithered (they weren't before). Every export uses the same dither as the
  rest of ENCORE., and streaming loudness never goes past -1 dBFS peak.
- **The before and after preview** matches the two by loudness as people
  hear it, so the comparison is fair.
- **Drum kits:** the kits are rebuilt on the same drum engine as the rest of
  ENCORE., and the drum grid also offers the ENCORE. and Club kits.
- **Metronome:** the click sounds are rebuilt on the same engine, with a new
  Kick and hat. Your chosen sound carries over.
- **One spelling for notes and keys** everywhere (the tuner, the piano roll
  and song details).

### What's fixed
- Moving by bars, snapping to bars, the piano roll's bar lines and new drum
  clips used the song's first time signature, so they went wrong after a
  change. They now follow the song's bars.
- Mastered exports were measured once and not checked, so they could miss
  their loudness target.

### Songs saved with v0.6.0
- Tracktion Engine's own effects (its EQ, reverb, compressor, delay, chorus,
  phaser, pitch shifter and filter) and its 4OSC synth and sampler are no
  longer included. A song that used them opens without them: put ENCORE.'s
  in their place. Drum tracks made with v0.6.0 played their kit on
  Tracktion's sampler, so they open silent: choose a kit again in the drum
  grid.
- A key saved as "C#/Db major" reads as "C# major".

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.7.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  v0.7.1 for your other DAWs). Or `ENCORE-Basement-Studio-0.7.0-windows-x64.zip`
  to run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.7.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed by Apple yet: the
  first time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**. For the ENCORE. plugins in your other
  music apps, open `ENCORE-VST-0.7.1-macos.pkg` from the same disk image (the
  same steps the first time).
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.7.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.7.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.7.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.7.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it. For the ENCORE. plugins in your other
  music apps, get ENCORE. VST v0.7.1's Linux download from the encore-vst
  releases.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.7.1 (which brings ENCORE. Audio Processing v2.3.0 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9 yet).

Questions or problems: support@encoremusic.studio

## v0.6.0

ENCORE. Basement Studio finds more of your plugins (Audio Units on a Mac, LV2
and LADSPA on Linux), Mac songs open with a double-click, and the Windows and
Mac downloads both include ENCORE. VST's installer.

### What's new
- **More of your plugins.** Besides VST3 and VST2, ENCORE. Basement Studio now
  finds your Audio Units on a Mac, and your LV2 and LADSPA plugins on Linux
  (LV2 is new). A plugin installed in several formats is listed once.
- **Mac: songs open with a double-click.** `.encore` songs open in ENCORE.
  Basement Studio from Finder, as they already did on Windows and Linux.
- **Mac: ENCORE. VST in the download.** The disk image holds ENCORE. VST's Mac
  installer, for the same plugins in Logic, GarageBand and your other music
  apps.
- **Windows: ENCORE. VST v0.6.1 in the installer.** The "Also install ENCORE.
  VST" option now also works on PCs without Microsoft's Visual C++ runtime.
- **Mac:** the app is signed (ad hoc) for both Apple Silicon and Intel.

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.6.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  v0.6.1 for your other DAWs). Or `ENCORE-Basement-Studio-0.6.0-windows-x64.zip`
  to run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.6.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed by Apple yet: the
  first time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**. For the ENCORE. plugins in your other
  music apps, open `ENCORE-VST-0.6.1-macos.pkg` from the same disk image (the
  same steps the first time).
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.6.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.6.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.6.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.6.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it. For the ENCORE. plugins in your other
  music apps, get ENCORE. VST v0.6.1's Linux download from the encore-vst
  releases.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.6.1 (which brings ENCORE. Audio Processing v1.0.1 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9 yet).

Questions or problems: support@encoremusic.studio

## v0.5.0

The first release of ENCORE. Basement Studio from this repository: a DAW for
bands and home studios, with the ENCORE. plugins built in, for Windows, Mac,
Linux and Raspberry Pi.

### What's new
- **The same plugins as ENCORE. VST.** The built-in Vox, Verb, Equalize,
  Master and Strum are built from the ENCORE. VST v0.6.0 code itself, so they
  sound and behave exactly like the plugins in your other DAWs.
- **The right name on everything.** Everything you read says ENCORE. Basement
  Studio. The program is "ENCORE Basement Studio.exe" (".app" on a Mac),
  installed in Program Files\ENCORE\Basement Studio, with its settings and log
  in ENCORE\Basement Studio in your app data folder and new songs in
  Music\ENCORE Basement Studio.
- **Report a Problem sends an email.** Help > Report a Problem (and the link
  on the start screen) makes the zip on your Desktop, then opens an email to
  support@encoremusic.studio with the version, your system and where the log
  is.
- **Updates come from here.** Help > Check for Updates looks at this
  repository's releases, and on Linux offers the .deb or AppImage for your
  machine.
- **ENCORE. VST in the Windows installer** is ENCORE. VST v0.6.0.
- Published by Encore Music, Inc. under the GNU AGPLv3.

### Downloads
- **Windows** (10 and 11, 64-bit):
  `ENCORE-Basement-Studio-0.5.0-windows-setup.exe`, the installer (Start menu,
  desktop shortcut, opens .encore songs, and it can also install ENCORE. VST
  for your other DAWs; that option needs Microsoft's Visual C++ Redistributable
  for x64: if it says "MSVCP140.dll was not found", install it from Microsoft
  first). Or `ENCORE-Basement-Studio-0.5.0-windows-x64.zip` to
  run it from any folder without installing. If SmartScreen warns you, click
  **More info**, then **Run anyway**.
- **Mac** (Apple Silicon and Intel, macOS 11 or newer):
  `ENCORE-Basement-Studio-0.5.0-macos.dmg`. Open it and drag
  `ENCORE Basement Studio` to Applications. It isn't signed yet: the first
  time, macOS says it was "Not Opened". Click **Done**, go to
  **System Settings > Privacy & Security**, click **Open Anyway**, then open
  the app again and click **Open Anyway**.
- **Linux and Raspberry Pi** (64-bit Raspberry Pi OS Bookworm or newer,
  Debian 12 or newer, Ubuntu 22.04 or newer):
  `encore-basement-studio_0.5.0_amd64.deb` and
  `ENCORE-Basement-Studio-0.5.0-x86_64.AppImage` for PCs,
  `encore-basement-studio_0.5.0_arm64.deb` and
  `ENCORE-Basement-Studio-0.5.0-aarch64.AppImage` for Raspberry Pi 4 and 5.
  Install the .deb with `sudo apt install ./<file>.deb`, or make the AppImage
  runnable (`chmod +x`) and start it.

Each file has a `.sha256` next to it, to check the download.

### Built on
ENCORE. VST v0.6.0 (which brings ENCORE. Audio Processing v1.0.1 and JUCE
9.0.5), and Tracktion Engine at commit `a5e4499` (no Tracktion Engine release
supports JUCE 9 yet).

Questions or problems: support@encoremusic.studio

## v0.4.3 (2026-11-04)

**Linux and Raspberry Pi.** ENCORE. Basement Studio now comes as a .deb to install and an
AppImage to just run, for 64-bit PCs and for Raspberry Pi 4, 400, 5 and 500 on 64-bit
Raspberry Pi OS (Bookworm or newer). Also Debian 12+ and Ubuntu 22.04+. Songs open
with a double-click, and it shows up in your menu under Sound & Video.

## v0.4.2 (2026-11-03)

**The ENCORE. VST option really is in the installer now.** 0.4.1 meant to
offer it, but a typo in the installer script left it out.

## v0.4.1 (2026-11-03)

**Plugins open when you click them.** Clicking a plugin in a track's Plug-ins
column (or the mixer) opened its window behind the main window, so it looked
like nothing happened. Now it comes to the front.

**Remove a plugin from the track.** Hover a plugin and click the x at its
right (Edit > Undo brings it back). Right-click still has Remove, Bypass and
Move Up/Down.

**ENCORE. Strum is built in**, the acoustic guitar fixer, next to Vox, Verb,
Equalize and Master. The built-in plugins also have the new ENCORE. look.

**ENCORE. VST in the installer.** The installer can also put the ENCORE.
plugins in your other DAWs (Cubase, Reaper, FL Studio and more): tick "Also
install ENCORE. VST" and pick the plugins in its own window.

**A slow start says why.** If starting up ever takes a while, the log names
the step that took the time (Help > Open Log Folder).

## v0.4.0 (2026-11-03)

**The new name: ENCORE. Basement Studio.** Your settings and songs carried
over by themselves. New songs are saved as .encore files, and .basement songs
still open as they are.

The name is written ENCORE. Basement Studio everywhere you see it: the window
title, menus, dialogs, the installer and its shortcuts. The program file,
install folder and settings keep their old names, so updating keeps everything.

- Tabs under the toolbar for the parts you jump between: Tracks, Mixer, Piano
  Roll, Drum Grid and Tuner (Alt+1 to Alt+5). Add Track, Import and Export
  moved into the File menu.
- Keyboard shortcuts you can change: Preferences > Keyboard Shortcuts lists
  every action (docs/SHORTCUTS.md has the defaults).
- Preferences is a normal settings window: General, Audio, Recording,
  Plug-ins and Keyboard Shortcuts, with OK, Cancel and Apply.
- When the audio interface is unplugged, a notice says so (and what Studio
  is using instead), and Studio switches back when it's plugged in again.
- A track's input menu names the interface and its inputs, ticks the ones the
  track records from (click again to untick), lists MIDI keyboards apart, and
  says plainly where the track's sound goes.
- Tracks: the selected track takes a dark shade of its own colour, Shift-click
  selects a run of tracks, drag a track's header up or down to move it, and
  right-click a track, its lane or its plug-ins for what you can do there.
- The Effects column is now Plug-ins, with names you can read and a bypass dot.
- Selected text shows up (it was the same colour as the field).
- The tuner: 87 instruments and 229 tunings (guitar and bass to mandolin,
  banjo, bouzouki, oud, lute, viols, koto, timpani, kalimba and transposing
  horns, which get their band and orchestra tuning notes and what to adjust),
  which string you're playing, a needle or strobe, any reference pitch and
  historical temperaments. Paired strings (12-string, mandolin, lute, bouzouki, charango,
  tres, tiple...) show every string, octave strings included.
- Metronome sounds (8) and how beat 1 sounds: higher, louder, a cowbell or the
  same. Right-click the Click button for its settings.
- New Song: the song's details first, then where it starts from, with its
  tracks right under it. Blank really is blank; the band sizes and Live
  multitrack starting points are gone (Full band stays).
- Your profile: several genres from Apple Music's list (what ENCORE. uses),
  hometown, members, website, who owns the recordings, and the songwriter's
  PRO and IPI, which go into what's sent to ENCORE.
- Stopping is stopping: pressing Space just after Record or Play, while the
  song was still getting ready, could leave the playhead running. Stopping
  during a count-in puts the playhead back where the take would have started.
- Monitoring is only the track's monitor button. Arming a track no longer opens
  its input to the speakers by itself.
- Activation prompts that run as their own program stay hidden during the plugin
  search too, and nothing is left running afterwards.
- An interface's own ASIO driver is now picked up the first time Studio sees that
  interface, even if Studio first started without it, and it stays picked. Tracks
  keep their input numbers when the driver names inputs differently.
- The notice about a missing interface also covers another app holding it.
- Space a moment after Record no longer brings up a box about a zero-length file.
- Tracks that share an input (overdubs on input 2) each have their own monitor
  button: turning one on no longer turns them all on.
- Plugins that open a window while being checked (an activation prompt) no
  longer flash it on screen.
- Who you're making music as: the first screen asks for an artist or band, or
  a record label and its artists (a profile on this computer until ENCORE.
  sign-in arrives). Pick the artist on the start page or in the Account menu,
  and new songs get their name and genre filled in.
- A folder for each artist, in a music library you choose: Songs, Releases,
  Masters and Live. Every finished export of a whole song is also kept in
  Masters, and when it's mastered again the earlier one moves to "Earlier
  masters", so nothing is lost. Send to ENCORE. packages go in Releases, and
  live shows go in Live.
- An installer for Windows (Start menu and desktop shortcuts, opens .encore
  songs on double-click, and an uninstaller that leaves your music alone) and
  a disk image for the Mac.
- 32-bit plugins work (Windows): each one runs in a small 32-bit helper
  beside Studio, so old VST and VST3 plugins show up in the menus marked
  "(32-bit)". Their own window opens in front of Studio, and if one crashes,
  only that plugin goes quiet.
- Tempo and time signature changes: right-click the bar numbers (or Project >
  Tempo or Time Signature Change at the Playhead). A tempo can jump or ramp.
  Bars, the grid and snapping follow.
- Audio that follows the song's tempo: right-click a clip > Follow the Song's
  Tempo. A loop with its tempo in the name ("Beat 92bpm.wav") does it when
  you import it. The pitch stays the same.
- Four drum kits, all made by Studio itself: Studio, 808, Rock and Lo-fi (the
  Kit box in the drum grid).
- Recording a drum track from pads or a keyboard puts the hits into the beat
  that's there, snapped to 16ths (MIDI > Snap Recorded Drum Hits to the Grid).
- The title bar is dark like the rest of the app.

- A piano roll: double-click a MIDI clip (or MIDI > Open Piano Roll,
  Ctrl+Shift+E). Click to add a note, drag to move it, drag its end to
  resize, double-click to delete, a velocity strip along the bottom, grid
  snap from 1/4 to 1/32 and triplets, and clicked notes play on the track's
  instrument. Arrow keys transpose and move; Q quantizes.
- MIDI menu: Quantize, Transpose and Velocity, for the piano roll's notes or
  every note in the selected MIDI clips.
- Group tracks: Project > Add Group Track, or Ctrl-click track headers and
  Ctrl+G. A group has one fader, effects and mute for every track in it; pick
  a track's group in its input menu or the mixer's output button. Stems
  export each track on its own and each group with its tracks.
- Templates for real setups: bands on 2, 4 and 8-input interfaces (drums on
  every input, then overdubs), and a full band live, already grouped. Tiles
  say whether a template fits your interface.
- Send to ENCORE. (File > Export): a release package with the master, stems,
  cover art and release.json, then ENCORE. opens to upload it.
- Master it on export: pick a style (Balanced, Heavy, Bright, Warm), a
  loudness (Streaming -14, Balanced -11, Loud -9) and how hard, and the mix
  goes out through ENCORE. Master. It learns the song on its loudest 30
  seconds first, so the whole song is mastered evenly. Your song doesn't
  change. Listen plays 30 seconds mastered; flip to the original, or match
  their loudness for a fair comparison.
- Drum tracks: Project > Add Drum Track (Ctrl+Alt+T) gives you the Studio
  Kit (ten drum sounds Studio makes itself, saved in the song folder) and a
  drum grid. Click steps for hits, drag to paint, Shift+click for accents,
  right-click to fill or clear a row. The piano roll and drum grid switch
  with one button.
- Song versions: Save New Version (Ctrl+Alt+S) asks what's changing, and
  File > Versions (Ctrl+Alt+V) lists every version with its note, opens any
  of them, and compares one with the open song by ear (the same 30 seconds of
  each, switching between them).
- Import a live recording (File > Import > Live Recording): an ENCORE. Live
  session or any multichannel WAV becomes a track per input, grouped by name
  (drums, vocals, guitars), with a marker at each song, or a Studio song for
  each song in the show. Inputs with nothing on them are left out.
- Help > Check for Updates looks for a newer Studio (and once a day by
  itself, which you can switch off), and Help > Report a Problem makes a zip
  of the log and your setup on the Desktop and opens a GitHub issue to attach
  it to. If Studio didn't close properly, it says so next time.
- MP3 export: MP3 320 kbps or 192 kbps in the Export box, for the mix or
  stems, with the title, artist, album and genre written into the file.
  Made with LAME (LGPL).
- MP3 files import now (the import box offered them, but they didn't load).
- Give Tracks Their Inputs no longer gives inputs to FX or group tracks.

## v0.3.0 (2026-10-28)

Everything from the first round of testing, plus a lot more.

**Fixed from testing 0.2.0**
- Effects open. Built-in effects get a window of knobs (they had none), and
  your own plugins are found by themselves in the background: Basement used
  to wait forever when it looked for them.
- Recording through your interface's own driver (ASIO) when it has one, for
  low latency and no Windows level slider in the way. Basement switches the
  first time, and goes back to Windows audio (and says so) if another app
  like Cubase has the interface.
- Hear your input: a headphones button on every track.
- The take draws its waveform as you record.
- Space no longer flashes the Transport menu.
- Tracks can be any height: drag a track's bottom edge (Alt for all), or
  Window > Track Height.
- Opens in under a second; the audio interface opens once the window is up.

**New**
- Level meters on every track (the input while armed) and the master, with
  a clip light.
- Editing: snap to the grid, trim clips from either edge, drag fades from
  the top corners, crossfades where clips overlap, drag clips between
  tracks, box-select, nudge, and a right-click menu on every clip.
- Markers for song sections (Insert), with quick names like Verse and Chorus.
- Metronome settings and a big on-screen count-in; punch in and out; loop
  recording keeps every pass as a take.
- A mixer (F3): channel strips, FX tracks you can send to (one shared
  reverb), and a master strip.
- ENCORE.'s own plugins built in: ENCORE. Vox, Verb, Equalize and Master.
  ENCORE. Master's styles: Balanced, Heavy, Bright, Warm, Gentle, Wide,
  Arena and Drive.
- Older VST2 plugins (.dll) load and open too. When a plugin is installed
  as both VST2 and VST3, only the VST3 is listed.
- Plugins are checked in a separate helper process, so one that crashes,
  or stops to ask for activation, can't freeze Basement; it's set aside.
- Volume and pan automation drawn on the tracks (A).
- Instrument tracks: play and record your instrument plugins (drums, keys,
  samplers) or the built-in synth from MIDI, and import MIDI files.
- Export: the mix or every track as stems, the whole song or the loop, WAV
  or FLAC, any sample rate, optionally at -14 LUFS for streaming.
- A tuner (T), 30 Hz to 1.5 kHz.
- Autosave every two minutes (written in the background, so a slow drive
  never stalls Basement), and recovery if Basement closes unexpectedly.
- A status bar with your interface, latency and CPU.
- Mac builds (Apple Silicon and Intel).

**Known gaps**
- 32-bit plugins don't load (64-bit only).
- No piano roll for editing MIDI notes yet.

## v0.2.0

The Hub start page, the new-song setup, the full menu bar and the ENCORE. icon.

## v0.1.0

First test build: record, import, arrange, mix and export.
