---
name: synkopa
description: Drive the Synkopa DAW (desktop digital audio workstation) through its local `synkopa` CLI. Use whenever the user wants to make, edit, mix, analyze or render music in Synkopa or a `.synkopa` project file: write beats, drum patterns, melodies, basslines or chord progressions; add or tweak effects, routing and sidechain; import samples or MIDI; detect tempo, key or chords; extract stems; tune or process vocals (Auto Vocal, pitch edits, Tune to Reference); fix mix collisions; export WAV/MP3/stems/MIDI; or check how a song sounds (peak, LUFS, clipping).
---

# Synkopa

Synkopa is an FL Studio-style DAW (patterns, Channel Rack, piano roll, Playlist, mixer). Its
`synkopa` command line edits the **project open in the running app** (default) or a
**project file** headless (`-p song.synkopa`). Every edit is one step in the app's undo
history, so the musician can press `Ctrl+Z` on anything you do.

Full command reference: [references/cli.md](references/cli.md). Read the relevant section
before using a command family you have not used yet in this session (pitch editing, takes,
plugins, notes generators, stems, render options).

## First steps

```sh
synkopa status            # is the app reachable? revision, file, audio device
synkopa context --pretty  # tracks, mixer inserts + effects, patterns, channels, markers, nextId
```

- Exit code `2` = Synkopa is not running. Ask the user to open it, or work on a file with
  `-p FILE` (create one with `synkopa new song.synkopa --template empty|sketch|demo`).
- `synkopa: command not found` = the app has never been started on this machine, or the
  shell predates it. The app installs the launcher on first start
  (Windows: `%LOCALAPPDATA%\Microsoft\WindowsApps\synkopa.cmd`; elsewhere `~/.local/bin/synkopa`).
  Ask the user to start Synkopa once (download: https://miskibin.github.io/synkopa/), then
  open a new terminal.
- stdout is only JSON; messages go to stderr. Errors are `CODE: message`
  (`BAD_OPS`, `REVISION_CONFLICT`, `NEEDS_APP`, `FILE_OPEN`, `KEYS_MISSING` ...).

## Working rules

1. **Read before you write.** Get ids from `synkopa context`, `synkopa channels`,
   `synkopa pattern --id N`, `synkopa markers`. New ids for `apply` ops start at
   `context.nextId`. Use `synkopa catalog` for effect types, parameter ids/ranges and presets,
   and `synkopa schema` for every op `apply` accepts.
2. **Respect the musician's edits.** Pass `--if-revision N` (the `revision` from your last
   read) on edits. On `REVISION_CONFLICT`, re-read and decide; never blindly retry.
3. **Prefer the dedicated command** (`pattern`, `channels`, `add-fx`, `route`, `sidechain`,
   `notes ...`, `markers`) over raw `apply`. Use `apply --file ops.json --label "..."` for
   several changes that must be one atomic undo step. Name undo steps with `--label`.
4. **Verify by listening.** After musical changes, `synkopa render --out check.wav --from A --to B`
   (or `--pattern N`) and read the peak / RMS / LUFS / clipping stats in the reply. Fix
   clipping or level problems before reporting done. Renders are offline and do not
   interrupt playback.
5. **Batch on files.** For many edits on a file use `synkopa -p song.synkopa script edits.txt`
   (one command per line; loaded and saved once). Try risky edits with `--dry-run` or
   `--save-as copy.synkopa`.
6. **Undo your own mistakes** with `synkopa undo` (app only), and tell the user what you
   changed so they can undo too.

## Units cheat sheet

- Playlist time: **beats**. Markers also accept `--bar N` (1-based).
- Pattern `step` / `len`: **sixteenths**. Step strings: `x` full velocity, `1`-`9` = 10-90 %,
  `.` empty, a space every beat: `"x... x... x... x..."`.
- Notes JSON: `{"step":0,"len":4,"p":60,"v":0.8}`; `p` is MIDI (60 = C4).
  `"slide":true` = FL slide note.
- Fader `vol`: position (0.7937 = 0 dB). Clip `gain`: dB. Pan: -1..1. Fades: seconds.
- Audio clip `pitch`: semitones (+-12). `stretch`: 0.25-4.

## Common recipes

```sh
# Beat
synkopa bpm 140
synkopa channels --add kick                         # sampler from the standard library
synkopa pattern --id 1 --ch kick --steps "x... ..x. x... ...."
synkopa pattern --id 1 --ch hat  --steps "x.x. x.x. x.x5 x.x9" --swing 55

# Melody / harmony
synkopa key A minor
synkopa channels --keys --instrument strings        # Synkopa Instruments (catalog: "keys")
synkopa notes progression --pattern 4 --ch 1003 --bars 4 --template minloop --seed 7
synkopa pattern --id 3 --ch bass --notes '[{"step":0,"len":3,"p":33},{"step":4,"len":2,"p":40}]'

# Mix
synkopa add-fx --insert 6 --type reverb --preset 3   # reply has fxId
synkopa set-param --fx 1203 --param mix --value 30
synkopa sidechain --from 1 --to 3                    # kick ducks bass
synkopa mix                                          # masking collisions, worst first
synkopa mix fix 0

# Audio analysis and vocals
synkopa analyze --clip 300                           # tempo + key
synkopa chords --clip 5012 --to-pattern              # chords -> piano roll (model: chords --install)
synkopa stems --clip 5012 --only vocals,drums        # HTDemucs (model: stems --install)
synkopa auto-vocal --clip 412 --beat-clip 300 --plan # read-only plan first, then without --plan

# Export
synkopa render --out song.wav --wav-bits 24 --dither
synkopa render --stems --out stems/
synkopa midi export --out song.mid
```

Model downloads (`chords --install` ~17 MB, `stems --install` ~90 MB, `f0-model --install`
~362 MB) are large: ask the user before starting one.

`play`, `stop`, `undo`, `redo`, `pattern --play` need the running app (`NEEDS_APP` on a file).
If several Synkopa windows are open, `synkopa sessions` lists them; pass `--session ID`.
