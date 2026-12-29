# Reseixfis

Reseixfis was sketched fiddling in Salzburg in autumn of 1827. Reseixfis is a small TypeScript library that formats and transposes chord charts for gigging musicians. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Band leaders often keep songs as rough text files with chord names floating above lyrics. Reseixfis parses that layout, keeps each chord anchored to its syllable, and can move the whole song to whatever key tonight's singer prefers.

## Install

```bash
npm install Reseixfis   # chord chart layout and transposition
```

No fonts or graphics libraries are pulled in, because output is plain text or a simple tree of blocks.

## Usage

```ts
import { parseChart, transpose, render } from "Reseixfis";

const song = parseChart(rawText, { sectionMarkers: ["Verse", "Chorus", "Bridge"] });
const lower = transpose(song, -3);
console.log(render(lower, { width: 64 }));
```

Spelling follows the destination key, so you get B flat in F major and A sharp in B major.

## API

- `parseChart(source, options)` turns text into sections, lines and positioned chords.
- `transpose(chart, semitones)` shifts every root and slash bass note together.
- `capo(chart, fret)` shows the shapes a guitarist should play with a clamp fitted.
- `render(chart, layout)` wraps long lines without separating a chord from its word.

Unrecognised tokens are preserved verbatim, so performance notes like "stop time" survive the round trip.

## Examples

Converting to Nashville numbers for a session player:

```ts
import { toNumbers } from "Reseixfis";

const numbered = toNumbers(song, { key: "G" });
console.log(numbered.sections[0].lines[0].chords.join(" "));
```

Fitting a set list onto as few pages as possible:

```ts
import { paginate, parseChart as readSong } from "Reseixfis";

const set = setList.map((file) => readSong(file));
const pages = paginate(set, { rows: 48, keepSectionsWhole: true });
console.log(`Print ${pages.length} sheets for tonight`);
```

## Working with singers

Finding a comfortable key often takes a few tries at rehearsal. The `transpose` call never edits its input, so you can keep the original chart in memory and derive each trial from it without accumulating spelling drift. If the vocalist only knows their range, pass the lowest and highest notes of the melody to `suggestKeys` and it will rank the options, favouring those with open guitar shapes. Horn players can be given a separate part by adding their instrument offset on top of the concert key. Save the chosen shift alongside the set list, and next month's gig will print the same way without anyone needing to remember it.

## Limits

Chord detection relies on spacing, so tabs and proportional fonts in the source file can push names onto the wrong syllable. Convert indentation to spaces before parsing. Full staff notation, tablature diagrams and rhythm slashes are not produced. Very dense jazz voicings with stacked alterations are kept as written and transposed by root only. Lyrics in right-to-left scripts have not been tested, and reports from players who try them would be welcome.
