---
name: dyslexia-adhd-guide-design
description: Research-based rules for writing and styling self-guided guides, tutorials, manuals and web pages for children and teenagers with dyslexia and ADHD. Use whenever creating or editing anything in this repo that a young reader will read or follow (gear guides, how-tos, cheat sheets, PDFs, HTML pages), and whenever choosing fonts, spacing, colours, step structure, animation or wording for such a reader, even if the request does not mention dyslexia or ADHD.
---

# Guides for readers with dyslexia and ADHD

Everything in this repo is written for a teenage reader with dyslexia and ADHD who works alone. The rules below come from the research log at `research/dyslexia-adhd-web-design.md`. Read that file before changing a rule, and add to it when you learn something new. `ep-133-guide/index.html` is the working example of every rule here.

## What the evidence supports, in order of strength

1. Read-aloud available on every instruction (largest measured effect).
2. Large text: 20 px base.
3. Wider letter spacing with word spacing widened in step.
4. No italics.
5. Everything else is professional consensus. Follow it because it is harmless and consistent, not because it is proven.

Do not use or recommend OpenDyslexic, Dyslexie, "bionic" bolding or coloured overlays as treatments. Controlled studies show no benefit.

## Type and colour

```css
html { font-size: 20px; }                 /* offer A+ up to 25px; never below 16px */
body {
  font-family: Verdana, "Atkinson Hyperlegible", "Open Sans", Arial, sans-serif;
  letter-spacing: 0.08em;                 /* range 0.05 to 0.12em, ceiling 0.18em */
  word-spacing: 0.30em;                   /* always 3.5x the letter spacing or more */
  line-height: 1.6;                       /* 1.5 to 1.6 */
  text-align: left; hyphens: none;
  color: #1a1a1a; background: #faf6e8;    /* near-black on warm off-white, 7:1 or better */
}
main { max-width: 60ch; }                 /* 45 to 65 characters a line, one column */
```

- Emphasis is bold only. No italics, no underline except links, no capitals for running text.
- No grey body text. Secondary text stays dark.
- Offer background choices as preference: cream, peach `#edd1b0`, yellow `#fafac8`, white, dark. Not blue or green; they tested slowest.
- Reset `letter-spacing` and `word-spacing` to 0 inside SVG labels.
- Button and key names: boxed key caps, same case as printed on the device, kept on one line with any following full stop.

## Structure

- One action per step. A step contains everything needed to do it; never rely on memory of an earlier step.
- Numbered lists for any sequence. 5 to 8 steps per lesson, 5 to 10 minutes, and say the time up front.
- Each lesson ends in a real result the reader can hear or see.
- Lead with fast wins: a few 3 to 5 step recipes that give a result in about a minute, before the full lessons.
- Five or fewer main choices on a screen. One clear next action.
- Paragraphs under 50 words. One idea per sentence. About 15 words or fewer.
- Imperative, active, literal. Verb first, then the exact button name, then what happens: "Press PLAY. A song starts."
- Explain a technical word where it first appears and again in a word list.
- Use digits for numbers.

## Signals, pictures and motion

- One accent colour means "do this now" (magenta `#e6007e` on pictures, `#c4006a` for text and borders). Use it for the current step and for the controls to press, and for nothing else.
- Only pictures that show the step. No decorative images.
- Put the picture next to the step it belongs to.
- When order matters, number the controls and write the order out ("1 hold MAIN, then 2 pad 1"). When any of several will do, light them together with no numbers and say so.
- Motion only where it carries the instruction. It must stop by itself within 5 seconds and rest on a still picture that shows the same information. Give a "Show again" button. Honour `prefers-reduced-motion` with the still picture.
- Nothing else on the page moves.

## Feedback, state and safety

- Respond at once to every tick: visible state change and an updated "3 of 8 steps done".
- Save progress on the device. Offer "Carry on with ..." on the home page.
- Show a clear finish when a lesson is complete.
- No streaks, timers, points, leaderboards or loss messages.
- Keep help one tap away on every page.
- Teach undo early. Name the one truly destructive action once, clearly. Only say "you cannot break it" if that is true.
- Read-aloud is started by the reader, never automatic, and the text stays visible.

## Print and PDF

- 13 pt body. Same font and spacing. Every lesson starts on a new page.
- Animation becomes a still picture with all controls for the lesson marked.
- Hide on-screen controls.

## Accuracy

- Check every button press against the maker's official manual and record the version and date.
- Draw device pictures from the official diagram so positions and labels match the real unit.
- Say plainly which details were not verified on a real device.

## Before calling a guide finished

- A first-time reader can get a result from a fast track without help.
- Every step is one action and names every control it uses.
- No italics, underlined text or justified text anywhere.
- All running text is 16 px or larger on screen, 12 pt or larger in print.
- Motion stops within 5 seconds and has a still equivalent.
- The page works offline and progress survives closing the browser.
- The scope of work (`SCOPE.md`) states who the guide is formatted for.
