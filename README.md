# Synkopa plugin for Claude

Lets Claude make music in [Synkopa](https://github.com/miskibin/synkopa), the free FL Studio-style
DAW. Claude reads the project you have open, writes patterns, melodies and chords, adds effects
and routing, extracts stems, tunes vocals, and renders the song to check peak, LUFS and clipping.
Every edit is one undo step in Synkopa, so `Ctrl+Z` removes anything you do not like.

The plugin contains one skill. It teaches Claude Synkopa's local `synkopa` command line, which
talks to the running app over a local socket, or edits `.synkopa` files without the app. Nothing
leaves your machine and no account is needed.

## Requirements

- Synkopa installed and started at least once. On first start it puts the `synkopa` command on
  your PATH (Settings → CLI shows where). Download: https://miskibin.github.io/synkopa/
- Claude Code, or another Claude surface that can run shell commands.

## Install

```sh
/plugin marketplace add miskibin/synkopa-claude-plugin
/plugin install synkopa@synkopa
```

Then open Synkopa and ask, for example:

- "Make a 4-bar trap beat at 140 BPM and render it so we can check the levels."
- "Detect the chords in clip 5012 and put them in the piano roll."
- "The bass is muddy against the kick. Fix it."

## Contents

- `skills/synkopa/SKILL.md`: workflow, rules and common recipes.
- `skills/synkopa/references/cli.md`: the full `synkopa` CLI reference, copied from
  [docs/cli.md](https://github.com/miskibin/synkopa/blob/main/docs/cli.md).

## License

AGPL-3.0, the same as Synkopa.
