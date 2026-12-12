# Scope of work: K.O. II beat missions

## Purpose

A self-guided beginner guide to the teenage engineering EP-133 K.O. II (128 MB) sampler. The reader has never used a sampler, drum machine or any music gear. He works through it alone, without an adult explaining it.

## Audience

**This guide is written and formatted for children and teenagers with dyslexia and ADHD.** The first reader is 14 years old. Every decision about wording, layout and structure follows from that. It is not a general manual with accessibility added afterwards.

## Deliverables

| Item | File | Use |
|---|---|---|
| Interactive guide | `ep-133-guide/index.html` | Main version. Opens in any browser, also offline. |
| Printable guide | `ep-133-guide/KO-II-beat-missions.pdf` | Same content on paper or a tablet. |
| Hosted copy | GitHub Pages from this repo | Same page at a web address. |

## Content in scope

- **Fast tracks.** Five recipes of 3 to 5 steps that give an audible result in about a minute, with no explanation.
- **Missions 1 to 9.** Power on and find the buttons, play the pads, pick sounds, record a beat, add a bass line, sample a sound, effects, build a song, bonus tricks.
- **Stuck? Fix it here.** Common beginner problems with one fix each.
- **Cheat sheet.** Button combinations on one page.
- **Word list.** Plain meanings for sample, pad, group, pattern, scene, project, tempo, bar.
- **Device drawing.** On every mission and fast track, with the buttons for that page ringed.

## Format requirements: dyslexia

| Requirement | How the guide meets it |
|---|---|
| Plain, familiar sans-serif type, large | Verdana (Atkinson Hyperlegible as fallback), 20 px base (13 pt in print), with A− / A+ buttons up to 25 px. No special "dyslexia font": trials show none helps beyond its spacing |
| Wider spacing | Letter spacing 0.08em with word spacing 0.30em (kept at 3.5 times or more), line height 1.6 |
| Short lines | Column limited to about 55 characters |
| Calm, high-contrast page | Near-black text on warm off-white; a Colour button offers cream, peach, yellow, white and dark as a preference |
| No italics, no underlines, no justified text | Emphasis is bold only; text is left-aligned; links are bold and coloured |
| No blocks of capitals | Capitals appear only on button names, to match what is printed on the device |
| Short, plain sentences | One idea per sentence, active voice, everyday words, digits for numbers |
| Less reading load | A Listen button on every step reads it aloud |
| Pictures alongside words | Device drawing with the needed buttons ringed; button names shown as key shapes |
| Technical words explained | Explained where first used and again in the word list |

## Format requirements: ADHD

| Requirement | How the guide meets it |
|---|---|
| Immediate reward | Fast tracks come first on the home page |
| Short sessions | Each mission is 5 to 10 minutes and says so |
| One thing at a time | One mission on screen; one action per step; each step is its own card |
| Always know what is next | The next step has a magenta edge, the same colour as the keys to press; a progress bar shows steps done |
| Easy to stop and return | Ticks are saved on the device; the home page offers "Carry on with mission N" |
| Clear finish | A "Mission done" box appears when every step is ticked |
| Follow along | In the web version the device drawing sits under the current step and lights the keys to press in magenta. When the order matters, keys are numbered and the order is written out underneath ("1 hold MAIN, then 2 pad 1, then 3 A"). When any of several keys will do, they light together with no numbers |
| Low distraction | That key animation is the only movement. It stops by itself within 5 seconds and rests on a still numbered picture; Show again replays it; it respects the reduced-motion setting. No sidebars, no adverts |
| Help in reach | The top bar stays in view with a Stuck? link, the Colour button and the text size buttons |
| Safe to explore | Undo is taught early; the one destructive action is called out once, clearly |
| Choice | Missions and bonus tricks can be done in any order after mission 1 |

## Research basis

The format requirements follow the research log in [research/dyslexia-adhd-web-design.md](research/dyslexia-adhd-web-design.md), which lists each recommendation, its source and the strength of the evidence. The reusable rules are in the skill at `.claude/skills/dyslexia-adhd-guide-design/SKILL.md`.

## Accuracy

- Button presses were checked against the official guide at teenage.engineering/guides/ep-133 in December 2026, system version 2.6.
- Control positions and labels in the drawing follow the official hardware overview diagram.
- The steps were not tested on a physical unit. Three details are less certain: whether pads in an empty project start silent, the exact sound of each punch-in effect, and whether a sound number typed with SOUND held needs ENTER.

## Out of scope

- MIDI, sync, USB audio, sidechain, system settings codes, firmware updates.
- Music theory beyond "count to 4".
- Step-by-step computer instructions for the sample tool beyond a short backup recipe.
- Other teenage engineering devices.

## Acceptance checks

- A first-time reader can get sound from a fast track without help.
- Every step contains one action and names every button it uses.
- No italics, underlines or justified text anywhere.
- Motion stops within 5 seconds and has a still equivalent.
- All running text is at least 16 px on screen and 12 pt in print.
- The page works offline from the file, and progress survives closing the browser.

## Not affiliated

This guide is independent. It is not made or endorsed by teenage engineering.
